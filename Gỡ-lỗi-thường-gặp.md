🌐 [English](Troubleshooting)

Bắt đầu bằng:

```sh
pnpm exec bieberkit doctor      # database, Valkey, mail, storage trả lời không?
pnpm exec bieberkit env:check   # cấu hình hợp lệ không?
pnpm check                      # quy tắc của dự án
```

Lỗi nào của framework cũng có `code` và `fix`. Đọc `fix` trước.

## Cài đặt và tạo dự án

| Hiện tượng | Nguyên nhân và cách sửa |
| --- | --- |
| Thư mục tạo ra trống hoặc lệnh không làm gì | bạn nhận gói giữ chỗ rỗng `0.0.1`, vốn là tag npm `latest` trước 1.0.0. Kiểm tra `npm view bieberkit dist-tags`: `latest` phải là 1.0.0 trở lên. Nếu chưa, hoặc cache còn trả kết quả cũ, chạy `pnpm create bieberkit@1.0.0` |
| Phiên bản mới "không tồn tại" | bản đó chưa đủ `minimumReleaseAge` (7 ngày) |
| Lỗi cú pháp hoặc lỗi `node:sqlite` | Node.js cũ hơn 24.12 |

## Khi phát triển

| Hiện tượng | Nguyên nhân và cách sửa |
| --- | --- |
| Cảnh báo về Valkey hoặc realtime | chưa chạy Valkey; bình thường khi phát triển, hoặc `docker compose up -d` |
| "The services of compose.yaml did not start" | Docker chưa chạy hoặc cổng bị chiếm. Dự án SQLite dùng được `pnpm dev --no-services` |
| Bảng không tồn tại | chạy `bieberkit migrate:make` và `bieberkit migrate` |
| Entity mới không hiện trong admin | đã nằm trong `entities` của `module.ts` chưa? có `api` chưa? role của bạn có quyền chưa? |
| `BK_HEADER_MISSING` | file thiếu comment header |
| `BK_GENERATED_STALE` | chạy `bieberkit generate` |
| `DATA_FIELD_INVALID` ở sequence | token viết thường: `{yyyy}`, `{yy}`, `{mm}`, `{seq:5}` |
| `BK_ADMIN_TWO_COPIES` | khớp phiên bản React và Ant Design giữa plugin và `apps/admin` |

## API

| Trả lời | Nguyên nhân và cách sửa |
| --- | --- |
| `400` ở trường tiền | amount là chuỗi: `{"amount":"45000","currency":"VND"}` |
| `400` ở tham số truy vấn | tham số lạ, hoặc lọc theo field chưa có index |
| `400` khi đổi trạng thái | dùng `POST .../actions/<name>`, không dùng `PATCH` |
| `403 HTTP_CSRF_FAILED` | script dùng cookie phải gửi `sec-fetch-site: same-origin`. Thông báo lỗi nhắc `/api/v1/csrf`; server API của 1.0.0 không phục vụ route này |
| Quản trị viên bị `403` ở entity hoặc plugin mới | chạy lại `bieberkit db:seed` |
| `403 MISSING_OR_NULL_ORIGIN` khi đăng nhập | script dùng `fetch` phải gửi `origin` bằng `APP_URL` |
| Workflow vẫn `waiting` sau khi duyệt | dự án vẫn chạy 0.7.0 (một công ty): nâng lên 0.7.1 trở lên, hoặc [tự đánh thức run](Ch%E1%BB%A9ng-t%E1%BB%AB-PDF-v%C3%A0-quy-tr%C3%ACnh#dự-án-một-công-ty-ở-070). Run đã kẹt từ trước khi nâng cấp cũng cần làm vậy một lần |
| `NOTIFICATIONS_ROLE_UNKNOWN` trong một bước của workflow, dù role có tồn tại | dự án vẫn chạy 0.7.0 (một công ty): bước không có role nào. Nâng lên 0.7.1 trở lên, hoặc [gửi theo id người dùng](Ch%E1%BB%A9ng-t%E1%BB%AB-PDF-v%C3%A0-quy-tr%C3%ACnh#dự-án-một-công-ty-ở-070) |
| Danh sách không hiện thay đổi của người khác | Valkey đã chạy chưa (`REDIS_URL`)? Trong dự án một công ty ở 0.7.0 đây là [giới hạn](Th%E1%BB%9Di-gian-th%E1%BB%B1c-v%C3%A0-th%C3%B4ng-b%C3%A1o): nâng lên 0.7.1 trở lên, hoặc tải lại trang |
| `403 AUTHZ_UNSUPPORTED_CONDITION` | điều kiện dòng gọi `createdBy`, đường dẫn có dấu chấm, hoặc toán tử không hỗ trợ |
| `412 DATA_VERSION_STALE` | đọc lại bản ghi rồi thử lại |
| `428 HTTP_PRECONDITION_REQUIRED` | gửi `If-Match` kèm version |
| `500 AUTH_CONFIG_INVALID` "API keys are not turned on" | request có header `x-api-key`; hãy bỏ (xem [Tích hợp hệ thống](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng)) |

## Tác vụ nền

| Hiện tượng | Nguyên nhân và cách sửa |
| --- | --- |
| Job không chạy ở production | đã chạy `worker` chưa? nó có phục vụ hàng đợi đó không? |
| Job theo lịch không chạy | `scheduler` đã chạy chưa (đúng một bản)? |
| Job bị mất | Valkey của queue phải dùng `noeviction` |
| Job chạy hai lần | giao ít nhất một lần; viết handler an toàn khi lặp |

## Vẫn chưa được?

Lấy `traceId` của lỗi, tìm trong log, rồi mở issue trên [GitHub](https://github.com/kieutrongthien/bieberkit/issues) kèm mã lỗi, phiên bản (`bieberkit --version`) và các bước tái hiện. Xóa bí mật trước khi gửi.

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
