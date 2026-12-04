---
title: Go Email Brevo SMTP Integration
tags: configs, backend, golang, email, smtp, brevo, sendinblue, templates
when: configuring Brevo/SendInBlue SMTP email delivery or HTML email templates in Go
---

# Go Email Brevo SMTP Integration

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), transactional email delivery is implemented in `pkg/mailing/send-in-blu.go` and `pkg/mailing/dto.go`, with HTML template rendering in `shared/base/port.go`.

## Environment Variables

Observed in `iam_module/internal/core/usecase/registration/usecase.go`:

| Variable | Example | Purpose |
| --- | --- | --- |
| `SMPT_SERVER_HOST` | `smtp-relay.brevo.com` | SMTP server hostname (note exact `SMPT_` spelling in codebase) |
| `SMPT_SERVER_PORT` | `587` | SMTP server port |
| `SUPPORT_EMAIL` | — | SMTP auth username and `From` sender address |
| `SUPPORT_EMAIL_PASS` | — | SMTP auth password / Brevo SMTP key |
| `FRONT_END_HOST` | — | Base URL prepended to verification links (`/register/verifikasi/<userID>`) |
| `EMAIL_VERIFICATION_OFF` | `true` | Boolean flag (`CheckFlag`); skips email verification when `true` |
| `EXPARATION_OTP_TIME` | `5` | OTP Redis TTL in minutes (note exact `EXPARATION_` spelling in codebase) |

## SMTP Delivery (`pkg/mailing/`)

`mailing.SendInBlue.NativeSendEmail(payload mailing.NativeSendEmailPayload) error` uses Go standard library `net/smtp`:

- Authenticates via `smtp.PlainAuth("", payload.Username, payload.Password, payload.Host)`.
- Formats `From`, `To`, `Subject`, `MIME-version: 1.0;`, and `Content-Type: text/html; charset="UTF-8"` headers before `payload.HtmlBody`.
- Sends via `smtp.SendMail(payload.Host+":"+payload.Port, auth, payload.Username, []string{payload.SendTo}, []byte(messageBody))`.

## HTML Email Templates (`shared/base/port.go`)

`base.Port` provides `GenerateEmailBodyVerifyOTP(ctx context.Context, payload payload.EmailBodyVerifyOTPPayload) (string, error)` using Go `html/template`:

- Parses `./resource/mailing/verification-email.html` via `template.Must(template.ParseFiles(htmlPath))`.
- Executes the template with `payload.EmailBodyVerifyOTPPayload`.

> [!note]
> **Status in `base-be-golang`**: The `resource/mailing/` directory (including `verification-email.html`) and a `GenerateEmailBodyChangePassword` helper are not currently present in `https://github.com/rdhmuhammad/base-be-golang`. Supply `./resource/mailing/verification-email.html` in the runtime working directory before calling `GenerateEmailBodyVerifyOTP` (otherwise `template.Must` panics).

## Notes & Caveats

Observed in `base-be-golang/pkg/mailing/`:

- `NativeSendEmailPayload.Port` (`pkg/mailing/dto.go:5`) uses JSON tag `` `json:"base"` `` instead of `"port"`.
- `SendInBlue.NativeSendEmail` (`pkg/mailing/send-in-blu.go:20, 28-29`) formats `From:  <%s>\n` with LF instead of CRLF and omits a blank `\r\n\r\n` separator between `Content-Type: text/html; charset="UTF-8"\r\n` and `payload.HtmlBody`, while passing `Subject` and `SendTo` unescaped.
