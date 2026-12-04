---
title: Android Compose and MVVM Coding Standards
tags: rules, mobile, android, kotlin, compose, mvvm, stateflow, koin
when: writing, modifying, or reviewing Android Compose screens, ViewModels, or mobile state flows
---

# Android Compose and MVVM Coding Standards

Design and implementation rules for Jetpack Compose UI, ViewModels, data flow, and dependency injection in Kotlin Multiplatform.

## 1. ViewModel Standards

1. **WAJIB** extend base ViewModel; expose state as a single immutable `StateFlow<XxxState>`. Actions must be public functions (`load()`, `submit()`, `retry()`).
2. **WAJIB** use cases results are handled via exhaustive pattern matching:
   ```kotlin
   when (result) {
       is AppResult.Success -> _state.update { it.copy(isLoading = false, data = result.data) }
       is AppResult.Failure -> _state.update { it.copy(isLoading = false, error = result.error) }
   }
   ```
3. **WAJIB** trigger dialogs, alerts, and snackbars via base ViewModel helper functions using string resource IDs; trigger post-action navigation via screen callbacks.
4. **JANGAN** store Android `Context`, `NavController`, or Composable functions inside a ViewModel.
5. **SEBAIKNYA** use shared base ViewModels for recurrent patterns (e.g. monthly lists, form draft persistence).

## 2. Jetpack Compose UI Standards

1. **WAJIB** Composable screens must accept navigation callbacks and default to `koinViewModel()`:
   ```kotlin
   @Composable
   fun LeaveScreen(
       onBack: () -> Unit,
       onNavigateDetail: (String) -> Unit,
       viewModel: LeaveViewModel = koinViewModel()
   )
   ```
2. **WAJIB** explicitly handle and render all UI states:
   - **Loading**: Skeleton or centered spinner matching screen layout.
   - **Error**: Inline error message with a "Retry" button.
   - **Empty**: Informative illustration and empty message.
   - **Content**: Normal populated data layout.
3. **WAJIB** use only design system tokens and shared components (scaffold, button, text field, picker, dialog, badge, spacing, shape, font). **JANGAN** hard-code hex colors or custom font sizes directly in feature screens.
4. **WAJIB** support both Dark and Light themes, and internationalization (default language + English):
   - Retrieve UI text via Compose string resources: `stringResource(Res.string.xxx)` (defined in `composeResources/values/strings.xml` and `values-en/strings.xml`).
   - Server-provided messages must be displayed verbatim.
5. **WAJIB** always provide a stable `key` for `LazyColumn` and `LazyRow` items (`key = { it.id }`). Sub-composables should be kept private within the same file.
6. **WAJIB** form input state must be maintained in the ViewModel so inputs survive screen rotation and process recreation.

## 3. Data & API Layer Standards

1. **WAJIB** API endpoint paths must be declared as constants in a single file (`Endpoints`).
2. **WAJIB** JSON to domain mapping belongs strictly in the data layer (inside the feature data package or `core:data` for shared data); map `snake_case` JSON keys with safe defaults for null values.
3. **WAJIB** repositories return `AppResult<T>`; HTTP error status codes are translated once centrally in `ApiClient`.
4. **WAJIB** auth tokens must be saved in secure storage (EncryptedSharedPreferences / Keychain); token refresh and session invalidation are managed by the session manager.
5. **WAJIB** local databases (Room / SQLDelight: entities, DAOs, migrations) reside exclusively in `core:database`, never in `core:data` or feature modules. Repositories consume DAOs; ViewModels and use cases must never touch database entities directly.

## 4. Koin Dependency Injection

1. Data layer: `single<XxxRepository> { XxxRepositoryImpl(get()) }`.
2. Domain layer: `factoryOf(::XxxUseCases)`.
3. Feature layer: `viewModelOf(::XxxViewModel)` or `viewModel { params -> XxxViewModel(params.get(), get()) }`.
4. **WAJIB** feature DI modules must be registered via the feature's `FeatureEntry`, never manually listed inside `composeApp`.
