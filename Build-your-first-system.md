🌐 [Tiếng Việt](X%C3%A2y-h%E1%BB%87-th%E1%BB%91ng-%C4%91%E1%BA%A7u-ti%C3%AAn)

You will build a small inventory: products, stock movements, one rule ("stock never goes below zero") and one background job. It takes about half an hour and touches the main parts of the framework.

Before you start, create a project as in [Installation](Installation):

```sh
pnpm create bieberkit@beta shop --yes --template blank --db sqlite
cd shop
pnpm install
```

The CLI writes a header on each file it makes. Keep it, and add the same header to the files you create by hand: `pnpm check` requires it. The code below leaves the headers out.

## 1. Generate the skeleton

```sh
pnpm bieberkit make:module inventory
pnpm bieberkit make:entity inventory.Product
pnpm bieberkit make:entity inventory.Movement
pnpm bieberkit make:job inventory.report-low-stock
```

The generators add the entities and the job to `module.ts`. For data that belongs to a tenant, add `--tenant` to `make:entity`.

## 2. Describe the data

`apps/server/src/modules/inventory/entities/product.ts`:

```ts
import { defineEntity, f } from '@bieberkit/data';
import type { EntityDef } from '@bieberkit/data';

export const Product: EntityDef<'inventory.Product'> = defineEntity({
  name: 'inventory.Product',
  table: 'inventory_products',
  fields: {
    id: f.id(),
    sku: f.string({ min: 1, max: 40 }).unique(),
    name: f.string({ min: 1, max: 200 }).searchable().index(),
    price: f.money({ currency: 'VND' }),
    reorderLevel: f.int({ min: 0 }).default(0),
    lastMovementAt: f.dateTime().optional(),
    createdAt: f.createdAt(),
    updatedAt: f.updatedAt(),
  },
  permissions: {
    read: 'inventory.product.read',
    create: 'inventory.product.create',
    update: 'inventory.product.update',
    delete: 'inventory.product.delete',
  },
  api: { list: true, get: true, create: true, update: true, delete: true },
  admin: { title: 'name', list: ['sku', 'name', 'price', 'reorderLevel'] },
  label: { en: 'Product', vi: 'Sản phẩm' },
});
```

`apps/server/src/modules/inventory/entities/movement.ts`:

```ts
import { defineEntity, f } from '@bieberkit/data';
import type { EntityDef } from '@bieberkit/data';
import { Product } from './product.ts';

export const DIRECTIONS = ['in', 'out'] as const;

export const Movement: EntityDef<'inventory.Movement'> = defineEntity({
  name: 'inventory.Movement',
  table: 'inventory_movements',
  fields: {
    id: f.id(),
    product: f.belongsTo(() => Product).index(),
    direction: f.oneOf(DIRECTIONS).index(),
    quantity: f.int({ min: 1 }),
    note: f.string({ max: 500 }).optional(),
    createdAt: f.createdAt(),
  },
  permissions: { read: 'inventory.movement.read', create: 'inventory.movement.create' },
  // No create, update or delete route: a movement is written by the service only.
  api: { list: true, get: true },
  admin: { list: ['product', 'direction', 'quantity', 'createdAt'] },
  label: { en: 'Stock movement', vi: 'Phiếu nhập xuất' },
});
```

From these two definitions you now have tables, validation, REST routes, permissions and admin screens.

## 3. Write the business rule

Rules live in **services**, and only services open transactions.

`apps/server/src/modules/inventory/services/record-movement.ts`:

