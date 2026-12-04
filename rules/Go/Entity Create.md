---
title: Entity Creation in Go
tags: rules, backend, go, entity, table, database
when: adding a new database entity struct to the domain or entity layer
---

# Entity Creation in Go

Reference implementation: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang).

### Basic Criteria

`BaseEntity` in `base-be-golang` lives at `iam_module/internal/core/domain/baseeintity.go` (or in `internal/core/domain/baseentity.go` for root business domains). If a business module does not yet have a local `BaseEntity`, mirror the `iam_module` definition:

```go
type BaseEntity struct {
	ID        uint      `gorm:"primaryKey;type:BIGINT UNSIGNED AUTO_INCREMENT" json:"id"`
	CreatedAt time.Time `gorm:"column:created_at;autoCreateTime:false" json:"createdAt"`
	UpdatedAt time.Time `gorm:"column:updated_at;autoUpdateTime:false" json:"updatedAt"`
	CreatedBy string    `gorm:"column:created_by;type:varchar(100)" json:"createdBy"`
	UpdatedBy string    `gorm:"column:updated_by;type:varchar(100)" json:"updatedBy"`
}

func (receiver *BaseEntity) SetCreated(actor string) {
	if actor != "" {
		receiver.CreatedBy = actor
		receiver.UpdatedBy = actor
	}
	receiver.CreatedAt = time.Now().UTC()
	receiver.UpdatedAt = time.Now().UTC()
}

func (receiver *BaseEntity) GetCreatedAt() time.Time {
	return receiver.CreatedAt
}

func (receiver *BaseEntity) GetUpdatedAt() time.Time {
	return receiver.UpdatedAt
}

func (receiver *BaseEntity) SetUpdated(actor string) {
	if actor != "" {
		receiver.UpdatedBy = actor
	}
	receiver.UpdatedAt = time.Now().UTC()
}

func (receiver *BaseEntity) SetPrimaryKey(id uint) {
	receiver.ID = id
}
```

### Example Case

Embed `BaseEntity` into your domain struct and implement `TableName() string` (required by `schema.Tabler` in `pkg/db/generic_repository.go`):

```go
type Payment struct {
	BaseEntity
	Code              string          `json:"code"`
	Total             float64         `json:"total"`
	ReferenceNumber   string          `json:"referenceNumber"`
	OrderID           uint            `json:"orderId"`
	PaymentDate       []PaymentDetail `gorm:"foreignKey:ParentPaymentID" json:"paymentDate"`
	Method            string          `json:"method"`
	Status            string          `json:"status"`
	TransactionID     string          `gorm:"column:transaction_id;type:varchar(100)" json:"transactionId"`
	PaidAt            *time.Time      `gorm:"column:paid_at" json:"paidAt"`
	TransferProofName string          `gorm:"column:transfer_proof_name;type:varchar(255)" json:"transferProofName"`
	TransferProofURL  string          `gorm:"column:transfer_proof_url;type:varchar(500)" json:"transferProofUrl"`
	Notes             string          `gorm:"column:notes;type:text" json:"notes"`
	ThirdPartyID      uint            `json:"thirdPartyId"`
}

func (p Payment) TableName() string {
	return "payments"
}
```
