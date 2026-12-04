---
title: Go Gin Router and Controller Endpoint Boilerplate
tags: snippets, backend, go, gin, controller, router, auth, dto
when: creating a new REST controller, defining Gin routes with auth middleware, or wiring DTO responses in Go
---

# Go Gin Router and Controller Endpoint Boilerplate

Reusable controller, route group, and endpoint handler boilerplate for [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) using `gin`, `base.BaseController`, role-based middleware, and standardized `shared/payload` responses.

## 1. Controller Struct, Interface, and Constructor

Place in `internal/adapter/controller/{module}.go`:

```go
package controller

import (
	"context"
	"net/http"

	"github.com/gin-gonic/gin"
	"base-be-golang/internal/constant"
	"base-be-golang/internal/core/usecase/{module}"
	"base-be-golang/shared/base"
	dto "base-be-golang/shared/payload"
	"gorm.io/gorm"
)

type PaymentManagementController struct {
	base.BaseController
	uc PaymentManagementUsecase
}

type PaymentManagementUsecase interface {
	GetPaymentList(ctx context.Context, query {module}.GetPaymentListQuery) ({module}.PaymentListResponse, error)
	GetPaymentDetail(ctx context.Context, code string) ({module}.PaymentDetailResponse, error)
	CreateItem(ctx context.Context, request {module}.CreateItemRequest) error
}

func NewPaymentManagementController(dbConn *gorm.DB, prt base.Port, ctrl base.BaseController) PaymentManagementController {
	return PaymentManagementController{
		BaseController: ctrl,
		uc:             {module}.NewUsecase(dbConn, prt),
	}
}
```

## 2. Endpoint Handler Patterns

### Create / Update (No Entity Data Returned)

Create and update usecase methods return only `error`, and the controller responds with `dto.NewSuccessResponseNoData(msg)`:

```go
func (ctrl ServiceController) CreateService(c *gin.Context) {
	var request service.CreateServiceRequest
	if errs := ctrl.Enigma.BindAndValidate(c, &request); len(errs) > 0 {
		c.JSON(http.StatusBadRequest, dto.DefaultInvalidInputFormResponse(errs))
		return
	}

	err := ctrl.uc.CreateService(c.Request.Context(), request)
	ctrl.Mapper.NewResponse(c, dto.NewSuccessResponseNoData(constant.CreateService.String()), err)
}
```

### Detail by `:code` Path Parameter

Use `:code` string identifiers in route paths rather than numeric IDs:

```go
func (ctrl PaymentManagementController) GetPaymentDetail(c *gin.Context) {
	code := c.Param("code")

	result, err := ctrl.uc.GetPaymentDetail(c.Request.Context(), code)
	ctrl.Mapper.NewResponse(c, dto.NewSuccessResponse(result, constant.GetPaymentDetail.String()), err)
}
```

### Paginated Query / List

```go
func (ctrl ServiceController) GetServiceList(c *gin.Context) {
	var request service.ServiceListQuery
	if errs := ctrl.Enigma.BindQueryToFilterAndValidate(c, &request); len(errs) > 0 {
		c.JSON(http.StatusBadRequest, dto.DefaultInvalidInputFormResponse(errs))
		return
	}

	request.SetIfEmpty()
	result, err := ctrl.uc.GetServiceList(c.Request.Context(), request)
	ctrl.Mapper.NewResponse(c, dto.NewSuccessResponse(result, constant.GetListService.String()), err)
}
```

## 3. Router Interface & Auth Middleware

Implement `api.Router` (`Route(*gin.RouterGroup)`), which mounts under `/api/v1`:

```go
func (ctrl PaymentManagementController) Route(router *gin.RouterGroup) {
	pmGroup := router.Group("/payment-management")

	pmGroup.Use(
		ctrl.Security.Validate(),
		ctrl.Security.Authorize(constant.RoleIsSuperadmin, constant.RoleIsAdmin),
	)

	pmGroup.GET("", ctrl.GetPaymentList)
	pmGroup.GET("/:code", ctrl.GetPaymentDetail)
	pmGroup.PUT("/:code/approval", ctrl.ApprovePayment)
	pmGroup.PUT("/:code/status", ctrl.UpdatePaymentStatus)
}
```

## 4. Registering the Controller at Startup

Register the controller in `cmd/api/api.go` using `start.Register(...)` (`shared/api/register_api.go`):

```go
start.Register(func(dbConn *gorm.DB, port base.Port, ctrl base.BaseController) api.Router {
	return controller.NewPaymentManagementController(dbConn, port, ctrl)
})
```

## 5. Optional Variants: UUID `:id` + Kafka Producer & Health Controller

When a controller injects a Kafka producer and parses UUID `:id` path parameters:

```go
func NewOrderController(dbConn *gorm.DB, prt base.Port, ctrl base.BaseController, producer kafka.ProducerInterface) OrderController {
	return OrderController{
		BaseController: ctrl,
		uc:             order.NewUsecase(dbConn, prt, producer),
	}
}

func (ctrl OrderController) GetDetail(c *gin.Context) {
	id, err := uuid.Parse(c.Param("id"))
	if err != nil {
		c.JSON(http.StatusBadRequest, dto.DefaultErrorInvalidDataWithMessage("Invalid order ID"))
		return
	}

	result, err := ctrl.uc.GetDetail(c.Request.Context(), id)
	ctrl.Mapper.NewResponse(c, dto.NewSuccessResponse(result, "Order detail fetched successfully"), err)
}
```

For lightweight `/health` checks without `BaseController`:

```go
func (h *HealthController) Route(rg *gin.RouterGroup) {
	rg.GET("/health", h.HealthCheck)
}

func (h *HealthController) HealthCheck(c *gin.Context) {
	result := h.usecase.HealthCheck(c.Request.Context())
	statusCode := http.StatusOK
	if result.Status == "unhealthy" {
		statusCode = http.StatusServiceUnavailable
	}
	c.JSON(statusCode, result)
}
```
