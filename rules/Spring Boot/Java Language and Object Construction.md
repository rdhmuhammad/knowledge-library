---
title: Java Language Baseline and Object Construction Standards
tags: rules, backend, java, spring-boot, lombok, object-construction, clean-code
when: writing Java classes, DTOs, entity constructors, object instantiation, or using Lombok
---

# Java Language Baseline and Object Construction Standards

Language constraints, Lombok usage policies, and explicit object construction standards for Spring Boot applications.

## 1. Java Version Baseline (Java 11 vs 17+)

When targeting a Java 11 project baseline, **JANGAN** use features introduced in later Java versions unless explicitly configured in `build.gradle`:

| Prohibited in Java 11 | Permitted Alternative in Java 11 |
|---|---|
| `record` | Lombok `@Data` / `@Value` / explicit constructor |
| Switch expressions / arrows (`case X ->`) | Classic `switch` or `if/else` |
| `Stream.toList()` | `.collect(Collectors.toList())` |
| Text blocks `"""` | Standard string literals; multi-line SQL in `.sql` files (`build-sql.gradle`) |
| Pattern matching `instanceof` (`o instanceof Foo f`) | Explicit type cast (`Foo f = (Foo) o;`) |

Projects targeting Java 17+ may utilize modern features where appropriate.

## 2. Lombok Annotations Usage

1. **DTOs / Request / Response Payloads**: Annotate with `@Data @NoArgsConstructor` (and `@AllArgsConstructor` when fields <= 3).
2. **JANGAN** use `@Builder` on DTOs, responses, requests, or database entities (see §3).
3. **Logging**: Annotate classes with `@Slf4j` and use parameterized log calls.
4. **JANGAN** use `@Data` on JPA entities with bidirectional relationships (to prevent recursive `equals()` and `hashCode()` stack overflows); use `@Getter` and `@Setter` instead.

## 3. Object Construction Rules & `@Builder` Restrictions

Code must communicate intent, not construction mechanics. Prioritize readability, explicitness, and maintainability over design pattern complexity.

| Scenario | Preferred Construction Pattern |
|---|---|
| **Standard DTO / Response / Request** | `@Data @NoArgsConstructor`: `new X()` followed by explicit setters |
| **Small Value Object (fields <= 3)** | Direct constructor call (`new Money(amount, currency)`) |
| **Object requiring validation upon creation** | Static factory method (`X.of(...)`, `X.fromEntity(...)`) |
| **System configuration class with many optional fields** | **PERMITTED** `@Builder` (e.g. HTTP client, cache config) |

### Explicit Calculation Before Construction
1. **JANGAN** mix business calculations, repository calls, or long stream transformations inside object builders or constructors:
   ```java
   // ❌ Bad: Complex logic entangled inside chained builder calls
   return OrderSummaryResponse.builder()
           .total(rows.size())
           .read(rows.stream().filter(r -> r.getReadAt() != null).count())
           .employees(rows.stream().map(r -> EmployeeResponse.builder().name(r.getName()).build()).collect(Collectors.toList()))
           .build();
   ```
   ```java
   // ✅ Good: Compute values into descriptive local variables, then instantiate
   long total = rows.size();
   long readCount = countReadOrders(rows);
   List<EmployeeResponse> employees = toEmployeeResponses(rows);

   OrderSummaryResponse response = new OrderSummaryResponse();
   response.setTotal(total);
   response.setRead(readCount);
   response.setEmployees(employees);
   return response;
   ```
2. Existing modules already utilizing `@Builder` should not be rewritten simply for style; maintain module consistency, but apply explicit construction to new modules and code.

## 4. Null Safety, `Optional`, and Types

1. **WAJIB** query methods returning nullable results return `Optional<T>`, unpacked using:
   `.orElseThrow(() -> new DataNotFoundException("Resource tidak ditemukan"))`.
2. **JANGAN** call `Optional.get()` without checking `isPresent()`.
3. **JANGAN** use `Optional` as class fields, method parameters, or collection elements.
4. **WAJIB** return empty collections (`Collections.emptyList()`, `Collections.emptyMap()`) rather than `null`.
5. **WAJIB** monetary amounts, percentages, and financial calculations must use `BigDecimal` with explicit scale and rounding mode, **NEVER** `double` or `float`.
6. **WAJIB** temporal data must use `java.time` (`LocalDate`, `LocalDateTime`, `YearMonth`, `ZoneId`). Legacy `java.util.Date` is reserved solely for backward-compatible audit column definitions.
7. **WAJIB** manage streams, files, and database connections using `try-with-resources`.
