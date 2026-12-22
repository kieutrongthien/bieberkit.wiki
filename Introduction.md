🌐 [Tiếng Việt](Gi%E1%BB%9Bi-thi%E1%BB%87u)

BieberKit is an open-source TypeScript framework (Apache 2.0) for management-style web applications and APIs: CRM, ERP, inventory, back offices, content sites with an admin.

You describe your data once. BieberKit gives you the database schema, validation, a REST API, an OpenAPI document, permissions and admin screens from that description. You write the business rules.

This guide describes version **1.0.0** (tag `v1.0.0`), the first stable release. It has the same code as 0.7.2: the number and the way it is published change, no feature is added. It is published on npm under the tag `latest`.

From 1.0.0 BieberKit follows Semantic Versioning: a breaking change of a public API needs a major release, a new feature a minor one, and a fix a patch. A public API is deprecated in a minor release before it is removed in the next major. The releases before 1.0 were betas, and a minor of them could break things. Pin your versions anyway, and read the changelog before you upgrade.

> **Stable does not mean that everything planned for 1.0 is done.** The Helm chart, `bieberkit docker:init`, the upgrade test on the previous major, the load, accessibility and Lighthouse checks of a release candidate, and the security review with a pilot in production are not recorded as done in the roadmap. Read [what is not done](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/1.0.0.md#what-is-not-done) before you call a project of yours stable.

## What you get

| Area | Included |
| --- | --- |
| Data | Entities on MikroORM 7, for PostgreSQL, MySQL and SQLite, with migrations |
| API | REST under `/api/v1`, filtering, sorting, paging, optimistic locking, OpenAPI 3 |
| Security | Sessions, two-factor sign in, roles and permissions, field masks, row conditions, multi-tenancy, audit log |
| Admin | A React admin (Ant Design) with generic list, form and detail screens, in English, Vietnamese and Chinese |
| Background work | Jobs, schedules, a transactional outbox, workflows |
| Services | Cache, mail, file storage, search, realtime signals, webhooks |
| Content | Pages, menus, SEO and a server-rendered public site (the `cms` template) |
| Operations | Docker image, a production compose file, backups, health checks, metrics |

## When it fits

Choose BieberKit when your system is mostly records, rules and screens for staff, and you want the security and operations work already done.

Look elsewhere when you build a game, a media streaming service, a mostly static marketing site, or when you need to choose your own ORM, web framework or admin library. BieberKit makes those choices for you (principle P1: one way to do each thing).

## What is not there yet

Read this before you plan a project:

- **No machine-to-machine sign in.** The code has API keys, OAuth and magic links, but the server does not turn them on. See [Integration](Integration).
- **No search route or search box.** The search engine and its index exist; you write the route. See [Cache, mail and search](Cache,-mail-and-search).
- **No multi-company admin.** Multi-tenancy works through the API; the admin app cannot choose a tenant. See [Permissions and tenants](Permissions-and-tenants#tenants).
- **Only two templates:** `blank` and `cms`.
- **No Helm chart** yet.

## How this guide is organised

1. **Getting started:** [Installation](Installation), [Project structure](Project-structure), [Configuration](Configuration), [Build your first system](Build-your-first-system).
2. **Core concepts:** [Architecture](Architecture), [Entities and data](Entities-and-data), [Modules, services and routes](Modules,-services-and-routes), [Transactions and events](Transactions-and-events), [Errors](Errors), [REST API](REST-API), [Authentication](Authentication), [Permissions and tenants](Permissions-and-tenants), [Admin app](Admin-app).
3. **Building features:** [Files and media](Files-and-media), [Background jobs](Background-jobs), [Cache, mail and search](Cache,-mail-and-search), [Realtime and notifications](Realtime-and-notifications), [Documents and workflows](Documents-and-workflows), [Import and export](Import-and-export), [Content and public site](Content-and-public-site), [Testing](Testing), [Writing a plugin](Writing-a-plugin), [Integration](Integration).
4. **Running it:** [Deployment](Deployment), [Upgrading](Upgrading), [Security checklist](Security-checklist), [Troubleshooting](Troubleshooting), [Plugins reference](Plugins-reference), [CLI reference](CLI-reference).

New to BieberKit? Read group 1, then [Architecture](Architecture).

## Reference documents

The specification is the source of truth: [docs/spec/SPEC.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md). Design decisions are in [docs/adr/](https://github.com/kieutrongthien/bieberkit/tree/main/docs/adr), module specifications in [docs/modules/](https://github.com/kieutrongthien/bieberkit/tree/main/docs/modules), and the state of the work in [docs/ROADMAP.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/ROADMAP.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