```ts
import { emitEvent, recordAudit, runInTransaction } from '@bieberkit/data/orm';
import type { Database } from '@bieberkit/data/orm';
import { HttpError } from '@bieberkit/http';
import { Movement } from '../entities/movement.ts';
import { Product } from '../entities/product.ts';

export interface NewMovement {
  readonly productId: string;
  readonly direction: 'in' | 'out';
  readonly quantity: number;
  readonly note?: string;
}

export const MOVEMENT_RECORDED: string = 'inventory.movement.recorded';

export async function recordMovement(db: Database, input: NewMovement): Promise<{ id: string; stock: number }> {
  return runInTransaction(db, async (em) => {
    const products = em.getMetadata().getByClassName(Product.name).class;
    const movements = em.getMetadata().getByClassName(Movement.name).class;
    const product = await em.findOne(products, { id: input.productId });
    if (product === null) {
      throw new HttpError('INVENTORY_PRODUCT_UNKNOWN', 404, 'No such product.', 'Choose a product of the list.');
    }
    const rows = await em.find(movements, { product: input.productId });
    const before = rows.reduce(
      (sum, row) =>
        sum + (Reflect.get(Object(row), 'direction') === 'in' ? 1 : -1) * Number(Reflect.get(Object(row), 'quantity')),
      0,
    );
    const stock = before + (input.direction === 'in' ? input.quantity : -input.quantity);
    if (stock < 0) {
      throw new HttpError(
        'INVENTORY_STOCK_SHORT',
        409,
        `There are only ${String(before)} in stock.`,
        'Take out less, or record the goods that came in first.',
      );
    }
    // Writing the product makes its `version` move, so of two movements at the same moment one fails and nothing is oversold.
    Reflect.set(product, 'lastMovementAt', new Date());
    const movement = em.create(movements, {
      product: input.productId,
      direction: input.direction,
      quantity: input.quantity,
      note: input.note ?? null,
    } as never);
    await em.flush();
    const id = String(Reflect.get(Object(movement), 'id'));
    emitEvent(em, {
      name: MOVEMENT_RECORDED,
      payload: { productId: input.productId, stock },
      record: { entity: Movement.name, id },
    });
    recordAudit(em, { action: MOVEMENT_RECORDED, entity: Movement.name, data: { stock } });
    await em.flush();
    return { id, stock };
  });
}
```

Three things to notice:

- **The version guard.** Two people can take out stock at the same moment. Without the line that writes `lastMovementAt`, both read the same stock and both succeed. With it, one of them gets an error and retries. The same test on PostgreSQL oversold without this line and held with it.
- **The event** is written to an outbox in the same transaction. The worker sends it after the commit, so it is never sent for a change that was rolled back.
- **The audit entry** is in the same transaction too.

The example adds up every movement to get the stock, which is fine to learn with. A real system keeps a balance column on the product and updates it in the same transaction.

## 4. Add a route

`apps/server/src/modules/inventory/routes/movements.ts`:

```ts
import { defineRoute } from '@bieberkit/http';
import type { RouteDef } from '@bieberkit/http';
import { DIRECTIONS } from '../entities/movement.ts';
import { recordMovement } from '../services/record-movement.ts';
import type { NewMovement } from '../services/record-movement.ts';

export const movementRoutes: readonly RouteDef[] = [
  defineRoute({
    method: 'POST',
    url: '/api/v1/inventory/record-movement',
    permission: 'inventory.movement.create',
    schema: {
      body: {
        type: 'object',
        additionalProperties: false,
        required: ['productId', 'direction', 'quantity'],
        properties: {
          productId: { type: 'string', format: 'uuid' },
          direction: { type: 'string', enum: [...DIRECTIONS] },
          quantity: { type: 'integer', minimum: 1 },
          note: { type: 'string', maxLength: 500 },
        },
      },
      response: {
        201: {
          type: 'object',
          properties: { id: { type: 'string' }, stock: { type: 'integer' } },
          required: ['id', 'stock'],
        },
      },
    },
    async handler(ctx) {
      const result = await recordMovement(ctx.services.database, ctx.body as NewMovement);
      ctx.status(201);
      return result;
    },
  }),
];
```

Every route declares a `permission` (or `public: true`) and a response schema. Fields that the schema does not list are not sent.

## 5. React to the event in the background

`apps/server/src/modules/inventory/jobs/report-low-stock.ts`:

```ts
import * as z from 'zod/mini';
import { defineJob } from '@bieberkit/queue';
import type { JobDef } from '@bieberkit/queue';

const input = z.object({ productId: z.string(), stock: z.number() });

export interface LowStockInput {
  readonly productId: string;
  readonly stock: number;
}

/** Delivery is at least once, so the handler must give the same result when it runs twice. */
export const reportLowStock: JobDef<LowStockInput> = defineJob({
  name: 'inventory.report-low-stock',
  input,
  handler: async (data: LowStockInput, context) => {
    if (data.stock <= 5) context.log.warn('Low stock', { productId: data.productId, stock: data.stock });
  },
});
```

`apps/server/src/modules/inventory/events/subscriptions.ts`:

```ts
import type { QueueSubscription } from '@bieberkit/queue';
import { reportLowStock } from '../jobs/report-low-stock.ts';
import { MOVEMENT_RECORDED } from '../services/record-movement.ts';

export const subscriptions: readonly QueueSubscription[] = [{ event: MOVEMENT_RECORDED, job: reportLowStock }];
```

## 6. Wire the module

