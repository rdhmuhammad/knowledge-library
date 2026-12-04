---
title: Go pkg/cio Socket.IO wrapper
tags: backend, golang, socket.io, realtime, adapter
when: when creating Socket.IO namespaces, connection hooks, rooms, or event handlers on Gin (optional pattern)
---

# Go `pkg/cio` Socket.IO wrapper

> [!note] Status in `base-be-golang`
> `pkg/cio` is an optional Gin-mounted Socket.IO reference pattern not currently included in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Keep this pattern when adding real-time Socket.IO namespaces to a Gin API service.

## Summary

`pkg/cio` wraps the Go Socket.IO server and provides a small namespace builder for connection, authentication, room, and event callbacks. It mounts Socket.IO's HTTP handler onto a Gin engine; application-specific namespace behavior stays in `internal/adapter/socket`.

In this pattern, the flow is:

`api.Default()` creates the `cio.IO` server → `cmd/api` registers socket adapters → `Api.Start()` asks each adapter to build its namespace.

## Main types and methods

| Type or method | Role |
| --- | --- |
| `IO` | Holds the Socket.IO server and the namespaces created through the wrapper. |
| `New(*gin.Engine) *IO` | Creates the Socket.IO server and mounts its handler on Gin. |
| `IO.NewSpace(name, middleware)` | Creates a Socket.IO namespace and returns the `*NS` builder for it. |
| `IO.GetSpace(name)` | Looks up a namespace already created through `NewSpace`. |
| `NSInitiate` | Function type passed by the API package to socket adapters; it creates a namespace. |
| `NS` | Namespace wrapper with chainable methods for auth, room behavior, connection callbacks, and events. |
| `NS.Build()` | Installs the configured middleware and connection/event callbacks. |

`NS.Space` exposes the underlying Socket.IO namespace for lower-level operations such as selecting a room, fetching sockets, and emitting events.

## Creating and registering a namespace

`api.Default()` calls `cio.New(server)`, which mounts the Socket.IO handler on `/socket.io` and `/socket.io/*any`. Socket adapters are registered through `api.RegisterSocket`; during `Api.Start()`, the API calls each adapter's `OnSpace` method with `IO.NewSpace`.

The application example in `internal/adapter/socket/chat.go` builds its namespace this way:

```go
func (ctrl ChatSocket) OnSpace(ns cio.NSInitiate) {
	ns("chat", nil).
		UserRoom().
		Auth(ctrl.Security.SocketValidate("token", "userRef")).
		Connect(ctrl.JoinRoom).
		Event(payload.Message.Topic(), &payload.ChatMessage{}, ctrl.SendChat).
		Disconnect(ctrl.LeaveRoom).
		Build()
}
```

The `cmd/api` entry point constructs the adapter and registers it with the API:

```go
app.RegisterSocket(func(conns api.Conns, port base.Port, sct base.BaseSocket) []api.Namespace {
	return []api.Namespace{
		socket.NewChatSocket(conns.Db, conns.MongoDb, sct, port),
	}
})
```

This separates the transport wrapper (`pkg/cio`) from chat behavior and dependencies (`internal/adapter/socket`). See [CMD.md](CMD.md) for the entry-point registration pattern and [pkg-api.md](pkg-api.md) for the API package lifecycle.

## Namespace builder behavior

The builder methods configure callbacks on `NS`; `Build()` attaches them to the namespace:

- `Auth(middleware)` installs namespace middleware before client connection handling. The chat adapter uses it to validate the `token` and `userRef` handshake values.
- `Connect(callback)` and `Disconnect(callback)` run for each client connection and disconnect.
- `Event(name, payload, callback)` subscribes to a client event. `payload` must implement `cio.MessagePayload`, whose `From(...any)` method decodes the Socket.IO event arguments. The wrapper allocates a fresh value when given a pointer payload type, calls `From`, then passes it to the callback.
- `UserRoom()` enables an automatic room join: on connection, the wrapper reads `roomId` from the handshake query and joins that room when it is non-empty. It does not require a `roomId` when one is absent.
- `Build()` applies auth middleware and registers the connection, configured event, and disconnect handlers. Call it after the other builder methods.

The chat adapter uses `NS.Space` to fetch sockets in a room, emit messages to other clients, send an acknowledgement request, and save chat state through its use case. Those details belong to the feature adapter rather than the generic `cio` package.

## Server options set by `New`

`New` starts from the Socket.IO library defaults, then overrides these values in `pkg/cio/hub.go`:

- Ping interval: 300 milliseconds.
- Ping timeout: 200 milliseconds.
- Maximum HTTP buffer: 1,000,000 bytes.
- Connection timeout: 1,000 milliseconds.
- CORS origin: `*`; credentials: enabled.

It wraps the Socket.IO server handler with `gin.WrapH` and registers it for both `/socket.io` and `/socket.io/*any` on any HTTP method.

## Special cases and limits

- `NewSpace` panics when the same namespace name is registered twice. Register namespaces once during API startup.
- `Event` inspects the payload's reflected type and calls `Kind()`. Pass a payload with a concrete reflected type (the chat adapter passes `&payload.ChatMessage{}`); an untyped `nil` payload would panic.
- `UserRoom()` joins the exact `roomId` query value after namespace middleware accepts the connection. Validate that value and access policy in the auth or connection logic for the application.
- The ping, buffer, connection, and CORS values are currently hard-coded in `New`; change the wrapper if deployments need different values.
- `IO` exposes no close or shutdown method in the current package. The API package starts the Gin server but does not currently manage a separate Socket.IO shutdown hook.

## Reference Notes

- `pkg/cio/hub.go` — server setup, namespace creation, and builder callbacks.
- `internal/adapter/socket/` — namespace builder and feature event handling.
- `cmd/api/api.go` — socket adapter registration.
- See [CMD.md](CMD.md) and [pkg-api.md](pkg-api.md) for how `base-be-golang` wires HTTP routers in `shared/api`.
