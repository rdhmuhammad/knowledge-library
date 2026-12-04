---
title: Go Environment Variables and Docker Deployment Config
tags: configs, backend, golang, env, docker, deployment
when: configuring environment variables, CLI flags, Dockerfile builds, or Docker Compose services for Go APIs
---

# Go Environment Variables and Docker Deployment Config

Reference implementation: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`go.mod`: `module base-be-golang`, `go 1.23.0`, `toolchain go1.23.10`).

## Environment Loading and `pkg/environment`

`cmd/api/api.go` blank-imports `github.com/joho/godotenv/autoload` and loads an env file via `github.com/joho/godotenv`, defaulting to `.env.stag`:

```go
var envFile string
flag.StringVar(&envFile, "env", ".env.stag", "Provide env file path")
flag.Parse()
err := godotenv.Load(envFile)
if err != nil {
	log.Println(err)
	panic(err)
}
```

> [!note]
> `cmd/api/api.go` panics if `godotenv.Load(envFile)` returns an error, so `.env.stag` (or the path passed to `-env`) must exist at startup.

`pkg/environment/environment.go` wraps `os.Getenv` in `ENV`:

| Method | Behavior |
| --- | --- |
| `Get(key)` | Returns `os.Getenv(key)` as string |
| `CheckFlag(flag)` | Parses via `strconv.ParseBool`; returns `false` on empty/invalid |
| `GetInt(key, defaultValue)` | `strconv.ParseInt(..., 10, 64)`; falls back to `defaultValue` on error |
| `GetUint(key, defaultValue)` | `strconv.ParseUint(..., 10, 64)`; falls back to `defaultValue` on error |
| `GetFloat(key, defaultValue)` | `strconv.ParseFloat(..., 64)`; falls back to `defaultValue` on error |
| `GetBranchID()` | Calls `GetUint("BRANCH_ID", 1)` |

## Application Env Vars

Observed in `.env.example`, `cmd/api/api.go`, and `shared/api/api.go`:

### `.env.example`

```env
APP_PORT=8999

# Standalone Kafka consumer example (optional for the HTTP API)
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
KAFKA_TOPIC=example.events
KAFKA_CONSUMER_GROUP=base-be-golang-example
```

### Runtime Env Vars Used by `cmd/api/api.go` & `shared/api/api.go`

| Variable | Example / Default | Purpose |
| --- | --- | --- |
| `APP_PORT` | `8999` | HTTP listen port (`0.0.0.0:<APP_PORT>`) in `shared/api/api.go` |
| `ENVIRONMENT` | `stag` / `dev` / `prod` | Selects MySQL config in `pkg/db/default.go` and Sentry environment in `shared/api/default.go` |
| `IAM_MODULE_OFF` | `false` | Boolean flag checked in `cmd/api/api.go` to skip registering `iam_module` controllers when `true` |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Kafka broker bootstrap list for `cmd/consumer` |
| `KAFKA_TOPIC` | `example.events` | Kafka topic for `cmd/consumer` |
| `KAFKA_CONSUMER_GROUP` | `base-be-golang-example` | Kafka consumer group for `cmd/consumer` |

## Optional Deployment Patterns (Not Included in `base-be-golang`)

> [!note]
> `Dockerfile`, `deployment/*` scripts/Compose files, and `cmd/scheduler` are **not** present in `https://github.com/rdhmuhammad/base-be-golang`. The patterns below are optional deployment references when containerizing a `base-be-golang`-based service.

### Optional Multi-Stage `Dockerfile` Pattern

- **Builder**: Build `./cmd/api/api.go` (and `./cmd/consumer` if used) with `-trimpath -ldflags="-w -s"`. Note `base-be-golang` uses pure-Go `github.com/segmentio/kafka-go`, so CGO is not required for Kafka.
- **Runtime (`debian:bookworm-slim` or `alpine`)**:
  - Set `TZ=UTC`, `APP_PORT=8999`, `GIN_MODE=release`.
  - Copy runtime assets required on disk (e.g., `resource/message`, and `resource/mailing` if email templates are added).
  - Create or mount `.env.stag` (or pass `-env`) since `cmd/api/api.go` calls `godotenv.Load(envFile)` and panics if missing.
  - Run as a non-root user (e.g., UID/GID `10001`).

### Optional Docker Compose Service Layout

- **Services**: `api`, `consumer` (`cmd/consumer`), `mysql` (`mysql:8.0`), `redis` (`redis:7.4-bookworm`), `minio`, and `kafka`.
- **Networking**: Attach services to a shared Docker network and override `DB_HOST` / `REDIS_HOST` / `MINIO_ENDPOINT` / `KAFKA_BOOTSTRAP_SERVERS` to container service names.
