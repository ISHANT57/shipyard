# Shipyard

A local-first developer automation platform, written in Go: submit a
repository and get back a pass/fail verdict from a pipeline of lint, test,
security and build stages run in isolated containers.

[![ci](https://github.com/ISHANT57/shipyard/actions/workflows/ci.yml/badge.svg)](https://github.com/ISHANT57/shipyard/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

Shipyard is being built in phases (see [docs/phases](docs/phases/README.md)).
The goal is that you submit a repository, Shipyard detects the project type,
runs each stage in a throwaway container, stores the reports as artifacts and
tells you whether the project passed and why.

**What works today:** the control-plane API (project registration, pipeline
submission with idempotency keys, health and readiness probes), the PostgreSQL
schema, and a durable PostgreSQL-backed job queue with a worker process. The
worker currently runs a placeholder handler that only logs. Container
execution, project-type detection, artifact storage and observability are
planned for later phases and not implemented yet.

## Features

Implemented:

- **Control-plane HTTP API** (`cmd/shipyard-api`) on Go's standard `net/http`
  router: `GET /healthz`, `GET /readyz` (checks the database),
  `POST /projects`, `POST /pipelines`.
- **Idempotent pipeline submission**: `POST /pipelines` takes an
  `idempotency_key`; a repeat key returns the existing pipeline with `200`
  instead of creating a duplicate (`201`).
- **Durable job queue in PostgreSQL** (`internal/queue`): at-least-once
  delivery with fenced completion, claims via `SELECT ... FOR UPDATE SKIP
  LOCKED`, leases and heartbeats, full-jitter exponential backoff, a `dead`
  status after max attempts, a stale-lease reaper, and `LISTEN`/`NOTIFY`
  wake-ups with polling as a fallback.
- **Worker** (`cmd/shipyard-worker`): bounded concurrency pool, per-job
  heartbeats, panic recovery, and graceful drain on `SIGINT`/`SIGTERM`.
- **Operational basics**: JSON structured logging (`log/slog`), request IDs
  (`X-Request-Id`), environment-only configuration with fail-fast validation,
  graceful shutdown, and distroless non-root Docker images.
- **Reversible SQL migrations** for `projects`, `pipelines`, `stages`, `jobs`,
  `job_attempts` and `audit_log`.

Planned (see [docs/phases](docs/phases/README.md)): pipeline DAG scheduling,
sandboxed container execution, security scanning stages, MinIO artifact
storage, OpenTelemetry + Grafana observability, and a CLI/UI.

## Tech stack

- Go (standard library `net/http`, `log/slog`)
- PostgreSQL 16 via [pgx](https://github.com/jackc/pgx), used for both state
  and the job queue
- [golang-migrate](https://github.com/golang-migrate/migrate) for migrations
- [Testcontainers for Go](https://golang.testcontainers.org/) for integration
  tests against a real PostgreSQL
- Docker and Docker Compose for local infrastructure and images
- GitHub Actions CI: gofmt, `go vet`, golangci-lint, race-enabled tests,
  image builds

## How it works

```mermaid
flowchart LR
    client[Client] -->|POST /projects, /pipelines| api[shipyard-api]
    api --> pg[(PostgreSQL<br/>state + jobs table)]
    worker[shipyard-worker] -->|claim / heartbeat / complete<br/>FOR UPDATE SKIP LOCKED| pg
    pg -.->|LISTEN/NOTIFY wake-up| worker
```

The API is the control plane: it records projects and pipelines and never
runs repository code. Workers form the execution plane: each claims a job
from the `jobs` table under a time-limited lease, keeps the lease alive with
heartbeats while the handler runs, and records success or failure. A failed
or abandoned job goes back to `queued` with a backoff delay until it reaches
its attempt limit and is marked `dead`. The design is documented in
[docs/architecture](docs/architecture/system-overview.md) and the decisions
in [docs/adr](docs/adr/README.md).

## Getting started

### Prerequisites

- Go 1.25.11 or newer (see `go.mod`)
- Docker with Docker Compose
- The `migrate` CLI:
  `go install -tags postgres github.com/golang-migrate/migrate/v4/cmd/migrate@latest`
- Optional: `golangci-lint` for `make lint`

### Run locally

```sh
make compose-up    # start PostgreSQL on localhost:5433
make migrate-up    # apply migrations
make build         # builds bin/shipyard-api and bin/shipyard-worker

./bin/shipyard-api      # listens on :8080
./bin/shipyard-worker   # in a second terminal
```

Try the API:

```sh
curl localhost:8080/readyz
curl -X POST localhost:8080/projects \
  -d '{"name":"demo","repo_url":"https://github.com/example/demo"}'
curl -X POST localhost:8080/pipelines \
  -d '{"project_id":"<id from the previous response>","idempotency_key":"run-1"}'
```

Stop the database with `make compose-down`.

### Configuration

All configuration is read from environment variables. Defaults target the
local Compose stack, so none are required for local development.

| Variable | Used by |
| -------- | ------- |
| `SHIPYARD_API_ADDR` | API listen address |
| `SHIPYARD_DATABASE_URL` | API and worker |
| `SHIPYARD_WORKER_ID` | worker |
| `SHIPYARD_WORKER_CONCURRENCY` | worker |
| `SHIPYARD_WORKER_POLL_INTERVAL` | worker |
| `SHIPYARD_WORKER_LEASE` | worker |
| `SHIPYARD_WORKER_REAP_INTERVAL` | worker |
| `SHIPYARD_WORKER_DRAIN_TIMEOUT` | worker |

The Makefile's migrate targets read `DATABASE_URL`.

### Development

```sh
make fmt-check   # gofmt check (as in CI)
make vet
make lint
make test        # go test ./... -race -cover (integration tests need Docker)
```

## Project structure

```text
cmd/shipyard-api/       control-plane HTTP server and Dockerfile
cmd/shipyard-worker/    queue worker and Dockerfile
internal/config/        environment configuration and validation
internal/store/         PostgreSQL access for projects and pipelines
internal/queue/         durable job queue
internal/worker/        worker pool, heartbeats, reaper, shutdown
internal/testdb/        Testcontainers PostgreSQL helper for tests
migrations/             SQL migrations (golang-migrate)
deployments/compose/    local Docker Compose stack
docs/                   product docs, architecture, ADRs, phase tracker
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
Changes are tracked in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
