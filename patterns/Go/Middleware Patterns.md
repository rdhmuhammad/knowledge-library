---
title: Middleware Patterns in Go
tags: patterns, backend, golang, gin, middleware, jwt, redis, validation, idempotency
when: securing routes with JWT and roles, validating JSON/query payloads with Enigma, or preventing duplicate submissions with Redis locks
---

# Middleware Patterns in Go

Route-level and global middleware patterns observed across `iam_module/pkg/middleware/` and `pkg/middleware/`.

## 1. JWT Authentication & Activity Tracking (`Auth.Validate`)

`iam_module/pkg/middleware/session.go` (`Auth.Validate()`) handles bearer token authentication:
1. Strips `"Bearer "` from the `Authorization` header and verifies the HS256 JWT signature (`SECRET` env var) plus expiration against UTC clock (`receiver.clock.NowUTC()`).
2. Unmarshals claims into `payload.UserData` (`UserId`, `RoleName`, `Lang`, `Timezone`).
3. Calls `receiver.setUserActivity(userDataStruct)` to update `last_active` (`UpdateSelectedCols(..., "last_active")`) on `domain.User` (when `RoleName == "USER"`) or `domain.UserAdmin`.
4. Resolves `time.Location` from `userDataStruct.Timezone` (defaulting to `time.UTC`).
5. Stores `userDataStruct` in both Gin context (`c.Set(string(AuthCodeContext), userDataStruct)`) and `c.Request.Context()` (`context.WithValue`), so downstream handlers and usecases read it via `uc.Security.GetUserContext(ctx)`.

### Redis Session Backing (`SetSession` / `GetSessionLogin`)
During login (`iam_module/internal/core/usecase/registration/usecase.go`), a `userReference` is generated, saved to `auth_code`, embedded in the JWT, and persisted in Redis via `Auth.SetSession` under key `USER_LOGIN_<userReference>` with TTL `EXPIRED_TOKEN_JWT` hours. Usecases call `uc.Security.GetSessionLogin(ctx, &sessionData)` to retrieve full `payload.SessionDataUser` or fail with `AccessControlError` on `redis.Nil`.

> Toggleable via `IAM_MODULE_OFF=true` (`shared/base/iam_module.go`), which swaps in `EmptyAuth` for local/test environments.

## 2. Role-Based Authorization (`Auth.Authorize`)

Chain `ctrl.Security.Authorize(roles...)` after `ctrl.Security.Validate()`:

```go
pmGroup.Use(ctrl.Security.Validate(), ctrl.Security.Authorize(constant.RoleIsSuperadmin, constant.RoleIsAdmin))
```

`isRoleAuthorized` compares normalized uppercase role names and treats `ADMIN` and `SUPERADMIN` as mutually recognized. Unauthorized requests abort with `401` and localized `AccessNotAllowed`.

## 3. Request Binding & Validation (`Enigma`)

`pkg/middleware/validator.go` wraps `go-playground/validator/v10` with JSON tag field names and custom validators (`enum`, `monthyearformat`):

- **Body binding**: `ctrl.Enigma.BindAndValidate(c, &req)` supports both JSON (`c.Bind`) and `multipart/form-data` (`c.ShouldBind`), returning `map[string][]string` keyed by JSON field name.
- **Query/Path binding**: `ctrl.Enigma.BindQueryToFilterAndValidate(c, &query)` uses reflection over `bindQuery` struct tags (`dataType=integer|bigint|float|string|boolean|timestamp|uuid`, `reqPlace=pathVariable|queryParams`, `reqName=...`, `format=...`, `dive`, `ignore`) before running struct validation:

```go
type ServiceListQuery struct {
	PerPage int    `bindQuery:"dataType=integer" json:"perPage"`
	Page    int    `bindQuery:"dataType=integer" json:"page"`
	Search  string `json:"search"`
}
```

## 4. In-Memory SHA-256 Idempotency Lock (`IDEMPOTENT.Idempotent`)

`pkg/middleware/idempotent.go` prevents rapid duplicate requests on mutating endpoints using SHA-256 request body hashing and `sync.Map`:

```go
bookingRouter.POST("/create",
	r.Security.Validate(),
	r.Security.Authorize(constant.RoleIsUser),
	r.Idem.Idempotent("/bookingRouter/create", time.Millisecond*2),
	r.CreateBooking,
)
```

How it works:
1. `NewIdempotent()` returns `*IDEMPOTENT` (pointer receiver so `sync.Map` is never copied across `BaseController` value copies).
2. Reads `c.Request.Body` and restores it via `io.NopCloser(bytes.NewReader(bodyBytes))` so downstream validators/handlers can still bind the body. Empty bodies pass through (`c.Next()`).
3. Computes `sha256.Sum256(bodyBytes)` and scopes the lock key to `<name>:<clientIP>:<sha256Hex>`.
4. Atomically acquires the lock via `sync.Map` (`LoadOrStore`, `CompareAndSwap` for expired entries, and `time.AfterFunc(..., CompareAndDelete)` for positive `lockTime`; when `lockTime <= 0`, releases via `defer CompareAndDelete` after `c.Next()`).
5. If an active lock already exists, aborts with `409 Conflict` (`payload.DefaultErrorResponseWithMessage("IDEMPOTENT request", nil)`).

> **Trade-offs**: Per-process only (not shared across multiple replicas and lost on restart); raw body hashing varies with JSON whitespace/key ordering.

## Enigma Validator Caveats (`pkg/middleware/validator.go`, `custome-validation.go`)

- `DataIsTime` (`validator.go:265-276`) reads `gCtx.Get(string(payload.AuthCodeContext))` for `payload.UserData.Tz`; if missing, `tz` remains `nil` and `time.ParseInLocation` panics.
- `preparingReflection` (`validator.go:219-223`) has `pVal.Kind() != reflect.Pointer` commented out before `pVal.IsNil()`, panicking on non-pointer inputs.
- `validateMonthYearFormat` (`custome-validation.go:47-48`) writes `(month > 12 && month < 1) && (year > 2100 && year < 2000)`, which is always `false` and bypasses range validation.
- `validateEnumValue` (`custome-validation.go:19`) uses `strings.Contains(params, input)` instead of splitting tokens, allowing partial substring matches.
