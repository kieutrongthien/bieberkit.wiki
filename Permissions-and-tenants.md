🌐 [Tiếng Việt](Ph%C3%A2n-quy%E1%BB%81n-v%C3%A0-tenant)

## Permissions are code, roles are data

A **permission** is a string that code declares, such as `sales.order.approve`. A **role** is a set of permissions that an administrator builds on the **Roles** screen. Users get roles.

Everything is denied unless a permission allows it. The `admin` role holds every permission, and `db:seed` is what gives it the new ones. **Run `pnpm exec bieberkit db:seed` again after you add an entity, a plugin or a permission**, or the administrator gets `403` on it. In production, use the seed command of [Deployment](Deployment).

```ts
permissions: {
  read: 'sales.order.read',
  create: 'sales.order.create',
  update: 'sales.order.update',
  delete: 'sales.order.delete',
}
```

Hiding a button in the screen is convenience. The server checks every request.

## Field masks

Some fields need their own permission:

```ts
permissions: {
  read: 'crm.customer.read',
  fields: { email: { read: 'crm.customer.read-pii', update: 'crm.customer.update-pii' } },
}
```

Without it the field is removed from answers and refused in input.

## Row conditions: "only my own"

A condition is code, attached to a permission, declared by the module:

```ts
defineModule({
  name: 'sales',
  entities: [Order],               // Order has: ownerId: f.string({ max: 36 }).index()
  scopedPermissions: {
    'sales.order.read-own': {
      subject: 'sales.Order', action: 'read',
      when: (user) => ({ ownerId: user.id }),
    },
    'sales.order.create-own': {
      subject: 'sales.Order', action: 'create',
      when: (user) => ({ ownerId: user.id }),
    },
  },
});
```

Give a *Seller* role `sales.order.create-own`, `sales.order.read-own`. Lists then return only their rows, filtered in the database.

Three traps:

1. **Scope every action.** `read-own` limits reading only. A role with plain `sales.order.create` can create a record in somebody else's name.
2. **Use your own field.** A condition can name declared fields plus `id`, `createdAt`, `updatedAt`. It cannot name `createdBy`: the request is refused with `AUTHZ_UNSUPPORTED_CONDITION`.
3. **The client sends the owner.** With the generated create route the caller sends `ownerId`, and the condition refuses another value. To fill it on the server, write your own route and service.

A condition uses one operator per field (`eq`, `ne`, `in`, `nin`, `gt`, `gte`, `lt`, `lte`), with no `or`, `and`, `not` or dotted paths.

## Tenants

Turn on tenancy when one installation serves several companies that must not see each other.

```ts
tenancy: { mode: 'shared-schema' },  // in bieberkit.config.ts; a new project has 'single'
```

```ts
defineEntity({ name: 'sales.Order', tenant: true, ... })
```

- A tenant entity has a `tenant_id` column, filtered in the data layer for every query.
- A tenant is a UUID. The tenant of a request comes from the `X-Tenant` header, and the user must hold a role in that tenant. It never comes from the session.
- Unique fields are unique **per tenant**.
- The database itself rejects a reference from one tenant to a row of another.
- Raw SQL does not pass the filter. `bieberkit check` warns when a statement names a tenant table without the tenant.

> **Limit in 0.7.0:** tenancy works through the API. The admin app has no tenant switcher and sends no `X-Tenant` header, and no screen creates tenants. Your code keeps the list of companies and gives users roles in each (`createRole` and `assignRole` of `@bieberkit/auth`). Check this before you plan a multi-company product on the admin.

Turning tenancy on later means migrating data. Decide early.

## Test it

```ts
const seller = await app.actingAs(app.newUser(), ['seller']);
const elsewhere = await app.withTenant(OTHER_TENANT).actingAs(app.newUser(), ['admin']);
expect((await elsewhere.get('/api/v1/sales/orders')).body.data).toEqual([]);
```

See [Testing](Testing).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
