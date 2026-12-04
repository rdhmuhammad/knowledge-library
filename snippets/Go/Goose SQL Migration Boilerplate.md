---
title: Goose SQL Migration Boilerplate
tags: snippets, backend, go, database, migration, goose, mysql
when: creating a new MySQL schema migration file or setting up embedded goose migrations in Go
---

# Goose SQL Migration Boilerplate

> **Status in `base-be-golang`**: [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) stores SQL changelogs in `resource/db-changelog/`, while `pkg/migrator` and `github.com/pressly/goose/v3` are an **optional pattern** not yet wired into `base-be-golang/go.mod`.

Conventions and SQL templates for `pressly/goose` embedded MySQL migrations in `resource/db-changelog/`.

## 1. Embedded Filesystem & Runner

`resource/db-changelog/migrations.go`:

```go
package migrations

import "embed"

//go:embed *.sql
var FS embed.FS
```

`pkg/migrator/migrator.go`:

```go
func Up(db *gorm.DB) error {
	goose.SetBaseFS(migrations.FS)

	sqlDB, err := db.DB()
	if err != nil {
		return err
	}
	if err := goose.SetDialect("mysql"); err != nil {
		return err
	}
	return goose.Up(sqlDB, ".")
}
```

## 2. Create Table + Alter Table Migration Template

File naming convention: `resource/db-changelog/{YYYYMMDD}{HHMMSS}_{description}.sql` (e.g., `20260730000008_reports.sql`).

Key rules:
- Wrap both sections with `SET FOREIGN_KEY_CHECKS = 0;` and `SET FOREIGN_KEY_CHECKS = 1;`
- Use backticks around identifiers, `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` for PKs, `DATETIME(3)` for timestamps, and `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci`
- Reverse every `Up` statement in exact reverse order in `-- +goose Down`

```sql
-- +goose Up
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

CREATE TABLE IF NOT EXISTS `payrolls` (
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    `therapist_id` BIGINT UNSIGNED NOT NULL,
    `total_payout` DECIMAL(15,2) NULL DEFAULT 0,
    `status` VARCHAR(20) NULL DEFAULT 'unpaid',
    `created_at` DATETIME(3) NULL DEFAULT NULL,
    `updated_at` DATETIME(3) NULL DEFAULT NULL,
    `created_by` VARCHAR(100) NULL DEFAULT NULL,
    `updated_by` VARCHAR(100) NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_payrolls_therapist_id` (`therapist_id`),
    KEY `idx_payrolls_status` (`status`),
    CONSTRAINT `fk_payrolls_therapist_id` FOREIGN KEY (`therapist_id`) REFERENCES `therapists` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `bookings` ADD COLUMN `payroll_status` VARCHAR(20) NULL DEFAULT NULL;

SET FOREIGN_KEY_CHECKS = 1;

-- +goose Down
SET FOREIGN_KEY_CHECKS = 0;

ALTER TABLE `bookings` DROP COLUMN `payroll_status`;

DROP TABLE IF EXISTS `payrolls`;

SET FOREIGN_KEY_CHECKS = 1;
```

## 3. Column Addition Migration Template

```sql
-- +goose Up
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

ALTER TABLE `users`
    ADD COLUMN `timezone` VARCHAR(50) NULL DEFAULT 'Asia/Jakarta' AFTER `lang`;

SET FOREIGN_KEY_CHECKS = 1;

-- +goose Down
SET FOREIGN_KEY_CHECKS = 0;

ALTER TABLE `users`
    DROP COLUMN `timezone`;

SET FOREIGN_KEY_CHECKS = 1;
```
