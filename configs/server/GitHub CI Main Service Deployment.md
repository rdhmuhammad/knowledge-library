---
title: Phisiobook GitHub CI Main Service Deployment and Troubleshooting
tags: configs, server, github-actions, cicd, docker, ghcr, api, scheduler, service-health, phisiobook
when: deploying or troubleshooting a tagged Phisiobook API, scheduler, and service-health release to staging or production
---

# GitHub CI Main Service Deployment

## Trigger and flow

`D:\learning\phisiobook-api\.github\workflows\deploy.yml` runs on pushed tags matching `v*-prod` or `v*-stag`, then validates the stricter form `vMAJOR.MINOR.PATCH-prod|stag`. `-prod` chooses GitHub Environment `prod` and server profile `.env.prod`; `-stag` chooses GitHub Environment `staging` and `.env.stag`. Pushing `main` alone does not deploy. The release job validates, CI runs Go tests/build checks, Docker builds and pushes `ghcr.io/<owner>/<repo>:<tag>`, then appleboy SSH runs the release on the VPS. The workflow fetches and verifies the exact tag commit, extracts it to a temporary release directory, and runs its `deployment/deploy.sh` against a **stable server checkout**.

The deploy script validates required files before touching containers, checks Compose configuration, pulls the image, and force recreates only `api`, `scheduler`, and `service-health` with `--no-deps`. It polls `http://127.0.0.1:${APP_PORT:-8990}/api/v1/health/ready` inside `phisiobook-api` and checks that all three containers remain running. A passing GitHub build is not proof of a healthy runtime.

## Where variables actually come from

| Location | Role |
| --- | --- |
| GitHub Environment (`prod` or `staging`) | SSH connection (`SSH_HOST`, `SSH_USER`, optional `SSH_PORT`, `SSH_FINGERPRINT`, secret `SSH_KEY`); optional `DEPLOY_DIR` and `APP_PORT`. GitHub supplies `GITHUB_TOKEN`. |
| Stable server checkout `.env.prod` / `.env.stag` | Application settings and secrets for the chosen profile. |
| Stable server checkout `deployment/.env.services` | Dependency credentials injected into app containers. |
| Stable server checkout `deployment/.env` | Docker Compose interpolation, including OTLP/Grafana settings. |
| Optional server-owned `deployment/docker-compose.prod.override.yml` or `.stag.override.yml` | Target-specific Compose changes. |

The main workflow **does not read an arbitrary `.env` from GitHub** or upload the application env file. It checks all three server files. `deploy.sh` computes and exports `DEPLOY_ENV`, `APP_ENV_FILE`, and `SERVICES_ENV_FILE`; they are profile selectors, not GitHub secrets to add. Compose reads the explicit env files and its `environment:` entries override same-name `env_file` values. Inspect the resolved model with `docker compose config` but avoid publishing its output because it can include secrets.

## Failure map

| Failing stage or message | First checks |
| --- | --- |
| Tag ignored or validation fails | Tag syntax and whether it was pushed. Use a new tag for rollback; do not move an existing release tag. |
| CI Go test/build fails | Read the first failing package/build step. No server changes occurred. |
| GHCR login/pull denied | Package permissions, `GITHUB_TOKEN`, image visibility, and server Docker login. |
| SSH handshake or fingerprint mismatch | See [GitHub SSH Host Fingerprint](GitHub%20SSH%20Host%20Fingerprint.md). This occurs before deployment scripts run. |
| Missing server configuration | Verify `DEPLOY_DIR` points to the stable checkout and `.env.<profile>`, `deployment/.env.services`, `deployment/.env` exist there. |
| Compose interpolation fails | Check required `${VAR:?}` settings in `deployment/.env` and selected profile file. Use `docker compose config --quiet`. |
| Container exits or readiness timeout | `docker ps -a`, `docker logs --tail 100 phisiobook-api`, scheduler/service-health logs, MySQL readiness, migration errors, credentials, and dependency network. |
| Public API returns 502 | First check container readiness and host port, then Nginx `proxy_pass`; see [Nginx Reverse Proxy and Cloudflare DNS](Nginx%20Reverse%20Proxy%20and%20Cloudflare%20DNS.md). |

## Server checks

```bash
docker ps -a --filter name=phisiobook
docker logs --tail 100 phisiobook-api
docker logs --tail 100 phisiobook-scheduler
curl -fsS http://127.0.0.1:8990/api/v1/health/ready
sudo nginx -t
```

Avoid running destructive Compose commands while diagnosing a production deploy. The application may run migrations at startup and the scheduler may update booking records; check the selected `.env.prod` and database before manually recreating containers.

## Sources

- Local repository: `D:\learning\phisiobook-api\.github\workflows\deploy.yml`, `deployment/deploy.sh`, `deployment/docker-compose.yml`, `README.md` (inspected 2026-11-23).
- [GitHub deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)
- [Docker Compose variable interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
- [Docker Compose environment precedence](https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/)
