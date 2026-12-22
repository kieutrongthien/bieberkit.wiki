🌐 [English](Realtime-and-notifications)

## Chỉ gửi tín hiệu, không gửi dữ liệu

Role web giữ một luồng server-sent events tại `GET /api/v1/events`. Nó gửi các **tín hiệu** ngắn ("bản ghi này đã đổi", "bạn có thông báo"). Client sau đó đọc lại dữ liệu qua API bình thường, nên quyền vẫn được áp dụng như mọi khi.

Admin tự làm mới danh sách và bản ghi khi người khác sửa. Một người chỉ nhận tín hiệu về một bản ghi nếu họ được đọc loại bản ghi đó.

**Chỉ ở 0.7.0, việc này không xảy ra trong dự án một công ty** (`tenancy.mode: 'single'`, mặc định): bước kiểm quyền loại bỏ các tín hiệu về bản ghi, nên phải tải lại trang mới thấy thay đổi của người khác. Tín hiệu thông báo vẫn tới. 0.7.1 trở lên, gồm cả 1.0.0, đã sửa lỗi này; dự án của bạn không phải đổi gì.

Tính năng cần Valkey (`REDIS_URL`). Không có thì luồng bị tắt, client hỏi lại định kỳ. Sau reverse proxy, hãy tắt buffering response cho địa chỉ này.

## Thông báo

Plugin `notifications` cho mỗi người một hộp thư trong admin, và tùy chọn gửi email.

```ts
await ctx.services.notifier.send({
  to: userId,                      // id người dùng, danh sách id, hoặc { role: 'sales-manager' }
  title: 'Đơn hàng chờ duyệt',
  body: 'Order SO-2026-00001',
  level: 'info',                   // info, success, warning, error
  category: 'sales.approval',
  link: '/sales/orders',
  channels: ['in-app', 'mail'],
  dedupeKey: `approve-${orderId}`,
});
```

Service này có kiểu khi file của bạn import `@bieberkit/plugin-notifications`.

- Gửi lần hai cùng `dedupeKey` cho cùng người thì không làm gì.
- Mỗi người tự chọn theo từng nhóm xem có nhận trong hộp thư và email hay không.
- Thông báo đã đọc bị xóa sau `NOTIFICATIONS_RETENTION_DAYS` (90).

## Webhook

Muốn báo cho **hệ thống khác**, dùng plugin `webhooks`: xem [Tích hợp hệ thống](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng).

Tham chiếu: [realtime](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/realtime.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
