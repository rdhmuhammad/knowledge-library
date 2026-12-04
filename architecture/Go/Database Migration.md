---
title: migration database
tags: backend, golang, pkg, database, mysql, postgres, gorm, migration
when: when setup migration to api configuration
---

> [!note] Status in `base-be-golang`
> `pkg/migrator` + `pressly/goose` embedded SQL migrations are an optional pattern not yet wired into [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang). Use this guide when adding `pressly/goose` migrations to a `base-be-golang`-based service.

Migrations use [pressly/goose](https://github.com/pressly/goose) with SQL files embedded via `go:embed` in `resource/db-changelog/migrations.go`. Goose reads SQL files and applies them in order by filename.  
  
### How to Create a Migration  
  
1. **Name the file** using the pattern:  
   ```  
   resource/db-changelog/{YYYYMMDD}{HHMMSS}_{description}.sql  
   ```   Example: `20260730000008_reports.sql`  
  
2. **Structure the file** with `-- +goose Up` and `-- +goose Down` markers:  
  
   ```sql  
   -- +goose Up  
   SET NAMES utf8mb4;   SET FOREIGN_KEY_CHECKS = 0;  
   -- Your DDL / DML statements here (CREATE, ALTER, INSERT, etc.)  
   SET FOREIGN_KEY_CHECKS = 1;  
   -- +goose Down   SET FOREIGN_KEY_CHECKS = 0;  
   -- Reverse every Up statement in exact reverse order  
   SET FOREIGN_KEY_CHECKS = 1;  
   ```  
3. **Conventions:**  
- Use backtick-quoted identifiers: `` `table_name` ``  
- Use `DATETIME(3)` for timestamp columns (not `DATETIME`)  
- Use `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` for primary keys  
- Add `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci` on `CREATE TABLE`  
- Always `SET FOREIGN_KEY_CHECKS = 0` at the start and `= 1` at the end of each section  
- Add indexes with `KEY idx_{table}_{column} ({column})`  
- The `Down` section must reverse every change from `Up` in reverse order  
- `Down` for `CREATE TABLE` → `DROP TABLE IF EXISTS`  
- `Down` for `ALTER TABLE ADD COLUMN` → `ALTER TABLE DROP COLUMN`  
- `Down` for `INSERT` → corresponding `DELETE`  
  
4. **No manual registration needed** — the `migrations.go` file uses `//go:embed *.sql` to embed all `.sql` files. Goose picks them up when migrations run at startup.  
  
### How Migrations Run  
  
Goose is invoked during application startup via the embedded `FS`. Each migration is tracked in a `goose_db_version` table so it runs only once. The `+goose Down` sections are used only when rolling back explicitly (typically in dev environments).

### Embedded Runner & Startup Wiring (`pkg/migrator`)

- `resource/db-changelog/migrations.go` embeds all `.sql` files in the folder via `//go:embed *.sql` as `var FS embed.FS`.
- `pkg/migrator/migrator.go` exposes `Up(db *gorm.DB) error`:
  1. Registers the embedded filesystem (`goose.SetBaseFS(migrations.FS)`) and extracts `*sql.DB` via `db.DB()`.
  2. Sets dialect to `"mysql"` (`goose.SetDialect("mysql")`).
  3. Logs the current `goose.GetDBVersion(sqlDB)`, executes `goose.Up(sqlDB, ".")`, and logs the new version.
- **Two execution paths in `cmd/api/api.go` and `pkg/api/default.go`:**
  - **Standalone CLI mode (`-migrate`)**: `cmd/api` opens `db.Default()`, runs `migrator.Up(dbConn)`, and exits before starting the HTTP server.
  - **Normal API startup**: `api.Default()` calls `migrator.Up(dbConn)` immediately after `db.Default()` and panics if migration fails.  
  
### Example (full file)  
  
```sql  
-- +goose Up  
SET NAMES utf8mb4;  
SET FOREIGN_KEY_CHECKS = 0;  
  
CREATE TABLE IF NOT EXISTS `payrolls` (  
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,    `therapist_id` BIGINT UNSIGNED NOT NULL,    `total_payout` DECIMAL(15,2) NULL DEFAULT 0,    `created_at` DATETIME(3) NULL DEFAULT NULL,    `updated_at` DATETIME(3) NULL DEFAULT NULL,    PRIMARY KEY (`id`),    KEY `idx_payrolls_therapist_id` (`therapist_id`),    CONSTRAINT `fk_payrolls_therapist_id` FOREIGN KEY (`therapist_id`) REFERENCES `therapists` (`id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;  
  
ALTER TABLE `bookings` ADD COLUMN `payroll_status` VARCHAR(20) NULL DEFAULT NULL;  
  
SET FOREIGN_KEY_CHECKS = 1;  
  
-- +goose Down  
SET FOREIGN_KEY_CHECKS = 0;  
  
ALTER TABLE `bookings` DROP COLUMN `payroll_status`;  
  
DROP TABLE IF EXISTS `payrolls`;  
  
SET FOREIGN_KEY_CHECKS = 1;  
```  

## PostgreSQL Variant (Optional Pattern)

When targeting PostgreSQL with `pressly/goose/v3`:

- **Directory & Embed (`resource/migrations/migrations.go`)**: SQL files live under `resource/migrations/` and are embedded via `//go:embed *.sql` as `var FS embed.FS`.
- **Runner (`pkg/migrator/migrator.go`)**: `Up(db *gorm.DB) error` calls `goose.SetBaseFS(migrations.FS)`, extracts `sqlDB, err := db.DB()`, sets `goose.SetDialect("postgres")`, and runs `goose.Up(sqlDB, ".")` (does not log `goose.GetDBVersion`).
- **Startup Wiring (`shared/api/default.go`)**: `api.Default()` invokes `migrator.Up(dbConn)` immediately after `db.Default()` and panics on error. `cmd/api/api.go` has no standalone `-migrate` CLI flag.
- **PostgreSQL Conventions**:
  - Enable UUID generation in the initial migration with `CREATE EXTENSION IF NOT EXISTS "uuid-ossp";` and use `UUID PRIMARY KEY DEFAULT uuid_generate_v4()`.
  - Use `TIMESTAMPTZ NOT NULL DEFAULT NOW()`, `NUMERIC(10,2)` for prices, `JSONB` for JSON payloads, and `ON DELETE CASCADE` on child foreign keys.
  - Create indexes with `CREATE INDEX idx_{table}_{col} ON {table} ({col});`.
  - Reverse every `-- +goose Up` statement in `-- +goose Down` (`DROP TABLE IF EXISTS`, `ALTER TABLE ... DROP COLUMN IF EXISTS`, scoped `DELETE`).

> For copy-paste PostgreSQL migration templates, see `snippets/Go/PostgreSQL Goose SQL Migration Boilerplate.md`.
