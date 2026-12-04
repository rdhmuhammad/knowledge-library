---
title: Go Database Queries, GenericRepository, and Transactions
tags: rules, backend, go, gorm, repository, transactions, concurrency
when: writing database queries, column selection structs, custom repositories, transactions, or parallel queries in Go
---

# Go Database Queries, GenericRepository, and Transactions

Standards for GORM data access in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) via `GenericRepository`, column selection, custom repositories, and `DBTransaction`.

## Mandatory Rules

### 1. GenericRepository Expression Builders (`pkg/db/generic_repository.go`)
- **DO** pass `ctx context.Context` to all repository calls.
- **DO** build conditions using `pkg/db/generic_repository.go` helpers inside `db.Query(...)`:
  - `db.Equal(val, "col")` (supports `"table.col"` or `"col"`).
  - `db.Search(term, "col1", "col2")` for `OR LIKE %term%` across columns.
  - `db.InArray(slice, "col")` / `db.NotInArray(slice, "col")`.
  - `db.DateRange(start, end, "created_at")` (formats `start` and `end` as `"2006-01-02 15:04:05"` with `clause.Gte` / `clause.Lte` on `clause.Column{Name: col}`).
- **DON'T** concatenate untrusted strings into raw SQL `WHERE` clauses.

### 2. Column Selection Structs
- **DO** use `Selection` methods (`FindOneByIDSelection`, `FindOneByExpSelection`, `FindAllByExpSelection`, `JoinOneByExpSelection`, `JoinAllByExpSelection`) when only a subset of columns is needed.
- **DO** tag every selected field with `gorm:"column:<col_name>"` (untagged fields are omitted from `SELECT`).
- **DON'T** pass a non-pointer (or pointer to a non-struct slice) to `*Selection` methods — `extractSelection` rejects non-pointers with an error.
- **DON'T** rely on `FindPagedByExpression`, `FindPagedByExpressionJoin`, `FindAllByExpressionPaginate`, or `FindAllByScopeAndJoin` in `pkg/db/generic_repository.go` without verifying/fixing them first (their `Find`/`First` calls execute before `Offset`/`Limit` or return a single row).

```go
type userSelection struct {
	ID    uint   `gorm:"column:id"`
	Code  string `gorm:"column:code"`
	Email string `gorm:"column:email"`
}
var user userSelection
err := uc.userRepo.FindOneByExpSelection(ctx, &user, db.Query(db.Equal(code, "code")))
```

### 3. Custom Repositories for Complex Queries
- **DO** create `internal/adapter/repository/{module}_repository.go` when queries need aggregations (`COUNT`, `SUM`, `AVG`, `CASE WHEN`, `COALESCE`), `UNION`, custom `ORDER BY`, keyset cursor `LIMIT`, cross-module table joins, or multi-table joins scanned into custom `Raw` structs beyond what `GenericRepository` provides.
- **DO** always attach `r.db.WithContext(ctx)` and scan into a dedicated `*Raw` struct with `gorm:"column:..."` tags.
- **DON'T** execute direct `uc.dbConn.WithContext(...)` GORM queries (`.Model`, `.Table`, `.Raw`, `.Where`, `.Select`, `.Order`, `.Find`, `.Scan`, `.Take`) inside usecase files — reserve `uc.dbConn` in usecases strictly for `db.NewDBTransaction(uc.dbConn, ...)` and repository construction (`db.NewGenericeRepo` / `db.NewGenericeRepoPointr` / `repository.New*Repository`).

### 4. Transaction Management (`pkg/db/dbTransaction.go`)
- **DO** initialize transactions with `trx := db.NewDBTransaction(uc.dbConn, repoPtrs...)`, call `trx.Begin()`, and register a `defer` that passes the function's `err` to `trx.End(err)`.
- **DO** retrieve transaction-bound repositories via `trx.GetRepository(repoPtr)` (which calls `SetupConnection(begin)` on registered `BaseRepository` pointers).
- **DON'T** use non-transactional `uc.xxxRepo` instances for writes inside a transaction, and **DON'T** forget `trx.End(err)` on early returns.

```go
userRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.User{})
trx := db.NewDBTransaction(uc.dbConn, userRepo)
trx.Begin()

var err error
defer func() {
	if err != nil {
		_ = trx.End(err)
	} else {
		_ = trx.End(nil)
	}
}()

txUserRepo := trx.GetRepository(userRepo).(*db.GenericRepository[domain.User])
_, err = txUserRepo.Store(ctx, user)
if err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}
```

### 5. Parallel Read Queries with `errgroup` (Optional Pattern)
> [!note]
> `golang.org/x/sync/errgroup` is not currently in `base-be-golang/go.mod`. If added for concurrent reads:
- **DO** use `g, gctx := errgroup.WithContext(ctx)` when independent read queries can run concurrently, and pass `gctx` into each goroutine.
- **DO** protect shared slices/maps across goroutines with `sync.Mutex` (unless each goroutine writes to its own distinct variable).

## Checklist

- [ ] Standard queries use `db.Query(...)` expression builders instead of raw string `WHERE` SQL.
- [ ] Partial fetches use `*Selection` methods with `gorm:"column:..."` tags and pointer targets.
- [ ] Complex aggregations, joins, custom ordering, and keyset queries live in `internal/adapter/repository/{module}_repository.go` (no direct `uc.dbConn.WithContext(...)` queries in usecases).
- [ ] Transactions use `db.NewDBTransaction(uc.dbConn, ...)`, `trx.Begin()`, `defer trx.End(err)`, and `trx.GetRepository(...)`.
