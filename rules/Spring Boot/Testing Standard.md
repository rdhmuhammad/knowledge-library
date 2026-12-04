---
title: Spring Boot Unit and Slice Testing Standards
tags: rules, backend, spring-boot, testing, junit5, mockito, tdd
when: writing, modifying, or reviewing tests in Spring Boot projects
---

# Spring Boot Unit and Slice Testing Standards

Clean, fast unit and slice testing rules conforming to Uncle Bob's Clean Tests and FIRST principles.

## Mandatory Rules

### 1. Test Policy
1. **WAJIB** write unit tests alongside new or modified features.
2. **WAJIB** test execution rule: **Run tests only when explicitly instructed by the user**. Always report whether tests were run and the actual results.
3. **WAJIB** run only targeted tests related to the change, never the entire test suite unless requested.
4. **JANGAN** change production business behavior merely to force a test to pass.
5. **WAJIB** test quality, clarity, and regression prevention take precedence over coverage percentage metrics.

### 2. Test Types & Tools

| Type | Target | Location | Stack / Tools |
|---|---|---|---|
| **Unit Test** (default) | Service, Converter, Validator, Job, Helper | `src/test/java` in the same module and package as target class | JUnit 5, Mockito (`@ExtendWith(MockitoExtension.class)`), AssertJ |
| **Slice Test** | Controller HTTP mapping, param validation, status codes | `src/test/java` in business module | `@WebMvcTest` + `MockMvc`, service mocked |
| **Integration Test** (optional) | Complex SQL, Flyway migrations | `database/src/test/java` | Testcontainers or dedicated isolated DB. **Never dev DB**. |

1. **WAJIB** unit tests must run **without Spring application context**: instantiate classes using `@InjectMocks` or constructor, and mock dependencies with `@Mock`.
2. **JANGAN** use `@SpringBootTest` for components that can be tested in isolation as a pure unit test.
3. Test fixtures and test `UserManifest` builders live in `{project}-test` and are imported via `testImplementation project(':{project}-test')`.

### 3. Clean Test Principles
- **Fast:** Instant feedback; no network, Spring container, or external I/O.
- **Independent:** No shared mutable state; test order does not matter.
- **Repeatable:** Deterministic; freeze clocks/time zones and use fixed test fixtures.
- **Self-validating:** Explicit boolean assertions (AssertJ); no human inspection needed.
- **One Concept per Test:** Each test verifies one logical behavior.
- **Naming Pattern:** `shouldResultWhenCondition`, e.g. `shouldRejectOrderWhenStockIsInsufficient()`, `shouldThrowNotFoundWhenOrderDoesNotExist()`.
- **Arrange-Act-Assert (AAA):** Clear visual separation between the three phases:
  ```java
  // Arrange
  when(repository.findById(1L)).thenReturn(Optional.of(entity));

  // Act
  ServiceResolver<OrderEntity> result = service.detail(manifest, 1L);

  // Assert
  assertThat(result.getResult()).isNotNull();
  ```

### 4. Service Unit Testing
1. Mock external boundaries only: JPA repositories, `QueryRepository`, `RestRepository`, and cross-module interface ports.
2. For optional dependencies (`ObjectProvider<Port>`): test both scenarios—when the bean is present (`getIfAvailable()` returns mock) and absent (`getIfAvailable()` returns `null`).
3. Stub only methods invoked in that test. Unused stubs in `@BeforeEach` must be declared `lenient()`.
4. Validate exceptions using AssertJ:
   ```java
   Throwable thrown = catchThrowable(() -> service.create(manifest, request));
   assertThat(thrown).isInstanceOf(InvalidDataException.class)
           .hasMessageContaining("Stok tidak cukup");
   ```
5. Test behavior through public methods; **never test private methods directly**.

## Code Example

```java
package com.company.shop.order.service;

import com.company.shop.applications.base.UserManifest;
import com.company.shop.applications.exceptions.InvalidDataException;
import com.company.shop.database.entities.order.OrderEntity;
import com.company.shop.database.repositories.order.OrderRepository;
import com.company.shop.payload.request.order.OrderRequest;
import com.onevour.core.applications.base.ServiceResolver;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.catchThrowable;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class OrderServiceImplTest {

    @Mock
    OrderRepository orderRepository;

    @InjectMocks
    OrderServiceImpl orderService;

    @Test
    void shouldCreateOrderSuccessfullyWhenPayloadIsValid() {
        // Arrange
        UserManifest manifest = UserManifest.builder().userId("user-1").companyId(10L).build();
        OrderRequest request = new OrderRequest();
        request.setCustomerId(99L);

        OrderEntity savedEntity = new OrderEntity();
        savedEntity.setOrderId(101L);
        savedEntity.setCompanyId(10L);

        when(orderRepository.save(any(OrderEntity.class))).thenReturn(savedEntity);

        // Act
        ServiceResolver<OrderEntity> resolver = orderService.create(manifest, request);

        // Assert
        assertThat(resolver.getCode()).isEqualTo(200);
        assertThat(resolver.getResult().getOrderId()).isEqualTo(101L);
        verify(orderRepository).save(any(OrderEntity.class));
    }

    @Test
    void shouldThrowInvalidDataExceptionWhenCustomerIsBlocked() {
        // Arrange
        UserManifest manifest = UserManifest.builder().userId("user-1").companyId(10L).build();
        OrderRequest request = new OrderRequest();
        request.setCustomerId(99L);

        // Act
        Throwable thrown = catchThrowable(() -> orderService.create(manifest, request));

        // Assert
        assertThat(thrown).isInstanceOf(InvalidDataException.class);
    }
}
```

## Checklist

- [ ] Unit tests test public methods without loading Spring context (`@SpringBootTest` avoided).
- [ ] Mocks placed strictly at system boundaries.
- [ ] Tests follow `shouldResultWhenCondition` naming and AAA formatting.
- [ ] Exceptions verified using `catchThrowable` and AssertJ assertions.
- [ ] Tests executed only when requested by user.
