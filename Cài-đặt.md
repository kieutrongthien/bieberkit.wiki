🌐 [English](Installation)

## Yêu cầu

| Công cụ | Phiên bản | Dùng cho |
| --- | --- | --- |
| Node.js | 24.12 trở lên | mọi việc |
| pnpm | phiên bản dự án ghim (`corepack enable`) | mọi việc; không hỗ trợ npm, yarn, bun |
| Docker | bản mới bất kỳ | PostgreSQL, MySQL, Valkey khi phát triển, và image production |

SQLite không cần gì thêm, nên bạn có thể thử BieberKit mà không cần Docker.

## Tạo dự án

```sh
corepack enable
pnpm create bieberkit shop
```

Lệnh cài phiên bản có tag npm `latest`, tức 1.0.0 trở lên. Dự án bạn đã tạo bằng một bản beta 0.x giữ nguyên các phiên bản đã ghim: xem [Nâng cấp](N%C3%A2ng-c%E1%BA%A5p).

Lệnh sẽ hỏi template, database và license. Muốn bỏ qua câu hỏi thì truyền cờ:

```sh
pnpm create bieberkit shop --yes --template blank --db sqlite
```

| Cờ | Giá trị | Mặc định |
| --- | --- | --- |
| `--template` | `blank`, `cms` | được hỏi |
| `--db` | `postgres`, `mysql`, `sqlite` | được hỏi (`sqlite` nếu có `--yes`) |
| `--plugins` | danh sách plugin | plugin của template |
| `--admin` / `--no-admin` | | có admin |
| `--site` / `--no-site` | | `cms` có site |
| `--author`, `--license` | | license `UNLICENSED` |
| `--no-install`, `--no-git` | | có cài đặt và `git init` |

> **Bản phát hành chưa đủ 7 ngày sẽ không cài được.** Dự án đặt `minimumReleaseAge` trong `pnpm-workspace.yaml` để phòng tấn công chuỗi cung ứng. Hãy chờ, hoặc tạo dự án từ bản trước đó. Đừng hạ thiết lập này.

## Chạy lần đầu

Dùng PostgreSQL hoặc MySQL thì database phải đang chạy trước khi `migrate`: hãy chạy dòng `docker compose`. Dùng SQLite thì bỏ qua.

```sh
cd shop
pnpm install
pnpm exec bieberkit generate
docker compose up -d        # chỉ PostgreSQL và MySQL
pnpm exec bieberkit migrate:make
pnpm exec bieberkit migrate
pnpm exec bieberkit db:seed
pnpm dev
```

`pnpm dev` chạy web, worker, scheduler trong một tiến trình ở chế độ watch, và phục vụ admin bằng Vite. Lệnh này tự bật các dịch vụ trong `compose.yaml`; thêm `--no-services` để bỏ qua.

| Địa chỉ | Là gì |
| --- | --- |
| `http://localhost:5173/` | trang quản trị |
| `http://localhost:3000` | API |
| `http://localhost:3000/api/v1/openapi.json` | tài liệu OpenAPI |
| `http://localhost:3000/health/ready` | kiểm tra sẵn sàng |

Đăng nhập bằng `USERS_ADMIN_EMAIL` và `USERS_ADMIN_PASSWORD` trong file `.env`. Mật khẩu này được sinh riêng cho dự án khi tạo.

Không có Valkey thì bạn sẽ thấy cảnh báo về realtime. Ứng dụng vẫn chạy; chỉ là màn hình không tự làm mới.

## Kiểm tra dự án ổn không

```sh
pnpm check      # quy tắc của dự án
pnpm test       # test
pnpm exec bieberkit doctor   # môi trường và dịch vụ
```

Tiếp theo: [Cấu trúc dự án](C%E1%BA%A5u-tr%C3%BAc-d%E1%BB%B1-%C3%A1n).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
