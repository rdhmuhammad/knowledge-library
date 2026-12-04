---
title: React API Integration and Data Handling Rules
tags: rules, frontend, react, nextjs, api, state, axios
when: connecting React components to backend APIs, handling authentication, or managing network requests
---

# React API Integration and Data Handling Rules

Standards for API communication, token/tenant handling, error responses, and state coordination.

## Mandatory Rules

### 1. Centralized API Caller & Interceptors
1. **WAJIB** all HTTP communication must pass through the centralized `apiRequest` helper or shared hook / slice from `@scope/core`.
   - Automatically attaches JWT bearer tokens.
   - Automatically attaches active tenant / site headers.
   - Automatically intercepts errors and normalizes responses.
2. **JANGAN** invoke raw `fetch` or instantiate direct `axios` instances inside React components.
3. **WAJIB** all non-CRUD endpoints for a domain must be declared in the module's `src/api.js` file.
   - Unimplemented or uncontracted endpoints must be flagged with `TODO(api)` and documented.
4. Base URL is configured via `NEXT_PUBLIC_API_URL` and baked into static builds. Rebuild when changing environments.

### 2. Response and Data Mapping
1. **WAJIB** retain the API JSON naming convention (`snake_case`) in data records without converting to camelCase across layers:
   ```js
   // ✅ Preserve API property naming
   const customerName = row?.customer_name ?? '-'
   ```
2. **WAJIB** format epoch millisecond timestamps or ISO dates using core formatting utilities (`formatDate`, `formatDateTime`), rather than custom per-component formatters.
3. **WAJIB** handle promises safely: every async call must be wrapped in `try/catch` or caught with `.catch()`.

### 3. Error Handling & User Feedback
1. **WAJIB** 401 Unauthorized responses must be handled centrally via Axios interceptors (refresh token flow or redirect to login). Never handle 401 on individual pages.
2. **WAJIB** server error messages (`message`) must be displayed via global toast notifications.
3. **WAJIB** field-level validation errors (HTTP 400 with `errors` map) must be mapped directly to corresponding form input helper texts.
4. **JANGAN** leave screens blank on network errors. Render an error alert with a "Coba Lagi" (retry) button.
5. **SEBAIKNYA** unexpected 5xx errors should surface the `X-Trace-Id` header in toast/error details so users can share it with engineering support.

## Code Example

```js
// packages/sales/src/api.js
export const api = {
  orderList: '/sales/order/page',
  orderDetail: (id) => `/sales/order/${id}`,
  orderCreate: '/sales/order',
  orderApprove: (id) => `/sales/order/${id}/approve`,
  orderCancel: (id) => `/sales/order/${id}/cancel`,
  orderExport: '/sales/order/export',
}
```

```jsx
// packages/sales/src/hooks/useOrderDetail.js
import { useState, useEffect, useCallback } from 'react'
import { apiRequest } from '@scope/core/config/axios'
import { toast } from '@scope/core/utils/toast'
import { api } from '../api'

export const useOrderDetail = (orderId) => {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  const fetchDetail = useCallback(async () => {
    if (!orderId) return
    setLoading(true)
    setError(null)
    try {
      const res = await apiRequest.get(api.orderDetail(orderId))
      setData(res.data.result)
    } catch (err) {
      const msg = err.response?.data?.message ?? 'Gagal memuat detail pesanan'
      setError(msg)
      toast.error(msg)
    } finally {
      setLoading(false)
    }
  }, [orderId])

  useEffect(() => {
    fetchDetail()
  }, [fetchDetail])

  return { data, loading, error, refetch: fetchDetail }
}
```

## Checklist

- [ ] Network requests go through `@scope/core` `apiRequest`.
- [ ] Endpoint paths centralized in `src/api.js`.
- [ ] Record fields maintain API `snake_case`.
- [ ] Timestamps formatted using shared format utilities.
- [ ] 401 handled globally by interceptor.
- [ ] Toast notifications and field errors mapped from error responses.
