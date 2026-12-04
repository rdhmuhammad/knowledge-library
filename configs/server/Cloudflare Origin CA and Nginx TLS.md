---
title: Cloudflare Origin CA Certificate and Nginx TLS for Myfisio
tags: configs, server, ssl, tls, certificate, cloudflare, origin-ca, nginx, myfisio
when: issuing, installing, renewing, or troubleshooting HTTPS certificates between Cloudflare and the Myfisio VPS
---

# Cloudflare Origin CA and Nginx TLS

## Which certificate is presented where

Visitors see a **Cloudflare edge certificate**. Host Nginx presents a separate **Cloudflare Origin CA certificate** to Cloudflare. Origin CA is suitable for proxied DNS and Full (strict) mode; direct browser access to the VPS does not trust it. If proxying is disabled, use a publicly trusted certificate instead. Cloudflare says it does not send expiration notifications for Origin CA certificates, so track expiry separately.

On 23 November 2026, the production origin certificate covered `myfisio.id` and `*.myfisio.id` and had `notAfter=Nov 19 14:45:00 2041 GMT`. The wildcard covers one subdomain label (`api`, `monitoring`, `storage`, `www`) and the explicit apex covers `myfisio.id`. This is the requested 15-year **origin** certificate, not a 15-year browser-facing certificate.

## Paths and live installation

The current host Nginx sites and the repository workflow use:

| File | Purpose | Permission |
| --- | --- | --- |
| `/etc/ssl/certs/origin.pem` | Public Origin CA certificate | `0644` |
| `/etc/ssl/private/origin.key` | Matching private key | `0600`, root owned |

The user originally installed copies under `/etc/ssl/cloudflare/myfisio.id.cert` and `/etc/ssl/cloudflare/myfisio.id.key`; the deployment workflow expects the standard paths above. Do not paste, log, commit, or send the private key in troubleshooting output. The Nginx workflow accepts **both** `CLOUDFLARE_ORIGIN_CERT_B64` and `CLOUDFLARE_ORIGIN_KEY_B64` GitHub Environment secrets, or uses the already installed server files if both secrets are absent. It validates the certificate, expiry, hostname coverage, and key match before installing Nginx.

## Validation without printing the key

```bash
sudo openssl x509 -in /etc/ssl/certs/origin.pem -noout -issuer -dates -ext subjectAltName
sudo openssl x509 -in /etc/ssl/certs/origin.pem -noout -checkhost api.myfisio.id
sudo stat -c '%a %U:%G %n' /etc/ssl/private/origin.key
sudo nginx -t
echo | openssl s_client -connect 127.0.0.1:443 -servername api.myfisio.id 2>/dev/null | openssl x509 -noout -issuer -enddate
curl -I https://api.myfisio.id/api/v1/health/ready
```

For the key-pair check, compare hashes of **public keys** derived from the cert and private key; never print the private key itself. `openssl s_client` to localhost shows what origin Nginx serves for a particular SNI hostname. Public `curl` through Cloudflare validates the edge path. A `502` after valid TLS points to the upstream service, not necessarily the certificate.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Cloudflare 526 | Full (strict) cannot validate the origin certificate: confirm validity, SAN, pair, and active Nginx `ssl_certificate` path. |
| Browser certificate authority error on direct origin | Expected with Origin CA; use proxied DNS or a public CA for direct access. |
| Nginx fails to start/reload | Run `nginx -t`; check missing PEM files, key permissions, malformed PEM, and certificate/key mismatch. |
| Public site has valid HTTPS but returns 502 | Check `proxy_pass`, backend listener, container health, and Nginx error log. |
| Workflow creates duplicate HTTPS hosts | Compare `/etc/nginx/sites-enabled/` with `/etc/nginx/sites-available/phisiobook`; consolidate overlapping hostnames. |

The prior Let's Encrypt site paths were replaced on the four active host files on 2026-11-23; their config backups are in `/root/nginx-origin-backup-20261123`. That backup path is an observed rollback aid, not part of the workflow. The prior Let's Encrypt files were retained. Recheck their validity before any rollback.

## Sources

- Local repository: `D:\learning\phisiobook-api\deployment\nginx\setup-cloudflare-origin.sh`, `deployment/nginx/phisiobook.conf`, `.github/workflows/setup-cloudflare-nginx.yml` (inspected 2026-11-23).
- Live VPS and Cloudflare dashboard inspection on 2026-11-23; certificate issuer, SAN, expiry, active site references, and permissions were checked.
- [Cloudflare Origin CA](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)
- [Cloudflare Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/)
