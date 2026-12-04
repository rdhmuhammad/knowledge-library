---
title: Go Mapper Collection, Formatting, and SQL Error Translation (pkg/mapper & pkg/localerror)
tags: patterns, backend, golang, error-handling, mapper, localization, reflection, formatting
when: wrapping errors with pkg/localerror, translating SQL errors, mapping localized HTTP responses in pkg/mapper, or using reflection slice/duration/base64 helpers
---

# Go Mapper Collection, Formatting, and SQL Error Translation (`pkg/mapper` & `pkg/localerror`)

`pkg/localerror` defines sentinel-free structured error types and a logger wrapper, while `pkg/mapper` combines i18n response mapping, SQL error translation, template error matching, and reflection-based slice/formatting helpers.

## Error Types & Logger Wrapper (`pkg/localerror/util.go`)

| Symbol | Purpose |
| --- | --- |
| `InvalidDataError` | `{Msg string, DataToTemplated map[string]string}` — maps to HTTP `400 Bad Request` with i18n template variables. |
| `AccessControlError` | `{Msg string}` — maps to HTTP `401 Unauthorized`. |
| `InternalError` | `{Msg string}` — internal server error wrapper returned by `HandleError.ErrorReturn`. |
| `InvalidData(msg)` / `InvalidDataWithData(msg, data)` | Constructors for `InvalidDataError`. |
| `NotFound(err, msg)` | Converts `gorm.ErrRecordNotFound` into `InvalidDataError{Msg: msg}`; passes other errors through unchanged. |
| `IsInvalidData(err)` / `IsNotFound(err)` / `IsNotFoundStr(target, source)` | Error inspection helpers using `errors.As` / `errors.Is`. |
| `HandleError` (`NewHandlerError(lg *logger.ReZero)`) | Provides `ErrorPrint(err)`, `DebugPrint(err, v...)`, and `ErrorReturn(err)` (logs via `ReZero.Error` and returns `InternalError{err.Error()}`). |

### Caveats in `pkg/localerror/util.go`
- `IsNotFound(err)` (`util.go:40-42`) calls `err.Error()` without checking `err == nil` (panics on `nil`), and compares `errors.Is(err, InvalidDataError{Msg: err.Error()})` which fails if `DataToTemplated != nil`.

## Localized Response & Error Mapping (`pkg/mapper/default.go`, `dto.go`, `errors.go`)

`mapper.NewMapper()` (`default.go:13-17`) loads `localize.NewLanguage("resource/message")` into `Mapper`.

### `Mapper.NewResponse(c, res, err)` (`errors.go:80-121`)
1. Reads `userData := m.GetAuthDataFromContext(c)` from Gin key `"authData"`.
2. Branching on `err`:
   - `InvalidDataError` → HTTP `400` (`payload.DefaultErrorInvalidDataWithMessage`) with `DataToTemplated` converted to `[]localize.TemplatingData`.
   - `AccessControlError` → HTTP `401` (`payload.DefaultErrorInvalidDataWithMessage`).
   - Any other error → calls `middleware.CaptureError(c, err)`, prints error to stdout, and returns HTTP `500` (`payload.DefaultErrorResponseWithMessage` with `"InternalError"` key and raw `err`).
3. If `err == nil` and `res != nil`: localizes `res.Message` and returns HTTP `200`; otherwise `c.Status(http.StatusOK)`.

### SQL Error Translation & Template Matching
- **MySQL error constants (`dto.go:3-7`)**: `DuplicateEntryCode = 1062`, `DataTruncateCode = 1265`, `ForeignConstrainFailCode = 1452`.
- **`TranslateSQLErr(mySqlErr *mysql.MySQLError, methodName string)` (`errors.go:19-69`)**: Uses regexes (`for key '([^']+)`, `for column '([^']+)`, ``CONSTRAINT `([^`]+)``) with template-leftover `kassir_*` cases commented out; currently passes `mySqlErr` through (or wraps `DataTruncateCode` with `methodName` when column is not `"gender"`).
- **Placeholder error helpers (`errors.go:139-181`)**:
  - `ReplaceLabelErr(template, params...)`: replaces `{0}`, `{1}`, ... in `template.Error()`.
  - `ErrorIs(template, target)`: replaces `\{[0-9]+}` with `.+` and matches `pattern + "$"`.
  - `CompareSliceOfErr(errs, target)`: checks `errors.Is` or `m.ErrorIs` across a slice.

### Caveats in `pkg/mapper/errors.go`
- `GetAuthDataFromContext` (`errors.go:71-78`) performs an unchecked `authDataStr.(middleware.UserData)` assertion (panics if `"authData"` has a different struct type such as `payload.UserData`).
- `ReplaceLabelErr` (`errors.go:180`) passes the interpolated string directly as the format string to `fmt.Errorf(customeErr)`.
- `ErrorIs` (`errors.go:152-167`) does not escape regex meta-characters (`regexp.QuoteMeta`) and lacks a `^` start anchor.

## Reflection Slice, Duration & Format Utilities (`formatter.go`, `reader.go`, `slice.go`)

| Method | File | Purpose & Caveats |
| --- | --- | --- |
| `ContainByStructField(target, fieldName, val)` | `formatter.go:106-121` | Checks slice/array elements via `reflect.DeepEqual` on `FieldByName(fieldName)`. |
| `UniqueByStructField(vals, fieldName)` | `formatter.go:123-139` | Deduplicates struct slice into `[]interface{}` preserving first occurrence. |
| `SortingByStructField(vals, fieldName, sorting)` | `formatter.go:141-169` | Intended to sort by `ASC`/`DESC` (`string`, `int`, `uint`, `time.Time` via `KindIsTime`). **Bugs**: runs only a single adjacent pass (`len-1`), `SortingDescending` lacks `reflect.Int`/`reflect.Uint` (nil func panic), and `stringAsc` lines 43–47 return `next, prev` in both `if` and `else` branches. |
| `ParseServiceDurationFormat(d string)` | `formatter.go:171-206` | Parses `"HH:MM:SS"` into `"%d Hari %.1f Jam"`. **Bug**: accesses `digits[0..2]` without checking `len(digits) == 3` (index panic on malformed input). |
| `FloatPrecision(val, precision)` | `reader.go:11-16` | Formats `val` to `precision` decimal places and parses back. **Bug**: passes `precision` as `bitSize` to `strconv.ParseFloat(i, precision)` instead of `64`. |
| `Base64ToReader(base64String)` | `reader.go:18-38` | Strips optional `data:<mime>;base64,` prefix (before `,`), decodes standard Base64, and returns `(*bytes.Reader, int64, error)`. |
| `removeCollectionInSlice()` | `slice.go:3-5` | Empty unexported stub. |

## Source Files Reviewed

- [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang):
  - `base-be-golang/pkg/localerror/util.go`
  - `base-be-golang/pkg/mapper/default.go`
  - `base-be-golang/pkg/mapper/dto.go`
  - `base-be-golang/pkg/mapper/errors.go`
  - `base-be-golang/pkg/mapper/formatter.go`
  - `base-be-golang/pkg/mapper/reader.go`
  - `base-be-golang/pkg/mapper/slice.go`
