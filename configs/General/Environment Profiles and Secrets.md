---
title: Environment Profiles and Secrets Management
tags: configs, devops, environment, profiles, security, secrets, spring-boot, nextjs, android
when: configuring environment profiles, secrets, credentials, or multi-environment deployment
---

# Environment Profiles and Secrets Management

Standard three-tier environment configuration (`local`, `dev`, `prod`), configuration precedence, secret safety, and stack-specific profile mechanics.

## 1. The Three Canonical Environments

| Profile | Target Environment | Purpose | Database & Data Source |
|---|---|---|---|
| `local` | Developer workstation | Coding, debugging, testing features | Local DB (Docker or local instance) with seed/dummy data |
| `dev` | Shared development server | Team integration, QA verification, stakeholder demo | Dev server DB with test data (anonymized, never raw production copies) |
| `prod` | Production server | Real end users and live operations | Production DB |

1. **WAJIB** use exactly `local`, `dev`, and `prod` across all stacks (Spring profiles, Next.js env files, Android build flavors, deployment scripts). **JANGAN** invent alternative aliases (`development`, `production`, `staging`, `server`).
2. **WAJIB** the `test` profile is reserved solely for automated unit and integration tests, never for shared server environments.
3. **WAJIB** default fallback profile when unspecified must be `local`. Servers must explicitly declare `SPRING_PROFILES_ACTIVE=dev` or `prod`.
4. **WAJIB** environment differences must be driven strictly by configuration files and environment variables, **NEVER** by hardcoded conditional statements in business code (`if (profile.equals("prod"))`).

## 2. Environment Behavior Matrix

| Aspect | `local` | `dev` | `prod` |
|---|---|---|---|
| **Secret Requirements** | Defaults allowed in config files | Must be injected via server env | Strict server env injection; must be cryptographically strong |
| **Startup Secret Validation** | Optional | Fails startup if missing | Fails startup if missing or weak (e.g. JWT secret < 32 chars) |
| **Project Package Log Level** | `DEBUG` | `DEBUG` | `INFO` |
| **SQL / HTTP Body Logging** | Allowed | Allowed (excluding PII) | **STRICTLY PROHIBITED** |
| **Flyway Dummy Data (`db/dummy`)**| Enabled | Enabled if configured | **STRICTLY PROHIBITED** |
| **Flyway `out-of-order`** | Permitted | Permitted | **STRICTLY PROHIBITED** |
| **Actuator & Swagger UI** | Publicly accessible | Behind internal auth/VPN | Disabled or restricted to `/health` |
| **Client Error Detail** | Stack trace permitted | User-friendly message; trace in log | User-friendly message; trace in log |
| **Scheduled Jobs (`app.scheduler`)**| Disabled by default (manual toggle)| Enabled | Enabled |
| **External APIs (Mail, SMS, Pay)** | Mock / Sandbox | Sandbox | Live Production APIs |
| **UI Environment Watermark** | "LOCAL" badge | "DEV" badge / banner | No badge |

## 3. Configuration Precedence & Secret Hygiene

1. **WAJIB** property resolution priority:
   `Server Environment Variables > Active Profile Config File > Default Configuration File`
2. **WAJIB** production and development must utilize completely different credentials (database passwords, JWT secret keys, encryption keys, external API tokens). **JANGAN** reuse production secrets in development.
3. **WAJIB** files containing actual secret values (`.env`, `.env.local`, `.env.dev`, `.env.prod`, `local.properties`) must be listed in `.gitignore`. Commit only template examples (`.env.example`).
4. **WAJIB** project `README.md` must maintain an environment variable registry table detailing key names, descriptions, mandatory profiles, and sanitized non-secret examples.

## 4. Stack-Specific Implementation

### Spring Boot
1. Location: `{project}-main/src/main/resources/`: `application.yaml`, `application-local.yaml`, `application-dev.yaml`, `application-prod.yaml`, `logback-spring.xml`.
2. `application.yaml` declares `spring.profiles.default: local`. Server runtime sets `SPRING_PROFILES_ACTIVE=dev|prod`.
3. Application JARs should exclude production configuration files during build; server profiles are mounted externally via `spring.config.location`.
4. Validate secrets on startup using `@Validated @ConfigurationProperties`.

### Next.js
1. Environment files: `.env.example` (committed), `.env.local` (workstation), `.env.dev` / `.env.prod` (server/CI, git-ignored).
2. Set `NEXT_PUBLIC_APP_ENV=local|dev|prod` for client-side watermarks; do not use `NODE_ENV` as an environment indicator (`next build` is always `production`).
3. Note that `NEXT_PUBLIC_*` variables are inlined at build time: `build:dev` and `build:prod` must be compiled separately against their respective env files.
4. **JANGAN** expose secrets in `NEXT_PUBLIC_*` variables.

### Android / Kotlin Multiplatform
1. Declare product flavors: `local`, `dev`, `prod` with `applicationIdSuffix` (`.local`, `.dev`, and none for prod) so all three can reside side-by-side on test devices.
2. Base API URLs configured per flavor in `gradle.properties` (`API_URL_LOCAL`, `API_URL_DEV`, `API_URL_PROD`), with local emulator pointing to `http://10.0.2.2:<port>`.
3. Cleartext HTTP permitted only in `local` flavor; `dev` and `prod` enforce HTTPS.
4. HTTP request/response body logging enabled only in `local` and `dev` debug builds; production releases strip logs and apply R8 obfuscation.
