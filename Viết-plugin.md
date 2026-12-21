🌐 [English](Writing-a-plugin)

Làm plugin khi một tính năng cần dùng lại ở nhiều dự án, hoặc để chia sẻ. Chỉ cho một dự án thì [module](Module,-service-v%C3%A0-route) là đủ.

## Bắt đầu

```sh
pnpm bieberkit make:plugin bieberkit-plugin-notes   # tạo plugins/notes
pnpm install
pnpm bieberkit add bieberkit-plugin-notes
pnpm bieberkit generate
pnpm bieberkit migrate
pnpm dev
```

## Bố cục

```
plugins/notes/
├── package.json
└── src/
    ├── index.ts        definePlugin: phần server nhận
    ├── entities/  services/  routes/  actions/  jobs/  events/  workflows/  settings/
    └── admin/
        ├── index.ts    defineAdminPlugin: phần admin nhận
        ├── pages/  tabs/  fields/  components/  lib/  messages/
        └── tsconfig.json
```

Gốc của `src/` chỉ chứa `index.ts` và test. Khi plugin còn nằm trong dự án của bạn, mã nguồn của nó là thứ được chạy.

## Admin part

```ts
import { defineAdminPlugin } from '@bieberkit/admin-core';
import type { AdminPart, AdminView } from '@bieberkit/admin-core';

const part: AdminPart<AdminView> = defineAdminPlugin({
  name: 'bieberkit-plugin-notes',     // tên của package
  menu: [{ page: '/notes', group: 'content' }],
  pages: [
    { path: '/notes', title: 'notes.title', permission: 'notes.read', load: () => import('./pages/NotesPage.tsx') },
  ],
  messages: { en: () => import('./messages/en.ts'), vi: () => import('./messages/vi.ts') },
});

export default part;
```

Không import màn hình hay style ở đầu file này: bước build đọc nó bằng Node.js.

React, Ant Design và các package admin là **peer dependency tùy chọn**. Giữ phiên bản devDependencies bằng với `apps/admin`.

## Quy tắc

- Chữ hiển thị: mọi key bắt đầu bằng tên ngắn (`notes.`); tiếng Anh là bản chuẩn.
- Màn hình chạy được ở bề rộng 360 px và đạt chuẩn truy cập WCAG 2.2 AA.
- Chỉ gọi plugin khác qua những gì package của nó export, không qua file hay bảng của nó.
- Migration thuộc về plugin: các bước có thứ tự và phiên bản. Không phát hành bước thêm và bước xóa trong cùng một bản minor.
- Khai báo các dialect bạn hỗ trợ. Tránh SQL riêng của một database.

## Plugin được tin tưởng hoàn toàn

Nó chạy bên trong server của bạn với mọi quyền của server. Chỉ cài plugin bạn tin, và đọc nó như đọc một dependency.

## Phát hành

```sh
cd plugins/notes
pnpm build
pnpm publish
```

Dự án khác chạy `pnpm bieberkit add bieberkit-plugin-notes`.

## Hướng dẫn đầy đủ (tiếng Anh)

Tài liệu cho tác giả plugin, đủ mọi slot và hook của admin: [docs/guides/writing-a-plugin.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/guides/writing-a-plugin.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
