---
title: Concurrency Pattern with Errgroup in Go
tags: patterns, backend, golang, concurrency, errgroup, parallel
when: executing independent database or I/O calls concurrently within a single usecase method in Go
---

# Concurrency Pattern with Errgroup in Go

> **Status in `base-be-golang`**: `golang.org/x/sync/errgroup` is an optional pattern not yet in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`go.mod`). Add `golang.org/x/sync/errgroup` when introducing parallel usecase reads.

Execute independent read/I/O operations concurrently using `golang.org/x/sync/errgroup` (`errgroup.WithContext(ctx)`), propagating cancellation on first error and collecting results safely.

## Pattern 1: Distinct Target Variables

When each goroutine writes to its own dedicated local variable (no shared slice/map mutation), no mutex is required:

```go
// internal/core/usecase/<feature>/usecase.go
var (
	primaryRows   []repository.PrimaryItemRaw
	secondaryRows []repository.SecondaryItemRaw
)

g, gctx := errgroup.WithContext(ctx)
g.Go(func() error {
	rows, pErr := uc.repo.GetPrimaryItems(gctx, id)
	if pErr != nil {
		return pErr
	}
	primaryRows = rows
	return nil
})
g.Go(func() error {
	rows, sErr := uc.secondaryRepo.GetSecondaryItems(gctx, id)
	if sErr != nil {
		return sErr
	}
	secondaryRows = rows
	return nil
})

if err := g.Wait(); err != nil {
	return DetailResponse{}, uc.ErrHandler.ErrorReturn(err)
}
```

## Pattern 2: Error-Only Parallel Calls

When parallel tasks only return `error` (no collected payloads):

```go
g, gctx := errgroup.WithContext(ctx)
g.Go(func() error { return featureA(gctx) })
g.Go(func() error { return featureB(gctx) })
g.Go(func() error { return featureC(gctx) })

if err := g.Wait(); err != nil {
	return err
}
```

## Pattern 3: Shared Map/Slice Aggregation with `sync.Mutex`

When multiple goroutines write into a shared map or slice, guard writes with `sync.Mutex`:

```go
var mu sync.Mutex
results := make(map[string]any)

g, gctx := errgroup.WithContext(ctx)
g.Go(func() error {
	data, err := featureA(gctx)
	if err != nil {
		return err
	}
	mu.Lock()
	results["a"] = data
	mu.Unlock()
	return nil
})
// ... additional g.Go calls ...

if err := g.Wait(); err != nil {
	return nil, err
}
```

## Key Practices
- Always derive `gctx` from the incoming `ctx` via `errgroup.WithContext(ctx)` and pass `gctx` (not the outer `ctx`) into each goroutine's DB/HTTP call so the first failure cancels sibling work immediately.
- Never share a GORM transaction (`*db.DBTransaction`) across concurrent goroutines.
