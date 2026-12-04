---
title: Go Logger, OpenTelemetry Tracing, and Sentry Error Bridge
tags: backend, golang, logger, zerolog, opentelemetry, sentry, observability
when: when configuring structured logging, request body logging, or unified OpenTelemetry and Sentry error reporting in Go services
---

# Go `pkg/logger`

## Summary

`pkg/logger` provides two observability layers in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`pkg/logger`):

1. **Structured console logging (`zerolog.go`)**: `ReZero` wraps `rs/zerolog` with `LOG_LEVEL`-driven filtering, short caller formatting, and debug request-body logging.
2. **Error & trace bridge (`logger.go`)**: `InitOpenTelemetry`, `Default`, and `Catch*` report errors to both OpenTelemetry spans and Sentry while stripping wrapper frames to locate the actual error origin.

## Structured Logging (`ReZero`)

`DefaultLogger()` initializes both the global `logger.Log` and a `ReZero` value:

- Reads `LOG_LEVEL` (`debug`, `info`, `warn`, `error`, `fatal`, `panic`, `disabled`; defaults to `info`) and sets `zerolog.SetGlobalLevel`.
- Sets `zerolog.CallerSkipFrameCount = 4` and customizes `CallerMarshalFunc` to emit `filename:line`.
- Writes to `os.Stdout` via `zerolog.ConsoleWriter` with `time.RFC3339` timestamps and caller info.
- `init()` runs `DefaultLogger()` at package load; entry points (`cmd/api`, `cmd/consumer`) can call `logger.DefaultLogger()` again after `godotenv.Load(...)` so `.env` `LOG_LEVEL` takes effect.

### Request Logging Middleware

`(*ReZero).LoggingRequest(c *gin.Context)` logs incoming HTTP requests only when `l.level == zerolog.DebugLevel`:

- Reads `c.Request.Body` and restores it with `io.NopCloser` so downstream binders can still read it.
- Masks `"password":"..."` fields using `sensitiveFieldRegex` (`"password":"*****"`).
- Emits `method`, `path`, `query`, `client_ip`, `user_agent`, and JSON/string `body`.

## OpenTelemetry & Sentry Error Bridge

| Symbol | Responsibility |
| --- | --- |
| `InitOpenTelemetry(serviceName, env)` | Initializes global `TracerProvider` and W3C `TraceContext`/`Baggage` propagators once (`otelOnce`), defaulting `serviceName` to `OTEL_SERVICE_NAME` or `"base-be-golang"`; returns a shutdown func with a 3s timeout. |
| `Default() Catcher` | Initializes Sentry once when `SENTRY_DSN` is set (sample rate `1.0`, or `0.2` when `SENTRY_ENVIRONMENT`/`ENVIRONMENT` is `production`), calls `InitOpenTelemetry`, and returns `&Sentry{}`. |
| `Catch(err)` / `CatchWithContext(ctx, err)` / `CatchWithGin(c, err)` | Extracts origin caller & stack, records error on OpenTelemetry, and sends event to Sentry. |
| `CallerInfoProvider` | Interface (`GetCallerInfo() (fn, file string, line int, stack []uintptr)`) implemented by `localerror.InternalError` so stack traces start at the original `ErrorReturn` call site. |

### OTLP Exporter Selection

`InitOpenTelemetry` reads `OTEL_EXPORTER_OTLP_ENDPOINT` (fallback `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`). If empty, tracing remains active in-memory with no exporter. When set:
- Uses `otlptracehttp` if endpoint contains `4318` or starts with `http://` (without `4317`), otherwise `otlptracegrpc`.
- Enables insecure transport when `OTEL_EXPORTER_OTLP_INSECURE=true`, `OTEL_INSECURE_MODE=true`, or the endpoint starts with `http://`, `localhost`, or `127.0.0.1`.

### Stack Unwrapping & Reporting

- `extractCallerAndStack(err)` checks `CallerInfoProvider` first; otherwise captures `runtime.Callers` and skips frames inside `pkg/logger`, `pkg/middleware`, `pkg/mapper`, `pkg/localerror`, `runtime/panic.go`, and `runtime/proc.go`.
- `reportToOTel` attaches `exception.stacktrace`, `code.filepath`, `code.lineno`, and `code.function` to the active span from `ctx`; if none is valid (e.g. background goroutine), it creates an ephemeral `"background.error"` span.
- `reportToSentry` resolves the hub from `*gin.Context`, `context.Context`, or `sentry.CurrentHub()`, builds reversed root-to-callee `sentry.Frame` entries, and calls `hub.CaptureEvent` when `SENTRY_DSN` is non-empty.

## Source Files Reviewed

- `base-be-golang/pkg/logger/zerolog.go`
- `base-be-golang/pkg/logger/logger.go`
