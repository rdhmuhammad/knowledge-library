---
title: Application and API Security Standards
tags: rules, security, backend, multi-tenant, authentication, authorization, permissions
when: implementing, reviewing, or securing APIs, multi-tenant data, authorization, or file uploads
---

# Application and API Security Standards

Security baseline for backend REST APIs, multi-tenant isolation, data protection, and client security boundaries.

## 1. Authentication and Authorization (Backend API)

1. **WAJIB** all API endpoints require authentication tokens by default. Public endpoints (login, registration, verified webhooks) must be explicitly whitelisted and protected with rate limiting or cryptographic signature validation.
2. **WAJIB** admin / CMS endpoints must be guarded with explicit permission checks:
   - Spring Boot: `@RequiresPermission("<menu_permission>")`.
   - Permissions must be seeded via Flyway database migrations.
3. **WAJIB** distinguish token scopes: mobile client tokens (`/mobile/**`) must be rejected by administrative CMS endpoints, and vice versa.
4. **WAJIB** ownership verification in the service layer: verify that the authenticated user owns the target record (or is an authorized manager/approver). **JANGAN** trust `user_id` or `employee_id` from request bodies; extract identity strictly from the authenticated token context (`UserManifest`).
5. **WAJIB** token lifecycles: Access tokens must be short-lived (e.g. 60 minutes); refresh tokens must be single-use (rotated on each refresh). Rate-limit login attempts and enforce account lockouts after consecutive failed credentials.

## 2. Multi-Tenant Data Isolation

1. **WAJIB** all business tables must include a tenant isolation column (`company_id`).
2. **WAJIB** tenant scoping in data queries:
   - JPA / Hibernate queries must enforce tenant filters automatically.
   - Native SQL queries do not filter automatically: **WAJIB** explicitly include `AND company_id = :companyId` sourced from the active user's `UserManifest`, never from unverified request parameters.
3. Only authorized super-administrators (lacking tenant affiliation) may switch company contexts via request parameters.
4. **WAJIB** requests querying records belonging to another tenant must return **HTTP 404 Not Found**, never 403 Forbidden (to prevent tenant ID enumeration).

## 3. Input Validation and Query Protection

1. **WAJIB** validate all incoming payloads at the DTO layer (`@Valid`, `@Validated`, custom constraints for base64, timezones, and enum boundaries).
2. **WAJIB** parameterized SQL execution: use named parameters (`:id`, `?`). **JANGAN** concatenate user inputs directly into SQL strings. Whitelist allowed column names for dynamic table sorting.
3. **WAJIB** file upload safety: validate MIME type and size, generate secure randomized filenames on the server, store files in secure storage, and serve them via authorized endpoints.
4. **WAJIB** sanitize user input rendered into HTML, PDF, or email templates to prevent XSS and template injection.

## 4. Secret Hygiene and Data Encryption

1. **WAJIB** secrets (database credentials, JWT keys, symmetric encryption keys, storage access tokens, SSH deploy keys) must be injected strictly from environment variables. **JANGAN** commit secrets to git, log them, or document them in code.
2. **WAJIB** encrypt sensitive database columns at rest (e.g. JPA `@Convert(converter = AttributeEncryptor.class)` for salaries, identification numbers, and credentials).
3. **WAJIB** production startup verification: the application must refuse to boot if required production secrets are missing or weak.

## 5. Client Security Boundaries (Mobile and Web)

1. **Mobile**:
   - Store auth tokens exclusively in hardware-backed secure storage (EncryptedSharedPreferences / Keychain), never in plain SharedPreferences or logs.
   - Enforce HTTPS and certificate pinning for sensitive communication.
   - When facial recognition or document verification requires authenticity, capture images directly from the camera into memory, bypassing the file gallery.
   - Production releases must apply R8/ProGuard code obfuscation and strip debug URLs.
2. **Web**:
   - Logout must fully invalidate client and server session tokens.
   - Hiding menu items in UI based on user role is presentation only: backend endpoints must independently enforce security permissions.
   - **JANGAN** use `dangerouslySetInnerHTML` with user-supplied data.
