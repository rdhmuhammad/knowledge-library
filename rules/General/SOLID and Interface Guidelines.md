---
title: SOLID Principles and Interface Design Guidelines
tags: rules, clean-code, solid, architecture, interfaces, yagni, refactoring
when: designing classes, interfaces, abstractions, design patterns, or refactoring code
---

# SOLID Principles and Interface Design Guidelines

Practical guidelines for evaluating class responsibilities, module boundaries, and interface abstractions without creating unnecessary boilerplate.

## 1. SOLID as an Evaluation Metric

SOLID principles serve as a yardstick to evaluate design quality, **NOT** as an excuse to fabricate arbitrary abstraction layers.

### S: Single Responsibility Principle (SRP)
1. **WAJIB** a class must have one, and only one, reason to change.
2. Concrete layer roles:
   - Controller: HTTP routing, parameter extraction, permission validation, response formatting.
   - Service: Business validation, workflow coordination, database transactions.
   - Repository: Data persistence and query execution.
   - Converter / Mapper: Data transformation between layers.
3. Separate core business logic from third-party vendor integrations (e.g. `FaceService` coordinates business attendance; `FaceRecognitionProvider` executes HTTP calls to the external engine).

### O: Open / Closed Principle (OCP)
1. **SEBAIKNYA** support new behavior by adding new classes rather than modifying existing `if`/`switch` blocks.
2. Standard patterns: Handler registries (new approval workflow = new handler class), pluggable providers (new payment method without touching existing service), strategy per type.

### L: Liskov Substitution Principle (LSP)
1. **WAJIB** subtypes must be substitutable for their base types without altering program correctness (identical error contracts, null guarantees, and side effects).
2. Example: All repository implementations return `AppResult` and do not throw unexpected runtime exceptions; platform `expect`/`actual` declarations exhibit identical semantics across Android and iOS.

### I: Interface Segregation Principle (ISP)
1. **WAJIB** clients should not be forced to depend on methods they do not use.
2. Prefer focused, cohesive interfaces (`OrderRepository`, `InvoiceRepository`) over bloated monolithic repository contracts (`ApiRepository`).

### D: Dependency Inversion Principle (DIP)
1. **WAJIB** high-level modules must depend on abstractions: domain defines port interfaces, data layer implements them; feature modules do not depend directly on data modules.
2. Cross-module communication between business domains must route through interfaces or DTO contracts defined in shared modules, not direct inter-module class imports.
3. External integrations (file storage, email, SMS, push notifications) reside in `integration-*` modules behind interface boundaries.

## 2. Anti-Overengineering Rules (The Limits of Abstraction)

1. **JANGAN** create an interface for a class that has only one implementation.
   - An interface is **PERMITTED ONLY** when:
     - There is (or immediately will be) more than one implementation (e.g. strategy, provider, mock).
     - It serves as a cross-module boundary port or external integration wrapper.
     - The target module already consistently follows the `XxxService` + `XxxServiceImpl` convention (maintain module consistency; do not mix styles within a single module).
   - A single service class with one implementation does NOT need an interface; unit tests can mock the concrete class directly with Mockito.
2. **JANGAN** introduce design patterns (Builder, Factory, Strategy, Registry) without a concrete problem that justifies them. When conducting code reviews, explicitly state why a pattern is required before proposing a refactoring.
3. **WAJIB** choose the simplest design that satisfies business requirements and architectural integrity.
