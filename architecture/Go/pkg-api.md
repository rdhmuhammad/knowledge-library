---
title: Go shared/api server bootstrap and registration
tags: backend, golang, api, dependency injection, gin
when: when wiring the HTTP API server or registering HTTP routers
---

# Go `shared/api`

## Summary

`shared/api` is the API server composition package in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). It creates the Gin server and shared infrastructure, accepts HTTP router registrations, then starts the server. The executable entry point lives in `cmd/api/api.go`; this package owns the reusable server setup.

The package follows this lifecycle:

`api.Default()` → `app.Register(...)` → `app.Start()`

## Main API

| API | Purpose |
| --- | --- |
| `Default() *Api` | Creates the Gin engine, CORS/Sentry middleware, MySQL DB connection (`db.Default()`), Redis cache (`cache.Default()`), and MinIO storage (`miniostorage.NewConnection(...)`). |
| `Register(r func(dbConn *gorm.DB, port base.Port, controller base.BaseController) Router)` | Calls a factory with `*gorm.DB`, `base.Port`, and `base.BaseController`; appends the returned `Router` to `a.routers`. |
| `Start() error` | Mounts all registered routers under `/api/v1` and runs Gin on `0.0.0.0:<APP_PORT>`. |

HTTP routers implement `api.Router`:

```go
type Router interface {
	Route(handler *gin.RouterGroup)
}
```

`Register` invokes the factory callback immediately and appends the returned `Router` to the `Api` instance.

## Minimal use from an entry point

The entry point loads configuration before `Default()`, registers the controllers, and starts the server:

```go
start := api.Default()

start.Register(func(dbConn *gorm.DB, port base.Port, ctrl base.BaseController) api.Router {
	return controller.NewAuthController(dbConn, port, ctrl)
})

if err := start.Start(); err != nil {
	panic(err)
}
```

The package mounts every HTTP router under `/api/v1`. A router adds its own path below that group (e.g., `/auth/login` becomes `/api/v1/auth/login`).

## Dependency injection

`Register` provides each controller factory with:

- `dbConn *gorm.DB`: the GORM MySQL connection.
- `port base.Port`: common application services built via `base.NewPort(a.db, a.cache, a.reZero)` (`Security`, `ErrHandler`, `Cache`, `Env`, `Davinci`, `Mailing`, `Clock`).
- `controller base.BaseController`: HTTP controller helpers built via `base.NewBaseController(a.db, a.cache)` (`Mapper`, `Enigma`, `Security`, `Idem`).

This keeps route construction in `cmd/api/api.go` while centralizing shared infrastructure in `shared/api`.

## What `Default()` does

`Default()` is an opinionated bootstrap with startup side effects:

1. Initializes Sentry using `ENVIRONMENT` (note: `Dsn: os.Getenv("")` is currently empty in `shared/api/default.go`).
2. Creates a `gin.Default()` engine and installs `middleware.AllowCORS()`, `sentrygin.New(...)`, and `middleware.SentryMiddleware()`.
3. Opens the MySQL connection via `db.Default()` — panics if connection fails.
4. Creates the Redis cache client via `cache.Default()`.
5. Creates the MinIO storage client via `miniostorage.NewConnection(...)` using `MINIO_ENDPOINT`, `MINIO_BUCKET`, `MINIO_ACCESS_KEY`, and `MINIO_SECRET_KEY`.

## Special cases and limits in the current implementation

- `Start()` reads `APP_PORT` and binds to `0.0.0.0:<APP_PORT>`. Ensure `APP_PORT` is set in the environment.
- `Api` has a `reZero *logger.ReZero` field which is not initialized in `Default()` (remains `nil` when passed to `base.NewPort`), and `minioStr` is stored on `Api` rather than included in `base.Port`.
- `Start()` calls `a.server.Run` directly; it does not expose a graceful HTTP shutdown hook.
- Configuration flags (`-env`), `godotenv` loading, and `IAM_MODULE_OFF` toggling belong in `cmd/api/api.go`, not inside `shared/api`. See [CMD.md](CMD.md) for the entry-point pattern.

## Source files reviewed

- `base-be-golang/shared/api/api.go` — `Api`, `Router` interface, and `Start()`.
- `base-be-golang/shared/api/default.go` — default server and dependency initialization.
- `base-be-golang/shared/api/register_api.go` — `Register` callback wiring `base.NewPort` and `base.NewBaseController`.
- `base-be-golang/cmd/api/api.go` — executable wiring example.
