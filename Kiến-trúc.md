🌐 [English](Architecture)

## Một codebase, bốn role tiến trình

Cùng một code, cùng một image, chạy thành các tiến trình khác nhau. Lệnh của container chọn role.

```mermaid
flowchart LR
  B[Trình duyệt và API client] --> P[Reverse proxy]
  P --> W[web x N]
  W --> DB[(Database)]
  W --> V[(Valkey)]
  K[worker x M] --> DB
  K --> V
  S[scheduler x 1] --> V
  M[migrate, một lần mỗi bản phát hành] --> DB
  K --> E[Mail, lưu trữ, webhook]
```

| Role | Làm gì | Số lượng |
| --- | --- | --- |
| `web` | phục vụ API, admin và đăng nhập | tùy lưu lượng |
| `worker` | chạy job và workflow, gửi sự kiện trong outbox | tùy độ dài hàng đợi |
| `scheduler` | khởi động job theo lịch | **đúng một** |
| `migrate` | đổi schema database | một lần, trước khi phát hành |

Khi phát triển, `pnpm dev` chạy web, worker và scheduler trong một tiến trình.

## Các tầng

Package chỉ được import xuống tầng dưới.

| Tầng | Package |
| --- | --- |
| Công cụ | `bieberkit` (CLI), `create-bieberkit`, `@bieberkit/mcp` |
| Sản phẩm | admin, site kit, tokens, content, testing |
| Hợp đồng | http, data, auth, queue, cache, storage, mail, search, log |
| Nền tảng | core (chỉ dùng module có sẵn của Node.js) |

Thư viện driver (client Valkey, SDK S3, thư viện SMTP) nằm sau adapter của package hợp đồng. Code của bạn nói chuyện với hợp đồng, nên đổi driver chỉ cần đổi biến môi trường.

## Bốn cách mở rộng

| Đơn vị | Là gì | Dùng khi |
| --- | --- | --- |
| **Module** | một thư mục trong dự án | các mảng nghiệp vụ của bạn |
| **Plugin** | package npm có entity, route, migration, màn hình riêng | tính năng dùng lại ở nhiều dự án |
| **Block** | mã nguồn được chép vào dự án (`bieberkit add <block>`) | điểm khởi đầu mà bạn sẽ sửa |
| **Recipe** | hướng dẫn bằng chữ | thứ quá đặc thù để đóng gói |

## Đường đi của một thao tác ghi

Hiểu đường đi này là hiểu được phần lớn các quy tắc.

```mermaid
sequenceDiagram
  participant C as Client
  participant R as Route
  participant S as Service
  participant D as Database
  participant O as Worker
  C->>R: POST (phiên hoặc token)
  R->>R: tenant, quyền, validation
  R->>S: gọi service
  S->>D: begin, ghi dữ liệu, outbox, audit, commit
  S-->>R: result
  R-->>C: response (chỉ field có trong schema)
  O->>D: đọc outbox
  O->>O: chạy job, gửi mail, webhook, tín hiệu
```

Các quy tắc suy ra từ đó:

1. Chỉ **service** mở transaction.
2. **Không làm gì ra bên ngoài trong transaction**: không gọi HTTP, không đẩy queue, không gửi mail, không ghi cache. Ghi một bản ghi outbox; worker làm sau khi commit.
3. Outbox giao **ít nhất một lần**, nên job phải cho cùng kết quả khi chạy hai lần.
4. Lỗi là object có mã ổn định, không bao giờ là chuỗi.

Tiếp theo: [Entity và dữ liệu](Entity-v%C3%A0-d%E1%BB%AF-li%E1%BB%87u). Tham chiếu: [đặc tả, mục 4 và 7](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
