---
title: React Resource CRUD Page Definition Snippet
tags: snippets, frontend, react, nextjs, crud, resource
when: scaffolding a new data-driven CRUD resource page in React/Next.js
---

# React Resource CRUD Page Definition Snippet

Scaffold for creating declarative CRUD screens using `@scope/core/resource`.

## 1. Resource Configuration File (`src/resources/customer.js`)

```javascript
import F from '@scope/core/resource/filters'

export const customerResource = {
  id: 'master.customer',
  route: '/master/customer',
  url: '/master/customer',
  idKey: 'customer_id',
  permission: 'customer',
  title: 'Data Pelanggan',
  icon: 'tabler:users',

  // Filters displayed in standard core filter bar
  filters: [
    F.search(),
    F.site,
    F.status('status')
  ],

  // Table columns
  columns: [
    { name: 'customer_code', label: 'Kode', sortable: true },
    { name: 'customer_name', label: 'Nama Pelanggan', sortable: true },
    { name: 'phone', label: 'No. Telepon' },
    { name: 'email', label: 'Email' },
    { name: 'status', label: 'Status', dict: 'customer_status', chip: true }
  ],

  // Create / Edit modal form fields
  form: [
    {
      name: 'customer_code',
      label: 'Kode Pelanggan',
      required: true,
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'customer_name',
      label: 'Nama Pelanggan',
      required: true,
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'phone',
      label: 'Nomor Telepon',
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'email',
      label: 'Alamat Email',
      grid: { xs: 12, sm: 6 }
    },
    {
      name: 'notes',
      label: 'Catatan',
      multiline: true,
      rows: 2,
      grid: { xs: 12 }
    }
  ],

  // Standard row actions
  rowActions: ['view', 'edit', 'delete']
}
```

## 2. Next.js Page Wrapper (`src/pages/master/customer/index.js`)

```javascript
import resourcePage from '@scope/core/resource/resourcePage'
import { customerResource } from '../../../resources/customer'

export default resourcePage(customerResource)
```
