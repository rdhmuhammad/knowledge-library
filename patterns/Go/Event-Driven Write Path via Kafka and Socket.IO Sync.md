---
title: Event-Driven Write Path via Kafka and Socket.IO Sync in Go
tags: patterns, backend, golang, kafka, cqrs, socketio, event-driven
when: decoupling HTTP write mutations from database persistence via Kafka topics and pushing real-time Socket.IO updates
---

# Event-Driven Write Path via Kafka and Socket.IO Sync

> **Status in `base-be-golang`**: [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) implements the Kafka producer/consumer infrastructure in `pkg/kafka/` (pure-Go `segmentio/kafka-go`) and `cmd/consumer/{main.go,worker.go}`, plus transactional writes via `db.NewDBTransaction` / `trx.GetRepository`. Socket.IO real-time sync (`pkg-socketio`) is an **optional extension** not currently included in `base-be-golang`.

Split HTTP read queries from asynchronous write persistence: HTTP write usecases publish commands to Kafka topics, a consumer worker handles them into a transactional sync usecase, and (optionally) broadcasts updates over a Socket.IO namespace.

## Architecture Flow

```text
HTTP Write (Usecase)
  ├─ Create / Update / UpdateStatus / Delete
  └─▶ kafka.ProducerInterface.Publish(...)  -> Kafka topic (with Envelope{Handler, Value, ...})
         │
         ▼
Kafka Consumer Worker (cmd/consumer/main.go & cmd/consumer/worker.go)
  ├─ Reads messages via pkg/kafka ConsumerInterface, dispatches by envelope.Handler
  ├─ Retries with backoff to <topic>.retry, or dead-letters to <topic>.dlq
  └─▶ Calls Usecase / Sync handler
         │
         ▼
Transactional Write & Optional Broadcast
  ├─ Transactional MySQL writes via db.NewDBTransaction + trx.GetRepository
  └─▶ (Optional) Socket.IO namespace broadcast after commit
```

## 1. Kafka Producer & Consumer in `base-be-golang`

- **Pure-Go Kafka (`pkg/kafka/producer.go`, `pkg/kafka/consumer.go`, `pkg/kafka/dto.go`)**:
  - Uses `github.com/segmentio/kafka-go` (`ProducerInterface`, `ConsumerInterface`, `Envelope`, `DeadLetter`).
  - `cmd/consumer/worker.go` processes one message at a time and commits offsets only after handler success or confirmed publish to `<topic>.retry` / `<topic>.dlq`.
- **Pitfall — Silent async drops**: If a write-dispatch usecase wraps `Producer.Publish` in an async `go func()`, callers receive `200 OK` even if Kafka is unreachable. Log/capture errors or publish synchronously/via outbox when delivery must be guaranteed.

## 2. Transactional Sync & Optional Socket.IO Broadcast

- **Transactional writes**: Use `trx := db.NewDBTransaction(uc.dbConn, repo)` with `trx.Begin()`, `defer trx.End(err)`, and `trx.GetRepository(repo)` (`pkg/db/dbTransaction.go`).
- **Critical Rule — Emit AFTER DB commit**: If adding an optional Socket.IO broadcast (`Space.Emit(...)`), always emit **only after** `trx.End(err)` commits successfully, never before DB writes complete or inside a goroutine racing with `defer trx.End(err)`. Also propagate lookup failures rather than persisting zero/default values.
