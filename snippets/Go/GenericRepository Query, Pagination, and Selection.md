---
title: Go GenericRepository Query, Pagination, and Column Selection Snippets
tags: snippets, backend, go, gorm, repository, pagination, selection
when: querying, paginating, or selecting specific columns using GenericRepository in Go
---

# Go GenericRepository Query, Pagination, and Column Selection Snippets

Reusable patterns for `pkg/db/generic_repository.go` in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang): expression queries, pagination with `payload.NewPagination`, and reflection-based column selection structs.

## 1. Repository Instantiation & Expression Builders

```go
// Instantiate in usecase constructor
serviceRepo := db.NewGenericeRepo(dbConn, domain.Service{})

// Compose WHERE expressions
conds := db.Query(
	db.Search(searchTerm, "services.name", "services.description"),
	db.Equal(status, "services.status"),
	db.InArray([]string{"paid", "pending"}, "status"),
	db.NotInArray([]string{"canceled"}, "status"),
	db.DateRange(startDate, endDate, "created_at"),
)
```

## 2. Paginated Queries (`FindPagedByExpression`) & `payload.NewPagination`

Use `FindPagedByExpression` (or `FindPagedByExpressionAndPreloadConditioned` when joins/preloads are needed) and wrap results with `payload.NewPagination`:

```go
services, total, err := uc.serviceRepo.FindPagedByExpression(
	ctx,
	conds,
	db.PaginationQuery{Page: query.Page, PerPage: query.PerPage},
)
if err != nil {
	return payload.PaginationResponse[domain.Service]{}, uc.ErrHandler.ErrorReturn(err)
}

return payload.NewPagination(services, total, query.PerPage, query.Page), nil
```

### Query DTO Defaults

```go
type ServiceListQuery struct {
	PerPage   int    `bindQuery:"dataType=integer" json:"perPage" example:"10"`
	Page      int    `bindQuery:"dataType=integer" json:"page" example:"1"`
	Search    string `json:"search"`
	Status    string `json:"status"`
	SortBy    string `json:"sortBy"`
	SortOrder string `json:"sortOrder"`
}

func (l *ServiceListQuery) SetIfEmpty() {
	if l.Page == 0 {
		l.Page = 1
	}
	if l.PerPage == 0 {
		l.PerPage = 10
	}
}
```

## 3. Column Selection Structs (`FindOneByExpSelection`, `FindAllByExpSelection`, `JoinAllByExpSelection`)

Define a struct with `gorm:"column:<col_name>"` tags and pass a pointer to it. `GenericRepository` extracts the column names via reflection and issues a targeted `SELECT`:

### Single Row Selection

```go
type therapistSelection struct {
	ID    uint   `gorm:"column:id" json:"id"`
	Code  string `gorm:"column:code" json:"code"`
	Price int    `gorm:"column:price" json:"price"`
}

var therapist therapistSelection
err := uc.therapistRepo.FindOneByExpSelection(
	ctx,
	&therapist,
	db.Query(db.Equal(therapistCode, "code")),
)
```

### Multi-Row & Joined Selection

Pass a pointer to a slice (`&list`) for `FindAllByExpSelection` or `JoinAllByExpSelection`:

```go
type therapistPartnerInfo struct {
	ChatRef string `gorm:"column:chat_ref" json:"chatRef"`
	Name    string `gorm:"column:name" json:"name"`
	Profile string `gorm:"column:profile" json:"profile"`
}

var list []therapistPartnerInfo
cond := db.Query(db.InArray(refs, "chat_ref"))

// Without joins
err := repo.FindAllByExpSelection(ctx, &list, cond)

// With joins
err = repo.JoinAllByExpSelection(ctx, &list, cond, []string{"JOIN users ON users.id = therapists.auth_id"})
```
