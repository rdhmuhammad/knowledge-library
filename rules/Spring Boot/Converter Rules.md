---
title: Spring Boot Response Converter Rules
tags: rules, backend, spring-boot, converter, mapping
when: creating or modifying ResponseConverter classes in Spring Boot
---

# Spring Boot Response Converter Rules

Converters transform service outputs (entities, query DTOs, or composite DTOs) into response DTOs. They perform pure data transformation without side effects.

## Mandatory Rules

### 1. Structure & Declaration
1. **WAJIB** extend `ResponseConverter<Source, XxxResponse>` (from `spring-common`), annotate with `@Component`, and override `convert(Source source)`.
   - `Source` is the service return type: single entity, query DTO, or composite DTO (`OrderDetailDTO`).
2. **WAJIB** located in the business module: package `repository/converter/` (or `converters/` in legacy layout).
3. **WAJIB** received in controller methods as `@ConverterResolver XxxConverter converter`.
4. **WAJIB** use field injection (`@Autowired`). Spring MVC initializes converters via default no-arg constructors before resolving attributes; constructor injection cannot be used.

### 2. Purity & Constraints
1. **JANGAN** access repositories, JDBC templates, or external network services inside converters. All related data must be preloaded in the service.
2. **WAJIB** only access direct entity fields. **JANGAN** traverse lazy relations (e.g. `order.getItems()`, `order.getCustomer()`) inside converters. Converters execute outside the database transaction, risking `LazyInitializationException`. Required relations must be passed via composite DTOs.
3. **JANGAN** modify inputs (e.g. invoking entity setters). Entities may remain attached to the JPA persistence context; modifications will trigger unintended updates upon flush.
4. **JANGAN** execute business validation or generate side effects. The output must be purely deterministic based on the input.
5. **WAJIB** handle `null` safely: a `null` input must return `null` (or an empty list for collection converters).
6. **WAJIB** never copy sensitive columns (password hashes, cryptographic salts, secret keys) to the response.

## Code Example

```java
package com.company.shop.order.repository.converter;

import com.company.shop.database.entities.order.OrderEntity;
import com.company.shop.order.repository.dto.OrderDetailDTO;
import com.company.shop.payload.response.order.OrderDetailResponse;
import com.company.shop.payload.response.order.OrderItemResponse;
import com.company.shop.payload.response.order.OrderResponse;
import com.onevour.core.applications.base.ResponseConverter;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.util.Collections;
import java.util.List;
import java.util.Objects;
import java.util.stream.Collectors;

@Component
public class OrderDetailConverter extends ResponseConverter<OrderDetailDTO, OrderDetailResponse> {

    @Autowired
    OrderConverter orderConverter;

    @Autowired
    OrderItemConverter itemConverter;

    @Override
    public OrderDetailResponse convert(OrderDetailDTO dto) {
        if (Objects.isNull(dto)) {
            return null;
        }

        OrderEntity order = dto.getOrder();
        List<OrderItemResponse> itemResponses = Objects.isNull(dto.getItems())
                ? Collections.emptyList()
                : dto.getItems().stream().map(itemConverter::convert).collect(Collectors.toList());

        return OrderDetailResponse.builder()
                .orderId(order.getOrderId())
                .orderNo(order.getOrderNo())
                .customerName(Objects.nonNull(dto.getCustomer()) ? dto.getCustomer().getCustomerName() : null)
                .total(order.getTotal())
                .status(OrderStatus.label(order.getStatus()))
                .items(itemResponses)
                .build();
    }
}
```

## Checklist

- [ ] Extends `ResponseConverter<S, R>` with `@Component`.
- [ ] Dependencies injected via `@Autowired` field injection.
- [ ] Zero database, repository, or external HTTP calls.
- [ ] No lazy relation traversal; inputs not mutated via setters.
- [ ] Returns `null` on `null` input; returns empty list on empty collections.
- [ ] Sensitive database columns omitted from response.
