🌐 [Tiếng Việt](Ki%E1%BB%83m-th%E1%BB%AD)

```sh
pnpm test                                        # all
pnpm test apps/server/src/modules/inventory      # one folder
pnpm exec bieberkit test --watch
```

Put tests next to the code as `*.test.ts`. They run with Vitest.

## The test application

`createTestApp` boots the real server over a database. Only the signed-in user and the tenant are faked, so permissions, validation and transactions behave as in production.

```ts
const app = await createTestApp({ modules: [inventory], roles: { keeper: ['inventory.product.read'] } });
```

| Call | Gives |
| --- | --- |
| `app.actingAs(app.newUser(), ['admin'])` | a client with roles |
| `app.actingWith(user, ['inventory.product.read'])` | a client with exactly these permissions |
| `app.anonymous()` | a client without a user |
| `app.withTenant(id)` | the same app in another tenant |
| `app.factory(Product).create(overrides)` | a valid row |
| `app.close()` | cleanup |

A client has `get`, `post`, `put`, `patch(url, body, version)` and `delete(url, version)`; each answers `{ status, headers, body }`.

## Tests you get for free

```ts
describeEntityContracts({ modules: [inventory] });     // validation and paging of every entity
describeEntityPermissions({ modules: [inventory] });   // permission and tenant matrix
```

## What to test by hand

- Each business rule, through its route.
- A caller without the permission gets `403`.
- Another tenant sees nothing.
- Two requests at the same moment, for rules like stock or credit.

## Other databases

```ts
describeDialects('stock', ({ open }) => {
  // createTestApp({ modules: [inventory], open })
});
```

It runs on SQLite, and on PostgreSQL and MySQL when their URLs are given. Or run the whole suite on one server with `BK_TEST_DIALECT=postgres` and `DATABASE_URL_POSTGRES`. If you deploy on PostgreSQL, test on PostgreSQL: concurrency differs from SQLite.

## No network

`installNetworkGuard` from `@bieberkit/testing` fails a test that connects outside your machine.

Reference: [testing](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/testing.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
