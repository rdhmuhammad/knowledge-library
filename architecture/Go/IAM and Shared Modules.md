---
title: Go Multi-Module Workspace, IAM Module, and Security Architecture
tags: backend, golang, go-work, iam, jwt, redis, rbac, middleware
when: when structuring multi-module Go workspaces or integrating iam_module authentication, sessions, and RBAC
---

# Go IAM & Multi-Module Workspace Architecture

## Summary

[`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses a Go workspace (`go.work`) to decouple identity and access management (`iam_module`) as a standalone Go module alongside the main application module (`base-be-golang`), connected through interfaces and shared payloads in `shared/`.

## Go Workspace (`go.work`)

```text
base-be-golang/
├── go.work              # go 1.23.10; use (., ./iam_module)
├── go.mod               # module base-be-golang
├── shared/
│   ├── base/            # Port, BaseController, Security interface, EmptyAuth
│   └── payload/         # UserData, SessionDataUser, AuthCodeContext, Response, Pagination
└── iam_module/
    ├── go.mod           # module github.com/rdhmuhammad/base-be-golang/iam-module
    ├── internal/
    │   ├── adapter/repository/user_repo.go
    │   └── core/
    │       ├── constant/registration.go
    │       ├── domain/  (BaseEntity, User, UserAdmin, MasterRole, UserEntityInterface)
    │       └── usecase/ (registration, usermanagement)
    ├── pkg/
    │   ├── middleware/session.go  (Auth: Validate, Authorize, Redis session)
    │   └── security/authenticate.go (HS256 JWT generation via SingleTokenClaim)
    └── shared/
        ├── adapter/controller/ (AuthController, UserManagementController)
        └── constant/
```

`cmd/api/api.go` mounts IAM routes directly into the main API server by importing `github.com/rdhmuhammad/base-be-golang/iam-module/shared/adapter/controller` and registering `controller.NewAuthController(dbConn, port, ctrl)` and `controller.NewUserManagementController(dbConn, port, ctrl)` inside `start.Register(...)`.

## `base.Security` Interface & `IAM_MODULE_OFF` Toggle

`shared/base/port.go` defines `base.Security` so feature controllers and use cases depend only on the abstraction:

- `Validate() gin.HandlerFunc`
- `Authorize(roles ...string) gin.HandlerFunc`
- `GetUserContext(ctx context.Context) payload.UserData`
- `SetSession`, `GetSession`, `GetSessionLogin`

`shared/base/iam_module.go` provides `NewAuth(dbConn, dbCache) Security`:
- When `IAM_MODULE_OFF` parses as `true`, it returns `EmptyAuth{}` (no-op middleware/session stub for local/isolated testing). Note: `EmptyAuth.SetSession`, `GetSession`, and `GetSessionLogin` block on `<-ctx.Done()`.
- Otherwise it returns `iam_module/pkg/middleware.NewAuth(dbConn, dbCache)`.

## Authentication, Session & RBAC Flow

1. **Token issuance (`iam_module/pkg/security/authenticate.go`)**: `GenerateSingleToken` signs HS256 JWTs with `SECRET` and expiration `EXPIRED_TOKEN_JWT` hours (via `clock.NowUTC()`).
2. **Redis sessions (`iam_module/pkg/middleware/session.go`)**: `SetSession` / `GetSession` store serialized `payload.SessionDataUser` under `"LOGIN_KEY_" + userReference` with TTL `EXPIRED_TOKEN_JWT` hours. Missing Redis keys (`redis.Nil`) map to `localerror.AccessControlError{Msg: constant2.AccessNotAllowed.String()}`.
3. **HTTP JWT validation (`Auth.Validate`)**:
   - Strips `Bearer ` from `Authorization`, verifies HS256 signature and expiration against `clock.NowUTC()`.
   - Loads `payload.UserData` (including `Tz` via `time.LoadLocation(userDataStruct.Timezone)`).
   - Updates `last_active` on `users` (when `RoleName == constant.RolesIsMobile`) or `user_admins` via `UpdateSelectedCols(..., "last_active")`.
   - Stores `userDataStruct` on both Gin context (`c.Set(string(AuthCodeContext), ...)` where `AuthCodeContext = "authCode"`) and `c.Request.Context()`.
4. **Role-based authorization (`Auth.Authorize(roles...)`)**:
   - Reads `payload.UserData` from `c.Get("authData")` and checks `slices.Contains(roles, authData.RoleName)`.
   - Returns HTTP `401 Unauthorized` with localized `AccessNotAllowed` message on failure.

## Source Files Reviewed

- `base-be-golang/go.work`, `go.mod`, `iam_module/go.mod`
- `base-be-golang/shared/base/iam_module.go`, `shared/base/port.go`
- `base-be-golang/iam_module/pkg/middleware/session.go`, `dto.go`
- `base-be-golang/iam_module/pkg/security/authenticate.go`
- `base-be-golang/iam_module/internal/core/constant/registration.go`
- `base-be-golang/iam_module/shared/adapter/controller/auth_controller.go`, `user_management_controller.go`
- `base-be-golang/cmd/api/api.go`
