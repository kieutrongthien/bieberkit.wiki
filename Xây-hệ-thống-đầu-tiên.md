🌐 [English](Build-your-first-system)

Bạn sẽ làm một kho hàng nhỏ: sản phẩm, phiếu nhập xuất, một quy tắc ("tồn kho không bao giờ âm") và một job chạy nền. Bài này mất khoảng nửa giờ và đi qua các phần chính của framework.

Trước hết, tạo dự án như trong [Cài đặt](C%C3%A0i-%C4%91%E1%BA%B7t):

```sh
pnpm create bieberkit@beta shop --yes --template blank --db sqlite
cd shop
pnpm install
```

CLI tự viết header cho mỗi file nó tạo. Hãy giữ lại, và thêm header tương tự cho file bạn tạo bằng tay: `pnpm check` bắt buộc. Code dưới đây lược bỏ header.

## 1. Sinh khung

```sh
pnpm bieberkit make:module inventory
pnpm bieberkit make:entity inventory.Product
pnpm bieberkit make:entity inventory.Movement
pnpm bieberkit make:job inventory.report-low-stock
```

Generator tự thêm entity và job vào `module.ts`. Dữ liệu thuộc về một tenant thì thêm `--tenant` vào `make:entity`.

## 2. Mô tả dữ liệu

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

Từ hai định nghĩa này, bạn đã có bảng, validation, route REST, permission và màn hình quản trị.

## 3. Viết quy tắc nghiệp vụ

Quy tắc nằm trong **service**, và chỉ service được mở transaction.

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

Ba điểm cần chú ý:

- **Chốt chặn bằng version.** Hai người có thể xuất kho cùng một lúc. Nếu không có dòng ghi `lastMovementAt`, cả hai đọc cùng một tồn kho và cả hai thành công. Có dòng đó, một người nhận lỗi và phải làm lại. Cùng một test trên PostgreSQL đã bán âm kho khi bỏ dòng này và giữ đúng khi có nó.
- **Sự kiện** được ghi vào outbox trong cùng transaction. Worker gửi nó sau khi commit, nên không bao giờ gửi cho thay đổi đã bị rollback.
- **Bản ghi audit** cũng nằm trong cùng transaction.

Ví dụ này cộng toàn bộ phiếu để ra tồn kho, đủ để học. Hệ thống thật nên có cột số dư trên sản phẩm và cập nhật nó trong cùng transaction.

## 4. Thêm route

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

Route nào cũng phải khai báo `permission` (hoặc `public: true`) và schema của response. Field không có trong schema sẽ không được gửi ra.

## 5. Xử lý sự kiện ở nền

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

Job được giao ít nhất một lần, nên handler phải cho cùng kết quả khi chạy hai lần.

`apps/server/src/modules/inventory/events/subscriptions.ts`:

```ts
import type { QueueSubscription } from '@bieberkit/queue';
import { reportLowStock } from '../jobs/report-low-stock.ts';
import { MOVEMENT_RECORDED } from '../services/record-movement.ts';

export const subscriptions: readonly QueueSubscription[] = [{ event: MOVEMENT_RECORDED, job: reportLowStock }];
```

## 6. Lắp module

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

Giữ lại các comment `// bieberkit:`: generator chèn mục mới vào đó.

## 7. Test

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

Test khởi động server thật trên database trong bộ nhớ. Chỉ người dùng đăng nhập là được giả lập.

```sh
pnpm exec bieberkit generate
pnpm check
pnpm test
```

## 8. Migrate và chạy

```sh
pnpm exec bieberkit migrate:make inventory
pnpm exec bieberkit migrate
pnpm exec bieberkit db:seed
pnpm dev
```

Commit các file mới trong `migrations/`. Mở `http://localhost:5173/`, đăng nhập bằng tài khoản quản trị trong `.env`, bạn sẽ thấy **Sản phẩm** và **Phiếu nhập xuất** trong menu, đủ danh sách và form.

## 9. Gọi API

```sh
# đăng nhập; cookie phiên được lưu vào cookies.txt
curl -c cookies.txt -H 'content-type: application/json' \
  -d '{"email":"admin@example.com","password":"YOUR_PASSWORD"}' \
  http://localhost:3000/api/auth/sign-in/email

# tạo sản phẩm (tiền là một object, amount là chuỗi)
curl -b cookies.txt -H 'content-type: application/json' -H 'sec-fetch-site: same-origin' \
  -d '{"sku":"TEA-1","name":"Green tea","price":{"amount":"45000","currency":"VND"}}' \
  http://localhost:3000/api/v1/inventory/products

# nhập kho; dùng id trong câu trả lời ở trên
curl -b cookies.txt -H 'content-type: application/json' -H 'sec-fetch-site: same-origin' \
  -d '{"productId":"PRODUCT_ID","direction":"in","quantity":10}' \
  http://localhost:3000/api/v1/inventory/record-movement

# liệt kê và tìm kiếm
curl -b cookies.txt 'http://localhost:3000/api/v1/inventory/products?q=tea&withTotal=true'
```

Header `sec-fetch-site` để qua bước kiểm tra request chéo trang. Trình duyệt tự gửi header này.

Xuất nhiều hơn tồn kho sẽ nhận `409` với mã `INVENTORY_STOCK_SHORT` và phần `fix` hướng dẫn cách sửa. Xuất đến khi còn từ năm trở xuống, worker sẽ ghi log `Low stock`.

## Đọc tiếp

- [Entity và dữ liệu](Entity-v%C3%A0-d%E1%BB%AF-li%E1%BB%87u): mọi loại field, trạng thái, số chứng từ.
- [Phân quyền và tenant](Ph%C3%A2n-quy%E1%BB%81n-v%C3%A0-tenant): role, "chỉ thấy dòng của mình", nhiều công ty.
- [Giao diện quản trị](Giao-di%E1%BB%87n-qu%E1%BA%A3n-tr%E1%BB%8B): màn hình tự viết.

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
