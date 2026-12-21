🌐 [English](Permissions-and-tenants)

## Permission là code, role là dữ liệu

**Permission** là một chuỗi do code khai báo, ví dụ `sales.order.approve`. **Role** là tập permission mà quản trị viên ghép ở màn **Roles**. Người dùng được gán role.

Mọi thứ đều bị từ chối trừ khi có permission cho phép. Role `admin` giữ mọi permission, và `db:seed` là thứ cấp quyền mới cho nó. **Chạy lại `pnpm exec bieberkit db:seed` sau khi thêm entity, plugin hoặc permission**, nếu không quản trị viên sẽ nhận `403`. Ở production, dùng lệnh seed trong [Triển khai](Tri%E1%BB%83n-khai).

```ts
permissions: {
  read: 'sales.order.read',
  create: 'sales.order.create',
  update: 'sales.order.update',
  delete: 'sales.order.delete',
}
```

Ẩn nút trên màn hình chỉ là tiện dụng. Server kiểm tra mọi request.

## Che field

Một số field cần permission riêng:

```ts
permissions: {
  read: 'crm.customer.read',
  fields: { email: { read: 'crm.customer.read-pii', update: 'crm.customer.update-pii' } },
}
```

Không có quyền đó thì field bị bỏ khỏi câu trả lời và bị từ chối khi gửi lên.

## Điều kiện theo dòng: "chỉ thấy của mình"

Điều kiện là code, gắn với một permission, do module khai báo:

```ts
defineModule({
  name: 'sales',
  entities: [Order],               // Order có: ownerId: f.string({ max: 36 }).index()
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

Cấp cho role *Seller* hai quyền `sales.order.create-own`, `sales.order.read-own`. Danh sách khi đó chỉ trả dòng của họ, lọc ngay trong database.

Ba cái bẫy:

1. **Giới hạn đủ mọi hành động.** `read-own` chỉ giới hạn việc đọc. Role có `sales.order.create` thường vẫn tạo được bản ghi đứng tên người khác.
2. **Dùng field của bạn.** Điều kiện gọi được field đã khai báo cùng `id`, `createdAt`, `updatedAt`. Không gọi được `createdBy`: request bị từ chối với `AUTHZ_UNSUPPORTED_CONDITION`.
3. **Client gửi chủ sở hữu.** Với route tạo sinh sẵn, người gọi gửi `ownerId`, và điều kiện từ chối giá trị khác. Muốn server tự điền thì viết route và service riêng.

Mỗi field chỉ một toán tử (`eq`, `ne`, `in`, `nin`, `gt`, `gte`, `lt`, `lte`), không có `or`, `and`, `not`, không có đường dẫn dấu chấm.

## Tenant

Bật tenancy khi một bản cài phục vụ nhiều công ty không được thấy dữ liệu của nhau.

```ts
tenancy: { mode: 'shared-schema' },  // trong bieberkit.config.ts; dự án mới là 'single'
```

```ts
defineEntity({ name: 'sales.Order', tenant: true, ... })
```

- Entity có tenant có cột `tenant_id`, được lọc ở tầng dữ liệu cho mọi truy vấn.
- Tenant là một UUID. Tenant của request lấy từ header `X-Tenant`, và người dùng phải có role trong tenant đó. Không bao giờ lấy từ phiên đăng nhập.
- Field duy nhất là duy nhất **trong từng tenant**.
- Chính database từ chối tham chiếu từ tenant này sang dòng của tenant khác.
- SQL thuần không qua bộ lọc. `bieberkit check` cảnh báo khi câu lệnh gọi bảng có tenant mà không nhắc tenant.

> **Giới hạn ở 0.7.0:** tenancy dùng được qua API. Admin chưa có chỗ chọn tenant, không gửi header `X-Tenant`, và không có màn hình tạo tenant. Code của bạn phải tự giữ danh sách công ty và gán role cho người dùng ở từng công ty (`createRole`, `assignRole` của `@bieberkit/auth`). Hãy kiểm tra điểm này trước khi định làm sản phẩm nhiều công ty dựa trên admin.

Bật tenancy về sau nghĩa là phải di chuyển dữ liệu. Hãy quyết định sớm.

## Test

```ts
const seller = await app.actingAs(app.newUser(), ['seller']);
const elsewhere = await app.withTenant(OTHER_TENANT).actingAs(app.newUser(), ['admin']);
expect((await elsewhere.get('/api/v1/sales/orders')).body.data).toEqual([]);
```

Xem [Kiểm thử](Ki%E1%BB%83m-th%E1%BB%AD).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
