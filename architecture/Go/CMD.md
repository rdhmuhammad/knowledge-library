---
title: cmd setup, depedency injection and adapter registration
tags: backend, golang, depedency injection, adapter registration
when: when initiate new go entry point, dependency injection, register new socket, controller, thirdpaty pkg ect.
---
## Summary
Its short for command, its where entrypoints of go application lives. When adding new entrypoint, you should define the folder first because each entrypoint define as package main candidate, and should have `func main(){}`. There are several known entrypoints, such as webserver, messaging consumer, and (optionally in other projects) scheduler and windows service.
> [!note] Note
> Golang service should always refer to [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`D:\learning\base-be-golang`).

## Example Entry point
### API Service
Here is the standard API entrypoint in `base-be-golang/cmd/api/api.go`:
```go
package main

import (
	"base-be-golang/shared/api"
	"base-be-golang/shared/base"
	"flag"
	"log"
	"os"
	"strconv"

	"github.com/joho/godotenv"
	_ "github.com/joho/godotenv/autoload"
	"github.com/rdhmuhammad/base-be-golang/iam-module/shared/adapter/controller"
	"gorm.io/gorm"
)

func main() {
	var envFile string
	flag.StringVar(&envFile, "env", ".env.stag", "Provide env file path")
	flag.Parse()
	err := godotenv.Load(envFile)
	if err != nil {
		log.Println(err)
		panic(err)
	}

	start := api.Default()

	// ========================= REGISTER CONTROLLER =========================
	// IAM MODULE
	if t, _ := strconv.ParseBool(os.Getenv("IAM_MODULE_OFF")); !t {
		start.Register(func(dbConn *gorm.DB, port base.Port, ctrl base.BaseController) api.Router {
			return controller.NewAuthController(dbConn, port, ctrl)
		})
		start.Register(func(dbConn *gorm.DB, port base.Port, ctrl base.BaseController) api.Router {
			return controller.NewUserManagementController(dbConn, port, ctrl)
		})
	}

	// BUSINESS MODULE

	err = start.Start()
	if err != nil {
		panic(err)
	}
}
```
- Uses `shared/api` (`api.Default()`, `start.Register(...)`, `start.Start()`).
- Loads `-env` (default `.env.stag`) via `godotenv.Load(envFile)` and panics on failure; also blank-imports `_ "github.com/joho/godotenv/autoload"`.
- Conditionally registers `iam-module` controllers (`NewAuthController`, `NewUserManagementController`) unless `IAM_MODULE_OFF=true`.
- Related docs: [[architecture/Go/Database]], [[architecture/Go/pkg-api]].

## Scheduler (Optional Pattern)
> [!note] Status in `base-be-golang`
> `cmd/scheduler` is an optional pattern not currently included in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Keep this pattern when adding a recurring or one-shot cron entrypoint.

A scheduler entry point assembles the dependencies needed by a job, then invokes that job either once or on a timer. Keep the schedule in `cmd/<name>/main.go`.

### Minimal scheduler
The smallest recurring scheduler needs a task, a ticker, and a way to stop. The immediate first run is optional; omit it when the task should first run after one interval.

```go
func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	ticker := time.NewTicker(time.Minute)
	defer ticker.Stop()

	run := func() {
		if err := runJob(ctx); err != nil {
			log.Printf("job failed: %v", err)
		}
	}

	run() // Optional: execute once immediately on startup.
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			run()
		}
	}
}
```

`runJob` represents the application operation and can be a use case method. A one-shot command, such as a task launched by an external cron, only needs to call the operation, handle its error, and return; it does not need a ticker or signal loop.

### Consumer
A consumer entry point builds its handler dependencies, subscribes to one or more topics, reads messages, dispatches each message to a handler, and closes the consumer on shutdown. See `base-be-golang/cmd/consumer/main.go` and `base-be-golang/cmd/consumer/worker.go`.

