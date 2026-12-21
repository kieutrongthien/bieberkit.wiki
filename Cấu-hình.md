🌐 [English](Configuration)

Có hai nơi cấu hình, mỗi nơi một nhiệm vụ:

| Nơi | Chứa | Commit | Đổi thì cần |
| --- | --- | --- | --- |
| `bieberkit.config.ts` | dự án **là gì**: plugin, loại database, ngôn ngữ, theme | có | build lại |
| biến môi trường (`.env` khi phát triển) | dự án **chạy ở đâu**: URL, bí mật, driver | không | khởi động lại |

Loại thứ ba là **setting**, do quản trị viên đổi khi hệ thống đang chạy (xem [Module, service và route](Module,-service-v%C3%A0-route)).

Code của bạn không bao giờ đọc `process.env`. Framework đưa cho bạn cấu hình đã được kiểm tra.

## bieberkit.config.ts

```ts
import { defineConfig } from '@bieberkit/core';
import type { ProjectConfigInput } from '@bieberkit/core';

const config: ProjectConfigInput = defineConfig({
  name: 'shop',
  author: 'Your Name <you@example.com>',
  license: 'UNLICENSED',
  database: { dialect: 'sqlite' },
  tenancy: { mode: 'single' },
  locales: { default: 'en', supported: ['en', 'vi'] },
  plugins: [
    '@bieberkit/plugin-audit-log',
    '@bieberkit/plugin-media',
    '@bieberkit/plugin-notifications',
    '@bieberkit/plugin-roles',
    '@bieberkit/plugin-settings',
    '@bieberkit/plugin-users',
  ],
});

export default config;
```

Các key khác:

| Key | Thiết lập gì |
| --- | --- |
| `theme` | `colors`, `dark.colors`, `radius` (0 đến 24), `spacing` (2 đến 8), `fonts.sans`, `fonts.mono`, `darkMode` (`auto`, `light`, `dark`) |
| `admin.brand` | `name`, `logo` (data URI), `tagline` trên màn đăng nhập |
| `admin.menu` | nhóm menu và thứ tự: `{ id, label, items }`; item là entity, module hoặc trang |

## Biến môi trường

`.env.example` liệt kê đủ mọi key của dự án, kể cả key của plugin.

```sh
pnpm exec bieberkit env:check            # giá trị có hợp lệ không?
pnpm exec bieberkit env:example --write  # cập nhật .env.example
```

Những key bạn gặp đầu tiên:

| Key | Ý nghĩa | Mặc định |
| --- | --- | --- |
| `APP_ENV` | `development`, `test` hoặc `production` | `development` |
| `APP_URL` | địa chỉ công khai của API | |
| `APP_PORT` | cổng của role web | `3000` |
| `APP_KEY`, `AUTH_SECRET` | khóa bí mật; được sinh sẵn khi phát triển | |
| `DB_CONNECTION`, `DATABASE_URL` | database ứng dụng dùng | |
| `MIGRATE_DATABASE_URL` | tài khoản có quyền DDL, chỉ migration dùng | `DATABASE_URL` |
| `REDIS_URL`, `CACHE_REDIS_URL` | Valkey cho queue và cho cache | |
| `QUEUE_DRIVER` | `sync`, `database`, `redis` | `sync` |
| `CACHE_DRIVER` | `memory`, `file`, `database`, `redis` | `file` |
| `STORAGE_DISK` | `local` hoặc `s3` (kèm `S3_*`) | `local` |
| `MAIL_DRIVER` | `log` hoặc `smtp` (kèm `SMTP_URL`, `MAIL_FROM`) | `log` |
| `TRUST_PROXY` | tin proxy nào khi lấy địa chỉ client | |
| `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD` | quản trị viên đầu tiên, `db:seed` dùng | |

Biến môi trường thật được ưu tiên hơn `.env`.

Khi chạy production, server **từ chối khởi động** nếu cấu hình thiếu hoặc không an toàn, và liệt kê mọi lỗi một lượt, kèm cách sửa từng lỗi. Xem [Triển khai](Tri%E1%BB%83n-khai).

Tiếp theo: [Xây hệ thống đầu tiên](X%C3%A2y-h%E1%BB%87-th%E1%BB%91ng-%C4%91%E1%BA%A7u-ti%C3%AAn).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
