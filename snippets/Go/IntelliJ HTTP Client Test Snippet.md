---
title: IntelliJ HTTP Client Test Case Snippet
tags: snippets, testing, api, intellij, http-client
when: writing or updating API endpoint test cases in .http files under resource/apidocs/tests/
---

# IntelliJ HTTP Client Test Case Snippet

> **Status in `base-be-golang`**: `resource/apidocs/tests/` is an optional test-suite layout for [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (add `resource/apidocs/tests/{module}.http` when writing endpoint integration tests).

Standard `.http` test file structure for `resource/apidocs/tests/{module}.http` using shared environment variables and inline assertions.

## 1. Environment Variables (`http-client.private.env.json`)

```json
{
  "local": {
    "baseUrl": "http://localhost:8990",
    "adminToken": "<jwt-token>",
    "therapistToken": "<jwt-token>",
    "patientToken": "<jwt-token>"
  }
}
```

## 2. JSON Request, Capture, and Status Assertions

Use `### ======` headers to organize sections, `>> {% ... %}` for concise assertions, and `capture` to reuse response values across steps:

```http
### ============================================================
### 1. AUTH & TOKEN CAPTURE
### ============================================================

### Login User
POST {{baseUrl}}/api/v1/auth-user/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

>> {%
  assert response.status === 200
  assert response.body.data.token !== ""
  capture authToken = response.body.data.token
%}

### ============================================================
### 2. ENTITY ENDPOINTS (HAPPY & ERROR FLOWS)
### ============================================================

### Get Detail by Code — Happy Flow
GET {{baseUrl}}/api/v1/payment-management/PAY-xxxxxxxx
Authorization: Bearer {{adminToken}}

>> {%
  assert response.status === 200
  assert response.body.data !== undefined
%}

### Update Action — Missing Required Field (expects 400)
PUT {{baseUrl}}/api/v1/booking/BOOK-05F7J4/finish
Authorization: Bearer {{therapistToken}}
Content-Type: application/json

{
  "subjective": "Keluhan pasien",
  "objective": ""
}

>> {%
  assert response.status === 400
%}
```

## 3. Multipart File Upload with Variable Capture

```http
### Upload File (Multipart)
POST {{baseUrl}}/api/v1/booking/report/upload
Authorization: Bearer {{therapistToken}}
Content-Type: multipart/form-data; boundary=WebAppBoundary

--WebAppBoundary
Content-Disposition: form-data; name="file"; filename="inform-consent.pdf"
Content-Type: application/pdf

%PDF-1.4 sample informed consent
--WebAppBoundary--

>> {%
  assert response.status === 200
  assert response.body.data !== undefined
  assert response.body.data.url !== ""
  assert response.body.data.fullUrl !== ""
  capture consentName = response.body.data.name
  capture consentFullUrl = response.body.data.fullUrl
%}
```
