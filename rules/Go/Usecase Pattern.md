---
title: Usecase Logic, TDD, Error Constants, and Timezone Rules in Go
tags: rules, backend, go, usecase, pattern, tdd, testing
when: implementing or modifying usecase methods, entity setters/getters, error constants, or timezone handling in Go
---

# Usecase Logic, TDD, Error Constants, and Timezone Rules in Go

Reference implementation: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang).

### Test-Driven Development (TDD)

- This pattern adopts **Test-Driven Development (TDD)**: always write failing unit tests **before** implementing or changing usecase business logic.
- Follow the **Contract & Mocks -> Red -> Green -> Refactor** workflow in `patterns/Go/Usecase Unit Testing and Mockery Pattern.md`:
  1. Define narrow dependency interfaces, DTOs, and a stub `Usecase` method signature, then run `go generate ./...` to generate `mockery` mocks.
  2. Write table-driven tests in `internal/core/usecase/<module>/usecase_test.go` (or `iam_module/internal/core/usecase/<module>/usecase_test.go`) covering happy flow, business rules, and edge/external failure cases, and run `go test` to verify they fail (Red).
  3. Implement the minimum usecase logic (following the entity, error, and timezone rules below) to pass all tests (Green), then refactor while keeping tests green.
- Test the real `Usecase` struct with mocked external I/O boundaries only; never mock usecase business logic with a `fakeUsecase`.

### Mutate data or present data

- For logic focused on mutating an entity or preparing presentation data from an entity (especially when >3 lines and reused in multiple places), put it on the entity struct as a setter or getter method.
- Never pass DTO structs or external non-domain structs as parameters to entity setters, and getters should never return DTOs. If a getter returns a struct, that struct should belong to the domain/entity package.
- When mapping one struct to another, avoid creating standalone mapper functions like `toMyFavouriteResponse(favor domain.MyEntity)`; perform struct mapping inline at the working line.

### Returning error

When returning an error specified by business rules:

- Define a constant message with translations for available languages in `resource/message/*.json` (e.g., `en.json`, `id.json`):

```json
{
  "ExampleConstant": "My message in english"
}
```

- Create a typed constant with `//go:generate stringer -type=ResponseMessage` (see `iam_module/shared/constant/response-message.go`), then run `go generate` for new message entries.
- In the usecase, return `localerror.InvalidData(constant.ExampleConstant.String())`.

For unexpected/internal errors not specified by business logic, use `return uc.ErrHandler.ErrorReturn(err)` or call `uc.ErrHandler.ErrorPrint(err)` (note: `ErrorPrint` does not return an `error`; use it for non-fatal / fire-and-forget logging).

### Time and timezone convention

- The server always stores time in UTC format, while user-facing parts (frontend) use local timezone. Service-to-service time processing should use UTC.
- Callers pass timezone in the request (e.g., `X-Timezone` header or login payload).
- The usecase layer handles timezone via `uc.Clock.*` (`pkg/clock/time.go`): `SetTimezoneToContext`, `GetTimezoneFromContext`, `GetTimeZoneByName`, `Now`, `NowUTC`, `NowUnix`. (Note: in `base-be-golang/pkg/clock/time.go`, `SetTimezoneToContext` currently panics with `"implement me"`, while `pkg/time/time.go` implements `SetTimezoneToContext`.)

### Method structure

- Always accept `ctx context.Context` as the first parameter.
- Apply Single Responsibility Principle when writing complex logic.
