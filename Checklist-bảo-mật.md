🌐 [English](Security-checklist)

Framework làm sẵn phần lớn. Dưới đây là phần việc của bạn. Rà danh sách trước khi đưa vào dùng thật, và rà lại sau mỗi thay đổi lớn.

## Truy cập

- [ ] Entity nào cũng có `permissions`; route tự viết nào cũng có `permission`, hoặc cố ý đặt `public: true`.
- [ ] Role chỉ giữ đúng những gì người dùng cần. Ít người là `admin`.
- [ ] Quản trị viên bắt buộc xác thực hai lớp.
- [ ] Điều kiện theo dòng phủ **mọi** hành động role có, không chỉ việc đọc.
- [ ] Route tự viết tự áp điều kiện dòng và che field.
- [ ] Có test tenant nếu dùng tenancy.
- [ ] Đặt giới hạn phiên trong **Settings** nếu chính sách yêu cầu.
- [ ] Tài khoản của người đã nghỉ bị khóa.

## Dữ liệu vào và ra

- [ ] Schema body và response chặt (`additionalProperties: false`).
- [ ] Route công khai chỉ trả dữ liệu công khai, và kiểm tra chữ ký của callback.
- [ ] Không ghép SQL thuần từ dữ liệu vào; câu lệnh thuần phải nêu tenant.
- [ ] Không có bí mật hay dữ liệu cá nhân trong log, lỗi, dữ liệu audit.

## Bí mật và cấu hình

- [ ] File `.env` không nằm trong git.
- [ ] `APP_KEY` và `AUTH_SECRET` ngẫu nhiên, dài, khác nhau, và khác nhau giữa các môi trường.
- [ ] Tài khoản database của ứng dụng không có quyền DDL; chỉ `migrate` dùng `MIGRATE_DATABASE_URL`.
- [ ] Database, Valkey, cổng metrics không truy cập được từ internet.
- [ ] `TRUST_PROXY` khớp với proxy của bạn.
- [ ] HTTPS ở mọi nơi.

## Dữ liệu

- [ ] Field cá nhân được đánh dấu `.pii()`, field nhạy cảm nhất `.encrypted()`.
- [ ] Đã quyết định thời hạn lưu cho dữ liệu không được giữ mãi.
- [ ] Bản sao lưu được mã hóa, cất nơi khác, và đã khôi phục thử.
- [ ] Bạn nắm nghĩa vụ pháp lý, ví dụ quy định bảo vệ dữ liệu cá nhân của Việt Nam. BieberKit cung cấp công cụ, không đảm bảo tuân thủ.

## Chuỗi cung ứng

- [ ] `pnpm-lock.yaml` được commit và CI cài theo nó.
- [ ] `minimumReleaseAge` và danh sách script build được phép không bị thay đổi.
- [ ] Đã rà từng plugin: plugin có mọi quyền của server.
- [ ] Đã áp dụng các bản vá bảo mật của BieberKit.

Phát hiện lỗ hổng trong BieberKit thì báo riêng theo [SECURITY.md](https://github.com/kieutrongthien/bieberkit/blob/main/SECURITY.md). Đừng mở issue công khai.

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
