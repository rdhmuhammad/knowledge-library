---
title: Go MySQL and GORM Connection Config
tags: configs, backend, golang, mysql, gorm, database, docker
when: configuring MySQL connection, GORM logger/batch settings, or MySQL Docker setup in Go
---

# Go MySQL and GORM Connection Config

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), MySQL connection setup lives in `pkg/db/default.go` (`db.Default() (*gorm.DB, error)`) using `gorm.io/driver/mysql`, called by `shared/api/default.go`.

## Environment Variables

Observed in `pkg/db/default.go`:

| Variable | Default / Example | Purpose |
| --- | --- | --- |
| `MYSQL_USER` | — | MySQL username |
| `MYSQL_PASSWORD` | — | MySQL password |
| `MYSQL_DATABASE` | — | Target schema name |
| `MYSQL_PORT` | `3306` | MySQL TCP port |
| `ENVIRONMENT` | `development` / `staging` / `docker` | Host selector: `development` -> `MYSQL_HOST_DEV`, `staging` -> `MYSQL_HOST_STAG_DOCKER`, `docker` -> `MYSQL_HOST_DOCKER` |
| `MYSQL_HOST_DEV` | `localhost` | Host used when `ENVIRONMENT=development` |
| `MYSQL_HOST_STAG_DOCKER` | — | Host used when `ENVIRONMENT=staging` |
| `MYSQL_HOST_DOCKER` | — | Host used when `ENVIRONMENT=docker` |
| `DB_LOG_MODE` | `2` (Error) | GORM log verbosity: `1`=Silent, `2`=Error, `3`=Warn, `4`=Info |

> [!warning]
> `pkg/db/default.go` switches on `ENVIRONMENT` (`development`, `staging`, `docker`) with no `default` branch. If `ENVIRONMENT` is unset or set to another value (e.g., `"production"`), `host` remains `""`.

## Connection Startup Flow

`db.Default()` builds the MySQL DSN directly (no ping retry loop and no automatic `CREATE DATABASE`):

```text
<username>:<password>@tcp(<host>:<port>)/<dbName>?charset=utf8mb4&parseTime=True&loc=UTC
```

And opens GORM with:

```go
dbConn, err := gorm.Open(
	mysql.Open(fmt.Sprintf(
		"%s:%s@tcp(%s:%s)/%s?charset=utf8mb4&parseTime=True&loc=UTC",
		username,
		password,
		host,
		port,
		dbName,
	)),
	&gorm.Config{
		CreateBatchSize: 500,
		Logger:          logger.Default.LogMode(logger.LogLevel(logLevel)),
	},
)
```

`shared/api/default.go` calls `db.Default()` and panics if `err != nil`.

> [!note]
> `loc=UTC` and `parseTime=True` are mandatory in the DSN; domain timestamps assume UTC storage.

## Optional Docker MySQL 8.0 Pattern

> [!note]
> Docker Compose and `pkg/migrator` are not included in `base-be-golang`. When running MySQL 8.0 in Docker, configure UTF-8 (`--character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci`) and ensure the target `MYSQL_DATABASE` exists before starting the API.
