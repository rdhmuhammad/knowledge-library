---
title: Go Error Handling, localerror, and Sentry Capture
tags: rules, backend, go, error-handling, localerror, 4xx, i18n, localize, responsemessage, sentry, opentelemetry
when: returning errors, defining 4xx error constants or i18n message keys, handling failures in usecases or controllers, or capturing errors in background tasks
---

# Go Error Handling, localerror, and Sentry Capture

Rules for classifying client vs internal errors with `pkg/localerror`, defining 4xx error constants with i18n mappings, routing HTTP errors via `pkg/mapper`, and capturing errors to Sentry and OpenTelemetry in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang).

## Mandatory Rules

### 1. Client vs Internal Errors (`pkg/localerror/util.go`)
- **DO** return `localerror.InvalidData(constant.Msg.String())` (or `localerror.InvalidDataWithData(msg, map[string]string{...})`) for business invariant violations and validation failures -> mapped by `mapper.Mapper.NewResponse` (`pkg/mapper/errors.go`) to **HTTP 400 Bad Request** (localized).
- **DO** convert `gorm.ErrRecordNotFound` to a client error via `localerror.NotFound(err, constant.XxxNotFound.String())` or explicit `errors.Is(err, gorm.ErrRecordNotFound)` check returning `localerror.InvalidData(...)`.
- **DO** return `localerror.AccessControlError{Msg: ...}` or `localerror.AccessNotAllowedUserNotFound(err)` for permission/session failures -> mapped by `NewResponse` to **HTTP 401 Unauthorized**.
- **DO** wrap unexpected/system errors via `return uc.ErrHandler.ErrorReturn(err)`:
  - Preserves `AccessNotAllowedUserNotFound` (`AccessControlError{Msg: constant.SessionExpired.String()}`), `InvalidData`, and `NotFound` errors unchanged.
  - Logs `h.logger.Error(err)` and wraps all other errors into `localerror.InternalError{err.Error()}`.
- **DO** use `uc.ErrHandler.ErrorPrint(err)` only for non-fatal / fire-and-forget failures where execution should continue; it logs `h.logger.Error(err)`.

### 2. Defining 4xx Error Constants and i18n Keys (`internal/constant/`, `iam_module/shared/constant/`, `resource/message/`)
- **DON'T** pass raw/hardcoded string literals, string concatenation, or `fmt.Sprintf(...)` into `localerror.InvalidData`, `localerror.InvalidDataWithData`, `localerror.NotFound`, or `localerror.AccessControlError{Msg: ...}`. `mapper.Mapper.NewResponse` passes `err.Error()` to `localizer.GetLocalized` (`pkg/localize/localize.go`); any unmapped key returns `""` to the client.
- **DO** define every 4xx/2xx response message key as a `ResponseMessage` enum entry (`//go:generate stringer -type=ResponseMessage`) — see `iam_module/shared/constant/response-message.go` for the IAM pattern (or `internal/constant/errors.go` for root module constants) — and run `go generate` so callers pass `constant.<Key>.String()`.
- **DO** add the exact constant name as a key in **both** `resource/message/en.json` and `resource/message/id.json` (and keep both files' key sets identical).
- **DO** use `localerror.InvalidDataWithData(constant.<Key>.String(), map[string]string{"param": value})` with Go template placeholders (`{{.param}}`) in `en.json` / `id.json` whenever a 4xx message needs dynamic context.
- **DO** assert against `constant.<Key>.String()` in unit tests (`*_test.go`) rather than hardcoded strings.

```go
// iam_module/shared/constant/response-message.go -> run: go generate ./iam_module/shared/constant/...
EmailRequired
InvalidStatusTransition

// resource/message/en.json & id.json
// "EmailRequired": "Email is required" / "Email wajib diisi"
// "InvalidStatusTransition": "Invalid status transition from '{{.from}}' to '{{.to}}'"

// usecase
if userEmail == "" {
	return localerror.InvalidData(constant.EmailRequired.String())
}
return localerror.InvalidDataWithData(constant.InvalidStatusTransition.String(), map[string]string{
	"from": currentStatus,
	"to":   newStatus,
})
```

### 3. Sentry & OpenTelemetry Capture Rules
- **DO** let `ctrl.Mapper.NewResponse` (`pkg/mapper/errors.go`) handle Sentry reporting for HTTP handlers (`middleware.CaptureError(c, err)` runs automatically on unexpected 500 errors, enriched by `middleware.SentryMiddleware()`).
- **DON'T** call `middleware.CaptureError(c, err)` manually before passing `err` to `ctrl.Mapper.NewResponse` (avoids duplicate reporting).
- **DO** call `middleware.CaptureErrorUsecase(ctx, err)` (`pkg/middleware/sentry.go`) when capturing errors in non-HTTP/background usecases where no Gin response mapper runs; it enriches the hub from `ctx` (`ctx.Value(payload.AuthCodeContext)`) and reports via `logger.CatchWithContext(ctx, err)`.
- **DON'T** leak sensitive auth headers to Sentry — `SentryMiddleware` filters `Authorization`, `Cookie`, and `X-Api-Key`. Preserve this filtering if adding custom header capture.
- **Note on `shared/api/default.go:20`**: `sentry.Init` currently reads `Dsn: os.Getenv("")` (empty env var name); ensure `SENTRY_DSN` is wired if enabling Sentry in `api.Default()`.

```go
// Propagating error in usecase (preserves InvalidDataError/AccessControlError, wraps others)
entity, err = repo.Store(ctx, entity)
if err != nil {
	return uc.ErrHandler.ErrorReturn(err)
}

// Fire-and-forget non-fatal error
if err := u.repo.BulkUpdate(bgCtx, toUpdate); err != nil {
	u.ErrHandler.ErrorPrint(err)
}

// Background/non-HTTP usecase capture
middleware.CaptureErrorUsecase(ctx, err)
```

## Checklist

- [ ] Business errors use `localerror.InvalidData(constant.<Key>.String())` / `localerror.NotFound(...)` / `InvalidDataWithData(...)` with `ResponseMessage` keys (never raw strings or `fmt.Sprintf`).
- [ ] Every `ResponseMessage` constant (4xx and 2xx) is mapped identically in both `resource/message/en.json` and `resource/message/id.json`, and `go generate` is up to date.
- [ ] Auth/session errors use `localerror.AccessControlError` / `localerror.AccessNotAllowedUserNotFound`.
- [ ] Unexpected errors in usecases return `uc.ErrHandler.ErrorReturn(err)`.
- [ ] HTTP endpoints delegate error formatting and 500 capture to `ctrl.Mapper.NewResponse` without duplicate `CaptureError` calls.
- [ ] Non-HTTP/background errors use `uc.ErrHandler.ErrorPrint(err)` or `middleware.CaptureErrorUsecase(ctx, err)`.
