---
title: React Component and View Separation Standard
tags: rules, frontend, react, nextjs, clean-code, hooks
when: authoring React components, hooks, views, or pages in web applications
---

# React Component and View Separation Standard

Clear boundaries between business logic, state management, presentation, and routing in Next.js / React 18 applications.

## Mandatory Rules

### 1. The Hook + View + Page Architectural Pattern
Every non-trivial screen (workflow or process screen) **MUST** be separated into three distinct layers:
1. **Hook (`src/hooks/useXxx.js`):**
   - Holds all state (`useState`, `useReducer`, Redux selectors).
   - Handles API calls, side effects, form validation, and event callbacks.
   - Returns a structured plain object containing state values and action handlers.
2. **View (`src/views/Xxx.jsx`):**
   - Pure presentational component.
   - Receives state and handlers strictly from the hook (or via props).
   - Contains zero business logic, zero direct API calls, and zero external side effects.
3. **Page (`src/pages/<route>/index.js`):**
   - Binds the hook to the view.
   - Defines access control and title metadata:
     ```js
     const Page = () => {
       const state = useOrderProcess()
       return <OrderProcessView {...state} />
     }
     Page.acl = { action: 'manage', subject: 'order' }
     Page.title = 'Order Processing'
     export default Page
     ```

### 2. State & Immutability
1. **JANGAN** mutate state or function arguments directly. Always produce new object or array references:
   - `{ ...values, newField: 123 }`
   - `[ ...list, newItem ]`
   - `list.filter(item => item.id !== targetId)`
2. **WAJIB** use stable unique IDs for `key` props when rendering lists. **JANGAN** use array index as a `key`.
3. **WAJIB** declare exhaustive dependency arrays in `useEffect`, `useCallback`, and `useMemo`.
4. **JANGAN** trigger network fetches directly in the component render phase; invoke via effects, event handlers, or custom hooks.
5. **JANGAN** use `dangerouslySetInnerHTML` for untrusted user-supplied data.

### 3. File Naming Conventions
- React Components & Views: `PascalCase.jsx` or `PascalCase.tsx`
- Custom Hooks: `camelCase` with `use` prefix, e.g. `useOrderProcess.js`
- Resource Definitions & Utilities: `camelCase.js`
- Route Folders & URL Paths: `kebab-case`

## Code Example

```jsx
// src/hooks/useOrderProcess.js
import { useState, useCallback } from 'react'
import { apiRequest } from '@scope/core/config/axios'
import { api } from '../api'

export const useOrderProcess = (orderId) => {
  const [loading, setLoading] = useState(false)
  const [order, setOrder] = useState(null)

  const handleApprove = useCallback(async () => {
    setLoading(true)
    try {
      const res = await apiRequest.post(api.orderApprove(orderId))
      setOrder(res.data.result)
    } finally {
      setLoading(false)
    }
  }, [orderId])

  return { loading, order, handleApprove }
}
```

```jsx
// src/views/OrderProcess.jsx
import React from 'react'
import Box from '@mui/material/Box'
import Button from '@mui/material/Button'
import Typography from '@mui/material/Typography'

export const OrderProcess = ({ loading, order, handleApprove }) => (
  <Box p={3}>
    <Typography variant="h5">Order #{order?.order_no ?? '-'}</Typography>
    <Button
      variant="contained"
      color="primary"
      disabled={loading}
      onClick={handleApprove}
    >
      Approve Order
    </Button>
  </Box>
)
```

## Checklist

- [ ] Business logic isolated in `useXxx` hook; view component contains presentation only.
- [ ] No direct state mutation (`...spread` used).
- [ ] List items use stable ID keys, never array indices.
- [ ] `useEffect` has complete dependency arrays.
- [ ] Page defines `acl` and `title` metadata matching backend permissions.
