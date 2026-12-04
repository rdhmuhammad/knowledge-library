---
title: Go Database Transaction and Entity Code Snippets
tags: snippets, backend, go, gorm, transaction, entity-code, usecase
when: writing multi-step database writes in a transaction or generating/resolving string entity codes in Go
---

# Go Database Transaction and Entity Code Snippets

Snippets for GORM transaction lifecycle management via `pkg/db/dbTransaction.go` in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) and optional string entity `code` generation/resolution in the usecase layer.

## 1. Transaction Management (`db.NewDBTransaction` + `trx.Begin()` + `defer trx.End`)

Wrap multi-table writes in `db.NewDBTransaction(uc.dbConn, repoPtr1, repoPtr2, ...)`, call `trx.Begin()`, and retrieve each transaction-bound repository via `trx.GetRepository(repoPtr).(*db.GenericRepository[domain.Model])`. Note that `err` must be visible to the `defer` closure so `trx.End(err)` rolls back on any non-nil error and commits on `nil`.

```go
func (uc Usecase) CreateOrder(ctx context.Context, request CreateOrderRequest) (err error) {
	bookingRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.Booking{})
	histRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.BookingStatusHistory{})
	paymentRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.Payment{})

	trx := db.NewDBTransaction(uc.dbConn, bookingRepo, histRepo, paymentRepo)
	trx.Begin()
	defer func() {
		if err != nil {
			_ = trx.End(err)
		} else {
			_ = trx.End(nil)
		}
	}()

	txBookingRepo := trx.GetRepository(bookingRepo).(*db.GenericRepository[domain.Booking])
	booking, err := txBookingRepo.Store(ctx, newBooking)
	if err != nil {
		return uc.ErrHandler.ErrorReturn(err)
	}

	txHistRepo := trx.GetRepository(histRepo).(*db.GenericRepository[domain.BookingStatusHistory])
	if _, err = txHistRepo.Store(ctx, statusHistory); err != nil {
		return uc.ErrHandler.ErrorReturn(err)
	}

	txPaymentRepo := trx.GetRepository(paymentRepo).(*db.GenericRepository[domain.Payment])
	if _, err = txPaymentRepo.Store(ctx, payment); err != nil {
		return uc.ErrHandler.ErrorReturn(err)
	}

	_ = booking
	return nil
}
```

## 2. Unique Entity Code Generation (`uc.GenerateCode`) — Optional Pattern

> **Status in `base-be-golang`**: `Port.GenerateCode` / `Davinci.GenerateCode` are optional helpers not currently implemented in `base-be-golang` (`shared/base/port.go` currently exposes `Davinci.GenerateUniqueKeyWithPredicate` and `Davinci.GenerateUniqueKey`).

If you add `GenerateCode` to `shared/base/port.go` and `pkg/davinci/davinci.go` to generate prefixed 6-character alphanumeric codes (`PREFIX-XXXXXX`) with a uniqueness retry predicate:

```go
paymentCode, err := uc.GenerateCode(ctx, "PAY-", func(ctx context.Context, code string) (bool, error) {
	return paymentRepo.IsExist(ctx, "code", code)
})
if err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}

payment.Code = paymentCode
if err = paymentRepo.UpdateSelectedCols(ctx, payment, "code"); err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}
```

## 3. Code-to-ID Resolution in Usecase

API contracts accept and return string `code` values (`therapistCode`, `bookingCode`, `paymentCode`). Resolve `code` to numeric `ID` inside the usecase before calling internal repositories:

```go
func (uc Usecase) resolveTherapistID(ctx context.Context, code string) (uint, error) {
	if code == "" {
		return 0, nil
	}
	therapistRepo := db.NewGenericeRepo(uc.dbConn, domain.Therapist{})
	therapist, err := therapistRepo.FindOneByExpression(ctx, db.Query(
		db.Equal(code, "code"),
	))
	if err != nil {
		return 0, err
	}
	return therapist.ID, nil
}
```
