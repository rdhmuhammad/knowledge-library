---
title: Spring Boot Service Layer and Transaction Standards
tags: rules, backend, spring-boot, service, transaction
when: writing business logic, service methods, or transaction boundaries in Spring Boot
---

# Spring Boot Service Layer and Transaction Standards

Services encapsulate business logic, domain rules, calculation flows, and transaction boundaries.

## Mandatory Rules

### 1. Class Structure & Signatures
1. **WAJIB** extend `AppService` (subclass of `BaseService` from `spring-common`) and annotate with `@Service`.
2. **WAJIB** public methods must return `ServiceResolver<T>` via `success(data)` or `success()`.
   - `T` can be an **Entity** (or `List<Entity>`, `Page<Entity>`) when the converter only needs a single object.
   - `T` can be a **Query DTO** (`XxxDTO`) returned by a native query repository.
   - `T` can be a **Composite DTO** (`OrderDetailDTO`), only when the converter requires more than one object or needs entity relations eagerly loaded within the transaction.
   - `T` can be `Void` for void actions.
3. **JANGAN** return `Map` or `Response` objects from a service. Response DTOs are exclusively created by converters.
4. **JANGAN** create DTOs solely to copy fields of a single entity.
5. **WAJIB** field injection (`@Autowired` on package-private fields).
6. **WAJIB** first parameter of user/tenant-scoped operations must be `UserManifest`.

### 2. Transactions
1. **WAJIB** annotate mutating operations with `@Transactional`.
2. **WAJIB** annotate read-only queries with `@Transactional(readOnly = true)`.
3. **JANGAN** make outbound HTTP calls inside a write transaction. Make external HTTP calls before or after the database transaction, or decouple via events/jobs.
4. **JANGAN** swallow exceptions inside a transactional method; allow transactions to rollback cleanly.

### 3. Business Rule Enforcement & Exceptions
1. **WAJIB** validate rules at the start of methods using guard clauses and throw specific business exceptions from the `application` module:
   - `InvalidDataException` (HTTP 422): Business logic / validation failed.
   - `InvalidStatusException` (HTTP 409): State conflict / invalid transition.
   - `DuplicateDataException` (HTTP 409): Unique constraint / duplicate records.
   - `DataNotFoundException` (HTTP 404): Record does not exist or belongs to another tenant.
   - `ForbiddenException` (HTTP 403): User lacks permission.
2. **WAJIB** exception messages must be user-friendly in the product's language (Indonesian by default). Never expose raw technical details in the message.
3. **WAJIB** verify tenant ownership using `UserManifest.getCompanyId()`, never trust client payload fields for identity or tenant.
4. **WAJIB** tenant-specific business rules must be fetched from configuration services, not hardcoded conditionals (`if (companyId == 3)`).
5. **WAJIB** eagerly load required lazy relations inside the service method before returning the composite DTO. Converters run outside the transaction; lazy access in converters causes `LazyInitializationException`.
6. **JANGAN** write SQL queries in service classes; delegate all persistence to JPA repositories or native query repositories.

## Code Example

```java
package com.company.shop.order.service;

import com.company.shop.applications.base.AppService;
import com.company.shop.applications.base.UserManifest;
import com.company.shop.applications.exceptions.DataNotFoundException;
import com.company.shop.applications.exceptions.InvalidDataException;
import com.company.shop.applications.exceptions.InvalidStatusException;
import com.company.shop.database.entities.customer.CustomerEntity;
import com.company.shop.database.entities.order.OrderEntity;
import com.company.shop.database.entities.order.OrderItemEntity;
import com.company.shop.database.repositories.customer.CustomerRepository;
import com.company.shop.database.repositories.order.OrderItemRepository;
import com.company.shop.database.repositories.order.OrderRepository;
import com.company.shop.order.repository.dto.OrderDetailDTO;
import com.onevour.core.applications.base.ServiceResolver;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Service
public class OrderServiceImpl extends AppService implements OrderService {

    @Autowired
    OrderRepository orderRepository;

    @Autowired
    OrderItemRepository orderItemRepository;

    @Autowired
    CustomerRepository customerRepository;

    @Override
    @Transactional(readOnly = true)
    public ServiceResolver<OrderEntity> detail(UserManifest sig, Long id) {
        OrderEntity order = orderRepository.findByOrderIdAndCompanyId(id, sig.getCompanyId())
                .orElseThrow(() -> new DataNotFoundException("Order tidak ditemukan"));
        return success(order);
    }

    @Override
    @Transactional(readOnly = true)
    public ServiceResolver<OrderDetailDTO> detailFull(UserManifest sig, Long id) {
        OrderEntity order = orderRepository.findByOrderIdAndCompanyId(id, sig.getCompanyId())
                .orElseThrow(() -> new DataNotFoundException("Order tidak ditemukan"));

        CustomerEntity customer = customerRepository.findById(order.getCustomerId()).orElse(null);
        List<OrderItemEntity> items = orderItemRepository.findByOrderId(order.getOrderId());

        // Composite DTO used when converter requires multiple related objects
        OrderDetailDTO dto = OrderDetailDTO.builder()
                .order(order)
                .customer(customer)
                .items(items)
                .build();

        return success(dto);
    }

    @Override
    @Transactional
    public ServiceResolver<Void> cancel(UserManifest sig, Long id) {
        OrderEntity order = orderRepository.findByOrderIdAndCompanyId(id, sig.getCompanyId())
                .orElseThrow(() -> new DataNotFoundException("Order tidak ditemukan"));

        boolean canCancel = Objects.equals(order.getStatus(), OrderStatus.PENDING);
        if (!canCancel) {
            throw new InvalidStatusException("Order sudah diproses, tidak bisa dibatalkan");
        }

        order.setStatus(OrderStatus.CANCELLED);
        orderRepository.save(order);
        return success();
    }
}
```

## Checklist

- [ ] Extends `AppService` and returns `ServiceResolver<T>`.
- [ ] Mutating methods annotated with `@Transactional`, read methods with `@Transactional(readOnly = true)`.
- [ ] No external HTTP requests inside write transactions.
- [ ] Guard clauses throw user-friendly domain exceptions.
- [ ] Records for other tenants return 404 (`DataNotFoundException`).
- [ ] Relations required by converters are pre-loaded into composite DTOs.
- [ ] No SQL queries written directly in service code.
