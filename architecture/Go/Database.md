---
title: Database pkg
tags: backend, golang, pkg, database, mysql, postgres, gorm
when: when the initiate database pkg to api, setup new connection
---

## Overview

`pkg/db` is the MySQL database access layer in [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). It opens a GORM MySQL connection, provides a generic repository for models that implement GORM's `schema.Tabler` (`TableName()`), and offers a transaction wrapper. Domain models/entities and business rules live outside this package; use cases construct repositories for their models and call them with a `context.Context`.

The usual path is: application startup calls `db.Default()` to obtain `*gorm.DB`; a use case creates `db.NewGenericeRepo(conn, domain.Model{})` (or `db.NewGenericeRepoPointr(conn, domain.Model{})`); repository methods build and execute GORM queries. For a multi-model operation, the use case creates `db.NewDBTransaction(conn, repos...)`, calls `trx.Begin()`, retrieves transaction-bound repositories via `trx.GetRepository(repo)`, and finishes with `trx.End(err)`.

## Source structure

| File | Responsibility |
| --- | --- |
| `default.go` | Uses `gorm.io/driver/mysql`; reads `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_PORT`, and `DB_LOG_MODE` (default `2`); switches host on `ENVIRONMENT` (`development` -> `MYSQL_HOST_DEV`, `staging` -> `MYSQL_HOST_STAG_DOCKER`, `docker` -> `MYSQL_HOST_DOCKER`); opens GORM with `charset=utf8mb4&parseTime=True&loc=UTC` and `CreateBatchSize: 500`. |
| `generic_repository.go` | Defines `GenericRepository[T]`, `GenericRepositoryInterface[T]`, query-expression helpers, and read/write operations. This is the main reusable data-access API. |
| `dbTransaction.go` | Defines `DBTransaction`, `BaseRepository`, `NewDBTransaction`, `Begin`, `GetRepository`, and `End` for sharing one GORM transaction across repositories. |
| `db-custome.go` | Legacy/unused `CustomORM` helper using reflection, GORM tags, and raw MySQL SQL. No application caller exists — do not use. |
| `dto.go` | Provides `NullTime` (`func(input time.Time) sql.NullTime`) for SQL nullable timestamps. |

## Capabilities

- **Connection setup:** `Default()` returns a configured `*gorm.DB` or an error. `DB_LOG_MODE` selects GORM's silent (`1`), error (`2`, default), warn (`3`), or info (`4`) logging level.
- **Typed CRUD:** `GenericRepository[T]` supports single and bulk create, update, and delete operations; selected-column updates; and reads by ID or conditions. Note: `DeleteByID(ctx, id uint)` assumes `uint` PKs.
- **Query composition:** Helpers produce GORM `clause.Expression` values (`Search`, `Equal`, `DateRange`, `Query`, `InArray`, `NotInArray`). Column names may be plain or `table.column` (note: `DateRange` uses `clause.Column{Name: col}` without splitting `table.column`).
- **Lists and summaries:** Repository methods provide pagination through `PaginationQuery`, optional conditioned preloads through `PreloadWithCondition`, existence checks, counts, and sums.
- **Projection:** The `*Selection` methods (`FindOneByIDSelection`, `FindOneByExpSelection`, `FindAllByExpSelection`, `JoinAllByExpSelection`, `JoinOneByExpSelection`) read into caller-supplied structs, selecting columns from their `gorm:"column:..."` tags.
- **Transactions:** `NewDBTransaction(db, repos...)` wraps registered `BaseRepository` instances. Calling `Begin()` starts a GORM transaction and binds each registered repo via `SetupConnection`, `GetRepository` retrieves a registered repo, and `End(err)` rolls back on error or commits otherwise.

## Boundaries
This package handles database access, not schema migrations. For optional `pressly/goose` embedded SQL migrations, see [[Database Migration]]. Domain models and feature-specific queries belong to `internal/core/domain` and `internal/adapter/repository/`.

## Capability Breakdown
- [[architecture/Go/generic-repository]]
- [[Database Migration]]