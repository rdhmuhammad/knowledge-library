---
title: Controller and Router Pattern in Go
tags: patterns, backend, golang, gin, controller, router, response, idempotency
when: implementing HTTP endpoints, registering feature routers, guarding mutating routes with idempotency, or standardizing controller request/response handling in Go
---

# Controller and Router Pattern in Go

Standardizes HTTP adapters in `internal/adapter/controller/` for [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) using Gin, `base.BaseController`, interface-driven usecase decoupling, and unified response mapping via `shared/payload/response.go`.

> For server bootstrap and `Api.Register` wiring, see `architecture/Go/pkg-api.md`.

## Structure & Decoupling

Each controller embeds `base.BaseController` and depends on a narrow local `<Module>Usecase` interface rather than the concrete usecase struct:

```go
// internal/adapter/controller/payment_management.go
type PaymentManagementController struct {
	base.BaseController
	uc PaymentManagementUsecase
}

type PaymentManagementUsecase interface {
	GetPaymentList(ctx context.Context, query payment_management.GetPaymentListQuery) (payment_management.PaymentListResponse, error)
	GetPaymentDetail(ctx context.Context, code string) (payment_management.PaymentDetailResponse, error)
	ApprovePayment(ctx context.Context, code string, request payment_management.ApprovePaymentRequest) (payment_management.UpdatePaymentStatusResponse, error)
}

func NewPaymentManagementController(dbConn *gorm.DB, prt base.Port, ctrl base.BaseController) PaymentManagementController {
	return PaymentManagementController{
		BaseController: ctrl,
		uc:             payment_management.NewUsecase(dbConn, prt),
	}
}
```

`base.BaseController` (`shared/base/port.go`) provides shared adapter utilities:
- `Mapper`: converts domain/usecase errors into localized HTTP status codes and JSON envelopes (`NewResponse`).
- `Enigma`: request body/query binding and struct validation (`BindAndValidate`, `BindQueryToFilterAndValidate`, `BindQueryToFilter`).
- `Security`: JWT validation and role authorization middleware (`Validate`, `Authorize`).
- `Idem`: SHA-256 + `sync.Map` in-memory idempotency middleware (`Idempotent`).

## Router Registration (`api.Router`)

Controllers implement `api.Router` (`Route(handler *gin.RouterGroup)`) from `shared/api/api.go`, which mounts all routes under `/api/v1`. Group-level or route-level middleware attaches directly inside `Route`:

```go
func (ctrl PaymentManagementController) Route(router *gin.RouterGroup) {
	pmGroup := router.Group("/payment-management")
	pmGroup.Use(ctrl.Security.Validate(), ctrl.Security.Authorize(constant.RoleIsSuperadmin, constant.RoleIsAdmin))

	pmGroup.GET("", ctrl.GetPaymentList)
	pmGroup.GET("/:code", ctrl.GetPaymentDetail)
	pmGroup.PUT("/:code/approval", ctrl.ApprovePayment)
}
```

Register new controllers in `cmd/api/api.go` via `start.Register(...)`, whose factory signature in `shared/api/register_api.go` is `func(dbConn *gorm.DB, port base.Port, controller base.BaseController) api.Router`.

## Idempotency Handling on Mutating Routes

Guard state-mutating routes against rapid duplicate submissions with `ctrl.Idem.Idempotent(name, lockTime)` (`pkg/middleware/idempotent.go`):

```go
bookingRouter.POST("/create",
	r.Security.Validate(),
	r.Security.Authorize(constant.RoleIsUser),
	r.Idem.Idempotent("/bookingRouter/create", time.Millisecond*2),
	r.CreateBooking,
)
```

