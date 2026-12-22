🌐 [English](Authentication)

Đăng nhập do [Better Auth](https://www.better-auth.com/) xử lý bên trong BieberKit. Plugin `users` bổ sung màn hình và phần quản lý tài khoản.

## Những gì đang dùng được

| Cách đăng nhập | Tình trạng |
| --- | --- |
| Email và mật khẩu | bật |
| Xác thực hai lớp bằng ứng dụng (TOTP) | bật |
| Passkey, magic link, OAuth / OpenID Connect | có trong code, **server chưa bật** |
| API key cho máy | có trong code, **server chưa bật** |

Hiện tại request mang header `x-api-key` sẽ lỗi `500 AUTH_CONFIG_INVALID`. Hãy tính đến điều này khi thiết kế tích hợp: xem [Tích hợp hệ thống](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng).

## Phiên đăng nhập

Phiên lưu ở server. Trình duyệt chỉ giữ một cookie tên `__Host-bk_session`, có `HttpOnly`, `Secure`, `SameSite=Lax`. Script không đọc được, và không có token nào nằm trong `localStorage`.

```sh
# đăng nhập
curl -c cookies.txt -H 'content-type: application/json' \
  -d '{"email":"admin@example.com","password":"..."}' http://localhost:3000/api/auth/sign-in/email

# tôi là ai
curl -b cookies.txt http://localhost:3000/api/auth/get-session
```

## Request khác trang

Request thay đổi dữ liệu và mang cookie phiên phải đến từ chính trang của bạn. Trình duyệt tự chứng minh điều này bằng header `Sec-Fetch-Site`. Script dùng cookie thì gửi `sec-fetch-site: same-origin`.

`fetch` của Node.js tự thêm header `Sec-Fetch-Mode`, khi đó đăng nhập trả `403 MISSING_OR_NULL_ORIGIN`: hãy gửi `origin` bằng `APP_URL` trong request đó. `curl` không cần. Đăng nhập bị giới hạn tần suất (`429`), nên đăng nhập một lần rồi giữ cookie.

Front end chạy ở **origin khác** không phải mô hình được tính tới: hãy phục vụ cùng origin phía sau reverse proxy.

## Mật khẩu và tài khoản

- Tối thiểu 8 ký tự; không ép quy tắc ký tự.
- Đăng nhập và đặt lại mật khẩu bị giới hạn tần suất theo địa chỉ và theo tài khoản.
- Đặt mật khẩu qua link sẽ kết thúc mọi phiên của tài khoản.
- Link đặt lại mật khẩu hoặc lời mời được lưu dưới dạng mã băm SHA-256 (`reset-password:h:<hash>`), trong database và trong Valkey, nên bản sao của một trong hai không chứa link còn hiệu lực. Link tạo trước 0.7.2 vẫn dùng được đến khi hết hạn. Truy vấn riêng của bạn trên `bk_auth_verifications` phải tra link bằng mã băm.
- Quản trị viên mời, khóa, mở khóa người dùng, đặt lại xác thực hai lớp và kết thúc phiên ở màn **Users**.

## Chính sách bảo mật

Ở **Settings**, quản trị viên đặt được:

| Setting | Mặc định |
| --- | --- |
| `security.session.idle-minutes` | 0 (không giới hạn) |
| `security.session.absolute-hours` | 0 (không giới hạn) |
| `security.session.max-concurrent` | 0 (không giới hạn) |
| `security.mfa.required-for-all` | tắt |
| `security.mfa.grace-days` | 7 |
| `security.network.admin-allowlist` | trống |
| `security.sign-in.notify-new-device` | bật |

Một role có thể bắt buộc xác thực hai lớp. Hãy bật cho quản trị viên trước khi đưa vào dùng thật.

Tham chiếu: [đặc tả module auth](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/auth.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
