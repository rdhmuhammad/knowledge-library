---
title: Entity Code Generation and Code-to-ID Resolution Pattern
tags: patterns, backend, golang, code-generation, security, api-contract
when: creating entities with public string codes or resolving :code path/query/body params to numeric database IDs
---

# Entity Code Generation and Code-to-ID Resolution Pattern

> **Status in `base-be-golang`**: `Port.GenerateCode` and `davinci.Engine.GenerateCode` are optional patterns not currently implemented in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Currently, `shared/base/port.go` exposes `Port.Davinci` (`base.Generator` interface backed by `pkg/davinci/davinci.go`) with `GenerateUniqueKeyWithPredicate`, `GenerateUniqueKey`, `GenerateHash`, `GenerateHashValue`, `EncryptMessage`, `DecryptMessage`, and `GenerateOTPCode`.

Keep auto-increment numeric primary keys internal to the database while exposing deterministic or random human-readable string `code` identifiers in all external API contracts.

## 1. Optional Entity Code Generation (`Port.GenerateCode`)

If your service requires prefixed random codes (e.g., `BOOK-`, `PAY-`, `ONB-`), add `GenerateCode(prefix string)` to `pkg/davinci/davinci.go` (generating `<PREFIX><6-char uppercase alphanumeric>` via `crypto/rand`) and expose `GenerateCode` on `shared/base/port.go` with a caller-provided uniqueness predicate:

```go
// Optional helper on shared/base/port.go
func (uc Port) GenerateCode(ctx context.Context, prefix string, isExist func(ctx context.Context, code string) (bool, error)) (string, error) {
	code := uc.Davinci.GenerateCode(prefix)
	if exist, err := isExist(ctx, code); err != nil {
		return "", err
	} else if !exist {
		return code, nil
	}

	return uc.GenerateCode(ctx, prefix, isExist)
}
```

Usage inside a transactional create flow (`internal/core/usecase/<feature>/usecase.go`):

```go
entityCode, err := uc.GenerateCode(ctx, "ORD-", func(ctx context.Context, code string) (bool, error) {
	return uc.repo.IsExist(ctx, "code", code)
})
if err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}

entity.Code = entityCode
err = txRepo.UpdateSelectedCols(ctx, entity, "ref_number", "code")
```

For deterministic/HMAC-based reference numbers tied to an ID (already available in `base-be-golang`), use `uc.Davinci.GenerateUniqueKeyWithPredicate(secret, uniqueID, length, predicate)`.

## 2. Code-to-ID Resolution in Usecases

Controllers accept `:code` path parameters, `*Code` query parameters, or `*Code` payload fields and pass them to the usecase. The usecase resolves the string `code` into a numeric `uint` ID (or domain entity) before calling repositories that join or filter on foreign key IDs:

```go
// internal/core/usecase/<feature>/usecase.go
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

### Variations
- **Optional filter resolution**: return `(0, nil)` when `code == ""` for optional query filters.
- **Custom repository lookup by code**: when detail views need joined data immediately, fetch by `code` in a custom repository and use `raw.ID` internally for child queries, omitting `raw.ID` from the API response DTO.
