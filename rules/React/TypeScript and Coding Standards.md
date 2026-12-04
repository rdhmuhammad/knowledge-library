---
title: React and TypeScript Coding Standards
tags: rules, frontend, typescript, javascript, eslint, prettier
when: writing JavaScript or TypeScript code in React/Next.js web applications
---

# React and TypeScript Coding Standards

Language, linting, formatting, and typing rules for web frontend development.

## Mandatory Rules

### 1. Formatting & Tooling
1. **WAJIB** adhere to project Prettier and ESLint configurations (`.prettierrc.js`, `.eslintrc.js`).
   - Baseline: No semicolons, single quotes, `arrowParens: 'avoid'`, max line length 120.
2. **WAJIB** match indentation of modified files; **JANGAN** reformat entire unrelated files.
3. **WAJIB** remove unused imports, dead variables, and leftover debugging statements (`console.log`, `debugger`). `console.error` is reserved for unexpected exceptions also displayed to users.

### 2. JavaScript / ECMAScript Language Rules
1. **WAJIB** use ES modules (`import` / `export`). Use `const` by default; use `let` only when reassigned. **JANGAN** use `var`.
2. Component definitions and helpers must use arrow functions. React components are functions, never ES6 classes.
3. **SEBAIKNYA** use optional chaining (`?.`) and nullish coalescing (`??`) instead of logical `&&` chains:
   ```js
   // ✅ Clean and safe
   const label = row?.customer?.name ?? '-'
   ```
4. Static metadata (options, default dropdown items, table config) should be declared as constants at top of file.
5. All promises must be handled (`async/await` with `try/catch` or `.catch()`).

### 3. TypeScript Rules
1. New projects **SEBAIKNYA** use TypeScript. Existing JavaScript projects must not be migrated wholesale without stakeholder decision.
2. **WAJIB** configure `strict: true` in `tsconfig.json`.
3. **WAJIB** `tsc --noEmit` must pass without errors.
4. **JANGAN** use `any`. Use `unknown` for unstructured inputs, then narrow with type guards.
5. **WAJIB** API response envelopes must be defined once and reused across all typings:
   ```ts
   export type ApiResponse<T> = {
     code: number
     message: string
     result: T
   }

   export type Page<T> = {
     values: T[]
     element_total: number
     page: number
     page_total: number
     first: boolean
     last: boolean
     empty: boolean
   }
   ```
6. Preserve API field names (`snake_case`) in data types.
7. Use `type` for data shapes and union types; use `interface` when extending contracts.
8. **SEBAIKNYA** use union string literals instead of TypeScript `enum`:
   ```ts
   export type OrderStatus = 'PENDING' | 'APPROVED' | 'REJECTED' | 'CANCELLED'
   ```
9. **JANGAN** use the non-null assertion operator `!` unless accompanied by an explanatory code comment.
10. **JANGAN** use `// @ts-ignore`. If strictly necessary, use `// @ts-expect-error` with an explicit reason.

## Checklist

- [ ] ESLint / Prettier rules respected without whole-file reformatting.
- [ ] No `var`, no direct state mutation, no unhandled promises.
- [ ] No `any` types; `tsc --noEmit` passes.
- [ ] `ApiResponse<T>` and `Page<T>` types reused.
- [ ] String literal unions preferred over `enum`.
- [ ] No `console.log` left in production code.
