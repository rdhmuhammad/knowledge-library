---
title: generic repository usage
tags: backend, golang, orm, gorm, repository
when: when creating query to database
---

### Generic Repository Pattern 
[`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses a generic repository (`pkg/db/generic_repository.go`) for database operations:  
- `GenericRepository[T]` - Type-safe repository for any GORM model implementing `schema.Tabler` (`NewGenericeRepo` returns value; `NewGenericeRepoPointr` returns `*GenericRepository[T]`)
- Query building helpers: `Search()`, `Equal()`, `InArray()`, `NotInArray()`, `DateRange()`, `Query()`
- Expression types: `ExpressionOr` and `ExpressionAnd` for combining clauses  
- Pagination support via `PaginationQuery` struct  
- Preload with conditions via `PreloadWithCondition`  
- Selection queries for fetching specific columns (`FindOneByIDSelection`, `FindOneByExpSelection`, `FindAllByExpSelection`, `JoinAllByExpSelection`, `JoinOneByExpSelection`)
  
Example usage:  
```go  
repo := db.NewGenericeRepo(dbConn, domain.User{})  
users, err := repo.FindAllByExpression(ctx, []clause.Expression{  
    db.Equal(userId, "id"),
})  
```  
  
### Database Configuration  

Connection setup is managed in `pkg/db/default.go`:
- **MySQL (`base-be-golang`)**: `gorm.io/driver/mysql` with `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_PORT`, and `ENVIRONMENT` switch (`development` -> `MYSQL_HOST_DEV`, `staging` -> `MYSQL_HOST_STAG_DOCKER`, `docker` -> `MYSQL_HOST_DOCKER`); `charset=utf8mb4&parseTime=True&loc=UTC`, `DB_LOG_MODE` (`1`=Silent, `2`=Error default, `3`=Warn, `4`=Info), `CreateBatchSize: 500`.
  
### Database Queries  
  
Use the generic repository's expression builders:  
```go  
// Search across multiple columns  
db.Query(  
    db.Search(searchTerm, "name", "email"),    
    db.Equal(status, "status"),
)  
  
// Date range queries (format: "2006-01-02 15:04:05")
db.DateRange(startDate, endDate, "created_at")  
  
// Array operations  
db.InArray([]string{"active", "pending"}, "status")  
```  
> **Note:** `DateRange` constructs `clause.Column{Name: col}` without splitting `table.column`, so qualify joined date columns carefully or use explicit `clause.Gte`/`clause.Lte` expressions.

### Query Selected Field  
1. Create a struct in the usecase `dto.go` (or an inline selection struct).  
2. Define the column name of each field with `gorm:"column:xxx"` (untagged fields are omitted by `fromStruct`).  
3. Pass a pointer to the struct or slice:  
   ```go
   var userInfo UserInfo  
   if err = userRepo.FindOneByExpSelection(ctx, &userInfo, db.Query(...)); err != nil {
       return ...   
   }      
   ```  
4. Selection methods: `FindOneByIDSelection`, `FindOneByExpSelection`, `FindAllByExpSelection`, `JoinAllByExpSelection`, `JoinOneByExpSelection`.

### When to use Find..Selection (load selected field) or Find.. (Load all)

**Query Find Without Selection**
- When querying a master data table
- In an Update endpoint or feature that requires loading all fields for update
- A table with fewer than 3 fields apart from `created_at`, `updated_at`, `created_by`, `updated_by`, `id`
- Low-traffic features (dashboard API, profile API, or infrequently accessed endpoints)
- When the feature requires ~70%+ of table fields

**Query Find With Selection (`*Selection`)**
- High-traffic features
- Wide tables or queries with multiple joins

### Working with Transactions

Use `pkg/db/dbTransaction.go` (`NewDBTransaction`, `Begin`, `GetRepository`, `End`) for transaction management inside usecase methods:
```go
userRepo := db.NewGenericeRepoPointr(uc.dbConn, domain.User{})
trx := db.NewDBTransaction(uc.dbConn, userRepo)
var err error
trx.Begin()
defer func() {
    _ = trx.End(err)
}()

txUserRepo := trx.GetRepository(userRepo).(*db.GenericRepository[domain.User])
user.SetCreated("actor name")
user, err = txUserRepo.Store(ctx, user)
if err != nil {
    return uc.ErrHandler.ErrorReturn(err)
}

user.SetUpdated("actor name")
err = txUserRepo.Update(ctx, user)
if err != nil {
    return uc.ErrHandler.ErrorReturn(err)
}
```
> Note: `GenericRepository.Update` returns `error` only (not `(T, error)`).

### Repository for Complex Queries  
  
When usecase methods require GORM raw queries beyond what `GenericRepository` provides (aggregation, UNION, multi-table joins with scanning), create a dedicated repository file at `internal/adapter/repository/{module}_repository.go`.  
  
```go  
// internal/adapter/repository/service_repository.go  
package repository  
  
import (  
    "context"    
    "base-be-golang/internal/core/domain"    
    "gorm.io/gorm"
)  
  
type ServiceRepository struct {  
    db *gorm.DB
}  
func NewServiceRepository(db *gorm.DB) ServiceRepository {  
    return ServiceRepository{db: db}
}  
// Use a single struct to return multiple aggregate values in one query  
type ServiceSummaryRaw struct {  
    TotalServices  int64   `gorm:"column:total_services"`
    ActiveServices int64   `gorm:"column:active_services"`
    AvgDuration    float64 `gorm:"column:avg_duration"`    
    AvgPrice       float64 `gorm:"column:avg_price"`
}  
  
func (r ServiceRepository) GetSummary(ctx context.Context) (ServiceSummaryRaw, error) {  
    var raw ServiceSummaryRaw
    err := r.db.WithContext(ctx).
	    Model(&domain.Service{}).        
	    Select(`            
	    COUNT(*) AS total_services,            
	    SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_services,
	    COALESCE(AVG(duration), 0) AS avg_duration,
		COALESCE(AVG(CASE WHEN status = 'active' THEN price END), 0) AS avg_price        
		`).        
		Scan(&raw).Error    
	return raw, err
}  
```  
  
The usecase instantiates the repository from its `dbConn`:  
```go  
func (uc Usecase) GetServiceSummary(ctx context.Context) (SummaryResponse, error) {  
    svcRepo := repository.NewServiceRepository(uc.dbConn)    
    summary, err := svcRepo.GetSummary(ctx)    
    ...
}  
```  

## Database Migrations

For embedded `pressly/goose` SQL migrations (`resource/db-changelog/` for MySQL, `resource/migrations/` for PostgreSQL), see [[Database Migration]].
