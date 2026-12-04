---
title: Spring Boot Project Structure and Multi-Module Architecture
tags: architecture, backend, spring-boot, gradle, multi-module
when: creating or structuring a Spring Boot multi-module backend project
---

# Spring Boot Project Structure and Multi-Module Architecture

Baseline multi-module structure, package boundaries, and class placement rules for enterprise Spring Boot backends.

## 1. Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Module folder | `{project}-{role}` | `shop-api-main`, `shop-api-order` |
| Base package | `com.{company}.{project}` | `com.onevour.shop` |
| Business module package | `{base}.{module}` | `com.onevour.shop.order` |
| Class naming | Role suffix at the end | `OrderController`, `OrderService`, `OrderServiceImpl`, `OrderRepository`, `OrderQueryRepository`, `OrderConverter`, `OrderRequest`, `OrderResponse`, `OrderDetailDTO`, `OrderEntity` |

## 2. Root Project Structure

```text
{project}/
├── build.gradle                 Root build, plugins, repositories (Maven Central + JitPack), shared subprojects
├── settings.gradle              rootProject.name + include all modules
├── gradle.properties            Library versions (springCommonVersion, etc.), JVM args
├── build-release.gradle         Deployment script (SFTP + Docker Compose)
├── build-sql.gradle             SQL constant generator task
├── gradlew, gradlew.bat
├── README.md                    Tech stack, module guide, setup instructions, env vars
├── docs/api/<module>.md         Module API contracts
└── {project}-*/                 Individual modules
```

## 3. Core Foundation Modules

### 3.1 `{project}-main`: Application Bootstrap
- Contains `@SpringBootApplication(scanBasePackages = "{base}")` and `@EnableScheduling`.
- Contains global `ControllerAdvisor` (`@RestControllerAdvice`) and `ErrorResponseController`.
- Contains `application.yaml`, `application-dev.yaml`, `application-prod.yaml`, and `logback-spring.xml`.
- **Constraint:** Zero business logic in this module.

### 3.2 `{project}-application`: Shared Application Base
- `base/`: `AppController` (extends `BaseRestController`), `AppService` (extends `BaseService`), `UserManifest` (token payload: user ID, tenant, role, permissions, site).
- `configurations/`: Cross-module Spring configs (Jackson, web MVC, tenant filters).
- `constants/`: Shared cross-module status codes and enums.
- `exceptions/`: Business exceptions (`InvalidDataException`, `DataNotFoundException`, `DuplicateDataException`, `InvalidStatusException`, `ForbiddenException`).
- `security/`: `@RequiresPermission` annotation.
- `spec/`: `FilterSpecification` / JPA query specification helpers.
- `time/` & `utils/`: Date/time utilities and pure stateless helpers.
- **Dependency:** Depends only on `database` and `payload`. Never depends on business modules or `security`.

### 3.3 `{project}-database`: Entities, Repositories, Migrations
- `entities/{module}/`: JPA entities (`XxxEntity`, `XxxEntityKey`).
- `repositories/{module}/`: JPA `JpaRepository` interfaces.
- `repositories/{module}/custom/`: Native query repositories (`XxxQueryRepository`) and query DTOs (`XxxDTO`).
- `crypto/`: Field encryption converters (`spring-common-crypto`).
- `resources/db/migration/`: Flyway migrations (`V1__baseline.sql`, `V2__...`).
- `resources/db/dummy/`: Dummy dev data migrations (`V1000__...`).
- `resources/queries/`: Multi-line native SQL files (`*.sql`).

### 3.4 `{project}-security`: Auth & Authorization Infrastructure
- Security configurations, JWT filter (`JwtAuthenticationFilter`), permission interceptor (`PermissionInterceptor`), user details, and token utilities.
- Note: REST endpoints for auth/user/role live in business module `{project}-api-security` (controller + converter), not here.

### 3.5 `{project}-payload`: Request & Response DTOs
- `request/{module}/`: `XxxRequest`, `XxxFilterRequest`.
- `response/{module}/`: `XxxResponse`, `XxxDetailResponse`.
- Only POJOs with Jackson / Bean Validation annotations. Never put entities or business logic here.

### 3.6 `{project}-validation`: Custom Bean Validation Constraints
- Custom validation annotations and `ConstraintValidator` implementations (e.g. `@Base64Image`).
- **Constraint:** Zero dependencies on other project modules or databases.

### 3.7 `{project}-integration-{x}`: External Integrations
- One module per third-party integration (e.g. storage, payment, mail, push notification).
- All outbound HTTP calls **must** use `RestRepository`.
- **Constraint:** Never depends on business modules.

### 3.8 `{project}-test`: Test Support Fixtures
- Shared mock builders, `UserManifest` builders, test helpers.
- Used strictly via `testImplementation project(':{project}-test')`. Never packaged into runtime JARs.

## 4. Business Modules (`{project}-{module}`)

Standard internal package layout:
```text
{project}-{module}/src/main/java/{base}/{module}/
├── controller/          OrderController.java
├── service/             OrderService.java, OrderServiceImpl.java
├── repository/
│   ├── converter/       OrderConverter.java
│   └── dto/             OrderDetailDTO.java (composite DTO when service returns >1 object)
├── exception/           Module-specific exceptions
└── scheduler/           XxxJob.java (@Scheduled background jobs)
```

Rules for business module packaging:
1. Package prefix must be `{base}/{module}/{layer}/...`, not `{base}/{layer}/{module}/...`.
2. Classes sit directly in the layer package unless there are multiple distinct groups. Do not create single-child subpackages (e.g., avoid `controller/process/` if there are no other controllers).

## 5. Domain Partitioning (Big Domain & Feature Modules)

For large domains:
- `{project}-{big}`: Shared domain base (approval workflows, domain configs, utilities, base CRUD).
- `{project}-{big}-{sub}`: Individual sub-features (e.g., `-leave`, `-attendance`).
- `{project}-{big}-mobile`: Aggregator module for cross-sub-feature flows and mobile-specific endpoints.

### Removable Feature Modules
To enable toggling features on/off without touching code:
- Register feature modules in a `features` list in `settings.gradle`.
- Main module dynamically includes remaining features: `gradle.ext.features.each { implementation project(":$it") }`.
- Cross-feature calls must use interface ports in `{big}` and resolve via `ObjectProvider<Port>` or `List<Port>`. If the module is excluded, the bean is absent and the caller handles it gracefully.

## 6. Dependency Hierarchy Guidelines

```text
main -> all modules
security -> application, database
application -> database, payload
{module} -> application, database, payload (+ integration-{x} if needed)
{big} -> application, database, payload
{big}-{sub} -> {big} (+ application, database, payload)
{big}-{aggregator} -> {big}, {big}-{sub-1}, {big}-{sub-2}
integration-{x} -> application (at most)
```

1. Never allow circular dependencies.
2. `application` must never depend on `security` or business modules.
3. Business modules should not depend on each other directly; use shared interfaces/contracts in `application` or `{big}`.
