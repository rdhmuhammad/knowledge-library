---
title: Shared HTTP Query, Pagination, and Response Payloads in Go
tags: patterns, backend, golang, pagination, query, response, payload
when: defining list filter queries, pagination metadata, or standard JSON response envelopes in shared/payload
---

# Shared HTTP Query, Pagination, and Response Payloads in Go

Standardize list filtering, pagination calculation, and HTTP response envelopes inside `shared/payload/` (`pagination.go`, `request.go`, `response.go`).

## 1. Pagination Envelope (`shared/payload/pagination.go`)

```go
type Pagination struct {
	PerPage      int `json:"perPage"`
	Total        int `json:"total"`
	CurrentPage  int `json:"currentPage"`
	PreviousPage int `json:"previousPage"`
	NextPage     int `json:"nextPage"`
}

type PaginationResponse[T any] struct {
	Data       []T        `json:"data"`
	Pagination Pagination `json:"pagination"`
}
```

- Construct responses via `payload.NewPagination(data, total, perPage, page)`, which calls `pagination.Evaluate()` to compute `PreviousPage` (`CurrentPage - 1` when `> 1`) and `NextPage` (`CurrentPage + 1` when `(CurrentPage * PerPage) < Total`).
- **Edge-case caveat**: Ensure `PerPage > 0` before calling `NewPagination`; if `PerPage == 0` and `Total > 0`, `(CurrentPage * 0) < Total` sets `NextPage = CurrentPage + 1`.

## 2. List Query Binding (`shared/payload/request.go`)

- **`GetListQueryNoPeriod`**: Used with `Enigma.BindQueryToFilterAndValidate` via `bindQuery` struct tags (`PerPage`, `Page`, `Search`, `Date`). Call `SetIfEmpty()` to default `Page = 1` and `PerPage = 15`.
  - When embedded as a pointer inside feature filter structs (e.g., `OrderFilterRequest.Filter *dto.GetListQueryNoPeriod` with `bindQuery:"dive=true"`), initialize or nil-check `query.Filter` before reading `query.Filter.Search`.
- **`GetListQuery` & `NewGetListQueryFromContext(c, rules)`**: Manually parses `search`, `month`, `periodType`, `year`, `perPage`, `page`, `date`, and dynamic `dateStartParams` / `endDateParams` using `timeFormat` from `rules`.
  - Enforces mutual exclusion across `Month`, `Year`, and `StartDate`/`EndDate`, returning `constant.ErrQueryPeriod` when combined.
  - **Known bug in `GetDateRange(tz)` (`request.go:212`)**: Uses `time.Date(year, time.Month(month+1), -1, 23, 59, 59, 59, tz)`. In Go's `time.Date`, day `0` is the last day of `month`, whereas `-1` resolves to the second-to-last day.

## 3. Standard Response & Error Envelopes (`shared/payload/response.go`)

- **Success**:
  - `NewSuccessResponse(data, msg)` -> `*Response` (`Success: true`, `MessageTitle: "Success"`)
  - `NewSuccessResponseNoMsg(data)` -> `*Response`
  - `NewSuccessResponseNoData(msg)` -> `*Response`
  - For paginated endpoints, wrap `payload.NewPagination(data, total, perPage, page)` inside `payload.NewSuccessResponse(paginated, msg)`.
- **Client / Server Errors**:
  - `DefaultErrorResponse(err)` / `DefaultErrorResponseWithMessage(msg, err)` -> `*ErrorResponse` (sets `ErrorServer: err.Error()` only when `err != nil`)
  - `DefaultBadRequestResponse()` -> `*ErrorResponse` (calls `DefaultErrorResponseWithMessage("Bad request", nil)`)
  - `DefaultErrorInvalidDataWithMessage(msg)` / `DefaultDataInvalidResponse(validationErrors)` -> `*ErrorResponse`
  - `DefaultInvalidInputFormResponse(errs map[string][]string)` -> `*Response`
- **Known caveat to avoid**:
  - `DefaultInvalidInputFormResponse` indexes `val[0]` without checking `len(val) > 0` and iterates a Go map in non-deterministic order to pick `Message`.
