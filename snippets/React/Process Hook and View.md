---
title: React Process Screen Hook and View Template
tags: snippets, frontend, react, nextjs, workflow, template
when: scaffolding a workflow, process screen, or custom action form in React/Next.js
---

# React Process Screen Hook and View Template

Scaffold for implementing custom process/workflow screens following the Hook + View + Page architecture.

## 1. Custom Hook (`src/hooks/useOrderApproval.js`)

```javascript
import { useState, useCallback, useEffect } from 'react'
import { apiRequest } from '@scope/core/config/axios'
import { toast } from '@scope/core/utils/toast'
import { api } from '../api'

export const useOrderApproval = (orderId) => {
  const [order, setOrder] = useState(null)
  const [loading, setLoading] = useState(true)
  const [processing, setProcessing] = useState(false)
  const [notes, setNotes] = useState('')

  const loadDetail = useCallback(async () => {
    if (!orderId) return
    setLoading(true)
    try {
      const res = await apiRequest.get(api.orderDetail(orderId))
      setOrder(res.data.result)
    } catch (err) {
      toast.error('Gagal memuat detail pesanan')
    } finally {
      setLoading(false)
    }
  }, [orderId])

  useEffect(() => {
    loadDetail()
  }, [loadDetail])

  const handleApprove = useCallback(async () => {
    setProcessing(true)
    try {
      await apiRequest.post(api.orderApprove(orderId), { notes })
      toast.success('Pesanan berhasil disetujui')
      loadDetail()
    } catch (err) {
      toast.error(err.response?.data?.message ?? 'Gagal menyetujui pesanan')
    } finally {
      setProcessing(false)
    }
  }, [orderId, notes, loadDetail])

  const handleReject = useCallback(async () => {
    if (!notes) {
      toast.error('Alasan penolakan wajib diisi')
      return
    }
    setProcessing(true)
    try {
      await apiRequest.post(api.orderReject(orderId), { notes })
      toast.success('Pesanan berhasil ditolak')
      loadDetail()
    } catch (err) {
      toast.error(err.response?.data?.message ?? 'Gagal menolak pesanan')
    } finally {
      setProcessing(false)
    }
  }, [orderId, notes, loadDetail])

  return {
    order,
    loading,
    processing,
    notes,
    setNotes,
    handleApprove,
    handleReject
  }
}
```

## 2. Presentational View (`src/views/OrderApprovalView.jsx`)

```jsx
import React from 'react'
import Box from '@mui/material/Box'
import Card from '@mui/material/Card'
import CardContent from '@mui/material/CardContent'
import Typography from '@mui/material/Typography'
import TextField from '@mui/material/TextField'
import Button from '@mui/material/Button'
import Stack from '@mui/material/Stack'
import CircularProgress from '@mui/material/CircularProgress'

export const OrderApprovalView = ({
  order,
  loading,
  processing,
  notes,
  setNotes,
  handleApprove,
  handleReject
}) => {
  if (loading) {
    return (
      <Box display="flex" justifyContent="center" p={6}>
        <CircularProgress />
      </Box>
    )
  }

  return (
    <Card sx={{ maxWidth: 800, mx: 'auto', mt: 3 }}>
      <CardContent>
        <Typography variant="h5" gutterBottom>
          Persetujuan Pesanan #{order?.order_no}
        </Typography>
        <Typography variant="body1" color="textSecondary" paragraph>
          Pelanggan: {order?.customer_name} | Total: Rp {order?.total?.toLocaleString('id-ID')}
        </Typography>

        <TextField
          fullWidth
          multiline
          rows={3}
          label="Catatan Persetujuan / Penolakan"
          value={notes}
          onChange={(e) => setNotes(e.target.value)}
          sx={{ my: 2 }}
        />

        <Stack direction="row" spacing={2} justifyContent="flex-end">
          <Button
            variant="outlined"
            color="error"
            disabled={processing}
            onClick={handleReject}
          >
            Tolak
          </Button>
          <Button
            variant="contained"
            color="primary"
            disabled={processing}
            onClick={handleApprove}
          >
            Setujui
          </Button>
        </Stack>
      </CardContent>
    </Card>
  )
}
```

## 3. Page Route (`src/pages/sales/order/approval/[id].js`)

```javascript
import React from 'react'
import { useRouter } from 'next/router'
import { useOrderApproval } from '../../../../hooks/useOrderApproval'
import { OrderApprovalView } from '../../../../views/OrderApprovalView'

const OrderApprovalPage = () => {
  const router = useRouter()
  const { id } = router.query
  const state = useOrderApproval(id)

  return <OrderApprovalView {...state} />
}

OrderApprovalPage.acl = {
  action: 'manage',
  subject: 'order_approval'
}
OrderApprovalPage.title = 'Persetujuan Pesanan'

export default OrderApprovalPage
```
