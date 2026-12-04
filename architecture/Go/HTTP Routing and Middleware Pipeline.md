---
title: Go HTTP Routing, Middleware Pipeline, Validation, and Idempotency
tags: backend, golang, gin, middleware, routing, validation, idempotency, cors
when: when designing HTTP middleware ordering, route groups, request binding/validation, or idempotency locks in Gin
---

# Go HTTP Routing & Middleware Pipeline

## Summary

[`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) layers Gin middleware in two stages: global infrastructure middleware installed by `shared/api.Default()`, followed by route-group and endpoint middleware applied by each `api.Router` controller via `base.BaseController`.

## Global Middleware Pipeline (`shared/api/default.go`)

`api.Default()` creates `gin.Default()` (which includes Gin's `Logger` and `Recovery`) and attaches global middleware in this order:

```text
Incoming HTTP Request
  ├─▶ Gin Logger & Recovery (gin.Default)
  ├─▶ middleware.AllowCORS()              # Dynamic Origin or *, credentials=true, handles OPTIONS -> 204
  ├─▶ sentrygin.New(Repanic: true, ...)   # Captures panics for Sentry (30s timeout)
  ├─▶ middleware.SentryMiddleware()       # Clones Sentry hub onto request ctx, snapshots body/headers (masks Authorization/Cookie/X-Api-Key), enriches user post-c.Next()
  └─▶ /api/v1/<controller-group>          # Mounted in Api.Start() for every registered api.Router
```

## Route-Level Middleware (`base.BaseController`)

Each controller embeds `base.BaseController` (`Mapper`, `Enigma`, `Security`, `Idem`) and composes route protection inside `Route(router *gin.RouterGroup)`:

| Middleware | Provider | Behavior |
| --- | --- | --- |
| `ctrl.Security.Validate()` | `base.Security` | Validates Bearer JWT, updates `last_active`, attaches `payload.UserData` to Gin and request `context.Context`. |
| `ctrl.Security.Authorize(roles...)` | `base.Security` | Checks `UserData.RoleName` against permitted roles; aborts with HTTP `401` if unauthorized. |
| `ctrl.Idem.Idempotent(name, lockTime)` | `middleware.IDEMPOTENT` | Prevents duplicate requests using an in-memory `sync.Map` lock keyed by route name, client IP, and SHA-256 body hash. |

### In-Memory Idempotency (`pkg/middleware/idempotent.go`)

`Idempotent(name, lockTime)` reads and restores `c.Request.Body`:
1. If the body is empty (`len(bodyBytes) == 0`), it skips locking and calls `c.Next()`.
2. Otherwise it hashes the body (`sha256.Sum256`) and builds key `<name>:<clientIP>:<sha256Hex>`.
3. If an active lock exists in `sync.Map`, it aborts with `409 Conflict` (`"IDEMPOTENT request"`).
4. If `lockTime > 0`, it sets an expiration (`time.Now().Add(lockTime)`) and schedules cleanup via `time.AfterFunc`; if `lockTime <= 0`, it unlocks with `defer idem.locks.CompareAndDelete(key, entry)` after `c.Next()`.

## Request Binding & Validation (`Enigma`)

`pkg/middleware/validator.go` (`Enigma`) wraps `go-playground/validator/v10` with English translations (`OverrideTranslation` in `custom-translation-validator.go`) and maps field names to their `json` tag name:

- **Body binding (`BindAndValidate`)**: Uses `c.ShouldBind` for `multipart/form-data` and `c.Bind` otherwise; converts `*json.UnmarshalTypeError` or validation errors into `map[string][]string` (returned via `payload.DefaultInvalidInputFormResponse(errs)` with `400 Bad Request`).
- **Query/Path reflection binding (`BindQueryToFilterAndValidate`)**: Reads `bindQuery` struct tags (`reqPlace=pathVariable|queryParams`, `reqName`, `dataType=timestamp|integer|bigint|float|string|boolean|uuid`, `format`, `regex`, `notNull`, `dive`, `ignore`), parses values (using `UserData.Tz` from `payload.AuthCodeContext` for `timestamp`), and runs struct validation.
- **Custom validators (`pkg/middleware/custome-validation.go`)**: Registers `enum` (substring check against parameter list) and `monthyearformat` (`MM-YYYY`).

## Source Files Reviewed

- `base-be-golang/shared/api/default.go`, `shared/api/api.go`
- `base-be-golang/pkg/middleware/cors.go`, `sentry.go`, `idempotent.go`, `validator.go`, `custome-validation.go`
- `base-be-golang/shared/base/port.go`
- `base-be-golang/iam_module/shared/adapter/controller/auth_controller.go`, `user_management_controller.go`
