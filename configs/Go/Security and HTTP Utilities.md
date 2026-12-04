---
title: Go Security, Auth, Validation, and Clock Utilities
tags: configs, backend, golang, security, jwt, crypto, cors, validator, idempotency, clock
when: configuring cryptography (davinci), JWT auth middleware, CORS, request validation, idempotency, or timezone clock utilities in Go
---

# Go Security, Auth, Validation, and Clock Utilities

Reference implementation: [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang).

## Cryptography & Token Generation (`pkg/davinci/davinci.go`)

`davinci.Engine` (`davinci.DefaultDavinci()`) provides encryption, hashing, OTP, and code generation:

- **Password Encryption (AES-GCM + scrypt)**:
  - `EncryptMessage(key, data []byte)` / `DecryptMessage(key []byte, hexCipher string)` derive a 32-byte AES key via `scrypt.Key(password, salt, 32768, 8, 1, 32)` with a random 32-byte salt appended to the hex-encoded output.
  - Note: `DecryptMessage` (lines 250, 270) slices without minimum-length guards.
- **Bcrypt**: `HashAndSalt(pwd)` (`bcrypt.DefaultCost`) and `ComparePassword(hashedPwd, pwd)`.
- **HOTP (RFC 4226)**: `GenerateOTPCode(secret, counter)` decodes Base32 `secret` and computes a 6-digit HMAC-SHA1 OTP.
- **HMAC & Reference Keys**:
  - `GenerateHash(secretKey, uniqueID)` — HMAC-SHA256 truncated to 17 bytes (34 hex chars), used for `auth_code` / `userReference`.
  - `GenerateUniqueKey` / `GenerateUniqueKeyWithPredicate` — lowercase `[a-z0-9]` HMAC-SHA256 key with collision callback (note: `GenerateUniqueKeyWithPredicate` recurses without a retry cap, and `VerifyReferenceNumber` calls time-seeded `GenerateUniqueKey`).
  - `GenerateHashValue(secretKey, uniqueID, bitLen)` — HMAC-SHA3-224 over Base32 key (slices `hmacBytes[:bitLen]` without bounds checks).
- **Transaction Codes**: `GenerateCodeTRX()` (`TRX-<6chars>-<unixNanoHex>`).

## JWT & Auth Middleware (`iam_module/pkg/middleware/session.go` & `shared/base/iam_module.go`)

| Variable | Default / Example | Purpose |
| --- | --- | --- |
| `SECRET` | — | HS256 JWT signing & verification secret |
| `EXPIRED_TOKEN_JWT` | — | JWT expiration and Redis login session TTL (`time.Hour * EXPIRED_TOKEN_JWT`) |
| `IAM_MODULE_OFF` | `false` | If `true`, `base.NewAuth` swaps in no-op `EmptyAuth` |

`Auth.Validate()` (`iam_module/pkg/middleware/session.go`) parses HS256 Bearer tokens, verifies expiry against UTC, loads session data (`LOGIN_KEY_<authCode>`), and sets `AuthCodeContext` (`"authCode"` on Gin context and `context.WithValue(olCtx, AuthCodeContext, userDataStruct)` on `request.Context()`).

## Gin Middleware Utilities (`pkg/middleware/`)

- **CORS (`pkg/middleware/cors.go` — `AllowCORS()`)**:
  - Sets `Access-Control-Allow-Origin: *`, `Access-Control-Allow-Credentials: true`, `Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS` (aborting `OPTIONS` with `204`), and `Access-Control-Allow-Headers: Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With, X-Menu-Slug, X-Origin-Path, X-Request-Id`.
  - Note: Browsers reject `Access-Control-Allow-Origin: *` combined with `Access-Control-Allow-Credentials: true` for credentialed browser requests; echo the `Origin` header when credentials are needed.
- **Validation (`pkg/middleware/validator.go` — `NewEnigma()`)**:
  - Uses `go-playground/validator/v10` with `json` tag field names.
  - Registers custom tags: `enum` (`validateEnumValue`) and `monthyearformat` (`validateMonthYearFormat`, `mm-yyyy` in `custome-validation.go`), plus Indonesian overrides in `OverrideTranslation` (`custom-translation-validator.go`).
  - `BindAndValidate(c, payload)` handles both `multipart/form-data` and standard Gin binding; `BindQueryToFilterAndValidate(c, payload)` binds path/query params via `bindQuery` struct tags (`reqPlace`, `reqName`, `dataType`, `format`, `notNull`, `regex`, `dive`, `ignore`).
- **Idempotency (`pkg/middleware/idempotent.go` — `NewIdempotent()`)**:
  - `Idempotent(name string, lockTime time.Duration)` hashes the request body with SHA-256, stores an in-memory lock in `sync.Map` keyed by `<name>:<clientIP>:<sha256(body)>` for `lockTime` (empty bodies pass through), and returns `409 Conflict` if already locked.

## Outbound HTTP Client (`pkg/inetproto/`)

Split into its own modular snippet: see [Outbound HTTP Client and Fluent Builder (pkg-inetproto)](../../snippets/Go/Outbound%20HTTP%20Client%20and%20Fluent%20Builder%20(pkg-inetproto).md).

## Timezone Clock Utilities (`pkg/clock/time.go`, `pkg/time/time.go`)

- **`pkg/clock/time.go` (`CLOCK`)**: Reads `ctx.Value(payload.AuthCodeContext).(payload.UserData)` for `Tz` in `GetTimezoneFromContext`, provides `Now`, `NowUTC`, `NowUnix`, `ParseWithTzFromCtx`, `GetTimeZoneByName`, and currently panics in `SetTimezoneToContext` (`panic("implement me")`, line 17).
- **`pkg/time/time.go` (`Clock` interface / `clock`)**: Uses `var CtxKeyTimezone = "time.location"`, implements `SetTimezoneToContext(ctx, val)` (note: ignores `time.LoadLocation` error and dereferences `*tz` at lines 33–34), and omits `NowUTC()`.
