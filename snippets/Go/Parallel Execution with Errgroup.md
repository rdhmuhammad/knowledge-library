---
title: Go Parallel Execution with Errgroup Snippets
tags: snippets, backend, go, concurrency, errgroup, mutex
when: running multiple independent queries or service calls concurrently in a Go usecase
---

# Go Parallel Execution with Errgroup Snippets

> **Status in `base-be-golang`**: `golang.org/x/sync/errgroup` is an optional pattern not yet in [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`go.mod`). Add `golang.org/x/sync/errgroup` when introducing parallel usecase reads.

Concurrent execution patterns using `golang.org/x/sync/errgroup` so independent I/O calls run in parallel and cancel siblings immediately on the first error.

## 1. Error-Only / Distinct Destination Variables

When each goroutine writes to its own separate variable (no shared map/slice), no mutex is required. Always pass the derived `gctx` to downstream calls:

```go
import (
	"context"

	"golang.org/x/sync/errgroup"
)

var (
	primaryRows   []repository.PrimaryItemRaw
	secondaryRows []repository.SecondaryItemRaw
)

g, gctx := errgroup.WithContext(ctx)
g.Go(func() error {
	rows, err := uc.repo.GetPrimaryItems(gctx, id)
	if err != nil {
		return err
	}
	primaryRows = rows
	return nil
})
g.Go(func() error {
	rows, err := uc.secondaryRepo.GetSecondaryItems(gctx, id)
	if err != nil {
		return err
	}
	secondaryRows = rows
	return nil
})

if err := g.Wait(); err != nil {
	return DetailResponse{}, uc.ErrHandler.ErrorReturn(err)
}
```

## 2. Error-Only Side Effects (No Return Data)

```go
g, gctx := errgroup.WithContext(ctx)

g.Go(func() error { return featureA(gctx) })
g.Go(func() error { return featureB(gctx) })
g.Go(func() error { return featureC(gctx) })

if err := g.Wait(); err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}
```

## 3. Mutex-Collected Results into Shared Map or Slice

When multiple goroutines write into a shared map or slice, guard writes with `sync.Mutex`:

```go
import (
	"context"
	"sync"

	"golang.org/x/sync/errgroup"
)

func fetchAll(ctx context.Context) (map[string]any, error) {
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

	g.Go(func() error {
		data, err := featureB(gctx)
		if err != nil {
			return err
		}
		mu.Lock()
		results["b"] = data
		mu.Unlock()
		return nil
	})

	if err := g.Wait(); err != nil {
		return nil, err
	}

	return results, nil
}
```