`apps/server/src/modules/inventory/module.ts`:

```ts
import { defineModule } from '@bieberkit/core';
import type { ModuleDef } from '@bieberkit/core';
import { Product } from './entities/product.ts';
import { Movement } from './entities/movement.ts';
import { subscriptions } from './events/subscriptions.ts';
import { reportLowStock } from './jobs/report-low-stock.ts';
import { movementRoutes } from './routes/movements.ts';
// bieberkit:imports

const definition: ModuleDef = defineModule({
  name: 'inventory',
  entities: [
    Product,
    Movement,
    // bieberkit:entities
  ],
  routes: movementRoutes,
  subscriptions,
  jobs: [
    reportLowStock,
    // bieberkit:jobs
  ],
});

export default definition;
```

Keep the `// bieberkit:` comments: the generators insert new items there.

## 7. Test it

`apps/server/src/modules/inventory/module.test.ts`:

```ts
import { createTestApp } from '@bieberkit/testing';
import type { TestApp } from '@bieberkit/testing';
import { afterAll, beforeAll, describe, expect, it } from 'vitest';
import { Product } from './entities/product.ts';
import inventory from './module.ts';

let app: TestApp;
beforeAll(async () => {
  app = await createTestApp({ modules: [inventory] });
});
afterAll(async () => {
  await app.close();
});

describe('inventory', () => {
  it('counts the stock and refuses to take out more than there is', async () => {
    const client = await app.actingAs(app.newUser(), ['admin']);
    const product = await app.factory(Product).create({ sku: 'TEA-1', name: 'Green tea' });

    const move = (direction: 'in' | 'out', quantity: number) =>
      client.post('/api/v1/inventory/record-movement', { productId: product['id'], direction, quantity });

    expect((await move('in', 10)).body).toMatchObject({ stock: 10 });
    expect((await move('out', 3)).body).toMatchObject({ stock: 7 });
    const refused = await move('out', 8);
    expect(refused.status).toBe(409);
    expect(refused.body).toMatchObject({ code: 'INVENTORY_STOCK_SHORT' });
  });

  it('refuses a caller without the permission', async () => {
    const client = await app.actingWith(app.newUser(), ['inventory.product.read']);
    const answer = await client.post('/api/v1/inventory/record-movement', {
      productId: '0198c5a0-0000-7000-8000-000000000000',
      direction: 'in',
      quantity: 1,
    });
    expect(answer.status).toBe(403);
  });
});
```

The test boots the real server over an in-memory database. Only the signed-in user is faked.

```sh
pnpm exec bieberkit generate
pnpm check
pnpm test
```

## 8. Migrate and run

```sh
pnpm exec bieberkit migrate:make inventory
pnpm exec bieberkit migrate
pnpm exec bieberkit db:seed
pnpm dev
```

Commit the new files in `migrations/`. Open `http://localhost:5173/`, sign in with the administrator of your `.env`, and you find **Product** and **Stock movement** in the menu, with their lists and forms.

## 9. Call the API

```sh
# sign in; the session cookie goes into cookies.txt
curl -c cookies.txt -H 'content-type: application/json' \
  -d '{"email":"admin@example.com","password":"YOUR_PASSWORD"}' \
  http://localhost:3000/api/auth/sign-in/email

# create a product (money is an object, and the amount is a string)
curl -b cookies.txt -H 'content-type: application/json' -H 'sec-fetch-site: same-origin' \
  -d '{"sku":"TEA-1","name":"Green tea","price":{"amount":"45000","currency":"VND"}}' \
  http://localhost:3000/api/v1/inventory/products

# take stock in; use the id of the answer above
curl -b cookies.txt -H 'content-type: application/json' -H 'sec-fetch-site: same-origin' \
  -d '{"productId":"PRODUCT_ID","direction":"in","quantity":10}' \
  http://localhost:3000/api/v1/inventory/record-movement

# list and search
curl -b cookies.txt 'http://localhost:3000/api/v1/inventory/products?q=tea&withTotal=true'
```

The `sec-fetch-site` header passes the cross-site request check. A browser sends it by itself.

Take out more than the stock and the answer is `409` with the code `INVENTORY_STOCK_SHORT` and a `fix` text. Take out until five or fewer remain and the worker logs `Low stock`.

## Where to go next

- [Entities and data](Entities-and-data): every field kind, states, document numbers.
- [Permissions and tenants](Permissions-and-tenants): roles, "only my own rows", multiple companies.
- [Admin app](Admin-app): your own screens.

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
