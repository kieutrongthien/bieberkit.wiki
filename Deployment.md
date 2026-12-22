🌐 [Tiếng Việt](Tri%E1%BB%83n-khai)

Every project includes a `Dockerfile`, `compose.prod.yaml`, a Caddy configuration and backup scripts.

> This page describes the generated files. The production compose stack was not run while this guide was written, so rehearse on a test server first.

## One image, four roles

| Role | Command | Instances |
| --- | --- | --- |
| web | `web` | 1 or more |
| worker | `worker` | 1 or more |
| scheduler | `scheduler` | exactly 1 |
| migrate | `migrate` | once per release, before the others |

`compose.prod.yaml` runs them with Caddy (HTTPS), two Valkey servers (queue and cache), a database for PostgreSQL and MySQL projects, a backup job and a backup upload. The `cms` template adds the `site` service.

## First deployment

1. Copy `.env.production.example` to `.env.production` on the server and fill it in. Replace every `change-me`.

   | Key | Value |
   | --- | --- |
   | `APP_ENV` | `production` |
   | `APP_URL`, `SITE_ADDRESS` | your `https` address and host name |
   | `APP_KEY`, `AUTH_SECRET` | long random values, different from each other |
   | database keys | the application role, and `MIGRATE_DATABASE_URL` with DDL rights |
   | `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD` | the first administrator |
   | `BACKUP_PASSPHRASE`, `BACKUP_BUCKET`, `BACKUP_S3_*` | encrypted backups, stored elsewhere |

2. Point the DNS name at the server, ports 80 and 443 open.
3. Start:

   ```sh
   docker compose --env-file .env.production -f compose.prod.yaml up -d --build
   ```

   Keep `--env-file`: the compose file takes the host name and memory limits from it.

4. Create the first administrator, once. **Nothing does this by itself**, and the image has no CLI, so call the seed function with `node`:

   ```sh
   docker compose --env-file .env.production -f compose.prod.yaml run --rm \
     --workdir /app/apps/server --entrypoint node web \
     --input-type=module -e "const { seed } = await import('@bieberkit/server'); console.log(await seed());"
   ```

   It seeds the plugins (roles, and the account of `USERS_ADMIN_EMAIL`) and does nothing the second time. Your own `apps/server/src/seed.ts` is not run this way. The seed function was checked against a fresh database outside Docker; this container command was not run.

5. Check `https://your-host/health/ready` and sign in.

The image build runs `bieberkit build`: type check, validators and the admin. The runtime image is a hardened Node.js image from `dhi.io` without a shell, running as a non-root user. Run `docker login dhi.io` first: without a login the registry answers `401`.

**The server refuses to start with unsafe production settings** and lists each problem with its fix. Read the log of the container that stopped.

Keep the passphrase of the backups somewhere else than the server. Without it the backups are useless.

## Releases

Order: **migrate, then web and worker, then the site.** Stop the old scheduler before starting the new one.

Old and new versions run side by side for a moment, so database changes must follow expand, migrate, contract (see [Entities](Entities-and-data#changing-the-schema)). Set `DEPLOY_ID` to the id of the release, so that a retried migration counts as the same deployment.

Back up before a release that migrates.

## Health and shutdown

| Address | Use |
| --- | --- |
| `/health/live` | the process is running |
| `/health/ready` | it can serve requests: use it in the load balancer |
| `/health/startup` | it has started |

On `SIGTERM` the server drains for a few seconds and stops within 20 seconds.

## Backups

The backup service makes a daily encrypted dump and uploads it to a bucket, keeping 7 daily, 4 weekly and 6 monthly copies. A backup you never restored is a hope, not a backup:

```sh
pnpm exec bieberkit backup:verify --dir ./backups
```

It restores the newest dump into a throwaway database. Uploaded files (the `storage` volume) need their own backup if you use the `local` disk.

## Several servers

Use S3 for files (`STORAGE_DISK=s3`), shared Valkey, a managed database, and set `APP_SINGLE_NODE=false`. SQLite is for one server only. Set `TRUST_PROXY` correctly, or client addresses in rate limits and the audit log are wrong.

## Observability

Logs are JSON on standard output. Metrics are served on `METRICS_PORT` (9464) for Prometheus; do not expose that port to the internet. Traces go to `OTEL_EXPORTER_OTLP_ENDPOINT`, errors to `ERROR_REPORTER_DSN`.

Next: [Security checklist](Security-checklist).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
