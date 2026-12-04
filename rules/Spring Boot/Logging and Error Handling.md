---
title: Spring Boot Logging and Centralized Error Handling Standards
tags: rules, backend, spring-boot, logging, error-handling, trace-id, slf4j
when: writing logs, handling errors, throwing exceptions, or configuring ControllerAdvisor
---

# Spring Boot Logging and Centralized Error Handling Standards

Error detection at origin, centralized normalization into standard envelopes, and actionable, non-leaking logging.

## Mandatory Rules

### 1. Logging Principles
1. **WAJIB** use Lombok `@Slf4j` (`log.debug`, `log.info`, `log.warn`, `log.error`). **JANGAN** use `System.out.println` or `e.printStackTrace()`.
2. **WAJIB** use SLF4J placeholders (`{}`), not string concatenation (`+`):
   ```java
   log.warn("Gagal menghubungkan gateway pembayaran {}: {}", provider, ex.getMessage());
   ```
3. Log levels:
   - `error`: Actionable failures requiring immediate operator attention (job crashed, data inconsistency). Always include the exception: `log.error("...", ex)`.
   - `warn`: Recovered/handled failures (external service failed and triggered fallback, unmapped config).
   - `info`: Infrequent significant events (app startup, scheduled job completed with item count).
   - `debug`: Detailed investigative logging for development and staging troubleshooting.
4. **WAJIB** log messages must include tracing context: data ID, tenant/company ID, and action name.
5. **WAJIB** log errors once at the handling boundary. Do not log an exception in a service and rethrow it to `ControllerAdvisor` to be logged a second time.
6. **JANGAN** log inside large loops; aggregate summary totals instead.

### 2. Request Tracing with MDC `traceId` and `X-Trace-Id`
1. **WAJIB** every request must carry a unique `traceId` in MDC.
   - For OpenTelemetry: extract from active span context (`Span.current().getSpanContext().getTraceId()`).
   - Without OpenTelemetry: generate a random `UUID.randomUUID().toString()`.
2. **WAJIB** configure a high-precedence filter (`TraceIdFilter`) that puts `traceId` into MDC, sets `response.setHeader("X-Trace-Id", traceId)`, and clears MDC in a `finally` block.
3. **WAJIB** log pattern in `logback-spring.xml` must include `[%X{traceId}]`.
4. Asynchronous tasks and `@Scheduled` background jobs must generate their own `traceId` in MDC and clear it in `finally`.

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TraceIdFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        try {
            String traceId = UUID.randomUUID().toString();
            MDC.put("traceId", traceId);
            response.setHeader("X-Trace-Id", traceId);
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

### 3. Masking & Sensitive Data Protection
**NEVER log:**
- Passwords, access tokens, refresh tokens, API keys, private keys, `Authorization` headers.
- Raw file bytes, Base64 strings, or uploaded document contents.
- Sensitive personal data (PII): identity numbers (NIK/SSN), bank accounts, salary details, full addresses, phone numbers. Use IDs or mask (`****1234`).
- Full request / response payloads in production environments.

### 4. Centralized Exception Handling (`ControllerAdvisor`)
1. **WAJIB** all negative outcomes are raised as domain exceptions from `{project}-application/exceptions/`.
2. **JANGAN** return `null` or craft custom error `ResponseEntity` instances directly in controllers.
3. **WAJIB** centralized `@RestControllerAdvice` (`ControllerAdvisor` in `{project}-main`) maps exceptions to HTTP status codes:

| Exception | HTTP Status | Use Case |
|---|---|---|
| `MethodArgumentNotValidException`, invalid JSON, parameter type mismatch | 400 Bad Request | Malformed input syntax (field details in `errors`) |
| Bad credentials, invalid/expired JWT | 401 Unauthorized | Authentication failure |
| `ForbiddenException`, `AccessDeniedException` | 403 Forbidden | User lacks permission for resource |
| `DataNotFoundException` | 404 Not Found | Record does not exist **or belongs to another tenant** |
| `DuplicateDataException`, `InvalidStatusException`, optimistic lock conflict | 409 Conflict | State or integrity conflict |
| `InvalidDataException` | 422 Unprocessable Entity | Business domain invariant violated |
| Unhandled exceptions | 500 Internal Server Error | System failure or bug |

4. **WAJIB** cross-tenant data requests must return **404 Not Found** (never 403) to prevent tenant enumeration.
5. **WAJIB** exception messages must be in the product's language and written for end-users. Technical stack traces belong in logs, not in user messages.
6. **JANGAN** write empty `catch (Exception e) {}` blocks. If catching an exception, provide fallback or rethrow wrapped.

## Checklist

- [ ] `@Slf4j` used with parameter placeholders `{}`.
- [ ] No `System.out.println` or leaked stack traces.
- [ ] `TraceIdFilter` populates MDC and sets `X-Trace-Id` response header.
- [ ] Logback pattern prints `[%X{traceId}]`.
- [ ] Secrets, tokens, and PII masked/excluded from logs.
- [ ] Exceptions inherit from `application` base exceptions and map to standardized HTTP statuses in `ControllerAdvisor`.
- [ ] Tenant access violations respond with 404.
