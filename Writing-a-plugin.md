🌐 [Tiếng Việt](Vi%E1%BA%BFt-plugin)

Make a plugin when a feature should be reused in several projects, or shared. For one project, a [module](Modules,-services-and-routes) is enough.

## Start

```sh
pnpm bieberkit make:plugin bieberkit-plugin-notes   # creates plugins/notes
pnpm install
pnpm bieberkit add bieberkit-plugin-notes
pnpm bieberkit generate
pnpm bieberkit migrate
pnpm dev
```

## Layout

```
plugins/notes/
├── package.json
└── src/
    ├── index.ts        definePlugin: what the server gets
    ├── entities/  services/  routes/  actions/  jobs/  events/  workflows/  settings/
    └── admin/
        ├── index.ts    defineAdminPlugin: what the admin gets
        ├── pages/  tabs/  fields/  components/  lib/  messages/
        └── tsconfig.json
```

The root of `src/` holds `index.ts` and tests only. While the plugin is in your project, its source is what runs.

## The admin part

```ts
import { defineAdminPlugin } from '@bieberkit/admin-core';
import type { AdminPart, AdminView } from '@bieberkit/admin-core';

const part: AdminPart<AdminView> = defineAdminPlugin({
  name: 'bieberkit-plugin-notes',     // the name of the package
  menu: [{ page: '/notes', group: 'content' }],
  pages: [
    { path: '/notes', title: 'notes.title', permission: 'notes.read', load: () => import('./pages/NotesPage.tsx') },
  ],
  messages: { en: () => import('./messages/en.ts'), vi: () => import('./messages/vi.ts') },
});

export default part;
```

Import no screen and no style at the top of this file: the build reads it in Node.js.

React, Ant Design and the admin packages are **optional peer dependencies**. Keep the versions of your development dependencies equal to those of `apps/admin`.

## Rules

- Texts: every key starts with the short name (`notes.`); English is the reference.
- A screen works at 360 px wide and is accessible (WCAG 2.2 AA).
- Reach another plugin only through what its package exports, never its files or tables.
- Migrations belong to the plugin: ordered, versioned steps. Never ship the step that adds and the step that removes in one minor release.
- Declare the dialects you support. Avoid database-specific SQL.

## A plugin has full trust

It runs inside your server with all its rights. Install only plugins you trust, and read them as you read a dependency.

## Publish

```sh
cd plugins/notes
pnpm build
pnpm publish
```

Another project runs `pnpm bieberkit add bieberkit-plugin-notes`.

## Full guide

The complete author guide, with every admin slot and hook: [docs/guides/writing-a-plugin.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/guides/writing-a-plugin.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
