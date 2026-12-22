🌐 [Tiếng Việt](C%E1%BA%A5u-tr%C3%BAc-d%E1%BB%B1-%C3%A1n)

A new `blank` project looks like this:

```
shop/
├── bieberkit.config.ts      what the project is: database, tenancy, languages, plugins
├── apps/
│   ├── server/
│   │   └── src/
│   │       ├── main.ts      the entry of every server role
│   │       ├── seed.ts      your own seed data (optional)
│   │       └── modules/     your business code
│   └── admin/
│       └── src/
│           ├── main.tsx     starts the admin
│           └── part.ts      your own screens (you add it)
├── packages/client/         typed API client, generated, committed
├── migrations/              migrations of your modules, committed
├── .bieberkit/              generated, not committed
├── compose.yaml             services for development
├── compose.prod.yaml        production
├── Dockerfile
├── deploy/                  Caddy, backup and upload scripts
├── .env                     your secrets, never committed
├── .env.example             every key, without values
├── AGENTS.md                rules for coding agents
└── .agents/skills/          Agent Skills: add an entity, a module, a workflow, tests, upgrade
```

The `cms` template adds `apps/site/` (the public website) and a `forms` module.

## A module

A module is one folder for one business area. Create it with the CLI so that the layout is right:

```sh
pnpm bieberkit make:module inventory
```

```
apps/server/src/modules/inventory/
├── module.ts        lists what the module contributes
├── module.test.ts
├── entities/        one defineEntity per file
├── services/        business logic and transactions
├── routes/          custom routes
├── actions/         actions of entities
├── jobs/            background jobs
├── events/          event names, payloads, subscriptions
├── workflows/       multi-step work
└── settings/        settings that an administrator can change
```

Make only the folders you need. `pnpm bieberkit check layout` warns when a file is in the wrong place.

The dependency direction is fixed: routes, actions, jobs and subscribers call services. A service never calls them.

## Exports declare their types

The project compiles with `isolatedDeclarations`. Write the type of every exported constant and function, as the generators do:

```ts
const definition: ModuleDef = defineModule({ name: 'sales' });
```

## Every file has a header

`pnpm check` requires a header comment on each file (spec section 23): project name, file path, description, author, copyright and license. The generators write it. Keep it when you create files by hand.

## What is generated

`pnpm exec bieberkit generate` writes `.bieberkit/` (types, OpenAPI) and `packages/client/`. Never edit a file marked `@generated`: change the entity or the route and generate again.

Next: [Configuration](Configuration).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