- **Key strategy**: reads and restores `c.Request.Body` (`io.NopCloser(bytes.NewReader(bodyBytes))`), skips empty bodies, hashes the body with SHA-256, and keys on `<name>:<clientIP>:<sha256>`.
- **Concurrency & TTL**: `NewIdempotent()` returns `*IDEMPOTENT` (pointer receiver to avoid copying `sync.Map`). `acquire` uses atomic `LoadOrStore` + `CompareAndSwap` (replacing expired entries) + `time.AfterFunc(..., CompareAndDelete)` for positive `lockTime`, or `defer CompareAndDelete` when `lockTime <= 0` (in-flight lock). Duplicate active keys abort immediately with `409 Conflict` (`"IDEMPOTENT request"`).
- **Trade-offs**: in-memory `sync.Map` locks are per-process only (not shared across multiple replicas and lost on restart), and raw body hashing is sensitive to JSON whitespace/key-order differences.

## Endpoint Handler Flow

1. **Bind & Validate** via `ctrl.Enigma.BindAndValidate` (JSON/multipart) or `ctrl.Enigma.BindQueryToFilterAndValidate` (query/path filters). Return `400` with `payload.DefaultInvalidInputFormResponse(errs)` on failure.
2. **Extract Path Params** (prefer entity `:code` over numeric `:id`).
3. **Call Usecase** passing `c.Request.Context()`.
4. **Map Response** via `ctrl.Mapper.NewResponse(c, res, err)`.

```go
func (ctrl ServiceController) CreateService(c *gin.Context) {
	var request service.CreateServiceRequest
	if errs := ctrl.Enigma.BindAndValidate(c, &request); len(errs) > 0 {
		c.JSON(http.StatusBadRequest, payload.DefaultInvalidInputFormResponse(errs))
		return
	}

	err := ctrl.uc.CreateService(c.Request.Context(), request)
	ctrl.Mapper.NewResponse(c, payload.NewSuccessResponseNoData(constant.CreateService.String()), err)
}
```

## Response Envelope & Error Mapping

`shared/payload/response.go` defines `Response` (`ResponseMeta` + `Data`) and `ErrorResponse` (`ResponseMeta` + `Data` + `Errors`):

| Helper | Use Case |
| --- | --- |
| `payload.NewSuccessResponse(data, msgKey)` | Queries / endpoints returning payload data |
| `payload.NewSuccessResponseNoData(msgKey)` | Create/Update/Delete endpoints returning only a localized message |
| `payload.NewSuccessResponseNoMsg(data)` | Success data without custom message |
| `payload.DefaultInvalidInputFormResponse(errs)` | Validation error map (`map[string][]string`) |

`Mapper.NewResponse` (`pkg/mapper/errors.go`) resolves the user's `lang` (default `"en"` via `localize.Language`), inspects `err`, and writes:
- `localerror.InvalidDataError` → `400 Bad Request` (localized with optional template data)
- `localerror.AccessControlError` → `401 Unauthorized` (localized)
- Any other error → `middleware.CaptureError(c, err)` (Sentry) + `500 Internal Server Error`
- `err == nil` → localizes `res.Message` and returns `200 OK`

## Optional Controller Variants

When extending `base-be-golang` for specialized services:

- **Extra Infra Dependency in Constructor**: When a usecase publishes events, pass the client (e.g., `producer kafka.ProducerInterface`) into the controller constructor alongside `(dbConn *gorm.DB, prt base.Port, ctrl base.BaseController)`.
- **UUID Path Parameters**: Services using UUIDv4 primary keys parse `:id` via `uuid.Parse(c.Param("id"))` and return `400` with `payload.DefaultErrorInvalidDataWithMessage("Invalid ID")` on parse failure (instead of `:code`).
- **Unauthenticated Route Groups**: Public or internal routes can omit `ctrl.Security.Validate()` / `Authorize()` and `ctrl.Idem.Idempotent()`.
- **Lightweight Health Controller (`HealthController`)**: Can omit embedding `base.BaseController` and bypass `Mapper.NewResponse`, writing `c.JSON(statusCode, result)` (`200 OK` or `503 Service Unavailable`).
