---
title: Go Domain Modeling, Usecase Validation, and Error-to-HTTP Mapping
tags: backend, golang, domain, errors, localerror, mapper, i18n
when: when designing domain entities, typed errors, or HTTP error translation in Go
---

# Go Domain & Error Architecture

## Summary

[`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) standardizes entity metadata in `domain.BaseEntity`, classifies failures with `pkg/localerror`, and translates errors into localized HTTP responses and telemetry via `pkg/mapper`.

## Domain Architecture (`iam_module/internal/core/domain`)

- **SQL `BaseEntity` (`iam_module/internal/core/domain/baseeintity.go`)**: Embedded by SQL domain models (`User`, `UserAdmin`, `MasterRole`). Defines `ID` (`BIGINT UNSIGNED AUTO_INCREMENT`), `CreatedAt`/`UpdatedAt` (`autoCreateTime:false` / `autoUpdateTime:false`), and `CreatedBy`/`UpdatedBy`. Callers explicitly invoke `SetCreated(actor)` / `SetUpdated(actor)` (recording `time.Now().UTC()`).
- **`UserEntityInterface`**: Shared contract in `iam_module/internal/core/domain/user_interface.go` allowing `Auth.setUserActivity` and IAM flows to operate uniformly across `User` and `UserAdmin`.

## Error Classification (`pkg/localerror/util.go`)

Errors are categorized into three explicit types so adapters never inspect raw DB/library errors:

| Type / Helper | Meaning | Behavior |
| --- | --- | --- |
| `InvalidDataError` (`InvalidData`, `InvalidDataWithData`, `NotFound`) | Client input, business rule, or missing record (`gorm.ErrRecordNotFound` -> `NotFound`). | Carries message key + optional `DataToTemplated` map for i18n interpolation. |
| `AccessControlError` (`AccessNotAllowedUserNotFound`) | Auth, session expiry (`constant.SessionExpired`), or permission failures. | Returned directly without `InternalError` wrapping. |
| `InternalError{Msg string}` (via `HandleError.ErrorReturn(err)`) | Unexpected system/DB failures. | Passes through `IsAccessNotAllowedUserNotFound(err)`, `IsNotFound(err)`, and `IsInvalidData(err)` untouched; logs all other errors via `h.logger.Error(err)` and returns `InternalError{err.Error()}`. |

`HandleError.ErrorPrint(err)` logs an error via `h.logger.Error(err)` and `HandleError.DebugPrint(err, v...)` logs via `h.logger.Debugf(err, v...)`.

## Error & Response Mapping (`pkg/mapper/errors.go`, `shared/payload/response.go`)

Controllers finish with `ctrl.Mapper.NewResponse(c, payload.NewSuccessResponse(...), err)` (or `NewSuccessResponseNoData` / `NewSuccessResponseNoMsg`):

1. **Success (`err == nil`)**: Localizes `res.Message` via `go-i18n` (`resource/message`) using `userData.Lang` (extracted from `c.Get("authData")`) and writes `200 OK` with `{ success, messageTitle, message, errorServer, data }`.
2. **`InvalidDataError`**: Writes `400 Bad Request` (`DefaultErrorInvalidDataWithMessage`) with localized message and template params.
3. **`AccessControlError`**: Writes `401 Unauthorized` (`DefaultErrorInvalidDataWithMessage`) with localized message.
4. **Other / `InternalError`**: Calls `middleware.CaptureError(c, err)` (logs to Sentry) and writes `500 Internal Server Error` (`DefaultErrorResponseWithMessage`) with localized `"InternalError"` message and `errorServer: err.Error()`.

In `shared/payload/response.go`:
- `DefaultBadRequestResponse()` calls `DefaultErrorResponseWithMessage("Bad request", nil)` which safely checks `if err != nil` before calling `err.Error()`.
- `DefaultInvalidInputFormResponse(errs map[string][]string)` reads `val[0]` from the first entry (callers must ensure non-empty error slices).

## Source Files Reviewed

- `base-be-golang/iam_module/internal/core/domain/baseeintity.go`, `user_interface.go`
- `base-be-golang/pkg/localerror/util.go`
- `base-be-golang/pkg/mapper/default.go`, `errors.go`
- `base-be-golang/shared/payload/response.go`
