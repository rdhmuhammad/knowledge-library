---
title: Go Clean Architecture, Layer Boundaries, and Dependency Port
tags: backend, golang, clean-architecture, hexagonal, layers, dependency-injection
when: when designing layer boundaries, request flow, or shared dependency injection ports in Go services
---

# Go Clean Architecture & Layer Boundaries

## Summary

[`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) organizes business code around hexagonal / clean-architecture boundaries:

`cmd/` (composition root) → `internal/adapter/` (HTTP controllers, custom SQL repositories) → `internal/core/usecase/` (business rules) → `internal/core/domain/` + `pkg/db.GenericRepository` (persistence).

Cross-cutting infrastructure is injected downward via `shared/base` (`Port`, `BaseController`) rather than imported directly inside controllers or use cases.

## Request & Dependency Flow

```text
cmd/api/api.go
  └─▶ shared/api.Default() + Register(...)
        ├─ Wires Gin, CORS, Sentry, MySQL (*gorm.DB), Redis (cache.DbClient), MinIO
        ├─ Injects base.Port (into Usecases)
        └─ Injects base.BaseController (into HTTP Adapters)
              │
              ▼
internal/adapter/controller/*.go  (or iam_module/shared/adapter/controller/)
  ├─ Middleware: Security.Validate(), Security.Authorize(), Idem.Idempotent(name, lockTime)
  ├─ Bind & Validate: ctrl.Enigma.BindAndValidate / BindQueryToFilterAndValidate
  ├─ Delegate: ctrl.uc.<Method>(c.Request.Context(), request)
  └─ Respond: ctrl.Mapper.NewResponse(c, payload.NewSuccessResponse(...), err)
              │
              ▼
internal/core/usecase/<feature>/usecase.go
  ├─ Embeds base.Port (Security, ErrHandler, Cache, Env, Davinci, Mailing, Clock)
  ├─ Enforces business rules & validation
  ├─ Manages transactions via db.NewDBTransaction(uc.dbConn) + trx.GetRepository(...)
  └─ Calls db.NewGenericRepository / db.GetRepository / internal/adapter/repository/<module>_repository.go
```

## Layer Responsibilities & Boundaries

| Layer | Location | Owns | Must NOT Do |
| --- | --- | --- | --- |
| **Composition Root** | `cmd/<app>/`, `shared/api/` | Env loading, DB/cache/storage init, wiring HTTP controllers (`api.Register`). | No business rules or query logic. |
| **HTTP Adapters** | `internal/adapter/controller/`, `iam_module/shared/adapter/controller/` | Route definitions (`Route(*gin.RouterGroup)`), auth/idempotency middleware, input binding (`Enigma`), single usecase call, response mapping (`Mapper.NewResponse`). | No business decisions, no direct GORM queries, no `http.Status*` error switching. |
| **Usecase** | `internal/core/usecase/<feature>/`, `iam_module/internal/core/usecase/` | Feature-scoped business logic, `dto.go` request/response/projection structs, transactions, `localerror` returns, Sentry/OTel capture. | No `*gin.Context` or HTTP status codes; no HTML/JSON serialization. |
| **Repository** | `pkg/db` (`GenericRepository[T]`), `internal/adapter/repository/` | Standard CRUD/expressions via `GenericRepository`; complex raw SQL, `UNION`, or aggregate scans in `{module}_repository.go`. | No business workflow decisions or HTTP error mapping. |
| **Domain / Entity** | `internal/core/domain/`, `iam_module/internal/core/domain/`, `internal/constant/` | GORM table structs embedding `BaseEntity`, `TableName()`, `SetCreated`/`SetUpdated`, domain enums/constants. | No transport or framework dependencies. |
| **Shared Payload Contracts** | `shared/payload/` | Cross-layer request/response/pagination/IAM DTOs (`Response`, `Pagination`, `UserData`, `SessionDataUser`). | No DB or HTTP framework logic. |

## Shared Dependency Port (`shared/base/port.go`)

Instead of passing 8+ infrastructure clients into every constructor, `shared/api/register_api.go` builds two bundle structs per `Register` call using `func(dbConn *gorm.DB, port base.Port, controller base.BaseController) Router`:

- **`base.Port`** (passed to use cases): `Security`, `ErrHandler` (`localerror.HandleError` — `ErrorPrint`, `DebugPrint`, `ErrorReturn`), `Cache`, `Env`, `Davinci` (`Generator`), `Mailing`, `Clock`, plus helper `GenerateEmailBodyVerifyOTP` (note: `StorageService` interface is declared in `shared/base/port.go`, though `Port` does not currently include a `Storage` field; `Port.GenerateEmailBodyVerifyOTP` uses `template.Must(template.ParseFiles("./resource/mailing/verification-email.html"))`).
- **`base.BaseController`** (embedded in HTTP controllers): `Mapper` (`NewResponse` only), `Enigma` (`Validator`), `Security`, `Idem` (`Idempotent` with `Idempotent(name string, lockTime time.Duration) gin.HandlerFunc`).

## Composition Root (`shared/api`)

In `https://github.com/rdhmuhammad/base-be-golang`, `shared/api/` (`api.go`, `default.go`, `register_api.go`) is the composition root:
- `shared/api/default.go` wires `gin.Default()`, `middleware.AllowCORS()`, `sentrygin`, `middleware.SentryMiddleware()`, MySQL via `db.Default()`, Redis via `cache.Default()`, and MinIO via `miniostorage.NewConnection(...)`. (Note: `sentry.Init` currently reads `Dsn: os.Getenv("")`.)
- `shared/api/api.go` exposes `Start()`, which mounts all registered `Router`s under `/api/v1` and listens on `0.0.0.0:<APP_PORT>`.
- `shared/api/register_api.go` exposes `Register(r func(dbConn *gorm.DB, port base.Port, controller base.BaseController) Router)`, injecting `a.db`, `base.NewPort(a.db, a.cache, a.reZero)`, and `base.NewBaseController(a.db, a.cache)`.

## Source Files Reviewed

- `base-be-golang/shared/base/port.go`
- `base-be-golang/shared/api/api.go`, `shared/api/default.go`, `shared/api/register_api.go`
- `base-be-golang/cmd/api/api.go`
- `base-be-golang/pkg/mapper/errors.go`, `pkg/localerror/util.go`
- `base-be-golang/iam_module/shared/adapter/controller/auth_controller.go`
