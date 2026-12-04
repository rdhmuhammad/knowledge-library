---
title: Go Redis Cache Config
tags: configs, backend, golang, redis, cache, session, idempotency
when: configuring Redis client, session caching, OTP caching, or idempotency locks in Go
---

# Go Redis Cache Config

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), Redis caching is implemented in `pkg/cache/cache.go` using `github.com/redis/go-redis/v9`.

## Environment Variables

| Variable | Example / Default | Purpose |
| --- | --- | --- |
| `REDIS_HOST` | `localhost:6379` | Redis `host:port` address |
| `REDIS_PASSWORD` | — | Redis `AUTH` password |

## Client Initialization

`cache.Default()` creates a `DbClient` wrapper around `*redis.Client`:

```go
newClient := redis.NewClient(&redis.Options{
    Addr:     host,
    Password: password,
    Protocol: 3,
})
```

It calls `Ping(context.Background())` on startup, logs any error to stdout without panicking, and returns `DbClient` (no `Ping`/`HealthCheck` or `Close` method is exposed on `DbClient`).

### Exposed Methods (`base.Cache` port)

- `Set(ctx, key string, value interface{}, exp time.Duration) error`
- `SetNX(ctx, key string, value interface{}, expiration time.Duration) error`
- `Get(ctx, key string) (string, error)`
- `Delete(ctx, keys ...string) error`

## Key Prefixes and TTL Conventions

Observed in `iam_module/pkg/middleware/session.go` and `iam_module/internal/core/usecase/registration/usecase.go`:

| Key Pattern | Value | TTL | Used By |
| --- | --- | --- | --- |
| `LOGIN_KEY_<authCode>` | JSON `payload.SessionDataUser` | `EXPIRED_TOKEN_JWT` hours | `Auth.SetSession` / `GetSession` (`iam_module/pkg/middleware/session.go`) |
| `KEY_OTP_<otp>` | `true` | `EXPARATION_OTP_TIME` minutes | Registration OTP verification (`iam_module/internal/core/usecase/registration/usecase.go`) |

## Idempotency Note (`pkg/middleware/idempotent.go`)

> [!note]
> In `base-be-golang`, `pkg/middleware/idempotent.go` (`NewIdempotent()`, `Idempotent(name, lockTime)`) is **in-memory** (`sync.Map` keyed by `<name>:<clientIP>:<sha256(body)>`) rather than Redis-backed. If multi-instance distributed idempotency is needed, back `Idempotent` with `cache.DbClient.SetNX`.
