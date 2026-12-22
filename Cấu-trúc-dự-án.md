🌐 [English](Project-structure)

Một dự án `blank` mới trông như sau:

```
shop/
├── bieberkit.config.ts      dự án là gì: database, tenancy, ngôn ngữ, plugin
├── apps/
│   ├── server/
│   │   └── src/
│   │       ├── main.ts      điểm vào của mọi role phía server
│   │       ├── seed.ts      dữ liệu mẫu của bạn (tùy chọn)
│   │       └── modules/     code nghiệp vụ của bạn
│   └── admin/
│       └── src/
│           ├── main.tsx     khởi động admin
│           └── part.ts      màn hình tự viết (bạn tạo thêm)
├── packages/client/         API client có kiểu, được sinh ra, commit vào git
├── migrations/              migration của module, commit vào git
├── .bieberkit/              được sinh ra, không commit
├── compose.yaml             dịch vụ cho phát triển
├── compose.prod.yaml        production
├── Dockerfile
├── deploy/                  Caddy, script sao lưu và tải bản sao lưu lên
├── .env                     bí mật của bạn, không bao giờ commit
├── .env.example             đủ mọi key, không có giá trị
├── AGENTS.md                quy tắc cho coding agent
└── .agents/skills/          Agent Skill: thêm entity, module, workflow, viết test, nâng cấp
```

Template `cms` có thêm `apps/site/` (website công khai) và module `forms`.

## Một module

Module là một thư mục cho một mảng nghiệp vụ. Tạo bằng CLI để đúng bố cục:

```sh
pnpm bieberkit make:module inventory
```

```
apps/server/src/modules/inventory/
├── module.ts        liệt kê những gì module đóng góp
├── module.test.ts
├── entities/        mỗi file một defineEntity
├── services/        logic nghiệp vụ và transaction
├── routes/          route tự viết
├── actions/         action của entity
├── jobs/            job chạy nền
├── events/          tên sự kiện, payload, subscription
├── workflows/       công việc nhiều bước
└── settings/        thiết lập quản trị viên đổi được
```

Chỉ tạo những thư mục bạn cần. `pnpm bieberkit check layout` cảnh báo khi file đặt sai chỗ.

Chiều phụ thuộc là cố định: route, action, job, subscriber gọi service. Service không bao giờ gọi ngược lại.

## Khai báo export phải ghi kiểu

Dự án biên dịch với `isolatedDeclarations`. Hãy ghi kiểu cho mọi hằng và hàm được export, như generator vẫn làm:

```ts
const definition: ModuleDef = defineModule({ name: 'sales' });
```

## File nào cũng có header

`pnpm check` bắt buộc mỗi file có comment header (mục 23 của đặc tả): tên dự án, đường dẫn file, mô tả, tác giả, bản quyền và license. Generator tự viết header. Khi tạo file bằng tay, hãy giữ quy tắc này.

## Những gì được sinh ra

`pnpm exec bieberkit generate` ghi ra `.bieberkit/` (type, OpenAPI) và `packages/client/`. Không sửa file có đánh dấu `@generated`: hãy sửa entity hoặc route rồi sinh lại.

Tiếp theo: [Cấu hình](C%E1%BA%A5u-h%C3%ACnh).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
