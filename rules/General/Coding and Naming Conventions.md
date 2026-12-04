---
title: Cross-Stack Coding and Naming Conventions
tags: rules, clean-code, conventions, naming, i18n, comments
when: naming classes, variables, database columns, API fields, or formatting code across stacks
---

# Cross-Stack Coding and Naming Conventions

Standard naming, language, commenting, and file structure rules across all stacks (Spring Boot, Kotlin/Android, Next.js/React).

## 1. Respect Surrounding Code Style

1. **WAJIB** inspect 1 to 2 existing files in the same module before writing new code. Mirror their naming, style conventions, comment density, and idioms.
2. **JANGAN** reformat or alter the style of untouched lines or unrelated files.
3. Large-scale stylistic changes (mass renames, altering injection styles, reformatting entire modules) must be performed as dedicated tasks, never mixed into functional changes.

## 2. Naming Standards Matrix

| Target Element | Naming Convention | Example |
|---|---|---|
| **Database Table & Column** | English, `snake_case`, module prefix | `hr_employee`, `sys_config` |
| **JSON API Field** | English, `snake_case` | `employee_id`, `effective_date` |
| **Class & Interface** | English, `PascalCase`, role suffix | `OrderService`, `OrderResponse`, `OrderQueryRepository` |
| **Method & Function** | English, `camelCase`, action verb prefix | `approve()`, `findActive()`, `calculateTotal()` |
| **Constant** | English, `UPPER_SNAKE_CASE` | `STATUS_APPROVED`, `MAX_RETRY_COUNT` |
| **Configuration Key** | Uppercase `MODULE_NAME` | `ATT_FACE_ENABLED`, `JWT_SECRET` |
| **Menu & API Permission** | Lowercase `snake_case` menu name | `report_attendance`, `master_company` |
| **Web Route / URL Path** | Lowercase `kebab-case` | `/master/company`, `/hr/leave-policy` |
| **Gradle / Monorepo Module** | `{project}-{role}` / `:feature:{name}` | `shop-api-order`, `:feature:leave` |

1. **WAJIB** names must reveal intent, not data types (use `approvedOrders`, not `list2`).
2. **SEBAIKNYA** use abbreviations only when standard in the domain (e.g. `hr`, `kpi`, `dto`, `sla`).
3. **JANGAN** use conflicting names for identical business concepts across API, web, and mobile layers.

## 3. Natural Language Rules

1. **WAJIB** user-facing messages (exceptions, validations, error toasts, alerts, and system dialogs) must be written in the product's primary language (default: Indonesian).
2. **WAJIB** all source code identifiers (classes, methods, variables), comments, and database schemas must be in English.
3. **WAJIB** UI text labels must use the project's i18n framework (mobile: Compose string resources; web: i18n helper + JSON files). **JANGAN** hard-code UI text strings if the project supports internationalization.
4. Inline comments must match the language of the surrounding file being modified.

## 4. Commenting Standards

1. **WAJIB** comments explain **WHY** a decision was made and document business rules, not paraphrase the code mechanics.
2. **SEBAIKNYA** provide a single-line Javadoc / KDoc comment on key classes, endpoints, and screens: summarize the feature, required permission, and core rules.
3. Cite external regulations, policy numbers, or contract clauses when code implements legal or compliance rules.
4. **JANGAN** leave commented-out code in source files; rely on Git history.
5. Use `TODO(<topic>)` only for work that is deliberately deferred, and mention it in completion reports.

## 5. File Structure and Imports

1. Java: One public class per file. Kotlin / JS: Multiple small related classes or components serving a single feature may reside in the same file.
2. Member ordering within classes: Constants -> Dependencies / Fields -> Public Methods -> Private Methods.
3. **JANGAN** use wildcard imports (`import java.util.*`) or leave unused imports.
4. **JANGAN** edit auto-generated files (marked "Generated"); modify the source generator or extend via partials/subclasses.
