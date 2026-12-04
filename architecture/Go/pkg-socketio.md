---
title: Go pkg/socketio Standalone Socket.IO v3 Server
tags: backend, golang, socket.io, realtime, websocket, cors
when: when hosting a standalone net/http Socket.IO v3 server or building fluent namespaces outside Gin
---

# Go `pkg/socketio` Standalone Socket.IO v3 Server

> [!note] Status in `base-be-golang`
> `pkg/socketio` is an optional standalone `net/http` Socket.IO v3 reference pattern not currently included in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Keep this pattern when a non-HTTP process (such as a Kafka consumer) needs to emit real-time events directly to connected clients.

## Summary

`pkg/socketio` wraps `github.com/zishang520/socket.io/servers/socket/v3` behind a standalone `net/http` server (`IO`) and a fluent namespace builder (`NS`). Unlike [[pkg-cio]] (which mounts onto a `*gin.Engine`), `pkg/socketio` owns its own `*http.Server` and `http.ServeMux`, allowing non-HTTP processes such as Kafka consumers to emit real-time events directly to connected clients.

## Main Types and Methods

| Type / Method | Role |
| --- | --- |
| `Options` | Configures `Port` (default `"8081"`) and `Endpoint` (default `"/socket.io"`). |
| `IO` | Holds `*socket.Server`, namespace map `ns`, and `*http.Server` (`srv`). |
| `New(opts Options) *IO` | Builds the Socket.IO v3 server and mounts `corsMiddleware(sc.ServeHandler(nil))` at `endpoint + "/"`. |
| `IO.Listen() error` | Starts `io.srv.ListenAndServe()`. |
| `IO.Shutdown(ctx) error` | Gracefully shuts down the underlying HTTP server (`io.srv.Shutdown(ctx)`). |
| `IO.NewSpace(name, middleware) *NS` | Registers a namespace on `io.socket.Of(name, middleware)` and returns its `*NS` builder; panics on duplicate `name`. |
| `IO.GetSpace(name) (*NS, bool)` | Looks up a registered `*NS` by name. |
| `NS` | Fluent builder wrapping `socket.Namespace` (`Space`). |
| `NS.UserRoom() *NS` | Enables auto-joining `socket.Room(roomId)` from handshake query `"roomId"` on `"connection"`. |
| `NS.Auth(mds)` | Registers `socket.NamespaceMiddleware` via `n.Space.Use(n.auth)` during `Build()`. |
| `NS.Connect(mds)` / `NS.Disconnect(md)` | Registers connection and `"disconnect"` callbacks (`NSListener`). |
| `NS.Event(evname, p, md)` | Registers a named client event; allocates a fresh instance when `p` is a pointer, calls `p.From(msg...)`, and invokes `md`. |
| `NS.Build()` | Attaches auth middleware and `"connection"` / event / `"disconnect"` handlers onto `n.Space`. |
| `MessagePayload` | Interface `{ From(msg ...any) }` for event payload decoding. |

## Usage in a Consumer and Usecase

In a consumer entrypoint, boot Socket.IO on a dedicated port (e.g. `8993`):

```go
socket := socketio.New(socketio.Options{
	Port:     "8993",
	Endpoint: "/socket.io",
})

go func() {
	reZero.Infof("Socket.IO server starting on :8993/socket.io")
	if err := socket.Listen(); err != nil {
		reZero.Errorf("Socket.IO server error: %v", err)
	}
}()
```

`internal/core/usecase/sync/usecase.go:34-37` creates and activates the `"tracking"` namespace, then emits order events via `uc.socket.Space.Emit(...)`:

```go
ns := socket.NewSpace("tracking", nil)
ns.Build()
uc.socket = ns
```

## Server Options and HTTP Middleware (`pkg/socketio/hub.go`)

`New(opts Options)` overrides `socket.DefaultServerOptions()` with:

- `PingInterval`: `300 * time.Millisecond`
- `PingTimeout`: `200 * time.Millisecond`
- `MaxHttpBufferSize`: `1000000` bytes
- `ConnectTimeout`: `1000 * time.Millisecond`
- `Cors`: `&types.Cors{Origin: "*", Credentials: true}`

`corsMiddleware` (`pkg/socketio/hub.go:72-84`) sets `Access-Control-Allow-Origin: *`, `Access-Control-Allow-Credentials: true`, `Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS`, `Access-Control-Allow-Headers: Content-Type, Authorization`, and returns `204 No Content` on `OPTIONS`.

## Caveats and Known Limits

- **Aggressive heartbeat timeouts**: `PingTimeout` of `200ms` (`hub.go:41`) is tight for non-local networks and can trigger spurious disconnects.
- **CORS wildcard + credentials**: Combining `Origin: "*"` with `Credentials: true` (`hub.go:44-47,74-75`) is rejected by browsers for credentialed requests.
- **`NS.Event` generic signature mismatch & nil panic**: `NSListenerMessage[T MessagePayload]` is generic, but `NS.Event` (`hub.go:157`) fixes the callback type to `NSListenerMessage[MessagePayload]`, forcing type assertions in handlers. Passing untyped `nil` as `p` panics on `payloadType.Kind()` (`hub.go:161`).
- **Shutdown & unused fields**: `IO.Shutdown` (`hub.go:68-70`) only calls `io.srv.Shutdown(ctx)` (does not close `io.socket`), and `cmd/consumer/consumer.go` never invokes `socket.Shutdown`. `IO.clients` and `IO.errHandler` (`hub.go:23-24`) are unused.
## Reference Notes

- `pkg/socketio/hub.go` — standalone Socket.IO v3 server, `corsMiddleware`, `IO`, and fluent `NS` builder.
- `cmd/consumer/main.go` and `shared/api/` in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) do not currently wire `pkg/socketio`; add `socketio.New(...)` and `Shutdown(ctx)` explicitly if real-time push from workers is required.
