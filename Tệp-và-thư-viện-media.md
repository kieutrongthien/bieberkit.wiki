🌐 [English](Files-and-media)

## Trên một bản ghi

```ts
contract: f.file({ accept: ['application/pdf'] }).optional(),
photo: f.image().optional(),
```

Admin vẽ control tải lên, còn bản ghi giữ id của tệp trong thư viện media (plugin `media`). `features: ['attachments']` cho mỗi bản ghi một tab chứa nhiều tệp.

## Tải tệp qua API

Tệp không đi qua route handler của bạn. Client tải thẳng lên một địa chỉ đã ký.

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant S as Storage
  C->>A: POST /api/v1/media/media {filename, contentType, size}
  A-->>C: 201 {data: {id}}
  C->>A: POST /api/v1/media/media/:id/upload-url
  A-->>C: {url, method, headers, expiresAt}
  C->>S: gửi tệp tới url, đúng method và headers
  C->>A: POST /api/v1/media/media/:id/confirm
  A-->>C: {id, status, size}
```

Muốn đọc: `GET /api/v1/media/media/:id/url` trả về địa chỉ sống ngắn.

- `visibility` là `private` (mặc định) hoặc `public`, cố định từ lúc tạo.
- `filename` chỉ gồm chữ cái ASCII, chữ số, khoảng trắng, `.`, `_`, `-`, và phải có đuôi. **Tên có dấu tiếng Việt cần đổi trước khi gửi.**
- Bản ghi không bao giờ được confirm sẽ bị xóa sau `MEDIA_PENDING_TTL_HOURS` (24).

## Giới hạn

| Biến | Thiết lập |
| --- | --- |
| `MEDIA_MAX_SIZE_MB` | tệp lớn nhất |
| `MEDIA_ALLOWED_TYPES` | loại nội dung được nhận |
| `MEDIA_TENANT_QUOTA_MB` | dung lượng mỗi tenant |
| `MEDIA_IMAGE_WIDTHS`, `MEDIA_IMAGE_FORMAT` | các biến thể ảnh; cần thêm `pnpm add sharp` trong `apps/server` |
| `MEDIA_AUDIT_DOWNLOADS` | ghi lượt tải xuống vào audit log |

`GET /api/v1/media/limits` cho client biết giới hạn đang áp dụng.

## Driver lưu trữ

`STORAGE_DISK=local` ghi vào `STORAGE_LOCAL_ROOT`; nhiều hơn một máy chủ thì dùng `s3` (kèm các biến `S3_*`), chạy được với các dịch vụ tương thích S3.

Trong code, `ctx.services.storage` có `put`, `get`, `stream`, `stat`, `copy`, `move`, `delete`, `url`, `signedUrl`, `signedUploadUrl`. Tệp của tenant thì dùng `storage.tenant`.

Tham chiếu: [storage](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/storage.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
