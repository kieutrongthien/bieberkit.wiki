🌐 [English](Import-and-export)

Entity nào có route danh sách đều xuất được CSV hoặc XLSX từ màn hình của nó. Entity có quyền tạo thì nhập được.

## Cập nhật bản ghi đã có

Chỉ định một field duy nhất làm khóa:

```ts
defineEntity({
  name: 'inventory.Product',
  fields: { sku: f.string({ max: 40 }).unique(), /* ... */ },
  importKey: 'sku',
});
```

Khi một dòng có khóa đã tồn tại, người dùng chọn: bỏ qua, ghi đè hoặc báo lỗi. Không có `importKey` thì import chỉ tạo mới.

## Diễn biến

1. Tải tệp lên; tiêu đề cột được ghép với field.
2. **Kiểm tra**: chạy thử mọi dòng với đúng quy tắc như ghi thật.
3. **Chạy**: mỗi dòng một transaction. Dòng lỗi được trả lại thành tệp kèm lý do.

Job chạy hai lần không nhập dữ liệu hai lần.

## Quy tắc

- Xuất và nhập chạy trong worker **với tư cách người yêu cầu**: quyền, tenant và che field của họ được áp dụng.
- CSV là UTF-8, ngăn cách bằng dấu phẩy hoặc chấm phẩy.
- Ô trông giống công thức được thoát ký tự, để bảo vệ phần mềm bảng tính.
- Giới hạn: `TRANSFER_MAX_ROWS`, `TRANSFER_MAX_FILE_MB`; mỗi người tối đa 5 lượt nhập chưa xong. Tệp bị xóa sau `TRANSFER_RETENTION_HOURS`.
- Audit log ghi ai đã xuất gì, bao nhiêu dòng.

## Qua API

| Route | Làm gì |
| --- | --- |
| `GET /api/v1/transfers/definitions` | những gì bạn được xuất hoặc nhập |
| `POST /api/v1/transfers/exports` | `{ definition, format, query?, ids? }` → `202` |
| `POST /api/v1/transfers/imports` | `{ definition, filename, size }` → địa chỉ tải lên |
| `POST /api/v1/transfers/imports/:id/uploaded` | báo tệp đã tải lên |
| `POST /api/v1/transfers/imports/:id/check` | `{ mapping, policy }` → chạy thử |
| `POST /api/v1/transfers/imports/:id/run` | ghi các dòng đã qua kiểm tra |
| `GET /api/v1/transfers/:id` | trạng thái và kết quả |

Mỗi bước chạy bất đồng bộ: chờ `state` của `GET /api/v1/transfers/:id` thành `uploaded`, rồi `checked`, rồi `done`. Câu trả lời đó cũng gợi ý `mapping` (`{ "code": 0, "customer": 1 }`: field và vị trí cột tiêu đề, tính từ 0). `policy` là `skip`, `overwrite` hoặc `fail`.

Dữ liệu có hình dạng riêng (báo cáo, tệp gồm hai entity) thì khai báo bằng `defineTransfer` và thêm vào `transfers` của module.

Tham chiếu: [transfer](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/transfer.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
