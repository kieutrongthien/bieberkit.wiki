🌐 [Tiếng Việt](Entity-v%C3%A0-d%E1%BB%AF-li%E1%BB%87u)

An entity is the single definition of one kind of record.

```ts
export const Order: EntityDef<'sales.Order'> = defineEntity({
  name: 'sales.Order',        // module.Entity
  table: 'sales_orders',      // snake case, starts with the module name
  tenant: true,               // rows belong to a tenant
  softDelete: true,           // delete marks the row, does not remove it
  fields: {
    id: f.id(),
    number: f.sequence({ pattern: 'SO-{yyyy}-{seq:5}', resetEvery: 'year' }),
    customer: f.string({ max: 200 }).index(),
    total: f.money({ currency: 'VND' }),
  },
  permissions: { read: 'sales.order.read', create: 'sales.order.create' },
  api: { list: true, get: true, create: true },
  admin: { title: 'number', list: ['number', 'customer', 'total'] },
  label: { en: 'Order', vi: 'Đơn hàng' },
});
```

Only the operations listed in `api` get a route. `admin.title` is the field that names a record in the screens.

Every table has `id`, `version`, `createdAt`, `updatedAt`, `createdBy` and `updatedBy`; `tenant_id` and `deletedAt` come with `tenant` and `softDelete`.

## Field kinds

| Kind | For |
| --- | --- |
| `f.id()` | UUIDv7 primary key |
| `f.string({ min, max })`, `f.text()`, `f.email()` | short text, long text, address |
| `f.int({ min, max })`, `f.decimal({ precision, scale })` | numbers |
| `f.money({ currency })` | money, stored as a scaled integer, sent as `{ amount: "45000", currency: "VND" }` |
| `f.boolean()`, `f.date()`, `f.dateTime()` | |
| `f.oneOf([...])` | a fixed list of values |
| `f.sequence({ pattern, resetEvery })` | document numbers. Tokens: `{yyyy}`, `{yy}`, `{mm}` and one `{seq:N}` |
| `f.state({ initial, transitions })` | a state machine |
| `f.file()`, `f.image()` | an uploaded file of the media library |
| `f.belongsTo()`, `f.hasOne()`, `f.hasMany()` | relations |
| `f.createdAt()`, `f.updatedAt()` | timestamps |
| `f.custom({ column, jsonSchema, zod, tsType })` | your own type |

## Modifiers

| Modifier | Effect |
| --- | --- |
| `.optional()` | may be empty |
| `.default(value)` | value when none is sent |
| `.unique()` | unique, per tenant on tenant entities |
| `.index()` | **needed to filter or sort** by the field |
| `.searchable()` | found by the search engine and by `?q=` |
| `.aggregatable()` | can be summed or grouped by the aggregate route |
| `.localized()` | one value per language (`?locale=`) |
| `.encrypted()` | encrypted at rest; cannot be indexed or searched |
| `.pii()` | marks personal data |
| `.computed(fn, { stored })` | calculated; store it to index it |
| `.admin({ widget, visibleWhen, requiredWhen, accept })` | how the form treats it |

## State machines

```ts
status: f.state({
  initial: 'draft',
  transitions: {
    submit:  { from: ['draft'], to: 'submitted', permission: 'sales.order.submit' },
    approve: { from: ['submitted'], to: 'approved', permission: 'sales.order.approve' },
    reject:  { from: ['submitted'], to: 'draft', permission: 'sales.order.approve',
               input: z.object({ reason: z.string() }) },
  },
}),
```

Each transition becomes `POST /api/v1/<module>/<resource>/:id/actions/<name>` and needs the header `If-Match` with the version you read. The state cannot be changed by a normal update: a `PATCH` that sends `status` is refused with `400`. (`z` is `import * as z from 'zod/mini'`.)

## Other options

| Option | Effect |
| --- | --- |
| `features: ['attachments', 'comments', 'timeline', 'tags']` | generic features on each record |
| `importKey: 'code'` | a unique field that lets an import update existing records |
| `retention` | how long rows are kept |
| `subjectField` | the field that names the person of a row, for privacy requests |
| `orm` | extra indexes and composite unique constraints |

## Changing the schema

```sh
pnpm exec bieberkit migrate:make add-customer-phone
pnpm exec bieberkit migrate
```

`migrate:make` compares your entities with a committed snapshot, not with a live database. Commit the files it writes.

Production releases run the old and the new version side by side. So change the schema in steps: **add** a column, **fill** it, and remove the old one only in a **later release**. `bieberkit check` flags destructive statements, and `migrate` refuses them without `--allow-destructive`.

## Databases

PostgreSQL 15+ and MySQL 8.4+ are first class. SQLite is for development, demos and small single-server systems. Text comparison can be exact, case-insensitive or accent-insensitive, and behaves the same on all three, including Vietnamese.

Reference: [specification, sections 9 and 10](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
