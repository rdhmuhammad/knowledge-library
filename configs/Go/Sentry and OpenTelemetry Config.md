---
title: Go Sentry, OpenTelemetry, and Zerolog Config
tags: configs, backend, golang, sentry, opentelemetry, zerolog, logging, middleware
when: configuring Sentry error tracking, OpenTelemetry OTLP tracing, or Zerolog logging in Go
---

# Go Sentry, OpenTelemetry, and Zerolog Config

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), observability is configured in `shared/api/default.go`, `pkg/logger/logger.go`, `pkg/logger/zerolog.go`, and `pkg/middleware/sentry.go`.

## Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `SENTRY_DSN` | `""` (disabled) | Sentry DSN; when empty `reportToSentry` is a no-op |
| `ENVIRONMENT` | `"dev"` | Deployment environment for Sentry & OTel resource attributes |
| `SENTRY_ENVIRONMENT` | falls back to `ENVIRONMENT` | Overrides Sentry environment; `"production"` sets `TracesSampleRate` to `0.2` in `logger.Default()` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | `""` (in-memory) | OTLP collector endpoint; empty runs OTel in-memory with zero network overhead |
| `OTEL_EXPORTER_OTLP_INSECURE` / `OTEL_INSECURE_MODE` | `false` | Disables TLS; also auto-enabled for `http://`, `localhost`, or `127.0.0.1` |
| `OTEL_SERVICE_NAME` | `"base-be-golang"` | Service name attribute (when `serviceName` argument is empty) |
| `LOG_LEVEL` | `"info"` | Zerolog global level: `debug`, `info`, `warn`, `error`, `fatal`, `panic`, `disabled` |

## API Middleware Order (`shared/api/default.go`)

`api.Default()` initializes Sentry (`sentry.Init` — note `Dsn: os.Getenv("")` is currently a blank env key in `shared/api/default.go:20`, whereas `logger.Default()` reads `os.Getenv("SENTRY_DSN")`) and mounts Gin middleware in this order:

1. `middleware.AllowCORS()`
2. `sentrygin.New(sentrygin.Options{Repanic: true, WaitForDelivery: false, Timeout: 30 * time.Second})`
3. `middleware.SentryMiddleware()` — clones Sentry hub to request context, captures and restores request body, filters `Authorization`, `Cookie`, and `X-Api-Key` headers to `"[Filtered]"`, and attaches user identity from `"authData"` / `payload.AuthCodeContext`.

> [!note]
> `pkg/middleware/otel.go` (`OTelMiddleware`) is **not** currently present in `base-be-golang`, though `pkg/logger/logger.go` provides `InitOpenTelemetry` and `reportToOTel`.

## OpenTelemetry Exporter Selection (`pkg/logger/logger.go`)

`logger.InitOpenTelemetry(serviceName, env)` initializes a `TracerProvider` once via `sync.Once` (defaulting `serviceName` to `"base-be-golang"`) and returns a 3-second shutdown function:

- Uses `otlptracehttp` if endpoint contains `4318` or starts with `http://` (and not `4317`).
- Otherwise uses `otlptracegrpc`.
- Strips `http://` / `https://` scheme before passing to `WithEndpoint`.

## Unified Error Capture (`pkg/logger/logger.go`)

- **Controllers**: `middleware.CaptureError(c, err)` enriches user context and delegates to `logger.CatchWithGin(c, err)`.
- **Usecases / Background**: `middleware.CaptureErrorUsecase(ctx, err)` or `localerror.HandleError` delegates to `logger.CatchWithContext(ctx, err)` / `logger.Catch(err)`.
- **Stack Cleaning**: `extractCallerAndStack` skips wrapper frames (`pkg/logger`, `pkg/middleware`, `pkg/mapper`, `pkg/localerror`) and honors `CallerInfoProvider` implemented by `localerror.InternalError`.
- If no active OTel span exists in context, `reportToOTel` creates an ephemeral `"background.error"` span.

## Zerolog Console Logger (`pkg/logger/zerolog.go`)

- `init()` calls `DefaultLogger()` automatically on package load so `logger.Log` is initialized immediately.
- `logger.DefaultLogger()` sets `zerolog.CallerSkipFrameCount = 4`, short `file:line` caller formatting, and `zerolog.ConsoleWriter` on `os.Stdout` with `time.RFC3339`.
- `ReZero.LoggingRequest` middleware only logs request method, path, query, IP, user-agent, and body (masking `"password"` JSON values as `"*****"`) when `LOG_LEVEL=debug`.

## Sentry Middleware Caveats (`pkg/middleware/sentry.go`)

- `SentryMiddleware` reads the full unbounded `c.Request.Body` into `scope.SetExtra("request.body", string(requestBody))` without masking passwords or tokens (only `Authorization`, `Cookie`, and `X-Api-Key` headers are filtered in `convertHeaders`).
- `getUserFromContext` reads `c.Value(payload.AuthCodeContext)` and asserts `authData.(UserData)` against `middleware.UserData` (`pkg/middleware/dto.go`) rather than `payload.UserData` (`shared/payload/iam_module.go`), silently skipping context enrichment when upstream stores `payload.UserData`.
