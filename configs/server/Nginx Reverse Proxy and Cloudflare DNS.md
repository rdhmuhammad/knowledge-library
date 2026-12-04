---
title: Phisiobook Nginx Reverse Proxy and Cloudflare DNS
tags: configs, server, nginx, reverse-proxy, cloudflare, dns, phisiobook, production
when: configuring or troubleshooting host Nginx routes for myfisio.id, API, Grafana monitoring, or MinIO storage behind Cloudflare
---

# Phisiobook Nginx Reverse Proxy and Cloudflare DNS

## Request path and ownership

For proxied DNS records, the path is browser → Cloudflare edge → VPS host Nginx → local published Docker port → container. Nginx runs **on the VPS host**, not in Docker. The application and dependencies run in Docker on the `backend` network. Cloudflare must proxy each public hostname and reach the VPS on TCP 443. Set Cloudflare SSL/TLS mode to **Full (strict)** when the origin has a valid Cloudflare Origin CA certificate.

| Hostname | Current intended upstream | Purpose |
| --- | --- | --- |
| `myfisio.id`, `www.myfisio.id` | `127.0.0.1:3000` | Website; requires a separate web process/container |
| `api.myfisio.id` | `127.0.0.1:8990` by workflow default | Go API, including `/api/v1/health/ready` |
| `monitoring.myfisio.id` | `127.0.0.1:3001` by workflow default | Grafana login/UI |
| `storage.myfisio.id` | `127.0.0.1:9001` by workflow default | MinIO **Console**, not the S3 API on port 9000 |

The exact ports can differ through GitHub Environment variables, `deployment/.env`, or a server-owned Compose override. Check the live Nginx config and `docker compose config` before assuming these defaults. `BACKEND_URL=https://api.myfisio.id` belongs in the server application env file when the API generates public links.

## Two Nginx configuration paths

- The current VPS has individual host files at `/etc/nginx/sites-available/{myfisio.id,api.myfisio.id,monitoring.myfisio.id,storage.myfisio.id}` with symlinks in `/etc/nginx/sites-enabled/`. The root/www route points to port 3000.
- The repository workflow `.github/workflows/setup-cloudflare-nginx.yml` renders `deployment/nginx/phisiobook.conf` and installs it as `/etc/nginx/sites-available/phisiobook`, enabled by `/etc/nginx/sites-enabled/phisiobook`. That template handles **only API, Grafana, and MinIO Console**. It does not create Cloudflare DNS records or configure the root/www site.
- If the workflow is run while the individual API/Grafana/MinIO site files remain enabled, Nginx can have duplicate `server_name` blocks. Review `nginx -T` and consolidate/disable duplicate sites before relying on the workflow. Keep a backup, then run `nginx -t` before reload.

The template forwards `Host`, `X-Forwarded-Proto`, and `X-Forwarded-For`, preserves WebSocket upgrades, and uses longer timeouts for MinIO Console. To retain actual visitor IPs in logs, trust only Cloudflare's published proxy IP ranges and configure `CF-Connecting-IP` as the real IP header.

## Read-only diagnosis

```bash
sudo nginx -t
sudo nginx -T 2>&1 | grep -E 'server_name|ssl_certificate|proxy_pass'
ls -l /etc/nginx/sites-enabled/
ss -ltnp | grep -E ':(3000|8990|3001|9001)\b'
curl -I https://api.myfisio.id/api/v1/health/ready
sudo journalctl -u nginx -n 80 --no-pager
```

`502` with successful TLS usually means Nginx cannot reach the selected upstream; inspect the `proxy_pass` target, listener, container state, and Nginx error log. On 23 November 2026, root/www returned `502` because nothing listened on the configured `127.0.0.1:3000`; API and storage returned `200`, and monitoring redirected to login. This is a dated observation, not a permanent status.

## Safe config change

Back up the actual enabled target, edit its source file, run `sudo nginx -t`, then `sudo systemctl reload nginx`. If the test fails, restore the backup before reloading. `systemctl status nginx` confirms the host service; `docker ps` checks upstream containers. Cloudflare's orange-cloud proxy can hide the origin's certificate from a normal browser view, so test origin TLS separately as described in [Cloudflare Origin CA and Nginx TLS](Cloudflare%20Origin%20CA%20and%20Nginx%20TLS.md).

## Sources

- Local repository: `D:\learning\phisiobook-api\deployment\nginx\phisiobook.conf`, `deployment/nginx/setup-cloudflare-origin.sh`, `.github/workflows/setup-cloudflare-nginx.yml`, `deployment/docker-compose.yml`, `README.md` (inspected 2026-11-23).
- Live VPS inspection on 2026-11-23: enabled site names, origin certificate, host ports, and HTTPS responses. Recheck live state before changes.
- [Cloudflare proxied DNS records](https://developers.cloudflare.com/dns/proxy-status/)
- [Cloudflare original visitor IP](https://developers.cloudflare.com/support/troubleshooting/restoring-visitor-ips/restoring-original-visitor-ips/)
