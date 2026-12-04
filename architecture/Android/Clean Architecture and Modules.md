---
title: Android and Kotlin Multiplatform Architecture
tags: architecture, mobile, android, kmp, kotlin, multiplatform, compose, clean-architecture
when: designing, structuring, or modularizing Android or Kotlin Multiplatform (KMP) mobile applications
---

# Android and Kotlin Multiplatform Architecture

Architecture and modularization patterns for mobile applications using Kotlin Multiplatform + Compose Multiplatform (targeting Android and iOS from shared code), Koin, Ktor, kotlinx.serialization, type-safe navigation-compose, and MVVM + Clean Architecture.

## 1. Module Hierarchy and Dependency Flow

```text
composeApp            Shell: Koin module registry, NavHost, bottom tabs, entry point Android (MainActivity) / iOS (MainViewController)
feature/<name>        Screen (Compose) + ViewModel + FeatureEntry (Koin module, nav graph, menu) + domain/data for the feature
core/domain           Domain models, repository interfaces (ports), shared use cases (session, employee)
core/network          ApiClient (Ktor), session + token management, HTTP error mapping; consumed by feature data layer
core/data             DTOs + mappers, shared repository implementations, small local key-value storage
core/database         Local database (entities, DAO / queries, migrations) if required by the application
core/designsystem     Theme (colors, spacing, shapes, typography), design tokens, shared UI components, shared string resources
core/ui               Base ViewModel and presentation helpers
core/navigation       Type-safe routes (@Serializable data objects/classes)
core/platform         Expect / actual implementations: camera, geolocation, push notifications, biometrics, file I/O
core/common           AppResult / AppError, pure utilities without platform dependencies
build-logic           Gradle convention plugins (kmp.library, kmp.compose, kmp.feature)
```

### Dependency Rules
1. **WAJIB** execution flow: `Screen -> ViewModel -> UseCase -> Repository (interface in domain) -> RepositoryImpl (in data) -> ApiClient`.
2. **WAJIB** feature modules depend ONLY on core modules: `core:common`, `core:domain`, `core:network`, `core:designsystem`, `core:ui`, `core:navigation`, and `core:platform` (enforced via `kmp.feature` convention plugin).
3. **JANGAN** feature modules depend on `core:data` or on other feature modules.
4. **JANGAN** leak framework dependencies (Ktor, JSON serializers, Compose) into `core:domain`.
5. **WAJIB** cross-feature navigation must occur solely through type-safe routes declared in `core:navigation`.
6. **WAJIB** package structure follows module path: `{baseApplicationId}.{modulePath}` (e.g., `feature/leave` -> `{base}.feature.leave`; hyphens translate to single package levels: `feature/leave-balance` -> `{base}.feature.leave.balance`).
7. **WAJIB** classes reside directly in the feature package if only one grouping exists; sub-packages (`model/`, `usecase/`, `repository/`, `detail/`, `form/`) are permitted only when managing multiple distinct domain concepts.

## 2. Removable Feature Module Pattern (Plug & Play)

Feature modules can be toggled on/off simply by commenting out their `include` statement in `settings.gradle.kts`.

1. **WAJIB** each feature module owns its domain and data layers:
   - `domain/`: feature models, repository interfaces, use cases.
   - `data/`: DTOs, mappers, `RepositoryImpl`, feature-specific API endpoints.
   - `core:domain` and `core:data` contain only shared concepts (user session, employee profile, `ApiClient`).
2. **WAJIB** features may depend directly on `core:network` to call their own endpoints, but **MUST NOT** depend on other feature modules.
3. **WAJIB** every feature module exposes a single `FeatureEntry` (providing its Koin DI module, navigation graph, and home/tab menu item) implemented inside the feature module.
4. **WAJIB** the active `FeatureEntry` registry is generated at build time by convention plugins from included `feature/*` modules (iOS cannot scan runtime classes); **JANGAN** maintain a manual registration list in `composeApp`.
5. **JANGAN** let hub screens (Home, TabContainer, CheckIn) import feature classes directly; hub screens only query `FeatureEntry` providers.
6. **WAJIB** verify builds without individual feature modules (Android build + iOS `commonMain` compile) before merging changes.

## 3. Adding a New Module Workflow

1. Create folder `feature/<name>` (apply plugin `kmp.feature`) or `core/<name>` (apply plugin `kmp.library`).
2. Add `include(":feature:<name>")` in `settings.gradle.kts`.
3. Package declaration follows naming rules (`{base}.feature.<name>`).
4. Declare UI string resources inside the module (`values/strings.xml` for default language, `values-en/strings.xml` for English).
5. Register route in `core:navigation`, and implement `FeatureEntry` (Koin module, nav graph, menu item) inside the feature module.
6. Declare dependencies strictly to required `core:*` modules.
