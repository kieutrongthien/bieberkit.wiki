🌐 [English](Entities-and-data)

Entity là định nghĩa duy nhất của một loại bản ghi.

```ts
export const Order: EntityDef<'sales.Order'> = defineEntity({
  name: 'sales.Order',        // module.Entity
  table: 'sales_orders',      // snake_case, bắt đầu bằng tên module
  tenant: true,               // dữ liệu thuộc về tenant
  softDelete: true,           // xóa mềm: chỉ đánh dấu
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

Chỉ những thao tác liệt kê trong `api` mới có route. `admin.title` là field dùng để gọi tên bản ghi trên màn hình.

Bảng nào cũng có `id`, `version`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`; `tenant_id` và `deletedAt` đi cùng `tenant` và `softDelete`.

## Các loại field

| Loại | Dùng cho |
| --- | --- |
| `f.id()` | khóa chính UUIDv7 |
| `f.string({ min, max })`, `f.text()`, `f.email()` | chữ ngắn, chữ dài, địa chỉ email |
| `f.int({ min, max })`, `f.decimal({ precision, scale })` | số |
| `f.money({ currency })` | tiền, lưu dạng số nguyên đã nhân hệ số, gửi dạng `{ amount: "45000", currency: "VND" }` |
| `f.boolean()`, `f.date()`, `f.dateTime()` | |
| `f.oneOf([...])` | danh sách giá trị cố định |
| `f.sequence({ pattern, resetEvery })` | số chứng từ. Token: `{yyyy}`, `{yy}`, `{mm}` và một `{seq:N}` |
| `f.state({ initial, transitions })` | máy trạng thái |
| `f.file()`, `f.image()` | tệp tải lên trong thư viện media |
| `f.belongsTo()`, `f.hasOne()`, `f.hasMany()` | quan hệ |
| `f.createdAt()`, `f.updatedAt()` | mốc thời gian |
| `f.custom({ column, jsonSchema, zod, tsType })` | kiểu riêng của bạn |

## Modifier

| Modifier | Tác dụng |
| --- | --- |
| `.optional()` | được để trống |
| `.default(value)` | giá trị khi không gửi |
| `.unique()` | duy nhất, theo từng tenant với entity có tenant |
| `.index()` | **bắt buộc nếu muốn lọc hoặc sắp xếp** theo field |
| `.searchable()` | được search engine và `?q=` tìm |
| `.aggregatable()` | được cộng hoặc nhóm qua route aggregate |
| `.localized()` | mỗi ngôn ngữ một giá trị (`?locale=`) |
| `.encrypted()` | mã hóa khi lưu; không index hay tìm kiếm được |
| `.pii()` | đánh dấu dữ liệu cá nhân |
| `.computed(fn, { stored })` | giá trị tính toán; muốn index thì phải lưu |
| `.admin({ widget, visibleWhen, requiredWhen, accept })` | cách form xử lý field |

## Máy trạng thái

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

Mỗi transition trở thành `POST /api/v1/<module>/<resource>/:id/actions/<name>` và cần header `If-Match` mang version bạn đã đọc. Không thể đổi trạng thái bằng cập nhật thường: `PATCH` có gửi `status` bị từ chối với `400`. (`z` là `import * as z from 'zod/mini'`.)

## Tùy chọn khác

| Tùy chọn | Tác dụng |
| --- | --- |
| `features: ['attachments', 'comments', 'timeline', 'tags']` | tính năng chung trên từng bản ghi |
| `importKey: 'code'` | field duy nhất để import cập nhật được bản ghi đã có |
| `retention` | giữ dữ liệu bao lâu |
| `subjectField` | field định danh con người của dòng, phục vụ yêu cầu về quyền riêng tư |
| `orm` | thêm index và ràng buộc unique nhiều cột |

## Đổi schema

```sh
pnpm exec bieberkit migrate:make add-customer-phone
pnpm exec bieberkit migrate
```

`migrate:make` so entity của bạn với snapshot đã commit, không so với database đang chạy. Commit các file nó ghi ra.

Khi phát hành production, bản cũ và bản mới chạy song song. Vì vậy đổi schema theo từng bước: **thêm** cột, **điền** dữ liệu, và chỉ xóa cột cũ ở **bản phát hành sau**. `bieberkit check` cảnh báo câu lệnh phá hủy dữ liệu, và `migrate` từ chối chạy chúng nếu không có `--allow-destructive`.

## Database

PostgreSQL 15+ và MySQL 8.4+ được hỗ trợ hạng nhất. SQLite dùng cho phát triển, demo và hệ thống nhỏ một máy. So sánh chữ có thể chính xác, không phân biệt hoa thường hoặc không phân biệt dấu, và cho kết quả giống nhau trên cả ba, kể cả tiếng Việt.

Tham chiếu: [đặc tả, mục 9 và 10](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
