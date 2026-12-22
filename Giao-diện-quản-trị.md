🌐 [English](Admin-app)

`apps/admin` là ứng dụng React dùng Ant Design. Nó tự vẽ từ metadata của server (`GET /api/v1/_meta`), nên entity mới hiện ra mà không cần viết code front end.

## Một entity được gì

- Một mục menu, danh sách có sắp xếp, lọc, tìm kiếm, phân trang, xuất và nhập dữ liệu.
- Form tạo và sửa với control đúng cho từng loại field.
- Trang chi tiết, có tab đính kèm, bình luận, dòng thời gian khi entity yêu cầu.
- Nút chuyển trạng thái mà người đó được phép chạy.
- Mọi thứ được lọc theo quyền của người đăng nhập.

## Chỉnh màn hình sinh sẵn từ entity

```ts
admin: { title: 'name', list: ['sku', 'name', 'price'] },
fields: {
  discount: f.int({ min: 0, max: 100 }).admin({ visibleWhen: { field: 'type', eq: 'wholesale' } }),
}
```

Ngôn ngữ, nhóm menu, màu và logo lấy từ `bieberkit.config.ts` (xem [Cấu hình](C%E1%BA%A5u-h%C3%ACnh)).

## Giao diện của admin

Màu, tên và logo của dự án bắt đầu từ `bieberkit.config.ts`. Khi server đang chạy, quản trị viên có quyền `settings.manage` đổi chúng ở nhóm **Appearance** trong màn hình thiết lập:

| Thiết lập | Hiện ở đâu |
| --- | --- |
| `settings.site.logo` | khung và màn đăng nhập |
| `settings.site.logo-dark` | như trên, khi đang dùng bảng màu tối |
| `settings.site.favicon` | biểu tượng của tab trình duyệt |
| `settings.site.tagline` | câu ở màn đăng nhập, mỗi ngôn ngữ của admin một câu |

Tệp tải lên là PNG, JPEG, WebP hoặc SVG, tối đa khoảng 43 KB. Ảnh được phục vụ ở `/api/v1/settings/look/<logo|logo-dark|favicon>?v=<version>`, trình duyệt giữ mãi; ảnh mới là địa chỉ mới. `GET /api/v1/settings/look` và `GET /api/v1/settings/public` trả địa chỉ đó, không còn là giá trị `data:`. Trang đổi ngay khi một thiết lập được lưu.

Tham chiếu: [admin identity](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/admin-identity.md).

## Màn hình tự viết

Tạo `apps/admin/src/part.ts`. Đây là một admin part tên `app`.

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

Key của message bắt đầu bằng `app.`. Mọi ngôn ngữ của dự án cần đủ cùng bộ key.

## Slot

Một part thêm được: mục menu, trang, nút trên header, thông báo, tab của bản ghi, control của field, khối trang chủ, tab tài khoản, trang công khai, màn đăng nhập, gate, nút trên danh sách, và màn thay thế cho danh sách hoặc form sinh sẵn. Danh sách slot là đóng: part không đổi được khung.

Plugin dùng cùng các slot này, xem [Viết plugin](Vi%E1%BA%BFt-plugin).

## Lỗi khi build

| Mã | Ý nghĩa |
| --- | --- |
| `BK_ADMIN_PART_INVALID` | một part có lỗi; thông báo liệt kê đủ |
| `BK_ADMIN_TWO_COPIES` | có hai bản React hoặc Ant Design; hãy khớp phiên bản |
| `BK_ADMIN_NOT_BUILT` | role web khởi động khi admin chưa build |

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
