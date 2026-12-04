---
title: Go HTTP Client (.http) Test Case Rules
tags: rules, backend, go, testing, http-client, intellij, api-tests
when: creating or updating IntelliJ HTTP Client (.http) test files in resource/apidocs/tests/
---

# Go HTTP Client (.http) Test Case Rules

Standards for API test suites stored in `resource/apidocs/tests/{module}.http` using IntelliJ HTTP Client format for [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) services.

## Mandatory Rules

### 1. File Organization & Environment Variables
- **DO** create one `.http` file per module at `resource/apidocs/tests/{module}.http` (e.g., `auth.http`, `user-management.http`).
- **DO** reference shared variables from `resource/apidocs/tests/http-client.private.env.json` (`{{baseUrl}}`, `{{adminToken}}`, `{{userToken}}`) rather than hardcoding URLs or JWTs in requests.
- **DO** separate logical groups with `# ============================================================` / `### ======` headers and give each request a clear `### {Test Name}` title.
- **DO** use entity codes/references (e.g., `{{userCode}}`) in path and query parameters rather than numeric IDs.

### 2. Assertions, Captures, and Negative Cases
- **DO** prefer `>> {% ... %}` assertion blocks with concise `assert` statements over verbose `> {% client.test(...) %}` blocks.
- **DO** assert `assert response.status === 200` and response payload checks (`assert response.body.data !== undefined`) on happy flows.
- **DO** capture values from earlier responses for chained requests using `capture varName = response.body.data.field` inside `>> {% ... %}` (then reference as `{{varName}}`).
- **DO** include negative/error test cases asserting expected 4xx status codes (e.g., `400` for missing/invalid fields, `401` for unauthenticated/invalid token, `403` for unauthorized roles).
- **DON'T** leave `Content-Type: application/json` off `POST`/`PUT` JSON requests, and use `multipart/form-data; boundary=...` for file upload tests.

```http
### Step 1: Login — Happy Flow
POST {{baseUrl}}/api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "Password123!"
}

>> {%
  assert response.status === 200
  assert response.body.data !== undefined
  capture userToken = response.body.data.token
%}

### Step 2: Get User Detail — Happy Flow
GET {{baseUrl}}/api/v1/user-management/detail/{{userCode}}
Authorization: Bearer {{adminToken}}

>> {%
  assert response.status === 200
  assert response.body.data !== undefined
%}

### Login — Missing Password (expects 400)
POST {{baseUrl}}/api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com"
}

>> {%
  assert response.status === 400
%}
```

## Checklist

- [ ] Stored in `resource/apidocs/tests/{module}.http` using `{{baseUrl}}` and role token variables.
- [ ] Entity codes used instead of numeric IDs in paths and queries.
- [ ] Happy flows assert `200` and payload presence using `>> {% ... %}` blocks.
- [ ] Chained values use `capture varName = ...` and `{{varName}}`.
- [ ] Error scenarios included asserting `400` / `401` / `403` / `>= 400`.
