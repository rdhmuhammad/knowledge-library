---
title: Phisiobook GitHub Dependencies Setup and Troubleshooting
tags: configs, server, github-actions, docker-compose, mysql, mongodb, redis, minio, grafana, observability, phisiobook
when: provisioning or diagnosing MySQL, MongoDB, Redis, MinIO, Grafana, and observability dependencies through GitHub Actions
---

# GitHub Dependencies Setup and Troubleshooting

## Workflow scope

`D:\learning\phisiobook-api\.github\workflows\setup-dependencies.yml` is manually dispatched with `environment=staging|prod` and `service=all|mysql|mongodb|minio|redis|observability`. It executes `deployment/setup-dependencies.sh` from an archive of the selected commit on the VPS. It targets the stable checkout for server env files and Docker data. The main tagged release workflow is separate and uses `--no-deps`, so publishing API code does not normally recreate dependency containers.

The script sets `TARGET_ENV` to `stag` or `prod`, loads `.env.<profile>`, then `deployment/.env.services`, then `deployment/.env`; nonempty values passed from the GitHub Environment take final precedence. It writes dependency credentials to ignored `deployment/.env.services` and Compose settings to ignored `deployment/.env`, both with mode `600`. Rerunning a setup can change server env values and provisioned service settings; use the **existing** credentials for initialized volumes unless intentionally rotating them.

## GitHub Environment key groups

Configure keys under the selected GitHub Environment. Put passwords and tokens in **Secrets**, ordinary identifiers and ports in **Variables**. Names below are the workflow inputs, not a request to duplicate all application secrets in GitHub.

| Selection | Variables | Secrets |
| --- | --- | --- |
| Every remote run | `SSH_HOST`, `SSH_USER`; optional `SSH_PORT`, `SSH_FINGERPRINT` | `SSH_KEY` |
| Every dependency run | `OTEL_EXPORTER_OTLP_API_KEY`; optional `GRAFANA_ADMIN_USER`, `GRAFANA_PORT`, `GRAFANA_ROOT_URL`, `DEPLOY_BIND_ADDRESS` | `GRAFANA_ADMIN_PASSWORD`, `OTEL_EXPORTER_OTLP_API_SECRET` |
| `mysql` or `all` | `MYSQL_DATABASE`, `MYSQL_USER` | `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD` |
| `mongodb` or `all` | `MONGO_INITDB_ROOT_USERNAME`, `MONGODB_DATABASE`, `MONGODB_USERNAME` | `MONGO_INITDB_ROOT_PASSWORD`, `MONGODB_PASSWORD` |
| `minio` or `all` | `MINIO_ROOT_USER`, `MINIO_BUCKET`; optional `MINIO_CONSOLE_PORT`, `MINIO_BROWSER_REDIRECT_URL` | `MINIO_ROOT_PASSWORD`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_LICENSE` |
| `redis` or `all` | — | `REDIS_PASSWORD` |

The workflow accepts some identifiers as secrets and `SSH_HOST`/`SSH_USER`/`SSH_PORT` as secrets. Use one location per key. The workflow currently validates Grafana password and both OTLP keys even for a single dependency selection. It validates selected service groups for `all` or matching service names. `GITHUB_TOKEN` is automatic.

## Diagnosis in order

1. **Workflow input and target:** Confirm `prod` versus `staging`, selected service, SSH host, and stable checkout. A wrong environment can provision the wrong server.
2. **Required key validation:** Read the workflow's “Missing GitHub environment settings” output. Confirm keys exist in the selected Environment, not only repository settings. Avoid echoing values.
3. **Server files:** Confirm `.env.<profile>`, `deployment/.env.services`, and `deployment/.env` paths and permissions. A value already in a server file can be used by the script, but the workflow's early validation still requires its selected GitHub keys.
4. **Compose/network:** Check `docker network inspect backend`, `docker ps -a`, and relevant container logs. Compose publishes most dependency ports on loopback by default; Nginx is the public route for Grafana and MinIO Console.
5. **Application readiness:** After dependency health is restored, verify API readiness and logs. A healthy dependency container does not prove the API can authenticate to it.

Useful read-only commands:

```bash
docker network inspect backend --format '{{.Name}}'
docker ps -a --filter name=phisiobook
docker logs --tail 100 phisiobook-mysql
docker logs --tail 100 phisiobook-mongodb
docker logs --tail 100 phisiobook-redis
docker logs --tail 100 phisiobook-minio
curl -I https://monitoring.myfisio.id/
curl -I https://storage.myfisio.id/
```

Do not print `docker compose config`, `.env.services`, or container environment into tickets/logs without redaction. Do not remove volumes or reset MySQL/MongoDB/Redis/MinIO as a routine fix; that destroys persistent data. MinIO Console (`storage.myfisio.id`) and the S3 API are separate endpoints.

## Sources

- Local repository: `D:\learning\phisiobook-api\.github\workflows\setup-dependencies.yml`, `deployment/setup-dependencies.sh`, `deployment/docker-compose.yml`, `README.md` (inspected 2026-11-23).
- [GitHub deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)
- [Docker Compose env files](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/)
