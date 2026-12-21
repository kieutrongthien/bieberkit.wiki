🌐 [English](Testing)

```sh
pnpm test                                        # tất cả
pnpm test apps/server/src/modules/inventory      # một thư mục
pnpm exec bieberkit test --watch
```

Đặt test cạnh code, tên `*.test.ts`. Test chạy bằng Vitest.

## Ứng dụng test

`createTestApp` khởi động server thật trên một database. Chỉ người dùng đăng nhập và tenant được giả lập, nên quyền, validation và transaction hoạt động như production.

```ts
const app = await createTestApp({ modules: [inventory], roles: { keeper: ['inventory.product.read'] } });
```

| Lệnh gọi | Được gì |
| --- | --- |
| `app.actingAs(app.newUser(), ['admin'])` | client mang role |
| `app.actingWith(user, ['inventory.product.read'])` | client có đúng các permission này |
| `app.anonymous()` | client không đăng nhập |
| `app.withTenant(id)` | cùng ứng dụng, ở tenant khác |
| `app.factory(Product).create(overrides)` | một dòng hợp lệ |
| `app.close()` | dọn dẹp |

Client có `get`, `post`, `put`, `patch(url, body, version)`, `delete(url, version)`; mỗi lệnh trả `{ status, headers, body }`.

## Test được tặng kèm

```ts
describeEntityContracts({ modules: [inventory] });     // validation và phân trang của mọi entity
describeEntityPermissions({ modules: [inventory] });   // ma trận quyền và tenant
```

## Những gì nên tự test

- Từng quy tắc nghiệp vụ, qua route của nó.
- Người không có quyền nhận `403`.
- Tenant khác không thấy gì.
- Hai request cùng lúc, với các quy tắc như tồn kho hay công nợ.

## Database khác

```ts
describeDialects('stock', ({ open }) => {
  // createTestApp({ modules: [inventory], open })
});
```

Bộ này chạy trên SQLite, và trên PostgreSQL, MySQL khi có URL. Hoặc chạy cả bộ test trên một server với `BK_TEST_DIALECT=postgres` và `DATABASE_URL_POSTGRES`. Nếu production dùng PostgreSQL, hãy test trên PostgreSQL: hành vi đồng thời khác SQLite.

## Không ra mạng ngoài

`installNetworkGuard` của `@bieberkit/testing` làm test thất bại nếu kết nối ra ngoài máy.

Tham chiếu: [testing](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/testing.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
