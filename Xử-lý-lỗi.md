🌐 [English](Errors)

## Câu trả lời của API

Lỗi theo chuẩn RFC 9457 (`application/problem+json`):

```json
{
  "type": "urn:bieberkit:error:INVENTORY_STOCK_SHORT",
  "title": "Conflict",
  "status": 409,
  "detail": "There are only 7 in stock.",
  "code": "INVENTORY_STOCK_SHORT",
  "traceId": "264582b9800ef7a073248219db2c941d",
  "instance": "/api/v1/inventory/record-movement",
  "fix": "Take out less, or record the goods that came in first."
}
```

- **`code`** ổn định. Chương trình dựa vào đây để quyết định.
- **`detail`** và **`fix`** dành cho con người.
- **`traceId`** giúp tìm đúng dòng log. Hãy xin giá trị này khi nhận báo lỗi.

## Ném lỗi trong code của bạn

Muốn từ chối kèm mã HTTP, dùng `HttpError` (code, status, message, fix):

```ts
import { HttpError } from '@bieberkit/http';

throw new HttpError('INVENTORY_STOCK_SHORT', 409, 'There are only 7 in stock.', 'Take out less.');
```

Ngoài HTTP (job, kiểm tra lúc khởi động), dùng `BkError`:

```ts
import { BkError } from '@bieberkit/core';

throw new BkError('The price list is empty.', {
  code: 'SALES_PRICE_LIST_EMPTY',
  status: 409,
  fix: 'Add a price before you make an order.',
});
```

Quy tắc:

- Mã viết hoa nối bằng gạch dưới, bắt đầu bằng chủ sở hữu: `SALES_`, `INVENTORY_`.
- Không bao giờ ném chuỗi.
- Message tới được client trừ khi bạn đặt `safeMessage`. Đừng đưa chi tiết nội bộ hay dữ liệu cá nhân vào đó.
- Viết `fix`. Đó là dòng hữu ích nhất cho người đọc lỗi.
- Lỗi ngoài dự kiến trả `500` không kèm chi tiết; chi tiết nằm trong log theo `traceId`.

## Một số mã thường gặp của framework

| Mã | Status | Ý nghĩa |
| --- | --- | --- |
| `HTTP_VALIDATION_FAILED` | 400 | request không khớp schema |
| `HTTP_CSRF_FAILED` | 403 | request khác trang mang theo cookie phiên |
| `AUTHZ_DENIED` | 403 | permission hoặc điều kiện dòng từ chối |
| `HTTP_PRECONDITION_REQUIRED` | 428 | thiếu `If-Match` |
| `DATA_VERSION_STALE` | 412 | người khác đã sửa bản ghi sau khi bạn đọc |
| `HTTP_CONFLICT` | 409 | ví dụ: bản ghi còn đang được tham chiếu |

Xem thêm [Gỡ lỗi thường gặp](G%E1%BB%A1-l%E1%BB%97i-th%C6%B0%E1%BB%9Dng-g%E1%BA%B7p).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
