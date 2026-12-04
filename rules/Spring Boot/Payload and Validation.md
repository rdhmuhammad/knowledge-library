---
title: Spring Boot Payload DTOs and Validation Rules
tags: rules, backend, spring-boot, payload, validation, dto
when: creating or modifying request/response DTOs or custom validators in Spring Boot
---

# Spring Boot Payload DTOs and Validation Rules

Rules for defining request/response data transfer objects in `{project}-payload` and custom validation constraints in `{project}-validation`.

## Mandatory Rules

### 1. Request DTOs
1. **WAJIB** located in `payload/request/{module}/XxxRequest.java` (shared across modules: `request/application/`).
2. **WAJIB** annotate with `@Data` and `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`.
3. **WAJIB** validate all fields using standard constraints: `@NotNull`, `@NotBlank`, `@Size`, `@Email`, `@Min`, `@Max`, `@Pattern`, and `@Valid` for nested objects/lists.
4. **WAJIB** validation failure messages must be in the product's language (Indonesian).
5. **JANGAN** trust user identity or tenant fields (`user_id`, `company_id`) from request payloads; extract them from `UserManifest`.

### 2. Response DTOs
1. **WAJIB** located in `payload/response/{module}/XxxResponse.java`.
2. **WAJIB** annotate with `@Data @Builder` and `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`.
3. **WAJIB** only expose fields defined in the public API contract. Never include internal technical fields, password hashes, encryption salts, or tokens.
4. **JANGAN** leak JPA entities or generic `Map<String, Object>` in API responses.
5. **WAJIB** format timestamps according to the project contract (e.g. epoch milliseconds or ISO string).
6. **WAJIB** request and response classes must be distinct, even if their fields are identical.

### 3. Standard Pagination Contract: `FilterRequest` and `PageResponse<T>`
1. **WAJIB** all paginated listings must use the standard pagination pair:
   - **Request: `FilterRequest`** (query parameters): `page` (0-indexed), `size` (default 15, max 200), `filter` (general keyword search), and `sort` (`field,asc|desc` in snake_case).
   - Additional column filters are received as query params (e.g. `?site_id=1&status=1`) via `@RequestParam Map<String, String> params`.
   - **Response: `PageResponse<T>`**: `values`, `element_total`, `page`, `page_total`, `first`, `last`, `empty`.
2. **WAJIB** paginated endpoints must be exposed on the `/page` path (`GET /{module}/{resource}/page`).
3. **JANGAN** invent alternative pagination envelopes (e.g., `total`, `data`, `items`, `hasNext`).

### 4. Custom Bean Validation
1. **WAJIB** constraints not available in standard validation packages must be placed in `{project}-validation`:
   - `@Xxx` annotation + `XxxValidator implements ConstraintValidator<Xxx, T>`.
2. **WAJIB** `{project}-validation` must not depend on any other project module and must not access the database.
3. **JANGAN** perform database queries (e.g. uniqueness checks, status validations) inside constraint validators; enforce them in the service layer.
4. **WAJIB** every custom validator must have unit test coverage.

## Code Example

```java
// Request DTO
package com.company.shop.payload.request.order;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;
import lombok.Data;

import javax.validation.Valid;
import javax.validation.constraints.NotEmpty;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;
import java.util.List;

@Data
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class OrderRequest {

    @NotNull(message = "Customer ID wajib diisi")
    private Long customerId;

    @NotEmpty(message = "Daftar item pesanan tidak boleh kosong")
    @Valid
    private List<OrderItemRequest> items;

    @Size(max = 255, message = "Catatan maksimal 255 karakter")
    private String notes;
}
```

```java
// Response DTO
package com.company.shop.payload.response.order;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;
import lombok.Builder;
import lombok.Data;

import java.math.BigDecimal;
import java.util.List;

@Data
@Builder
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class OrderDetailResponse {

    private Long orderId;
    private String orderNo;
    private String customerName;
    private BigDecimal total;
    private Long orderDate;
    private String status;
    private List<OrderItemResponse> items;
}
```

## Checklist

- [ ] Request and response classes are strictly separated.
- [ ] Both use `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`.
- [ ] Request fields validated with explicit user-facing error messages.
- [ ] No entities or sensitive internal columns exposed in responses.
- [ ] Paginated endpoints use `FilterRequest` and `PageResponse<T>` on `/page`.
- [ ] Custom constraints placed in `validation` module without DB access.
