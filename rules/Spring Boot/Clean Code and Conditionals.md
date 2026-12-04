---
title: Spring Boot Clean Code and Conditional Logic Rules
tags: rules, backend, clean-code, conditionals, java
when: writing Java methods, complex conditions, guard clauses, or refactoring logic
---

# Spring Boot Clean Code and Conditional Logic Rules

Standards for writing readable, maintainable, debuggable, and testable code.

## Mandatory Rules

### 1. Conditionals & Expressions
1. **JANGAN** invoke repositories, services, external APIs, complex calculations, or multi-operator chains (`&&`, `||`) directly inside an `if (...)` statement.
   - Store the outcome in a descriptive boolean variable first, then evaluate the variable in `if`:
   ```java
   boolean isOrderFound = orderRepository.existsById(id);
   boolean isAmountAccepted = amount == 100;
   if (isOrderFound || isAmountAccepted) { ... }
   ```
2. **BOLEH** direct evaluation in `if` is allowed **ONLY** for single, primitive checks (no `&&` / `||`):
   - Null / empty checks: `Objects.isNull(order)`, `list.isEmpty()`, `StringUtils.isBlank(name)`.
   - Existing boolean getters: `order.isActive()`, `!user.isLocked()`.
   - Simple single comparisons: `stock > 0`, `Objects.equals(status, STATUS_PENDING)`.
3. **WAJIB** boolean variable names must be positive statements: prefixes `is`, `has`, `can`, `should`, or `<noun><state>` (e.g. `isOrderFound`, `hasStock`, `canCancel`, `amountAccepted`). Avoid negative names (`isNotActive`) to prevent double negatives like `!isNotActive`.
4. **JANGAN** nest `if` statements more than 1 level deep. Use **early returns / guard clauses**: check negative conditions upfront (`if (!condition)`), exit immediately (`return` or `throw`), and proceed linearly.
5. **WAJIB** preserve short-circuit evaluation: if subsequent conditions involve expensive operations (queries, remote calls), **JANGAN** compute all boolean variables upfront. Evaluate step-by-step with early returns:
   ```java
   // ✅ Short-circuit preserved
   boolean isOrderFound = orderRepository.existsById(id);
   if (isOrderFound) {
       return proceed();
   }
   boolean isCreditValid = creditService.isValidCredit(customerId); // Only executed if needed
   if (!isCreditValid) {
       throw new InvalidDataException("Kredit tidak valid");
   }
   ```
6. **JANGAN** add `else` after a branch that already executes `return`, `throw`, or `continue`.
7. **WAJIB** return boolean expressions directly: `return isValid;`, never `if (isValid) return true; else return false;`.
8. **WAJIB** use `switch` with an explicit `default` branch for more than two branches on the same value (status, type, enum).
9. **WAJIB** in loops, filter unwanted items using guard clauses with `continue` at the start of the loop body, rather than wrapping the entire body in an `if`.
10. **WAJIB** null-safe comparisons: `Objects.equals(a, b)` or put literal constants first (`"Y".equals(flag)`, `STATUS_PENDING.equals(status)`). Never invoke methods on potentially null variables (`flag.equals("Y")`).

### 2. Methods and Classes
1. **WAJIB** single responsibility principle: one method performs one task at a single level of abstraction.
2. **SEBAIKNYA** keep methods short (target < 40 lines).
3. **SEBAIKNYA** keep parameters ≤ 4. If more are needed, encapsulate into a request DTO.
4. **JANGAN** introduce hidden side effects in query methods (`get...`, `find...`, `is...` must not mutate state).
5. **JANGAN** use magic numbers or raw strings; use named constants (`public static final`), enums, or configuration keys.
6. **WAJIB** money and financial calculations must use `BigDecimal` with explicit scale and rounding mode, never `double` or `float`.
7. **WAJIB** date/time operations must use `java.time` (`LocalDate`, `LocalDateTime`, `ZoneId`).

## Checklist

- [ ] Complex conditionals extracted into descriptive boolean variables.
- [ ] No `if` nested more than 1 level deep; guard clauses used throughout.
- [ ] Expensive checks not precomputed before early returns.
- [ ] No `else` after `return` or `throw`.
- [ ] Null-safe comparisons used (`Objects.equals` or constant on left).
- [ ] `BigDecimal` used for financial math.
- [ ] No magic numbers or hardcoded status strings.
