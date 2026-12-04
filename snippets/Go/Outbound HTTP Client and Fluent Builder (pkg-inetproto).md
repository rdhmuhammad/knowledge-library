---
title: Go Outbound HTTP Client and Fluent Builder (pkg/inetproto)
tags: snippets, backend, golang, http, client, builder, reflection
when: making outbound JSON or URL-form-encoded HTTP calls using pkg/inetproto HttpServer, RestRepoBuilder, or RestRepoTemplate
---

# Go Outbound HTTP Client and Fluent Builder (`pkg/inetproto`)

`pkg/inetproto` wraps Go's `net/http` client with JSON/form serialization, response unmarshaling, a fluent request builder (`RestRepoBuilder`), and a map-returning template (`RestRepoTemplate`).

## Core Components

| Component | File | Role |
| --- | --- | --- |
| `HttpServer` / `HttpInterface` | `pkg/inetproto/http.go:20-46` | Wraps `*http.Client` (`inetproto.Default()` uses `http.DefaultClient`) with `CreateRequest`, `NewRequestWithContext`, `ReadRequest`, `Do`, `BindResponse`. |
| `RequestHeader` | `pkg/inetproto/http.go:48-51` | `{Key string, Value string}` header pair. |
| `RestRepoBuilder` / `Statement` | `pkg/inetproto/builder.go:13-35` | Fluent POST builder (`WithContext`, `Post`, `Header`, `BodyJSON`, `BodyMultipart`, `BodyResponse`, `Send`). |
| `RestRepoTemplate` | `pkg/inetproto/repo.go:9-53` | Stateless `Post(ctx, path, request, header) (map[string]interface{}, error)` returning decoded JSON map. |
| `TypeIsInt`, `TypeIsFloat`, `TypeIsUint` | `pkg/inetproto/reflects.go:5-26` | `[]reflect.Kind` slices used by `convertToUrlFormData` (`http.go:53-93`). |

## Usage Snippets

### 1. Fluent `RestRepoBuilder` (`pkg/inetproto/builder.go`)

```go
client := inetproto.NewRestRepoBuilder("https://api.example.com", inetproto.RequestHeader{
	Key:   "Authorization",
	Value: "Bearer " + token,
})

var resp MyResponse
err := client.Builder.
	WithContext(ctx).
	Post("/v1/orders", inetproto.QueryKeyVal{Key: "source", Val: "sync"}).
	BodyJSON(reqBody).
	BodyResponse(&resp).
	Send()
```

### 2. Map-Returning `RestRepoTemplate` (`pkg/inetproto/repo.go`)

```go
tpl := inetproto.NewRestRepoTemplate("https://api.example.com", inetproto.RequestHeader{
	Key:   "Content-Type",
	Value: gin.MIMEJSON,
})

resMap, err := tpl.Post(ctx, "/v1/webhook", payload, nil)
```

### 3. Form-Encoded Structs (`pkg/inetproto/http.go:53-93`)

When `Content-Type` is `application/x-www-form-urlencoded` (`gin.MIMEPOSTForm`) or `multipart/form-data` (`gin.MIMEMultipartPOSTForm`), `convertToUrlFormData` inspects struct fields by their `json` tag and encodes `string`, `int*`, `uint*`, and `float*` values into `url.Values`.

## Known Bugs & Caveats

- **`Statement.Send()` corrupts `baseUrl` on reset (`builder.go:127-128`)**: Sets `r.baseUrl = strings.ToLower(baseUrl.Scheme) + baseUrl.Host` (omits `"://"`), breaking subsequent calls on the same `Statement`; `r.baseHeader = r.baseHeader[:1]` panics if zero default headers were configured and drops any default headers past index `0`; `r.method` is never reset.
- **Query string formatting (`builder.go:49-54`)**: `Post()` builds `"?&key=val"` without `url.QueryEscape`.
- **Nil pointer panic in `Send()` (`builder.go:90`)**: Calls `reflect.TypeOf(r.bodyResponse).Kind()` without checking `r.bodyResponse == nil`.
- **Unclosed `res.Body` (`http.go:183-198`)**: `BindResponse` reads `res.Body` via `io.ReadAll` without `defer res.Body.Close()`.
- **Unchecked type assertion (`http.go:137`)**: `CreateRequest` falls through to `body.(io.ReadCloser)` for any `Content-Type` other than `MIMEPOSTForm`, `MIMEMultipartPOSTForm`, or `MIMEJSON` (panics if `body` is a struct/string).
- **Form tag & float32 precision (`http.go:64, 81`)**: `convertToUrlFormData` uses raw `Tag.Get("json")` without stripping `,omitempty` and formats all floats with `bitSize = 32`.

## Source Files Reviewed

- [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang):
  - `base-be-golang/pkg/inetproto/builder.go`
  - `base-be-golang/pkg/inetproto/http.go`
  - `base-be-golang/pkg/inetproto/reflects.go`
  - `base-be-golang/pkg/inetproto/repo.go`
