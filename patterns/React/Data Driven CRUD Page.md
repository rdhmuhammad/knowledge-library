---
title: Data-Driven Resource CRUD Page Pattern in React
tags: patterns, frontend, react, nextjs, crud, resource
when: implementing standard master data or transaction CRUD screens in React/Next.js
---

# Data-Driven Resource CRUD Page Pattern in React

Standardize administration and master data CRUD interfaces by defining pages declaratively as pure data rather than duplicating table/form component trees.

## Concept
Instead of hand-coding separate listing tables, search bars, pagination bars, create modals, edit modals, and delete dialogs for every entity, a business domain declares a **resource definition object** (`resource`). The shared engine in `@scope/core` (`resourcePage`) renders the complete UI with built-in permissions, notifications, loading states, and responsive behaviors.

```text
Resource Definition (Data)  ──►  resourcePage(def)  ──►  Standardized Full CRUD UI
```

## Structure

```text
packages/<module>/
  src/resources/
    company.js              Declarative resource definition
  src/pages/<module>/company/
    index.js                One-line page export: resourcePage(company)
```

## Code Example

```js
// packages/master/src/resources/company.js
import F from '@scope/core/resource/filters'

export const company = {
  id: 'master.company',
  route: '/master/company',
  url: '/master/company',
  idKey: 'company_id',
  permission: 'company',
  title: 'Company Management',
  icon: 'tabler:building',

  // Standardized filter bar definitions
  filters: [
    F.search(),
    F.site,
    F.status('status')
  ],

  // Listing table columns
  columns: [
    { name: 'company_code', label: 'Kode Perusahaan', sortable: true },
    { name: 'company_name', label: 'Nama Perusahaan', sortable: true },
    { name: 'address', label: 'Alamat' },
    { name: 'active', label: 'Status', dict: 'status', chip: true }
  ],

  // Form field configurations for modal/drawer creation and editing
  form: [
    {
      name: 'company_code',
      label: 'Kode Perusahaan',
      required: true,
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'company_name',
      label: 'Nama Perusahaan',
      required: true,
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'address',
      label: 'Alamat',
      multiline: true,
      rows: 3,
      grid: { xs: 12 }
    },
    {
      name: 'active',
      label: 'Status Aktif',
      type: 'switch',
      default: true
    }
  ],

  // Row-level actions
  rowActions: ['view', 'edit', 'delete']
}
```

```js
// packages/master/src/pages/master/company/index.js
import resourcePage from '@scope/core/resource/resourcePage'
import { company } from '../../../resources/company'

export default resourcePage(company)
```

## Extensibility Options
- `rowActions`: Custom action buttons per table row (`['view', 'edit', 'delete', { label: 'Print', icon: 'tabler:printer', action: ... }]`).
- `modes`: Custom tabs or switchers above the table.
- `beforeSubmit(payload)` / `afterSubmit(response)`: Transform payload or trigger custom post-submit side effects.
