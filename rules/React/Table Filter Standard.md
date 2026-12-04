---
title: React Table and List Filter Standard
tags: rules, frontend, react, nextjs, table, filter, mui
when: creating or modifying table filters, search bars, or list views in React/Next.js
---

# React Table and List Filter Standard

Every listing page (data-driven resource tables or custom workflow lists) must follow a unified table filter standard.

## Mandatory Rules

### 1. Unified Core Filter Bar Component
1. **WAJIB** all listing screens must use the standard filter bar component from `@scope/core`.
2. **JANGAN** craft custom `Select`, search inputs, or DatePickers directly above tables.
   - *Exception:* Analytical dashboards with custom widget controls.

### 2. Strict Filter Ordering (Left to Right)
The filter bar automatically enforces canonical left-to-right ordering:
1. **Search (`search`):** General keyword text search.
2. **Period (`period`):** Date range (From - To), Month, or Year.
3. **Organizational Scope:** Site -> Division -> Department -> Position.
4. **Personnel / Actor:** Employee, Customer, User (dependent on selected Site where applicable).
5. **Status / Type:** Status dropdown or tab group.
6. **Other Domain Filters:** Any additional domain-specific filter.

*Note:* Use the `order` property only for deliberate, documented business exceptions.

### 3. Display Limits and Responsive Behavior
1. **WAJIB** at most **4 primary filters** visible on the desktop bar.
2. Filters beyond the 4th must be tucked under a "Filter lain (n)" button (`more: true`), opened via popover.
3. On mobile viewports, only the **Search** input remains visible; all other filters collapse into a single "Filter (n)" button/drawer.

### 4. Active Chips and Reset Behavior
1. **WAJIB** each active filter must be visualized as a dismissible chip showing label and value.
2. A "Reset filter" action resets filters back to domain defaults (not completely blank).
3. Distinguish empty states:
   - When table is empty due to active filters: display *"Tidak ada data untuk filter ini"* with a prominent **Reset filter** button.
   - When table has zero records in the database: display *"Belum ada data"*.

### 5. URL Query String Synchronization
1. **WAJIB** active filters, search keywords, sorting, and pagination page indices must be synchronized to URL query parameters via shallow routing (`router.replace(..., undefined, { shallow: true })`).
2. Navigating back from a detail screen or sharing a URL must restore the exact filter and pagination state.

### 6. Shared Filter Definitions
1. **WAJIB** reuse shared filter definitions from `@scope/core/resource/filters` (e.g. `F.range()`, `F.site`, `F.employee`, `F.year()`, `F.status(dict)`).
2. **JANGAN** split a single concept across multiple separate filter inputs (e.g., three separate risk checkboxes; combine into a multi-select or single dropdown).
3. **SEBAIKNYA** statuses that represent the primary operational workflow axis and have ≤ 5 discrete values should render as **tabs** above the table (`tabs: true`). Otherwise, use a dropdown.

### 7. Standard Defaults
- **Transaction data:** Start of current month through today.
- **Yearly logs:** Current year.
- **Master data:** No filter default ("Semua").
- **Approval queues:** "Menunggu" (Pending) status.

## Code Example

```js
// packages/sales/src/resources/order.js
import F from '@scope/core/resource/filters'

export const orderResource = {
  id: 'sales.order',
  route: '/sales/order',
  url: '/sales/order',
  idKey: 'order_id',
  permission: 'order',
  title: 'Order List',
  icon: 'tabler:shopping-cart',

  // Standard filters automatically arranged and bound to query params
  filters: [
    F.search(),
    F.range('order_date', { default: 'current_month' }),
    F.site,
    F.status('order_status', { tabs: true }),
    { name: 'payment_method', label: 'Metode Pembayaran', ref: 'payment_methods', more: true }
  ],

  columns: [
    { name: 'order_no', label: 'No. Order', sortable: true },
    { name: 'customer_name', label: 'Customer' },
    { name: 'total', label: 'Total', format: 'currency', align: 'right' },
    { name: 'status', label: 'Status', dict: 'order_status', chip: true },
    { name: 'created_date', label: 'Tanggal', format: 'date' }
  ]
}
```

## Checklist

- [ ] Filter bar from `@scope/core` used on list screens.
- [ ] Strict filter order followed: Search -> Period -> Org Scope -> Person -> Status -> Others.
- [ ] Max 4 primary filters visible on bar; excess in "Filter lain".
- [ ] Active filter chips and "Reset filter" button present.
- [ ] Shallow URL sync (`router.replace`) ensures state persists on back navigation.
- [ ] Appropriate default filters applied per domain type.
