🌐 [Tiếng Việt](C%C3%A0i-%C4%91%E1%BA%B7t)

## Requirements

| Tool | Version | Needed for |
| --- | --- | --- |
| Node.js | 24.12 or later | everything |
| pnpm | the version the project pins (`corepack enable`) | everything; npm, yarn and bun are not supported |
| Docker | any recent version | PostgreSQL, MySQL, Valkey in development, and the production image |

SQLite needs nothing else, so you can try BieberKit without Docker.

## Create a project

```sh
corepack enable
pnpm create bieberkit shop
```

This installs the version with the npm tag `latest`, which is 1.0.0 or later. A project that you made with a 0.x beta keeps its pinned versions: see [Upgrading](Upgrading).

The command asks for the template, the database and the license. To skip the questions, pass flags:

```sh
pnpm create bieberkit shop --yes --template blank --db sqlite
```

| Flag | Values | Default |
| --- | --- | --- |
| `--template` | `blank`, `cms` | asked |
| `--db` | `postgres`, `mysql`, `sqlite` | asked (`sqlite` with `--yes`) |
| `--plugins` | list of plugins | the plugins of the template |
| `--admin` / `--no-admin` | | admin included |
| `--site` / `--no-site` | | site on for `cms` |
| `--author`, `--license` | | license `UNLICENSED` |
| `--no-install`, `--no-git` | | install and `git init` |

> **A release younger than 7 days does not install.** The project sets `minimumReleaseAge` in `pnpm-workspace.yaml` as a supply-chain protection. Wait, or create the project from the previous release. Do not lower the setting.

## First run

With PostgreSQL or MySQL, the database must be running before `migrate`: run the `docker compose` line. With SQLite, skip it.

```sh
cd shop
pnpm install
pnpm exec bieberkit generate
docker compose up -d        # PostgreSQL and MySQL only
pnpm exec bieberkit migrate:make
pnpm exec bieberkit migrate
pnpm exec bieberkit db:seed
pnpm dev
```

`pnpm dev` runs web, worker and scheduler in one process in watch mode, and serves the admin with Vite. It starts the services of `compose.yaml` itself; add `--no-services` to skip that.

| Address | What |
| --- | --- |
| `http://localhost:5173/` | the admin |
| `http://localhost:3000` | the API |
| `http://localhost:3000/api/v1/openapi.json` | the OpenAPI document |
| `http://localhost:3000/health/ready` | readiness |

Sign in with `USERS_ADMIN_EMAIL` and `USERS_ADMIN_PASSWORD` from your `.env`. The creator generated the password for this project.

Without Valkey you see warnings about realtime. The application works; screens do not refresh by themselves.

## Check that the project is healthy

```sh
pnpm check      # project rules
pnpm test       # tests
pnpm exec bieberkit doctor   # environment and services
```

Next: [Project structure](Project-structure).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