#### `cmd/consumer` in `base-be-golang`
`cmd/consumer` uses the `base-be-golang/pkg/kafka` wrapper (`segmentio/kafka-go`):
- `main.go` optionally loads `-env` via `godotenv.Load`, reads `KAFKA_TOPIC` (default `"example.events"`) and `KAFKA_CONSUMER_GROUP` (default `"base-be-golang-example"`), creates a `kafka.NewProducer()`, and creates two `kafka.NewConsumer` instances:
  - `mainConsumer` (`group + "-main"`) subscribed to `topic`
  - `retryConsumer` (`group + "-retry"`) subscribed to `topic + ".retry"`
- It registers a `map[string]Handler` (`func(context.Context, json.RawMessage) error`), starts both `Worker` goroutines, and cancels/drains on `os.Interrupt`/`SIGTERM` or first worker error.
- `worker.go` defines `Worker.Run(ctx)`:
  1. Calls `w.Consumer.Read(ctx)` (returns cleanly on `context.Canceled`).
  2. Decodes `kafka.Envelope` via `kafka.DecodeEnvelope(message.Value)` and looks up `w.Handlers[envelope.Handler]`. Unknown handlers or decode errors are sent directly to `<baseTopic>.dlq` as `kafka.DeadLetter`.
  3. On retry workers (`Retry: true`), waits until `envelope.RetryAt` before invoking the handler.
  4. On handler error, increments `envelope.Retry`, schedules `RetryAt` using `retryDelays` (`30s`, `30s`, `90s`, `120s`), and publishes to `<baseTopic>.retry` — or to `<baseTopic>.dlq` once retries are exhausted.
  5. Calls `w.Consumer.Commit(message)` only after handling or confirmed publish to retry/DLQ.

### Windows service (Optional Pattern)
> [!note] Status in `base-be-golang`
> `cmd/windows` is an optional pattern not currently included in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Keep this pattern when wrapping an HTTP server as a Windows service.

A Windows service is a `cmd/<name>` entry point whose long-running process is started and controlled by the Windows Service Control Manager (SCM). Implement `svc.Handler.Execute` to report service states, run the application while listening for SCM control requests, and stop the application when asked.

#### Minimal Windows service shape
The application server must run separately from the control loop so `Execute` can continue receiving stop and shutdown requests:

```go
type WinService struct {
	app *api.Api
}

func (w *WinService) Execute(_ []string, requests <-chan svc.ChangeRequest, status chan<- svc.Status) (bool, uint32) {
	status <- svc.Status{State: svc.StartPending}
	w.app = buildApp() // Build dependencies and register routes before serving.

	serverDone := make(chan error, 1)
	go func() { serverDone <- w.app.Start() }()
	status <- svc.Status{State: svc.Running, Accepts: svc.AcceptStop | svc.AcceptShutdown}

	for {
		select {
		case err := <-serverDone:
			status <- svc.Status{State: svc.StopPending}
			if err != nil {
				return false, 1
			}
			return false, 0
		case change := <-requests:
			switch change.Cmd {
			case svc.Interrogate:
				status <- change.CurrentStatus
			case svc.Stop, svc.Shutdown:
				status <- svc.Status{State: svc.StopPending}
				ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
				_ = w.app.Shutdown(ctx)
				cancel()
				if err := <-serverDone; err != nil {
					return false, 1
				}
				return false, 0
			}
		}
	}
}

func main() {
	if err := svc.Run("my-service", &WinService{}); err != nil {
		log.Fatal(err)
	}
}
```

`buildApp`, `api.Api`, and the import setup are placeholders for the application. The example shows the service lifecycle: `StartPending` → start the server → `Running` → `StopPending` → shut down and return an exit code. `svc.Run` connects the handler to SCM; use `debug.Run` from `golang.org/x/sys/windows/svc/debug` when the same handler should run in a console for local debugging.

#### Windows-service implementation notes
- Use `-debug` to choose `debug.Run` for console execution; otherwise `svc.Run` uses SCM (requires `golang.org/x/sys/windows/svc`, built for Windows).
- Report `Running` only after the server is ready or handle startup errors via `serverDone`; on `svc.Stop`/`svc.Shutdown`, call graceful `Shutdown(ctx)` and wait for `serverDone` before returning.