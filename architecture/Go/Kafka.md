---
title: Go Kafka Event-Driven Wrapper and Consumer Topology
tags: backend, golang, kafka, events, consumer, retry, dlq
when: when designing Kafka producers, consumers, event handler registration, or retry/DLQ pipelines in Go
---

# Go Kafka Architecture (`pkg/kafka` + `cmd/consumer`)

## Summary

Kafka messaging in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses `github.com/segmentio/kafka-go` across two layers:

1. **Transport wrapper (`pkg/kafka`)**: Wraps `segmentio/kafka-go` behind `ProducerInterface` and `ConsumerInterface`, with `Envelope` and `DeadLetter` JSON contracts.
2. **Consumer workers (`cmd/consumer`)**: Runs separate main-topic and retry-topic `Worker` loops with explicit offset commits, backoff delays, and dead-letter routing.

## Transport Layer (`pkg/kafka`)

Both `NewProducer()` and `NewConsumer(groupID)` connect to `KAFKA_BOOTSTRAP_SERVERS` (comma-separated, default `localhost:9092`).

| Type / Method | Role |
| --- | --- |
| `ProducerInterface` / `Producer` | `Publish(ctx, topic, key, value []byte) error` (synchronous `segmentio.Writer` with `Hash` balancer and `RequireAll` acks), `Close()`. |
| `ConsumerInterface` / `Consumer` | `Subscribe(topics []string) error`, `Read(ctx) (MessageReceived, error)`, `Commit(message MessageReceived) error`, `Close() error`. |
| `Envelope` (`NewEnvelope`, `DecodeEnvelope`) | JSON envelope carrying `Handler` (`string`), `Value` (`json.RawMessage`), `Retry` (`int`), and `RetryAt` (`time.Time`). |
| `MessageReceived` | Carries `Topic`, `Key`, `Value`, `Timestamp`, and the underlying `*segmentio.Message` for explicit commits. |
| `DeadLetter` | Captures `SourceTopic`, `Reason`, and raw `Value` (`[]byte`, base64-encoded in JSON) for malformed or exhausted messages. |

Notable implementation details:
- `Consumer.Subscribe` configures `segmentio.NewReader` with `CommitInterval: 0` and `StartOffset: segmentio.FirstOffset`; callers must call `Commit(message)` explicitly.
- `Consumer.Commit` uses a 10-second `context.WithTimeout` around `CommitMessages`.
- `Producer.Publish` blocks until broker acknowledgement (`Async: false`, `RequiredAcks: segmentio.RequireAll`) so `Worker.Run` can safely commit the source offset only after retry or DLQ publish succeeds.

## Consumer Worker Topology (`cmd/consumer`)

`cmd/consumer/main.go` optionally loads `-env` via `godotenv.Load`, reads `KAFKA_TOPIC` (default `"example.events"`) and `KAFKA_CONSUMER_GROUP` (default `"base-be-golang-example"`), creates one `kafka.Producer`, and starts two `Worker` goroutines (`cmd/consumer/worker.go`):

1. **Main worker**:
   - Consumer group `<group>-main`, subscribed to `topic`.
   - Reads one message at a time via `w.Consumer.Read(ctx)`.
2. **Retry worker (`Retry: true`)**:
   - Consumer group `<group>-retry`, subscribed to `<topic>.retry`.
   - Strips the `.retry` suffix from `message.Topic` to determine `baseTopic`.
   - Waits until `envelope.RetryAt` (respecting `ctx.Done()`) before invoking the handler.

### Message Processing, Retry & DLQ (`cmd/consumer/worker.go`)

For each message, `Worker.process`:
1. Calls `kafka.DecodeEnvelope(message.Value)` and looks up `w.Handlers[envelope.Handler]` (`map[string]Handler`, where `Handler` is `func(context.Context, json.RawMessage) error`).
2. Routes decode errors or unknown handlers directly to `<baseTopic>.dlq` as `kafka.DeadLetter`.
3. On handler failure, checks `retryDelays` (`30s`, `30s`, `90s`, `120s`):
   - If `envelope.Retry >= len(retryDelays)`, publishes a `kafka.DeadLetter` to `<baseTopic>.dlq`.
   - Otherwise increments `envelope.Retry`, sets `envelope.RetryAt` to `now + retryDelays[envelope.Retry-1]`, and publishes to `<baseTopic>.retry`.
4. `Worker.Run` calls `w.Consumer.Commit(message)` only after `process` returns `nil`, ensuring at-least-once delivery without losing failed messages.

Shutdown in `cmd/consumer/main.go` listens for `os.Interrupt` / `syscall.SIGTERM` via `signal.NotifyContext`, cancels the shared context when either signal fires or a worker returns, and waits for both workers before closing the producer and consumers.

## Source Files Reviewed

- `base-be-golang/pkg/kafka/producer.go`, `consumer.go`, `dto.go`
- `base-be-golang/cmd/consumer/main.go`, `worker.go`
