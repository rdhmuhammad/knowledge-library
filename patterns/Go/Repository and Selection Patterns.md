---
title: Repository and Selection Patterns in Go
tags: patterns, backend, golang, repository, gorm, selection, sql
when: choosing between GenericRepository, Selection structs, or custom complex-query repositories in Go
---

# Repository and Selection Patterns in Go

Choose the right data-access strategy in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang): `db.GenericRepository[T]` for standard entity CRUD/filtering, **Selection structs** for lean column projections, or a dedicated `internal/adapter/repository/` struct for aggregations and multi-table joins.

> For `GenericRepository[T]` expression helpers (`db.Query`, `db.Equal`, `db.Search`, `db.InArray`) and basic `Find...Selection` rules, see `architecture/Go/generic-repository.md`.

## Decision Matrix

| Need | Pattern | Location |
| --- | --- | --- |
| Standard CRUD, single-entity lookup, paginated list with `clause.Expression` | `db.GenericRepository[domain.X]` | Instantiated in `NewUsecase` via `db.NewGenericeRepo(dbConn, domain.X{})` |
| Partial columns / high-traffic lookup without loading full entity | Selection struct + `FindOneByExpSelection` / `FindAllByExpSelection` / `JoinAllByExpSelection` | Inline or DTO struct with `gorm:"column:..."` tags |
| `SUM`/`COUNT`/`AVG`/`CASE`, `LEFT JOIN` across 3+ tables, sanitized dynamic `ORDER BY` | Custom `<Module>Repository` | `internal/adapter/repository/<module>_repository.go` |

## 1. Selection Struct Pattern

When a usecase only needs a few columns (or a lean join projection), define a struct tagged with `gorm:"column:..."` and pass a pointer to a `*Selection` method on `GenericRepository[T]`:

```go
// internal/core/usecase/booking/usecase.go
func (uc Usecase) GetAdjustPrice(ctx context.Context, therapistCode string) (AdjustPriceResponse, error) {
	type therapistSelection struct {
		Price int `gorm:"column:price" json:"price"`
	}

	var therapist therapistSelection
	err := uc.therapistRepo.FindOneByExpSelection(
		ctx,
		&therapist,
		db.Query(db.Equal(therapistCode, "code")),
	)
	if err != nil {
		return AdjustPriceResponse{}, uc.ErrHandler.ErrorReturn(err)
	}
	...
}
```

Available selection methods on `GenericRepository[T]` (`pkg/db/generic_repository.go`):
- `FindOneByIDSelection(ctx, &dest, id)`
- `FindOneByExpSelection(ctx, &dest, cond)`
- `FindAllByExpSelection(ctx, &destSlice, cond)`
- `JoinOneByExpSelection(ctx, &dest, cond, joins)` / `JoinAllByExpSelection(ctx, &destSlice, cond, joins)`

## 2. Custom Complex Repository Pattern

For dashboard/reporting aggregations, multi-table `LEFT JOIN` lists, or conditional `SUM(CASE WHEN ...)` stats, create `internal/adapter/repository/<module>_repository.go` holding `*gorm.DB` and scanning into `*Raw` structs:

```go
// internal/adapter/repository/payment_management_repository.go
type PaymentManagementRepository struct {
	db *gorm.DB
}

func NewPaymentManagementRepository(db *gorm.DB) PaymentManagementRepository {
	return PaymentManagementRepository{db: db}
}

type PMSummaryRaw struct {
	TotalRevenue float64 `gorm:"column:total_revenue"`
	TotalCount   int64   `gorm:"column:total_count"`
	UnpaidAmount float64 `gorm:"column:unpaid_amount"`
	UnpaidCount  int64   `gorm:"column:unpaid_count"`
}

func (r PaymentManagementRepository) GetPaymentStats(ctx context.Context, query PMQuery) PMSummaryRaw {
	var raw PMSummaryRaw
	q := r.db.WithContext(ctx).
		Table("payments pay").
		Joins("LEFT JOIN bookings b ON b.id = pay.booking_id").
		Joins("LEFT JOIN users u ON u.id = b.user_id").
		Joins("LEFT JOIN master_banks mb ON mb.code = pay.bank_code")

	r.applyFilters(q, query) // shared filter helper reused by GetPaymentStats and GetPaymentList

	q.Select(`
		COALESCE(SUM(CASE WHEN pay.status = 'paid' THEN pay.total ELSE 0 END), 0) AS total_revenue,
		COUNT(*) AS total_count,
		COALESCE(SUM(CASE WHEN pay.status = 'unpaid' THEN pay.total ELSE 0 END), 0) AS unpaid_amount,
		COALESCE(SUM(CASE WHEN pay.status = 'unpaid' THEN 1 ELSE 0 END), 0) AS unpaid_count
	`).Scan(&raw)
	return raw
}
```

### Custom Repository Conventions
- **Shared filter builder**: extract `applyFilters(q *gorm.DB, query ...)` so both `Get*List` (with `Count(&total)` + `Offset`/`Limit`) and `Get*Stats` apply identical filtering.
- **SQL sort allow-list**: map `query.SortBy` through a `sanitize*SortColumn(...)` function and validate `SortOrder` (`ASC`/`DESC`) before passing to `.Order(...)` to prevent SQL injection.
- **Keep raw DB rows separate from API DTOs**: return `*Raw` structs (which may include internal numeric `ID` for subsequent queries) and map to API response DTOs in the usecase layer.
- **Interface-backed batch-map repositories**: expose a `<Module>RepositoryInterface` (returned by `New<Module>Repository(db *gorm.DB)`) and separate scan structs into `internal/adapter/repository/dto.go`. Use `IN (?)` + Go-side map grouping to prevent N+1 queries on paginated lists (always guard empty ID slices before `IN` and verify `SELECT` aliases match `gorm:"column:..."` tags).
