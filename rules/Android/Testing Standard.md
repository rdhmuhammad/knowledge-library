---
title: Android and KMP Testing Standards
tags: rules, mobile, android, kmp, testing, kotlin, compose-test, fake-repository
when: writing, modifying, or reviewing tests for Android or Kotlin Multiplatform applications
---

# Android and Kotlin Multiplatform Testing Standards

Unit testing and instrumented testing standards for Kotlin Multiplatform + Jetpack Compose applications, conforming to FIRST principles, AAA structure, and risk-based testing.

## 1. Test Policy

1. **WAJIB** write unit tests alongside every new or modified use case, ViewModel, and mapper.
2. **WAJIB** test execution rule: **Run tests only when explicitly instructed by the user**. Always report whether tests were run and the actual results.
3. **WAJIB** Android instrumented tests on physical devices or emulators must **NEVER** run without user consent (as they may clear app data `pm clear` or reinstall APKs).

## 2. Test Classification and Tools

| Type | Target | Location | Tools |
|---|---|---|---|
| **Unit Test** (`commonTest`) | Use cases, ViewModels, mapper/DTO, validation, business rules | `src/commonTest/kotlin` in the target module | `kotlin.test`, `kotlinx-coroutines-test` (`runTest`), Fake repository |
| **Platform Unit Test** | Platform `actual` logic (formatting, encryption, parsing) | `src/androidUnitTest` / `src/iosTest` | `kotlin.test` |
| **Instrumented Test** | User journeys: navigation, forms, permissions, local storage | `src/androidInstrumentedTest/kotlin` in `composeApp` or feature module | Compose UI test (`createAndroidComposeRule`), `androidx.test`, `GrantPermissionRule` |
| **iOS UI Test** (optional) | iOS-specific workflows | `iosApp/iosAppUITests` | XCUITest |

## 3. Unit Testing in `commonTest`

1. **WAJIB** use **Fake Repositories** (lightweight test-scoped classes implementing the domain repository interface) rather than mock HTTP servers or real network calls.
2. **WAJIB** test suspend code using `runTest`; **JANGAN** use `runBlocking` or real `delay()`.
3. **WAJIB** ViewModel testing: configure `Dispatchers.setMain(StandardTestDispatcher())` in `@BeforeTest` and `Dispatchers.resetMain()` in `@AfterTest`. Assert on final `StateFlow` state values using `advanceUntilIdle()`, not on intermediate emissions.
4. **WAJIB** control time and ID generation: inject Clock and ID generator abstractions via constructor; never call `Clock.System` or `UUID.randomUUID()` directly in production code.
5. **WAJIB** mapper/DTO testing: verify minimal JSON sample strings map correctly to domain models, including null fields and legacy key names.
6. **JANGAN** initialize Koin in unit tests; instantiate objects directly with fake dependencies.

## 4. Android Instrumented Testing

1. **WAJIB** run instrumented tests only upon user authorization.
2. **WAJIB** maintain deterministic data: override repositories with fakes via Koin (`loadKoinModules(module { single<XRepository> { Fake() } }, allowOverride = true)`) or connect to dev sandbox APIs with static test fixtures. **JANGAN** depend on real production credentials or data.
3. **WAJIB** locate UI elements via `testTag` (`Modifier.testTag("submit_button")`) or string resource text, never by screen coordinates or index.
4. Camera and location permissions must be granted via `GrantPermissionRule`; mock locations must use a test provider.
5. **WAJIB** test isolation: each test starts from a clean session state without depending on previous tests.
6. **JANGAN** use `Thread.sleep()`; wait via `waitUntil { ... }` or `waitForIdle()`.
7. **WAJIB** naming pattern: `shouldResultWhenCondition` (e.g. `shouldShowLeaveInHistoryWhenRequestIsSubmitted`).

## 5. Test Scenarios Matrix

| Scenario | Example (Mobile) |
|---|---|
| **Normal Success** | Valid draft submitted -> Repository called with sanitized payload, success UI state rendered |
| **Invalid Input** | Blank mandatory field / out of range -> `AppError.Validation` with field name, repository not invoked |
| **Data Not Found / Unauthorized** | Repository returns 404 / 403 -> Error state rendered with user-friendly retry / dialog |
| **Boundary Values** | Exact boundary (e.g., installments 1 and 24) and one step outside (0, 25) |
| **Business Rule Violation** | Modifying record owned by another user or in final status -> Rejected before server call |
| **Dependency Failure** | Repository returns Network/500 `Failure` -> Error state with retry; offline action queued |
| **Dismounted Feature** | Navigation link to an excluded feature is safely hidden or disabled |
