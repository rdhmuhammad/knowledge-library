---
title: Go i18n Localization Setup
tags: configs, backend, golang, i18n, localize, messages
when: configuring multi-language message localization with go-i18n in Go
---

# Go i18n Localization Setup

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), localization uses `github.com/nicksnyder/go-i18n/v2/i18n` and `golang.org/x/text/language` in `pkg/localize/localize.go`, backed by JSON files in `resource/message/`.

## Environment Variable

| Variable | Example | Purpose |
| --- | --- | --- |
| `FALLBACK_LANG` | `en` / `id` | Default language key used by `GetLocalized` when `lang` is empty |

## Message Files (`resource/message/`)

Flat key-value JSON files named by language code (`en.json`, `id.json`):

```json
{
  "LoginPasswordMismatch": "Username or Password is mismatch",
  "InternalError": "Internal server error"
}
```

> [!warning]
> In `base-be-golang`, `resource/message/en.json` and `resource/message/id.json` are currently 0 bytes (`resource/message/README.md` only links RFC 5646 language tags). Calling `localize.NewLanguage("resource/message")` (`pkg/localize/localize.go:83-86`) panics on `LoadMessageFile` until valid JSON is populated.

## Initialization & Usage

`localize.NewLanguage("resource/message")` is called in `pkg/mapper/default.go` (used by `shared/base/port.go` `NewBaseController`):

1. Creates an `i18n.Bundle` with `language.English` default and registers `json.Unmarshal`.
2. Scans `basePath` for `*.json` files (panics if directory read or file load fails).
3. Maps each filename stem (`en`, `id`) to an `i18n.NewLocalizer(bundle, code, language.English.String())`.

```go
msg := locale.GetLocalized(lang, "LoginSuccess")
msgWithVars := locale.GetLocalized(lang, "SomeTemplateMsg", localize.TemplatingData{
    Name:  "field",
    Value: "email",
})
```

> [!warning]
> `GetLocalized` (`pkg/localize/localize.go:46`) indexes `l.localizer[lang]` directly without checking map membership—an unknown `lang` or empty `FALLBACK_LANG` causes a nil-pointer panic. Ensure callers pass a loaded language key (e.g., `"en"` or `"id"`) and `FALLBACK_LANG` matches a JSON file in `resource/message/`.

## Language Resolution in HTTP Responses (`pkg/mapper/errors.go`)

`pkg/mapper/errors.go:80-121` provides `NewResponse(c *gin.Context, res *payload.Response, err error)`:

- Reads `userData.Lang` via `GetAuthDataFromContext(c)` from Gin context key `"authData"`.
- Passes `userData.Lang` to `m.localizer.GetLocalized(...)` (falling back to `FALLBACK_LANG` when `userData.Lang == ""`).

## Deployment Requirement

Relative path `"resource/message"` requires running binaries from the working directory containing `resource/message/` (and populating `en.json` / `id.json` with valid JSON).
