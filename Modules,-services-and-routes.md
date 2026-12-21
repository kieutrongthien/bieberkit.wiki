🌐 [Tiếng Việt](Module,-service-v%C3%A0-route)

## What a module contributes

`module.ts` is the list of everything a module adds to the application.

| Key | Contributes |
| --- | --- |
| `entities` | entities |
| `routes` | custom routes |
| `jobs`, `subscriptions`, `schedules` | background work |
| `workflows` | multi-step work |
| `settings` | settings an administrator can change |
| `services` | services in the container |
| `documents`, `transfers` | PDF documents, import and export |
| `scopedPermissions` | permissions with a row condition |
| `extends` | additions to what a plugin offers |
| `fragments` | parts of public pages |

## Services

A service is a plain function that holds a business rule. It receives the database and typed input, and it is the only place that opens a transaction. Routes, actions, jobs and subscribers call it, so the rule holds for every way in.

See `recordMovement` in [Build your first system](Build-your-first-system#3-write-the-business-rule).

## Routes

```ts
defineRoute({
  method: 'POST',
  url: '/api/v1/inventory/record-movement',
  permission: 'inventory.movement.create',   // or public: true
  schema: { body: { /* JSON Schema */ }, response: { 201: { /* JSON Schema */ } } },
  async handler(ctx) { /* ... */ },
});
```

Each route needs exactly one of `permission` or `public: true`, and a response schema. Only what the response schema lists is sent, so a new database column does not leak by accident.

The handler context:

| Member | Holds |
| --- | --- |
| `ctx.params`, `ctx.query`, `ctx.body`, `ctx.headers` | the request, already validated |
| `ctx.principal`, `ctx.tenantId`, `ctx.ip` | who calls, for which tenant |
| `ctx.can(permission)` | a second permission check |
| `ctx.access(...)`, `ctx.allows(...)` | the row condition and field mask of the caller |
| `ctx.status(code)`, `ctx.header(name, value)` | the response |
| `ctx.log`, `ctx.requestId`, `ctx.traceId` | logging |
| `ctx.services` | `database`, `config`, `mail`, `queue`, `cache`, `storage`, `auth`, `content`, `permissions`, `settingReader`, `entities`, `pluginEnv` |

> A route you write yourself is responsible for the row conditions that the generated routes apply by themselves. If a role limits rows, apply `ctx.access` in your query, or read through the entity.

A public route (a contact form, for example) gets a rate limit and no user. Validate strictly.

## Settings

A setting is a value that an administrator changes without a release.

```ts
import { defineSetting } from '@bieberkit/core';

defineSetting({
  key: 'sales.approval.limit',        // lower case, dots
  type: 'number',                     // string, number, boolean, enum, json
  default: 10_000_000,
  min: 0,
  label: { en: 'Approval limit', vi: 'Hạn mức duyệt' },
  scope: 'tenant',                    // or 'global'
  public: false,                      // true: readable without sign in
  secret: false,                      // true: stored encrypted, never sent back
});
```

Add it to `settings` of the module. It appears in the admin under **Settings**; read it in a route with `ctx.services.settingReader`.

Reference: [core module specification](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/core.md), [HTTP](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/http.md).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
