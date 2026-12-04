---
title: Go MongoDB and Kafka Config
tags: configs, backend, golang, mongodb, kafka, messaging, docker
when: configuring Kafka producer/consumer or optional MongoDB connections in Go
---

# Go MongoDB and Kafka Config

Reference repository: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang).

## Kafka (`pkg/kafka/` & `cmd/consumer/`)

`base-be-golang` uses pure-Go `github.com/segmentio/kafka-go` (no CGO required) in `pkg/kafka/` and `cmd/consumer/{main.go,worker.go}`.

### Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Comma-separated Kafka broker addresses |
| `KAFKA_TOPIC` | `example.events` | Kafka topic consumed by `cmd/consumer` |
| `KAFKA_CONSUMER_GROUP` | `base-be-golang-example` | Consumer group ID for `cmd/consumer` |

### Producer (`pkg/kafka/producer.go`)

- `kafka.NewProducer() (*Producer, error)` creates a `segmentio.Writer` with `segmentio.TCP(bootstrapServers()...)`, `Balancer: &segmentio.Hash{}`, `RequiredAcks: segmentio.RequireAll`, and `Async: false` (synchronous writes).
- `Publish(ctx context.Context, topic string, key, value []byte) error` validates non-empty `topic` and writes `segmentio.Message{Topic, Key, Value}` via `WriteMessages`, waiting for broker acknowledgement.
- `Close()` closes the underlying `segmentio.Writer`.

### Consumer (`pkg/kafka/consumer.go`)

- `kafka.NewConsumer(groupID string) (*Consumer, error)` validates non-empty `groupID`.
- `Subscribe(topics []string) error` initializes `segmentio.NewReader` with `Brokers: bootstrapServers()`, `GroupID`, `GroupTopics`, `MinBytes: 1`, `MaxBytes: 10e6`, `CommitInterval: 0` (explicit commits), and `StartOffset: segmentio.FirstOffset`.
- `Read(ctx context.Context) (MessageReceived, error)` calls `c.client.FetchMessage(ctx)` and wraps the message in `MessageReceived{Topic, Key, Value, Timestamp, raw}`.
- `Commit(message MessageReceived) error` commits `message.raw` with a 10-second timeout via `CommitMessages`.
- `Close() error` closes the reader if subscribed.

### Envelope & Dead-Letter Types (`pkg/kafka/dto.go`)

- `Envelope{Handler string, Value json.RawMessage, Retry int, RetryAt time.Time}`:
  - `NewEnvelope(handler string, value any) (Envelope, error)` marshals `value` and validates non-empty `handler`.
  - `DecodeEnvelope(data []byte) (Envelope, error)` unmarshals JSON and validates non-empty `Handler`, non-empty `Value`, and `Retry >= 0`.
- `MessageReceived{Topic, Key, Value, Timestamp, raw}` retains the original `*segmentio.Message` for explicit commits.
- `DeadLetter{SourceTopic string, Reason string, Value []byte}` preserves raw bytes (including malformed envelopes) when routing failed messages to a DLQ.

## MongoDB (Optional Pattern — Not in `base-be-golang`)

> [!note]
> **Status in `base-be-golang`**: `pkg/mongodb` and `go.mongodb.org/mongo-driver/v2` are **not** present in `https://github.com/rdhmuhammad/base-be-golang`. The configuration below is kept as an optional reference pattern if MongoDB is added.

### Optional Environment Variables

| Variable | Example | Purpose |
| --- | --- | --- |
| `MONGODB_USERNAME` | `app-mongo` | MongoDB user (authenticated against `admin`) |
| `MONGODB_PASSWORD` | `app-mongo-secret` | MongoDB password |
| `MONGODB_HOST` | `localhost` | MongoDB host |
| `MONGODB_PORT` | `27017` | MongoDB port |
| `MONGODB_DATABASE` | `chatSystem` | Application database name |

### Optional Connection Pattern (`go.mongodb.org/mongo-driver/v2/mongo`)

- Build URI: `mongodb://<Username>:<Password>@<Host>:<Port>/?authSource=admin`.
- Set `LogComponentConnection` to `options.LogLevelInfo` and fail fast (or recover in optional background workers if `MONGODB_HOST` is empty).
