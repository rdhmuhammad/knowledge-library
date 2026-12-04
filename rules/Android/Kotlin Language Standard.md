---
title: Kotlin Multiplatform Language Standards
tags: rules, mobile, kotlin, kmp, coroutines, null-safety, stateflow
when: writing or reviewing Kotlin code in Android or Kotlin Multiplatform projects
---

# Kotlin Multiplatform Language Standards

Language syntax, safety, concurrency, and formatting rules for Kotlin Multiplatform (Android & iOS).

## 1. Multiplatform Constraints

1. **WAJIB** code in `commonMain` must only reference Kotlin standard library and multiplatform dependencies (coroutines, kotlinx.serialization, kotlinx-datetime, Ktor, Koin, Compose Multiplatform).
2. **JANGAN** import `java.*`, `javax.*`, or `android.*` packages inside `commonMain`.
3. **WAJIB** platform-specific capabilities (biometrics, camera, filesystem, secure storage) must be routed through `expect`/`actual` declarations or interfaces with platform implementations in `androidMain` and `iosMain`.
4. **WAJIB** any change to `commonMain` must compile cleanly on both Android and iOS targets.

## 2. Null Safety Rules

1. **JANGAN** use the not-null assertion operator `!!`.
   - Prefer safe call `?.`, Elvis operator `?:`, `requireNotNull(x) { "Message" }`, early return, or local `val` bindings for smart casting:
   ```kotlin
   // ✅ Safe unwrapping
   val name = user?.fullName ?: return
   ```
2. **WAJIB** all server responses must be treated as potentially nullable; provide safe fallbacks in mappers (`obj.str("name").orEmpty()`).
3. `lateinit` is permitted ONLY for dependency-injected properties that are guaranteed to be initialized before access.

## 3. Data Modeling and State Management

1. **WAJIB** screen states must be modeled as immutable `data class XxxState(...)` with default values, updated via `_state.update { it.copy(...) }`.
2. **WAJIB** expose state as read-only `StateFlow`:
   ```kotlin
   private val _state = MutableStateFlow(LeaveState())
   val state: StateFlow<LeaveState> = _state.asStateFlow()
   ```
3. Finite status options must use `enum class`. Success/failure results must use sealed classes (`AppResult`, `AppError`).
4. Type-safe navigation routes must be `@Serializable data object` or `data class`.

## 4. Coroutines and Concurrency

1. **WAJIB** ViewModels launch coroutines within ViewModel scope (`viewModelScope.launch` or base ViewModel `launch`). **JANGAN** use `GlobalScope`.
2. **WAJIB** I/O, database, and network calls must be `suspend` functions executing on `Dispatchers.IO`. CPU-heavy operations must switch to `withContext(Dispatchers.Default)`.
3. **JANGAN** call `runBlocking` in application code.

## 5. Style and Conventions

1. Formatting follows `kotlin.code.style=official` with 4-space indentation.
2. Short functions may use expression body syntax: `fun total() = items.sumOf { it.price }`.
3. **SEBAIKNYA** use named arguments for boolean flags and functions with multiple parameters of the same type: `Screen(onBack = ..., onSave = ...)`.
4. Multiple small related classes/composables for a single feature may reside in a single file (e.g. `LeaveViewModels.kt`, `LeaveScreens.kt`).
5. **WAJIB** UI strings must come from Compose string resources (`values/strings.xml` and `values-en/strings.xml`), never hard-coded string literals.
