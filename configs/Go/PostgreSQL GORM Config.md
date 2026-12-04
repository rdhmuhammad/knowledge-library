---
title: Go PostgreSQL and GORM Connection Config
tags: configs, backend, golang, postgres, gorm, database
when: configuring PostgreSQL connection, ENVIRONMENT-based host switching, or GORM logger/batch settings in Go
---

# Go PostgreSQL and GORM Connection Config

> [!note]
> **Status in `base-be-golang`**: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) currently uses **MySQL** (`gorm.io/driver/mysql` in `pkg/db/default.go`). This document serves as an alternative PostgreSQL dialect reference following the same `ENVIRONMENT`-switch and `gorm.Config` pattern used in `base-be-golang/pkg/db/default.go`.

## Environment Variables (PostgreSQL Dialect Reference)

| Variable | Example / Default | Purpose |
| --- | --- | --- |
| `POSTGRES_USER` | `postgres` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `password` | PostgreSQL password |
| `POSTGRES_DB` | `app_db` | PostgreSQL database name |
| `POSTGRES_PORT` | `5432` | PostgreSQL TCP port |
| `ENVIRONMENT` | `development` / `staging` / `docker` | Host selector: `development` -> `POSTGRES_HOST_DEV`, `staging` -> `POSTGRES_HOST_STAG`, `docker` -> `POSTGRES_HOST_DOCKER` |
| `POSTGRES_HOST_DEV` | `localhost` | Host used when `ENVIRONMENT=development` |
| `POSTGRES_HOST_STAG` | `localhost` | Host used when `ENVIRONMENT=staging` |
| `POSTGRES_HOST_DOCKER` | `postgres` | Host used when `ENVIRONMENT=docker` |
| `DB_LOG_MODE` | `2` (Error) | GORM log verbosity: `1`=Silent, `2`=Error, `3`=Warn, `4`=Info |

> [!warning]
> When mirroring `pkg/db/default.go`'s `switch os.Getenv("ENVIRONMENT")` pattern (`development`, `staging`, `docker`), include a `default` branch (or validate `host != ""`) so other values like `"production"` do not leave `host` empty.

## Connection Startup Flow (`gorm.io/driver/postgres`)

Build a PostgreSQL DSN directly:

```text
host=<host> user=<username> password=<password> dbname=<dbName> port=<port> sslmode=disable TimeZone=UTC
```

And open GORM with the same `gorm.Config` settings as `base-be-golang/pkg/db/default.go`:

```go
gorm.Open(postgres.Open(dsn), &gorm.Config{
	CreateBatchSize: 500,
	Logger:          logger.Default.LogMode(logger.LogLevel(logLevel)),
})
```
