---
title: Performance Optimization and Query Standards
tags: rules, performance, optimization, database, queries, indexing, pagination
when: optimizing performance, database queries, pagination, or handling large datasets
---

# Performance Optimization and Query Standards

Rules for measuring and optimizing system performance across databases, APIs, web interfaces, and mobile applications.

## 1. Core Principle: Measure Before Optimizing

1. **WAJIB** measure baseline metrics before introducing optimizations. Every optimization claim must include verifiable before/after numbers (response time, query count, memory footprint, cold start duration, frame render times).
2. **JANGAN** add speculative complexity or prematurely optimize code without measured bottlenecks.

## 2. Database and API Query Performance

1. **WAJIB** all collections with unbounded growth must be paginated:
   - Offset pagination (`page`, `size`) for administrative tables and search results.
   - Keyset / cursor pagination (using `id` or timestamp cursor) for high-frequency or infinite append streams.
2. **JANGAN** introduce N+1 query patterns:
   - Fetch related associations using SQL `JOIN` or a single batch query `WHERE id IN (:ids)`.
   - Converters and mappers must **NEVER** execute repository queries inside loops.
3. **WAJIB** native SQL queries must select only the required columns; **JANGAN** execute `SELECT *` for lists or analytical projections.
4. **WAJIB** create database indexes for frequently filtered, joined, or sorted columns (`company_id`, foreign keys, transaction dates, statuses) directly inside Flyway migrations alongside the feature.
5. **WAJIB** mark read queries with `@Transactional(readOnly = true)`.
6. **WAJIB** keep write transactions as brief as possible: **NEVER** execute outbound HTTP calls or heavy third-party integrations inside a database transaction block.
7. **WAJIB** heavy background operations (payroll computation, end-of-month recalculations, bulk exports) must be offloaded to background jobs or batch queues rather than blocking synchronous HTTP request threads.
8. **SEBAIKNYA** stream large file exports directly to the HTTP response output stream instead of buffering entire datasets in server memory.
9. **WAJIB** configure explicit connection and read timeouts on all outbound HTTP calls to third-party services.

## 3. Mobile Performance (Android / KMP)

1. **WAJIB** benchmark mobile performance on release builds with R8 optimizations enabled (debug Compose builds are significantly slower).
2. **WAJIB** scrollable lists must use `LazyColumn` or `LazyRow` with stable keys (`key = { item.id }`).
3. **WAJIB** expensive derivations or calculations must be memoized using `remember` or `derivedStateOf` to prevent re-execution during recomposition.
4. **SEBAIKNYA** scale and compress images before upload and cache downloaded images locally.
5. **WAJIB** offload heavy computations, JSON parsing, or disk operations to `Dispatchers.Default` or `Dispatchers.IO`, never on the Android main thread.

## 4. Web Performance (Next.js / React)

1. **WAJIB** large data tables must utilize server-side pagination and server-side filtering; do not download thousands of rows to filter in the browser.
2. **SEBAIKNYA** static lookup dictionaries (reference dropdowns) should be fetched from lightweight endpoints and cached per user session.
3. **SEBAIKNYA** heavy interactive components (chart libraries, diagram renderers, rich text editors) that appear on isolated pages should be imported dynamically via `next/dynamic` or `React.lazy()`.
