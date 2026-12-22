🌐 [Tiếng Việt](Giao-di%E1%BB%87n-qu%E1%BA%A3n-tr%E1%BB%8B)

`apps/admin` is a React application with Ant Design. It draws itself from the metadata of the server (`GET /api/v1/_meta`), so a new entity appears with no front-end code.

## What you get for an entity

- A menu entry, a list with sorting, filtering, search and paging, export and import.
- A create and edit form with the right control for each field kind.
- A detail page, with tabs for attachments, comments and timeline when the entity asks for them.
- Buttons for state transitions the person may run.
- Everything filtered by the permissions of the person.

## Change the generic screens from the entity

```ts
admin: { title: 'name', list: ['sku', 'name', 'price'] },
fields: {
  discount: f.int({ min: 0, max: 100 }).admin({ visibleWhen: { field: 'type', eq: 'wholesale' } }),
}
```

Languages, menu groups, colours and logo come from `bieberkit.config.ts` (see [Configuration](Configuration)).

## Look of the admin

Colours, name and logo of the project start in `bieberkit.config.ts`. While the server runs, an administrator with `settings.manage` changes them in the group **Appearance** of the settings:

| Setting | Where it shows |
| --- | --- |
| `settings.site.logo` | the frame and the sign in |
| `settings.site.logo-dark` | the same, while the dark palette is drawn |
| `settings.site.favicon` | the icon of the browser tab |
| `settings.site.tagline` | the sentence of the sign in, one for each language of the admin |

An upload is a PNG, JPEG, WebP or SVG file of about 43 KB at most. A picture is served as `/api/v1/settings/look/<logo|logo-dark|favicon>?v=<version>`, which the browser keeps for ever; a new picture is a new address. `GET /api/v1/settings/look` and `GET /api/v1/settings/public` answer that address, no longer a `data:` value. The page changes as soon as a setting is saved.

Reference: [admin identity](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/admin-identity.md).

## Your own screen

Create `apps/admin/src/part.ts`. It is an admin part with the name `app`.

```ts
import { defineAdminPlugin } from '@bieberkit/admin-core';
import type { AdminPart, AdminView } from '@bieberkit/admin-core';

const part: AdminPart<AdminView> = defineAdminPlugin({
  name: 'app',
  menu: [{ page: '/stock', group: 'app' }],
  pages: [
    {
      path: '/stock',
      title: 'app.stock.title',
      permission: 'inventory.product.read',
      load: () => import('./pages/StockPage.tsx'),
    },
  ],
  messages: { en: () => import('./messages/en.ts') },
});

export default part;
```

`apps/admin/src/messages/en.ts`:

```ts
const messages: Readonly<Record<string, string>> = {
  'app.stock.title': 'Stock',
  'app.stock.name': 'Product',
  'app.stock.level': 'Reorder level',
  'app.stock.empty': 'No products yet.',
};
export default messages;
```

`apps/admin/src/pages/StockPage.tsx`:

```tsx
import { DataList, Pager, useCursorList, useText } from '@bieberkit/admin-antd';

interface Row {
  readonly id: string;
  readonly name: string;
  readonly reorderLevel: number;
}

export default function StockPage() {
  const text = useText();
  const list = useCursorList<Row>({
    path: '/api/v1/inventory/products',
    query: { sort: 'name' },
    read: (row) => ({
      id: String(row['id']),
      name: String(row['name']),
      reorderLevel: Number(row['reorderLevel']),
    }),
  });
  return (
    <>
      <DataList<Row>
        label={text('app.stock.title')}
        rows={list.rows}
        rowKey={(row) => row.id}
        loading={list.loading}
        error={list.error}
        empty={text('app.stock.empty')}
        columns={[
          { key: 'name', title: text('app.stock.name'), render: (row) => row.name },
          { key: 'level', title: text('app.stock.level'), render: (row) => row.reorderLevel },
        ]}
      />
      <Pager list={list} />
    </>
  );
}
```

Message keys start with `app.`. Every language of your project needs the same keys.

## Slots

A part can add: menu entries, pages, header buttons, notices, record tabs, field controls, home blocks, account tabs, public pages, the sign in, gates, list buttons, and replacements of a generic list or form. The list is closed: a part cannot change the frame.

Plugins use the same slots, see [Writing a plugin](Writing-a-plugin).

## Build errors

| Code | Meaning |
| --- | --- |
| `BK_ADMIN_PART_INVALID` | a part has a mistake; the message lists them all |
| `BK_ADMIN_TWO_COPIES` | two copies of React or Ant Design; match the versions |
| `BK_ADMIN_NOT_BUILT` | the web role started without a built admin |

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
