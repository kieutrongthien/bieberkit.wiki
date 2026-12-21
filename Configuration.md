🌐 [Tiếng Việt](C%E1%BA%A5u-h%C3%ACnh)

There are two places, with different jobs:

| Place | Holds | Committed | Changes need |
| --- | --- | --- | --- |
| `bieberkit.config.ts` | what the project **is**: plugins, database dialect, languages, theme | yes | a new build |
| environment variables (`.env` in development) | where it **runs**: URLs, secrets, drivers | no | a restart |

A third kind, **settings**, is changed by an administrator while the system runs (see [Modules, services and routes](Modules,-services-and-routes)).

Your code never reads `process.env`. It gets validated configuration from the framework.

## bieberkit.config.ts

```ts
import { defineConfig } from '@bieberkit/core';
import type { ProjectConfigInput } from '@bieberkit/core';

const config: ProjectConfigInput = defineConfig({
  name: 'shop',
  author: 'Your Name <you@example.com>',
  license: 'UNLICENSED',
  database: { dialect: 'sqlite' },
  tenancy: { mode: 'single' },
  locales: { default: 'en', supported: ['en', 'vi'] },
  plugins: [
    '@bieberkit/plugin-audit-log',
    '@bieberkit/plugin-media',
    '@bieberkit/plugin-notifications',
    '@bieberkit/plugin-roles',
    '@bieberkit/plugin-settings',
    '@bieberkit/plugin-users',
  ],
});

export default config;
```

Other keys:

| Key | What it sets |
| --- | --- |
| `theme` | `colors`, `dark.colors`, `radius` (0 to 24), `spacing` (2 to 8), `fonts.sans`, `fonts.mono`, `darkMode` (`auto`, `light`, `dark`) |
| `admin.brand` | `name`, `logo` (a data URI), `tagline` on the sign in screen |
| `admin.menu` | menu groups and their order: `{ id, label, items }`; an item is an entity, a module or a page |

## Environment variables

`.env.example` lists every key of your project, including those of plugins.

```sh
pnpm exec bieberkit env:check            # are the values valid?
pnpm exec bieberkit env:example --write  # refresh .env.example
```

The ones you meet first:

| Key | Meaning | Default |
| --- | --- | --- |
| `APP_ENV` | `development`, `test` or `production` | `development` |
| `APP_URL` | public address of the API | |
| `APP_PORT` | port of the web role | `3000` |
| `APP_KEY`, `AUTH_SECRET` | secrets; generated for you in development | |
| `DB_CONNECTION`, `DATABASE_URL` | the database the application uses | |
| `MIGRATE_DATABASE_URL` | a role with DDL rights, used only by migrations | `DATABASE_URL` |
| `REDIS_URL`, `CACHE_REDIS_URL` | Valkey for queues and for the cache | |
| `QUEUE_DRIVER` | `sync`, `database`, `redis` | `sync` |
| `CACHE_DRIVER` | `memory`, `file`, `database`, `redis` | `file` |
| `STORAGE_DISK` | `local` or `s3` (with `S3_*`) | `local` |
| `MAIL_DRIVER` | `log` or `smtp` (with `SMTP_URL`, `MAIL_FROM`) | `log` |
| `TRUST_PROXY` | which proxy to believe for the client address | |
| `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD` | the first administrator, used by `db:seed` | |

Real environment variables win over `.env`.

A production start **refuses to boot** with unsafe or incomplete configuration, and lists every problem at once, each with its fix. See [Deployment](Deployment).

Next: [Build your first system](Build-your-first-system).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
