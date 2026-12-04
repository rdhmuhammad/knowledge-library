---
title: PostgreSQL Goose SQL Migration Boilerplate
tags: snippets, backend, go, database, migration, goose, postgres, sql
when: creating PostgreSQL schema migrations or seed scripts with embedded pressly/goose in Go
---

# PostgreSQL Goose SQL Migration Boilerplate

> **Status in `base-be-golang`**: [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses MySQL (`gorm.io/driver/mysql`) with `resource/db-changelog/` by default. `pkg/migrator`, `github.com/pressly/goose/v3`, and PostgreSQL `resource/migrations/` are an **optional pattern** when adapting a service to PostgreSQL + Goose.

Conventions and SQL templates for `pressly/goose/v3` embedded PostgreSQL migrations in `resource/migrations/`.

## 1. Embedded Filesystem & Runner

`resource/migrations/migrations.go`:

```go
package migrations

import "embed"

//go:embed *.sql
var FS embed.FS
```

`pkg/migrator/migrator.go`:

```go
package migrator

import (
	"base-be-golang/resource/migrations"

	"github.com/pressly/goose/v3"
	"gorm.io/gorm"
)

func Up(db *gorm.DB) error {
	goose.SetBaseFS(migrations.FS)

	sqlDB, err := db.DB()
	if err != nil {
		return err
	}

	if err := goose.SetDialect("postgres"); err != nil {
		return err
	}

	return goose.Up(sqlDB, ".")
}
```

## 2. Initial Extension & UUID Table Template

Observed in `resource/migrations/20240703000001_init.sql`:

```sql
-- +goose Up
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    customer_name VARCHAR(100) NOT NULL,
    items JSONB NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_status ON orders (status);
CREATE INDEX idx_orders_created_at ON orders (created_at);

-- +goose Down
DROP TABLE IF EXISTS orders;
```

## 3. Child Foreign-Key Table & Column Alteration Template

Observed in `resource/migrations/20260704000002_add_products_order_items.sql` and `20260705000004_add_audit_columns_to_orders.sql`:

```sql
-- +goose Up
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    quantity INT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by VARCHAR(100),
    updated_by VARCHAR(100)
);

CREATE INDEX idx_order_items_order_id ON order_items (order_id);
CREATE INDEX idx_order_items_product_id ON order_items (product_id);

ALTER TABLE orders
    ADD COLUMN created_by VARCHAR(100),
    ADD COLUMN updated_by VARCHAR(100);

-- +goose Down
ALTER TABLE orders
    DROP COLUMN IF EXISTS created_by,
    DROP COLUMN IF EXISTS updated_by;

DROP INDEX IF EXISTS idx_order_items_order_id;
DROP INDEX IF EXISTS idx_order_items_product_id;
DROP TABLE IF EXISTS order_items;
```
