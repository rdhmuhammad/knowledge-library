---
title: Go Custom Complex Query Repository Snippet
tags: snippets, backend, go, gorm, repository, sql, aggregation
when: writing a dedicated repository for SQL aggregations, multi-table joins, or custom raw projections beyond GenericRepository
---

# Go Custom Complex Query Repository Snippet

> **Example pattern for `base-be-golang`**: [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses `db.GenericRepository[T]` by default; use this pattern when adding custom repositories in `internal/adapter/repository/{module}_repository.go`.

Pattern for dedicated repositories in `internal/adapter/repository/{module}_repository.go` when queries need SQL aggregations, `CASE WHEN` sums, or multi-table joins scanned into raw structs.

## 1. Aggregate Scan Repository (`internal/adapter/repository/service_repository.go`)

Return multiple aggregate metrics in a single query using a `Raw` struct with `gorm:"column:..."` tags and `.Scan(&raw)`:

```go
package repository

import (
	"context"

	"base-be-golang/internal/core/domain"
	"gorm.io/gorm"
)

type ServiceRepository struct {
	db *gorm.DB
}

func NewServiceRepository(db *gorm.DB) ServiceRepository {
	return ServiceRepository{db: db}
}

type ServiceSummaryRaw struct {
	TotalServices  int64   `gorm:"column:total_services"`
	ActiveServices int64   `gorm:"column:active_services"`
	AvgDuration    float64 `gorm:"column:avg_duration"`
	AvgPrice       float64 `gorm:"column:avg_price"`
}

func (r ServiceRepository) GetSummary(ctx context.Context) (ServiceSummaryRaw, error) {
	var raw ServiceSummaryRaw
	err := r.db.WithContext(ctx).
		Model(&domain.Service{}).
		Select(`
			COUNT(*) AS total_services,
			SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_services,
			COALESCE(AVG(duration), 0) AS avg_duration,
			COALESCE(AVG(CASE WHEN status = 'active' THEN price END), 0) AS avg_price
		`).
		Scan(&raw).Error
	return raw, err
}
```

## 2. Multi-Table Join Aggregate with Shared Filter Helper

When summary stats and paginated lists share the same `WHERE` filters across joined tables, extract an `applyFilters(q *gorm.DB, query ...)` helper:

```go
func (r PaymentManagementRepository) GetPaymentStats(ctx context.Context, query PMQuery) PMSummaryRaw {
	var raw PMSummaryRaw
	q := r.db.WithContext(ctx).
		Table("payments pay").
		Joins("LEFT JOIN bookings b ON b.id = pay.booking_id").
		Joins("LEFT JOIN users u ON u.id = b.user_id").
		Joins("LEFT JOIN master_banks mb ON mb.code = pay.bank_code")

	r.applyFilters(q, query)

	q.Select(`
		COALESCE(SUM(CASE WHEN pay.status = 'paid' THEN pay.total ELSE 0 END), 0) AS total_revenue,
		COUNT(*) AS total_count,
		COALESCE(SUM(CASE WHEN pay.status = 'unpaid' THEN pay.total ELSE 0 END), 0) AS unpaid_amount,
		COALESCE(SUM(CASE WHEN pay.status = 'unpaid' THEN 1 ELSE 0 END), 0) AS unpaid_count,
		COALESCE(SUM(CASE WHEN pay.status = 'pending' THEN pay.total ELSE 0 END), 0) AS pending_amount,
		COALESCE(SUM(CASE WHEN pay.status = 'pending' THEN 1 ELSE 0 END), 0) AS pending_count
	`).Scan(&raw)
	return raw
}
```

## 3. Wiring into the Usecase

```go
type Usecase struct {
	base.Port
	dbConn             *gorm.DB
	serviceSummaryRepo repository.ServiceRepository
}

func NewUsecase(dbConn *gorm.DB, prt base.Port) Usecase {
	return Usecase{
		Port:               prt,
		dbConn:             dbConn,
		serviceSummaryRepo: repository.NewServiceRepository(dbConn),
	}
}
```
