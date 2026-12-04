---
title: Spring Boot Request Lifecycle and Layer Responsibilities
tags: architecture, backend, spring-boot, request-flow, layers
when: designing request flows, layer boundaries, or REST handling in Spring Boot
---

# Spring Boot Request Lifecycle and Layer Responsibilities

## 1. Request Flow

```text
HTTP Request
     │
     ▼
[ JwtFilter ]                       Extracts token, builds SecurityContext, sets MDC traceId & X-Trace-Id header
     │
     ▼
[ PermissionInterceptor ]           Validates @RequiresPermission("<perm>") for authenticated UserManifest
     │
     ▼
[ Controller ]                      Accepts UserManifest, @Valid Request, and @ConverterResolver Converter
     │                              Calls service: ServiceResolver<T> resolver = service.action(...)
     │                              Logs debug output, forwards to return response(resolver[, converter])
     ▼
[ Service ]                         @Transactional boundary, executes business logic, guard clauses, exceptions
     │                              Fetches entities / executes queries; returns ServiceResolver<T>
     ▼
[ Repository / QueryRepository ]    JPA Repository (tenant-filtered) or Native Query (SqlQueries from .sql files)
     │
     ▼ (return data)
[ Service ]                         Wraps result in success(entity / composite DTO) -> ServiceResolver<T>
     │
     ▼ (resolver returned to Controller)
[ Converter ]                       ResponseConverter<Source, Response> transforms entity/DTO to final Response DTO
     │                              Invoked automatically by spring-common response(resolver, converter)
     ▼
HTTP Response { "code": 200, "message": "success", "result": { ... } }

(If any exception occurs)
     │
     ▼
[ ControllerAdvisor ]               @RestControllerAdvice catches business/system exceptions
     │                              Maps to HTTP status code and uniform envelope:
     ▼
HTTP Response { "code": 4xx/5xx, "message": "User-friendly message", "errors": { ... } }
```

## 2. Layer Responsibilities & Strict Boundaries

| Layer | Responsibility | What It CAN Do | What It MUST NOT Do |
|---|---|---|---|
| **Controller** | HTTP routing, parameters, permissions, request validation dispatch | Extract `UserManifest`, validate `@RequestBody`, call 1 service method, call `response()` | No business logic, no SQL/repository calls, no `try/catch` error transformation, no manual Response creation |
| **Service** | Business rules, calculations, transaction boundary (`@Transactional`) | Enforce validation/invariants, throw business exceptions, load lazy relations into composite DTOs, call repositories | No direct response mapping, no raw `Map` returns, no external HTTP calls inside write transactions |
| **Repository** | Persistence & retrieval | Execute JPA queries, run native SQL via `NamedParameterJdbcTemplate` | No business decisions, no direct response generation |
| **Converter** | Pure object transformation | Map entity/DTO to response DTO, format dates/strings per contract | No repository/DB calls, no lazy relation traversal (must be loaded by service), no side effects or setters on persistent entities |
| **Advisor** | Global error normalization | Map exceptions to HTTP status & standard response envelope | No business decision handling |

## 3. Envelope Contract

### Standard Success Response
```json
{
  "code": 200,
  "message": "success",
  "result": {
    "order_id": 101,
    "order_no": "ORD-2026-0001",
    "total": 150000.00,
    "status": "APPROVED"
  }
}
```

### Standard Paginated Response (`PageResponse<T>`)
```json
{
  "code": 200,
  "message": "success",
  "result": {
    "values": [ ... ],
    "element_total": 45,
    "page": 0,
    "page_total": 3,
    "first": true,
    "last": false,
    "empty": false
  }
}
```

### Standard Error Response
```json
{
  "code": 422,
  "message": "Stok barang tidak mencukupi untuk item SKU-001",
  "errors": {
    "quantity": ["Melebihi sisa stok 2"]
  }
}
```
