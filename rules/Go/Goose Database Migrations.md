---
title: Go Goose Database Migration Rules
tags: rules, backend, go, goose, mysql, postgres, migrations, sql, ddl
when: creating or modifying MySQL or PostgreSQL schema migrations or seed scripts with pressly/goose
---

# Go Goose Database Migration Rules

Standards for embedded [pressly/goose](https://github.com/pressly/goose) migrations.

> [!note]
> **Status in `base-be-golang`**: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) does **not** currently include `pkg/migrator`, `pressly/goose/v3` in `go.mod`, or `resource/db-changelog/`. Follow these rules when adding Goose migrations to a `base-be-golang`-based service.

## Mandatory Rules

### 1. File Naming & Immutability
- **DO** name migration files `{YYYYMMDD}{HHMMSS}_{description}.sql` (e.g., `20260730000008_users.sql`) inside `resource/db-changelog/` (MySQL) or `resource/migrations/` (PostgreSQL).
- **DO** rely on `//go:embed *.sql` so no manual file registration is needed.
- **DON'T** edit or rewrite an existing migration file after it has been applied; always create a new timestamped file.

### 2. Required Goose Structure & Foreign Key Safety
- **DO** include both `-- +goose Up` and `-- +goose Down` sections in every migration file.
- **DO** start `-- +goose Up` with `SET NAMES utf8mb4;` (MySQL) and wrap both Up and Down statements with:
  - `SET FOREIGN_KEY_CHECKS = 0;` at the top
  - `SET FOREIGN_KEY_CHECKS = 1;` at the bottom
- **DO** reverse every Up statement in `-- +goose Down` in **exact reverse order**:
  - `ALTER TABLE ... ADD COLUMN` -> `ALTER TABLE ... DROP COLUMN` (and `DROP INDEX` for added indexes)
  - `CREATE TABLE` -> `DROP TABLE IF EXISTS` (child/join tables before parent tables)
  - `INSERT INTO` -> corresponding `DELETE`

### 3. MySQL Column, Index, and Table Conventions
- **DO** backtick-quote all table, column, index, and constraint identifiers (`` `table_name` ``).
- **DO** use `` `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT `` as the primary key (matching `BaseEntity` in `iam_module/internal/core/domain/baseeintity.go`).
- **DO** use `DATETIME(3)` (never plain `DATETIME`) for timestamp columns, and `CURRENT_TIMESTAMP(3)` for seed inserts.
- **DO** include `BaseEntity` audit columns on business tables: `created_at DATETIME(3)`, `updated_at DATETIME(3)`, `created_by VARCHAR(100)`, `updated_by VARCHAR(100)`.
- **DO** end `CREATE TABLE` with `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci`.
- **DO** name indexes and constraints consistently: `KEY idx_{table}_{column}`, `UNIQUE KEY uk_{table}_{column}`, `CONSTRAINT fk_{table}_{column}`.
- **DO** write idempotent DDL/seeds where possible (`CREATE TABLE IF NOT EXISTS`, `ON DUPLICATE KEY UPDATE`).

```sql
-- +goose Up
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

CREATE TABLE IF NOT EXISTS `orders` (
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    `user_id` BIGINT UNSIGNED NOT NULL,
    `total_amount` DECIMAL(15,2) NULL DEFAULT 0,
    `created_at` DATETIME(3) NULL DEFAULT NULL,
    `updated_at` DATETIME(3) NULL DEFAULT NULL,
    `created_by` VARCHAR(100) NULL DEFAULT NULL,
    `updated_by` VARCHAR(100) NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_orders_user_id` (`user_id`),
    CONSTRAINT `fk_orders_user_id` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `orders` ADD COLUMN `status` VARCHAR(20) NULL DEFAULT NULL;

SET FOREIGN_KEY_CHECKS = 1;

-- +goose Down
SET FOREIGN_KEY_CHECKS = 0;

ALTER TABLE `orders` DROP COLUMN `status`;

DROP TABLE IF EXISTS `orders`;

SET FOREIGN_KEY_CHECKS = 1;
```

## Checklist

- [ ] Filename follows `{YYYYMMDD}{HHMMSS}_{description}.sql` under `resource/db-changelog/` (MySQL) or `resource/migrations/` (PostgreSQL).
- [ ] Existing executed migrations untouched.
- [ ] For MySQL: both `-- +goose Up` and `-- +goose Down` wrap statements in `SET FOREIGN_KEY_CHECKS = 0` / `= 1`; identifiers backtick-quoted; timestamps use `DATETIME(3)`; tables use `InnoDB` + `utf8mb4_unicode_ci`.
- [ ] For PostgreSQL dialect (`goose.SetDialect("postgres")`): use `UUID PRIMARY KEY DEFAULT uuid_generate_v4()`, `TIMESTAMPTZ`, `NUMERIC(10,2)`, `JSONB`, and `CREATE INDEX idx_{table}_{col} ON {table} ({col})` (no MySQL syntax).
- [ ] `-- +goose Down` reverses every `-- +goose Up` statement in exact reverse order (and seed `DELETE`s only remove seeded rows, not unrelated child rows).
