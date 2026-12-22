🌐 [English](Content-and-public-site)

## Bắt đầu với template cms

```sh
pnpm create bieberkit mysite --template cms --db postgres
```

Template thêm `apps/site` (website TanStack Start render phía server), module `forms` cho form công khai, và các plugin: pages, categories, tags, menus, seo, theme, redirects, privacy, media.

Trong admin, biên tập viên viết trang bằng trình soạn khối, dựng menu, đặt trường SEO và chuyển hướng. Website hiển thị chúng kèm sitemap, `robots.txt`, xem trước bản nháp, mỗi ngôn ngữ một địa chỉ (`/en/...`, `/vi/...`) và cache tự xóa khi nội dung đổi.

- Template bắt đầu với một ngôn ngữ là `en`. Thêm ngôn ngữ khác vào `locales.supported`, nếu không `/vi/...` trả `404`. Một bài chỉ được viết bằng ngôn ngữ mà website phục vụ (`locales.supported`), và website nhiều ngôn ngữ cũng liệt kê chúng trong `apps/site/src/locales.ts`.
- Sitemap chỉ có khi site chạy với `APP_ENV=production` và `SITE_URL`.
- `pnpm check` báo 4 cảnh báo về dữ liệu cá nhân chưa có quy tắc lưu giữ (form và consent). Hãy quyết định giữ bao lâu trước khi chạy thật.

## Tài liệu nội dung

Nội dung giàu định dạng được lưu dạng khối, không bao giờ là HTML thô:

```ts
{ version: 1, blocks: [ /* đoạn văn, tiêu đề, danh sách, ảnh, ... */ ] }
```

```ts
import { createContent } from '@bieberkit/content';

const content = createContent();
const document = content.parse(input);   // chặt: từ chối dữ liệu sai khi ghi
const html = content.html(document);     // dễ dãi: bỏ qua phần không vẽ được
```

Video chỉ nhận YouTube và Vimeo. Muốn thêm khối riêng thì dùng `defineBlock({ type, schema, render })` và truyền vào `createContent({ blocks: [...] })`.

## Route công khai

Website công khai gọi API như mọi client khác. Route cho khách được khai báo `public: true`; nó không có người dùng và bị giới hạn tần suất. Chỉ trả về những gì khách được xem, và validate chặt. Module `forms` của template là ví dụ đầy đủ.

## Thêm trang công khai của riêng bạn

`apps/site` là code của bạn. Thêm route trong `apps/site/src/routes/`. Giữ bí mật ở phía server của site.

Tham chiếu: [content](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/content.md), [composition](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/composition.md), [public forms](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/public-forms.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
