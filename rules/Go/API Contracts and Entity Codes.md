---
title: Go API Contracts, Entity Codes, and No-Data Mutations
tags: rules, backend, go, gin, api-contract, entity-code, controller, rest-api
when: designing or implementing Go API endpoints, controllers, routes, request/response DTOs, or create/update usecases
---

# Go API Contracts, Entity Codes, and No-Data Mutations

Rules for REST endpoint contracts, external entity identifiers, and mutation responses in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`internal/adapter/controller/`, `internal/core/usecase/`, `iam_module/`).

## Mandatory Rules

### 1. Entity Codes Over Numeric IDs in API Contracts
> Scope: Applies when domain entities use auto-increment numeric (`uint`) primary keys (such as `BaseEntity` in `iam_module/internal/core/domain/baseeintity.go`).
- **NEVER** expose numeric database primary keys (`id`, `*Id`) in API inputs or outputs when the domain entity has a `code` / reference column.
- **Exception (Master/Lookup Tables):** Non-critical master/lookup tables that do not define a `code` column may expose numeric `uint` IDs (`id`, `cityIds`, `provinceId`, `serviceId`) in API requests, queries, and responses.
- **DO** use string `code` identifiers across all API boundaries:
  - **Path params:** use `:code` instead of `:id` (e.g., `GET /resource/:code`).
  - **Query params:** use `<entity>Code` (string) instead of `<entity>Id` (uint).
  - **Request payloads:** use `<entity>Code` / `<entity>Codes` (strings) instead of numeric IDs.
  - **Response DTOs:** expose `code` (string) instead of `id` (uint).
- **DO** resolve `code` -> numeric `uint` ID inside the **usecase** layer, then pass numeric IDs to repositories (keep repository signatures unchanged).
- **DO** generate unique keys/codes on entity creation via `uc.Davinci.GenerateUniqueKeyWithPredicate(...)` or `davinci.DefaultDavinci().GenerateCodeTRX()` (`shared/base/port.go`, `pkg/davinci/davinci.go`).

```go
// Code -> ID resolution in usecase
func (uc Usecase) resolveEntityID(ctx context.Context, code string) (uint, error) {
	if code == "" {
		return 0, nil
	}
	repo := db.NewGenericeRepo(uc.dbConn, domain.YourEntity{})
	entity, err := repo.FindOneByExpression(ctx, db.Query(
		db.Equal(code, "code"),
	))
	if err != nil {
		return 0, err
	}
	return entity.ID, nil
}
```

### 2. Create/Update Endpoints Return No Entity Data
- **DO** return only `error` from Create and Update usecase methods (do **NOT** return the created or updated entity/detail DTO).
- **DO** respond in the controller using `payload.NewSuccessResponseNoData(constant.Xxx.String())` (`shared/payload/response.go`) passed to `ctrl.Mapper.NewResponse(c, ..., err)`.
- **DON'T** execute extra `GetDetail` queries after a write just to populate a mutation response; clients must call the `GET` detail endpoint separately if they need full entity data.

```go
// Usecase interface & controller
type ExampleUsecase interface {
	CreateExample(ctx context.Context, request example.CreateRequest) error
	UpdateExample(ctx context.Context, request example.UpdateRequest) error
}

func (ctrl ExampleController) CreateExample(c *gin.Context) {
	var request example.CreateRequest
	if errs := ctrl.Enigma.BindAndValidate(c, &request); len(errs) > 0 {
		c.JSON(http.StatusBadRequest, payload.DefaultInvalidInputFormResponse(errs))
		return
	}

	err := ctrl.uc.CreateExample(c.Request.Context(), request)
	ctrl.Mapper.NewResponse(c, payload.NewSuccessResponseNoData(constant.CreateExample.String()), err)
}
```

### 3. Routing, Validation, and Auth Middleware
- **DO** implement `api.Router` (`Route(handler *gin.RouterGroup)` in `shared/api/api.go`); all routes are mounted under `/api/v1`.
- **DO** validate JSON/form bodies with `ctrl.Enigma.BindAndValidate(c, &request)` and query params with `ctrl.Enigma.BindQueryToFilterAndValidate(c, &request)`, returning `http.StatusBadRequest` with `payload.DefaultInvalidInputFormResponse(errs)` when `len(errs) > 0`.
- **DO** attach `ctrl.Security.Validate()` and `ctrl.Security.Authorize(roles...)` on protected route groups.

## Checklist

- [ ] No numeric `id` / `*Id` fields exposed in inputs or response DTOs for entities that have a `code` column.
- [ ] `code` -> `uint` ID resolution performed in usecase; repository functions still accept `uint` IDs.
- [ ] Create/Update usecases return `error` only and controllers use `payload.NewSuccessResponseNoData(...)`.
- [ ] Request body/query validated via `ctrl.Enigma` before calling usecase.
