🌐 [English](Plugins-reference)

Plugin chính chủ là các package tên `@bieberkit/plugin-<name>`.

```sh
pnpm exec bieberkit plugins                                   # đã cài, theo thứ tự khởi động
pnpm exec bieberkit add @bieberkit/plugin-webhooks            # cài đặt
pnpm exec bieberkit remove @bieberkit/plugin-webhooks         # liệt kê dữ liệu, hỏi, rồi gỡ
```

Sau khi `add`, chạy `bieberkit generate` và `bieberkit migrate`.

## Có trong mọi dự án mới

| Plugin | Cung cấp | Biến môi trường |
| --- | --- | --- |
| `users` | tài khoản, lời mời, đăng nhập, trang mật khẩu, xác thực hai lớp, "Tài khoản của tôi" | `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD`, `USERS_INVITE_TTL_DAYS` |
| `roles` | role, danh mục permission, gán role | |
| `settings` | setting lưu trong database, màn hệ thống, gửi mail thử | |
| `audit-log` | đọc audit log, lọc, xuất, giữ dữ liệu theo yêu cầu pháp lý | `AUDIT_LOG_EXPORT_MAX_ROWS` |
| `notifications` | hộp thư và thông báo qua email | `NOTIFICATIONS_RETENTION_DAYS` |
| `media` | tệp, thư mục, tải lên và tải xuống | `MEDIA_*` |

## Template cms thêm

| Plugin | Cung cấp |
| --- | --- |
| `pages` | nội dung dạng khối đa ngữ và địa chỉ của chúng |
| `categories`, `tags` | phân loại bài viết |
| `menus` | điều hướng đa ngữ của website |
| `seo` | metadata cho công cụ tìm kiếm |
| `redirects` | chuyển hướng và địa chỉ đã ngừng |
| `theme` | bố cục công khai mặc định và cách vẽ các khối |
| `privacy` | đồng ý cho script tùy chọn trên website công khai |

## Tùy chọn

| Plugin | Cung cấp |
| --- | --- |
| `webhooks` | gửi sự kiện sang hệ thống khác, có chữ ký, thử lại, ghi log |
| `workflows` | màn hình theo dõi, thử lại, hủy các lượt workflow |
| `custom-fields` | quản trị viên thêm field vào entity mà không cần code |

Custom field được bật theo từng entity:

```ts
defineModule({ name: 'sales', extends: { 'sales.Invoice': customFields({ entity: 'sales.Invoice' }) } });
```

Muốn tự làm plugin, xem [Viết plugin](Vi%E1%BA%BFt-plugin).

Mã nguồn: [plugins/](https://github.com/kieutrongthien/bieberkit/tree/main/plugins).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
