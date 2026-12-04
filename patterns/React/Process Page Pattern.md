---
title: Stateful Process and Workflow Screen Pattern in React
tags: patterns, frontend, react, nextjs, workflow, hooks, view
when: building complex non-CRUD workflow, wizard, or stateful process screens in React
---

# Stateful Process and Workflow Screen Pattern in React

Standard architectural pattern for screens with bespoke state machines, multi-step actions, custom dashboards, or complex forms that cannot be modeled as a plain CRUD resource.

## Architecture
Decompose the screen into three files:
1. `useXxx.js` (Hook): State, async effects, calculations, and mutations.
2. `Xxx.jsx` (View): Pure MUI components and layout.
3. `index.js` (Page): Next.js routing wrapper attaching ACL permissions and document title.

```text
       ┌──────────────┐
       │   index.js   │ (Page Route + ACL)
       └──────┬───────┘
              │ binds
       ┌──────▼───────┐
       │   Xxx.jsx    │ (Presentational View)
       └──────▲───────┘
              │ consumes state & callbacks
       ┌──────┴───────┐
       │  useXxx.js   │ (Hook: State, Redux, API)
       └──────────────┘
```

## Implementation Walkthrough

### 1. The Custom Hook (`src/hooks/useInventoryAudit.js`)
```javascript
import { useState, useEffect, useCallback } from 'react'
import { apiRequest } from '@scope/core/config/axios'
import { toast } from '@scope/core/utils/toast'
import { api } from '../api'

export const useInventoryAudit = (auditId) => {
  const [loading, setLoading] = useState(false)
  const [submitting, setSubmitting] = useState(false)
  const [audit, setAudit] = useState(null)
  const [discrepancies, setDiscrepancies] = useState([])

  const loadAudit = useCallback(async () => {
    setLoading(true)
    try {
      const res = await apiRequest.get(api.auditDetail(auditId))
      setAudit(res.data.result)
    } catch (err) {
      toast.error('Gagal memuat data audit stok')
    } finally {
      setLoading(false)
    }
  }, [auditId])

  useEffect(() => {
    if (auditId) loadAudit()
  }, [auditId, loadAudit])

  const submitAudit = useCallback(async () => {
    setSubmitting(true)
    try {
      await apiRequest.post(api.auditSubmit(auditId), { items: discrepancies })
      toast.success('Hasil audit berhasil disubmit')
      loadAudit()
    } catch (err) {
      toast.error(err.response?.data?.message ?? 'Gagal menyimpan hasil audit')
    } finally {
      setSubmitting(false)
    }
  }, [auditId, discrepancies, loadAudit])

  return {
    loading,
    submitting,
    audit,
    discrepancies,
    setDiscrepancies,
    submitAudit,
    reload: loadAudit
  }
}
```

### 2. The View Component (`src/views/InventoryAuditView.jsx`)
```jsx
import React from 'react'
import Box from '@mui/material/Box'
import Card from '@mui/material/Card'
import CardContent from '@mui/material/CardContent'
import Typography from '@mui/material/Typography'
import Button from '@mui/material/Button'
import CircularProgress from '@mui/material/CircularProgress'

export const InventoryAuditView = ({
  loading,
  submitting,
  audit,
  submitAudit
}) => {
  if (loading) {
    return (
      <Box display="flex" justifyContent="center" p={5}>
        <CircularProgress />
      </Box>
    )
  }

  return (
    <Card>
      <CardContent>
        <Typography variant="h5" gutterBottom>
          Audit Stok: {audit?.audit_code ?? '-'}
        </Typography>
        <Typography color="textSecondary" paragraph>
          Lokasi: {audit?.warehouse_name ?? '-'}
        </Typography>

        <Button
          variant="contained"
          color="primary"
          disabled={submitting}
          onClick={submitAudit}
        >
          {submitting ? 'Menyimpan...' : 'Submit Audit'}
        </Button>
      </CardContent>
    </Card>
  )
}
```

### 3. The Next.js Page Route (`src/pages/inventory/audit/[id].js`)
```javascript
import React from 'react'
import { useRouter } from 'next/router'
import { useInventoryAudit } from '../../../hooks/useInventoryAudit'
import { InventoryAuditView } from '../../../views/InventoryAuditView'

const AuditPage = () => {
  const router = useRouter()
  const { id } = router.query
  const state = useInventoryAudit(id)

  return <InventoryAuditView {...state} />
}

// Mandatory access control metadata
AuditPage.acl = {
  action: 'manage',
  subject: 'inventory_audit'
}
AuditPage.title = 'Audit Stok'

export default AuditPage
```
