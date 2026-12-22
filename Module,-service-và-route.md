🌐 [English](Modules,-services-and-routes)

## Module đóng góp những gì

`module.ts` là danh sách mọi thứ module thêm vào ứng dụng.

| Key | Đóng góp |
| --- | --- |
| `entities` | entity |
| `routes` | route tự viết |
| `jobs`, `subscriptions`, `schedules` | xử lý nền |
| `workflows` | công việc nhiều bước |
| `settings` | thiết lập quản trị viên đổi được |
| `services` | service trong container |
| `documents`, `transfers` | chứng từ PDF, nhập và xuất |
| `scopedPermissions` | permission có điều kiện theo dòng |
| `extends` | bổ sung vào thứ mà plugin cung cấp |
| `fragments` | các phần của trang công khai |

## Service

Service là một hàm thường giữ một quy tắc nghiệp vụ. Nó nhận database và dữ liệu vào có kiểu, và là nơi duy nhất mở transaction. Route, action, job, subscriber gọi service, nên quy tắc đúng ở mọi lối vào.

Xem `recordMovement` trong [Xây hệ thống đầu tiên](X%C3%A2y-h%E1%BB%87-th%E1%BB%91ng-%C4%91%E1%BA%A7u-ti%C3%AAn).

## Route

```ts
defineRoute({
  method: 'POST',
  url: '/api/v1/inventory/record-movement',
  permission: 'inventory.movement.create',   // hoặc public: true
  schema: { body: { /* JSON Schema */ }, response: { 201: { /* JSON Schema */ } } },
  async handler(ctx) { /* ... */ },
});
```

Mỗi route cần đúng một trong hai: `permission` hoặc `public: true`, và phải có schema response. Chỉ những gì schema response liệt kê mới được gửi đi, nên cột mới trong database không vô tình bị lộ.

Context của handler:

| Thành phần | Chứa |
| --- | --- |
| `ctx.params`, `ctx.query`, `ctx.body`, `ctx.headers` | request, đã được validate |
| `ctx.principal`, `ctx.tenantId`, `ctx.ip` | ai gọi, cho tenant nào |
| `ctx.can(permission)` | kiểm tra thêm một quyền |
| `ctx.access(...)`, `ctx.allows(...)` | điều kiện dòng và che field của người gọi |
| `ctx.status(code)`, `ctx.header(name, value)` | response |
| `ctx.log`, `ctx.requestId`, `ctx.traceId` | ghi log |
| `ctx.services` | `database`, `config`, `mail`, `queue`, `cache`, `storage`, `auth`, `content`, `permissions`, `settingReader`, `entities`, `pluginEnv` |

> Route bạn tự viết phải tự áp điều kiện theo dòng, thứ mà route sinh sẵn làm giúp. Nếu role giới hạn dòng, hãy áp `ctx.access` vào truy vấn, hoặc đọc qua entity.

Route công khai (ví dụ form liên hệ) bị giới hạn tần suất và không có người dùng. Hãy validate chặt.

## Setting

Setting là giá trị quản trị viên đổi được mà không cần phát hành.

```ts
import { defineSetting } from '@bieberkit/core';

defineSetting({
  key: 'sales.approval.limit',        // chữ thường, ngăn bằng dấu chấm
  type: 'number',                     // string, number, boolean, enum, json
  default: 10_000_000,
  min: 0,
  label: { en: 'Approval limit', vi: 'Hạn mức duyệt' },
  scope: 'tenant',                    // hoặc 'global'
  public: false,                      // true: đọc được không cần đăng nhập
  secret: false,                      // true: lưu mã hóa, không bao giờ gửi lại
});
```

Thêm vào `settings` của module. Nó hiện trong admin ở **Settings**; đọc trong route qua `ctx.services.settingReader`.

Tham chiếu: [đặc tả module core](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/core.md), [HTTP](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/http.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
