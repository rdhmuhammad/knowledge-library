---
title: Usecase and Transaction Pattern in Go
tags: patterns, backend, golang, usecase, transaction, gorm, singleflight, concurrency
when: designing usecase structs, wiring dependencies via base.Port, coordinating multi-write database transactions, or coalescing high-concurrency reads with singleflight in Go
---

# Usecase and Transaction Pattern in Go

Structure business logic inside `internal/core/usecase/<module>/usecase.go` using `base.Port` injection, explicit session/error handling, and `db.DBTransaction` for atomic multi-table writes.

> For entity setter/getter rules, error constant generation, and timezone conventions, see `rules/Go/Usecase Pattern.md`.

## Usecase Composition (`base.Port`)

Each usecase embeds `base.Port` (`shared/base/port.go`), keeps a `*gorm.DB` reference when transactions or custom repositories are needed, and instantiates its `db.GenericRepository[T]` or custom `repository.*` dependencies in `NewUsecase`:

```go
// internal/core/usecase/service/usecase.go
type Usecase struct {
	base.Port
	dbConn             *gorm.DB
	serviceRepo        db.GenericRepository[domain.Service]
	categoryRepo       db.GenericRepository[domain.MasterServiceCategory]
	serviceSummaryRepo repository.ServiceRepository
}

func NewUsecase(dbConn *gorm.DB, prt base.Port) Usecase {
	return Usecase{
		Port:               prt,
		dbConn:             dbConn,
		serviceRepo:        db.NewGenericeRepo(dbConn, domain.Service{}),
		categoryRepo:       db.NewGenericeRepo(dbConn, domain.MasterServiceCategory{}),
		serviceSummaryRepo: repository.NewServiceRepository(dbConn),
	}
}
```

`base.Port` supplies `Security`, `ErrHandler`, `Cache`, `Env`, `Davinci`, `Mailing`, and `Clock` without bloating constructor signatures.

## Session & Actor Resolution

- **Full session (DB ID, email, role, reference)**: `var userLogin payload.SessionDataUser; err := uc.Security.GetSessionLogin(ctx, &userLogin)` reads the Redis session keyed by the JWT `UserId`.
- **Token context only**: `userCtx := uc.Security.GetUserContext(ctx)` extracts `payload.UserData` directly from `ctx` without a Redis lookup.

Pass the actor identifier (`userLogin.Email` or `userLogin.UserReference`) to `entity.SetCreated(...)` and `entity.SetUpdated(...)`.

## Transaction Management (`db.DBTransaction`)

Use `pkg/db/dbTransaction.go` whenever a usecase mutates multiple tables or performs dependent writes that must commit or roll back atomically:

```go
func (uc Usecase) UpdateStatus(ctx context.Context, request UpdateStatus) (roomId string, err error) {
	// ... pre-transaction validation ...

	historyRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.BookingStatusHistory{})
	bookingRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.Booking{})

	trx := db.NewDBTransaction(uc.dbConn, historyRepo, bookingRepo)
	trx.Begin()
	defer func() {
		if err != nil {
			_ = trx.End(err)
		} else {
			_ = trx.End(nil)
		}
	}()

	txHistoryRepo := trx.GetRepository(historyRepo).(*db.GenericRepository[domain.BookingStatusHistory])
	history := domain.BookingStatusHistory{BookingID: booking.ID, StatusID: status.ID}
	history.SetCreated(userLogin.Email)
	if _, err = txHistoryRepo.Store(ctx, history); err != nil {
		return roomId, uc.ErrHandler.ErrorReturn(err)
	}

	txBookingRepo := trx.GetRepository(bookingRepo).(*db.GenericRepository[domain.Booking])
	booking.SetUpdated(userLogin.Email)
	booking.Status = request.Status
	if err = txBookingRepo.Update(ctx, booking); err != nil {
		return roomId, uc.ErrHandler.ErrorReturn(err)
	}

	return roomId, nil
}
```

