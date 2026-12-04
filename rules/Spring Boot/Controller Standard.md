---
title: Spring Boot Controller Coding Standard
tags: rules, backend, spring-boot, controller, rest-api
when: implementing, modifying, or reviewing Spring Boot REST controllers
---

# Spring Boot Controller Coding Standard

Controllers represent the HTTP layer: routing, parameter extraction, permission authorization, input validation dispatch, and delegating to a single service call.

## Mandatory Rules

### 1. Class Declaration
1. **WAJIB** extend `AppController` (subclass of `BaseRestController` from `com.github.onevour.spring-commons:spring-common`) and annotate with `@RestController`.
2. **WAJIB** location: inside the business module, package `{base}.{module}.controller` (or legacy `{base}.{module}.controllers`).
3. **WAJIB** field injection: `@Autowired XxxService service;` (package-private).
4. **WAJIB** annotate with `@Slf4j` and `@SuppressWarnings({"rawtypes"})` (due to raw `ResponseEntity` return types from `spring-common`).
5. **SEBAIKNYA** include a one-line Javadoc summarizing the UI screen, menu, and required permission.
6. **WAJIB** common path prefixes must be defined on `@RequestMapping(path = "/...")` at the class level. **JANGAN** duplicate prefix strings on every method annotation.
7. **JANGAN** store path strings in static constants (`private static final String PATH = ...`). Paths must be string literals directly inside annotations for discoverability and text search.

### 2. Mandatory 3-Step Endpoint Execution Pattern
Every controller method **MUST** strictly follow this exact 3-step sequence without condensing into one line:

```java
ServiceResolver resolver = service.action(...);               // 1. Invoke service
log.debug("<actionName> code {}", resolver.getCode());         // 2. Debug log outcome code
return response(resolver);                                     // 3. Dispatch response (or response(resolver, converter))
```

- **JANGAN** insert additional logic, conditions, calculations, or transformations between these 3 steps.
- **WAJIB** always forward `resolver` to `response(...)`.
- **JANGAN** perform repository access, entity queries, status checks, or file generation in the controller.
- **JANGAN** write `try/catch` blocks in controller methods (error transformation is handled centrally by `ControllerAdvisor`).

### 3. Parameters, Security, and Validation
1. **WAJIB** user authentication context is received via the `UserManifest` argument. **JANGAN** extract tokens or headers manually.
2. **WAJIB** CMS / admin endpoints must be annotated with `@RequiresPermission("<menu_permission>")`.
3. **WAJIB** mobile endpoints reside under path `/mobile/**` (mobile user token only).
4. **WAJIB** request bodies must be validated with `@Valid` or `@Validated @RequestBody XxxRequest`.
5. **WAJIB** response converters, when needed, are received as method parameters annotated with `@ConverterResolver XxxConverter converter`.

### 4. HTTP Method and Route Conventions

| Action | HTTP Method | Route Convention |
|---|---|---|
| Paginated list | GET | `/{module}/{resource}/page` |
| Item detail | GET | `/{module}/{resource}/{id}` |
| Create | POST | `/{module}/{resource}` |
| Update | PUT | `/{module}/{resource}/{id}` |
| Soft delete | DELETE | `/{module}/{resource}/{id}` |
| Process action | POST | `/{module}/{resource}/{id}/{action}` (e.g. `approve`, `cancel`, `notify`) |
| Mobile endpoint | matching above | `/mobile/{area}/...` |

- URL paths must use `kebab-case`.
- Query parameters must use `snake_case`.

## Code Example

```java
package com.company.shop.order.controller;

import com.company.shop.applications.base.AppController;
import com.company.shop.applications.base.UserManifest;
import com.company.shop.order.repository.converter.OrderConverter;
import com.company.shop.order.repository.converter.OrderPageConverter;
import com.company.shop.order.service.OrderService;
import com.company.shop.payload.request.order.FilterRequest;
import com.company.shop.payload.request.order.OrderRequest;
import com.onevour.core.applications.annotation.ConverterResolver;
import com.onevour.core.applications.annotation.RequiresPermission;
import com.onevour.core.applications.base.ServiceResolver;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

/** CMS Sales > Order Management (permission: order) */
@Slf4j
@RestController
@RequestMapping(path = "/sales/order")
@SuppressWarnings({"rawtypes"})
public class OrderController extends AppController {

    @Autowired
    OrderService service;

    @RequiresPermission("order")
    @GetMapping("/page")
    public ResponseEntity page(@ConverterResolver OrderPageConverter converter,
                               UserManifest sig,
                               FilterRequest request,
                               @RequestParam Map<String, String> params) {
        ServiceResolver resolver = service.page(sig, request, params);
        log.debug("order page code {}", resolver.getCode());
        return response(resolver, converter);
    }

    @RequiresPermission("order")
    @GetMapping("/{id}")
    public ResponseEntity detail(UserManifest sig,
                                 @PathVariable("id") Long id,
                                 @ConverterResolver OrderConverter converter) {
        ServiceResolver resolver = service.detail(sig, id);
        log.debug("detail order {} code {}", id, resolver.getCode());
        return response(resolver, converter);
    }

    @RequiresPermission("order")
    @PostMapping
    public ResponseEntity create(UserManifest sig,
                                 @Validated @RequestBody OrderRequest request) {
        ServiceResolver resolver = service.create(sig, request);
        log.debug("create order code {}", resolver.getCode());
        return response(resolver);
    }

    @RequiresPermission("order")
    @PostMapping("/{id}/cancel")
    public ResponseEntity cancel(UserManifest sig,
                                 @PathVariable("id") Long id) {
        ServiceResolver resolver = service.cancel(sig, id);
        log.debug("cancel order {} code {}", id, resolver.getCode());
        return response(resolver);
    }
}
```

## Checklist

- [ ] Controller extends `AppController` and has `@Slf4j`.
- [ ] Dependencies injected via package-private `@Autowired` field.
- [ ] Every endpoint implements: `resolver = service.x(...)`, `log.debug(...)`, `return response(resolver[, converter])`.
- [ ] Path strings defined directly inside annotations, no constants, shared prefix at class level.
- [ ] Permissions enforced via `@RequiresPermission` or mobile path `/mobile/**`.
- [ ] Zero business logic, zero SQL queries, and zero try/catch blocks in the controller.
