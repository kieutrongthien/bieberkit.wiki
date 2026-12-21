🌐 [English](REST-API)

Entity nào có `api` đều được route REST dưới `/api/v1/<module>/<resources>`.

| Request | Làm gì | Trả lời |
| --- | --- | --- |
| `GET /api/v1/inventory/products` | danh sách | `200 { data: [...], meta }` |
| `GET /api/v1/inventory/products/:id` | một bản ghi | `200 { data }` kèm `ETag` |
| `POST /api/v1/inventory/products` | tạo | `201 { data }` |
| `PATCH /api/v1/inventory/products/:id` | sửa; cần `If-Match` | `200 { data }` |
| `DELETE /api/v1/inventory/products/:id` | xóa; cần `If-Match` | `204` |
| `POST .../:id/actions/:name` | chuyển trạng thái; cần `If-Match` | `200 { data }` |
| `POST .../bulk` | nhiều bản ghi | `200` hoặc `202` |
| `GET .../aggregate` | đếm và cộng | chỉ entity có field `.aggregatable()` |

Tài liệu đầy đủ ở `GET /api/v1/openapi.json`. Ghi ra file bằng `bieberkit openapi --out openapi.json`, liệt kê route bằng `bieberkit routes`.

## Danh sách

| Tham số | Ví dụ | Ghi chú |
| --- | --- | --- |
| `pageSize` | `pageSize=50` | mặc định 25, tối đa 100 |
| `cursor` | `cursor=...` | lấy từ `meta.nextCursor`; dùng cho bảng lớn |
| `page` | `page=3` | không dùng chung với `cursor`; chỉ tới 10 000 dòng đầu |
| `sort` | `sort=name,-createdAt` | `-` là giảm dần; field cần có index |
| `filter[field][op]` | `filter[direction][eq]=in` | `eq ne in lt lte gt gte null`; field cần có index |
| `q` | `q=tea` | tìm trong field `.searchable()`, không cần gõ dấu |
| `include` | `include=product` | nhúng bản ghi liên quan |
| `fields` | `fields=sku,name` | chỉ lấy các field này |
| `withTotal` | `withTotal=true` | thêm `meta.total`; tốn một lần đếm |
| `locale` | `locale=vi` | ngôn ngữ của field đa ngữ |

Tham số lạ bị từ chối, nên gõ sai không âm thầm trả về mọi thứ.

## Sửa bản ghi an toàn

Đọc bản ghi, giữ `version` (cũng có trong `ETag`), rồi gửi lại:

```sh
curl -X PATCH -H 'If-Match: 3' -H 'content-type: application/json' \
  -d '{"name":"Green tea 100g"}' .../api/v1/inventory/products/ID
```

| Trả lời | Ý nghĩa |
| --- | --- |
| `428 HTTP_PRECONDITION_REQUIRED` | bạn không gửi `If-Match` |
| `412 DATA_VERSION_STALE` | người khác nhanh hơn: hãy đọc lại |

## Hàng loạt

```json
POST /api/v1/inventory/products/bulk
{
  "operation": "update",
  "items": [{ "id": "…", "version": 1 }, { "id": "…", "version": 4 }],
  "data": { "reorderLevel": 10 }
}
```

`operation` là `update`, `delete` hoặc `transition` (kèm `transition` và `input`). Tối đa 500 mục. Từng dòng được kiểm tra và báo kết quả (`ok`, `conflict`, `not_found`, `invalid`). Trên 100 dòng, lệnh trả `202` kèm job id; xem kết quả ở `GET /api/v1/_jobs/:id`. Header `Idempotency-Key` giúp gửi lại an toàn.

## Định dạng

- Thời gian là UTC, ISO 8601.
- Id là chuỗi UUID.
- Tiền là `{ "amount": "45000", "currency": "VND" }`. Amount là chuỗi; gửi số sẽ bị từ chối.
- Lỗi: xem [Xử lý lỗi](X%E1%BB%AD-l%C3%BD-l%E1%BB%97i).

## Client có kiểu

`bieberkit generate` ghi client có kiểu vào `packages/client`. `bieberkit client:generate --check` làm CI thất bại khi client đã cũ.

Tham chiếu: [đặc tả, mục 13](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