### Critical Transaction Rules
1. **Named return `err error` (or shared `err` variable)** so the `defer` closure sees the actual outcome and calls `trx.End(err)` (`Rollback()`) vs `trx.End(nil)` (`Commit()`). Avoid shadowing `err` inside `if` blocks if the `defer` relies on it.
2. **Pass pointer repositories to `db.NewDBTransaction(uc.dbConn, repoPtr1, repoPtr2)`**, call `trx.Begin()`, and retrieve each bound repository via `trx.GetRepository(repoPtr).(*db.GenericRepository[domain.Model])`. Using an unbound repository inside a transaction executes outside `trx`.
3. **Validate read-only preconditions before `trx.Begin()`** when possible to keep lock duration minimal.

## Error Classification in Usecases

- **Expected business/validation errors**: return `localerror.InvalidData(constant.SomeMsg.String())` (mapped to HTTP `400`).
- **Unexpected infrastructure/DB errors**: return `uc.ErrHandler.ErrorReturn(err)` (logs and propagates as `500`).
- **Non-fatal side effects** (e.g., optional settings lookup or cache cleanup): log with `uc.ErrHandler.ErrorPrint(err)` without failing the operation.

## High-Concurrency Read Coalescing (`singleflight`) — Optional Pattern

> **Status in `base-be-golang`**: `golang.org/x/sync/singleflight` (`shared/base/singleflight.go`) is an optional pattern not currently wired into [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Add it when coalescing high-concurrency public reads.

For public or shared-object DB read endpoints (e.g. homepage summary, city/bank dropdowns, search/availability, checkout price lookup) where many callers concurrently query the same data, deduplicate overlapping in-flight queries with `golang.org/x/sync/singleflight` via `base.DoSingleflight[T]`:

```go
type Usecase struct {
	base.Port
	dbConn  *gorm.DB
	sfGroup *singleflight.Group // MUST be a pointer on value-receiver usecases (avoids copylocks)
}

func (uc Usecase) GetAvailableDates(ctx context.Context, therapistCode, month string) (Response, error) {
	// 1. Validate inputs and resolve timezone-dependent date keys BEFORE entering singleflight.
	if therapistCode == "" {
		return Response{}, localerror.InvalidData("therapistCode is required")
	}
	key := fmt.Sprintf("available-dates:%s:from:%s", therapistCode, todayStr)

	// 2. Coalesce concurrent identical calls; isolate caller cancellation via context.WithoutCancel.
	return base.DoSingleflight(ctx, uc.sfGroup, key, func(sctx context.Context) (Response, error) {
		return uc.fetchAvailableDates(sctx, therapistCode, ...)
	})
}
```

### Critical `singleflight` Rules
1. **Store `*singleflight.Group` as a pointer** on `Usecase` (initialized via `&singleflight.Group{}` in `New` / `NewUsecase`) so value-receiver calls `(uc Usecase)` share one group and never copy the embedded mutex (`go vet` `copylocks`).
2. **Isolate caller cancellation**: inside `DoSingleflight`, run `fn` with `context.WithoutCancel(ctx)` via `group.DoChan` and `select` on `<-ctx.Done()` vs `<-ch` so a disconnecting leader cannot cancel the shared DB query for waiting callers. Check `ctx.Err()` upfront before launching `DoChan`.
3. **Graceful nil-group fallback**: if `group == nil` (zero-value `Usecase{}` in unit tests), execute `fn(ctx)` directly.
4. **Validate and compute timezone keys before `DoSingleflight`**: reject invalid params early and include timezone-derived dates (e.g. `todayStr` from `uc.Clock.Now(ctx)`) in the key.
5. **When NOT to use `singleflight`**: skip user/session-scoped reads (risk of cross-user leaks), low-concurrency admin/back-office queries with varied filters, live DB health checks, and large binary file downloads. Returned slices/pointers are shared across waiters and must remain read-only.

## Additional Usecase Variants

- **Pointer repositories (`NewGenericeRepoPointr`)**: Usecases participating in `db.NewDBTransaction` store `*db.GenericRepository[domain.X]` pointers initialized with `db.NewGenericeRepoPointr(dbConn, domain.X{})` instead of value fields.
- **Background/Kafka actor handling**: When `IAM_MODULE_OFF=true` (`EmptyAuth`), async usecases pass `"system"` to `SetCreated("system")` (and `""` to `SetUpdated("")` on updates, preserving existing `UpdatedBy`).
