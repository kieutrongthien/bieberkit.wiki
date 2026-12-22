🌐 [English](Introduction)

BieberKit là framework TypeScript mã nguồn mở (Apache 2.0) để làm ứng dụng web và API kiểu quản lý: CRM, ERP, quản lý kho, hệ thống nội bộ, website nội dung có trang quản trị.

Bạn mô tả dữ liệu một lần. Từ mô tả đó, BieberKit sinh ra schema cơ sở dữ liệu, validation, REST API, tài liệu OpenAPI, phân quyền và màn hình quản trị. Phần bạn viết là quy tắc nghiệp vụ.

Tài liệu này mô tả phiên bản **1.0.0** (tag `v1.0.0`), bản ổn định đầu tiên. Code của nó giống hệt 0.7.2: số phiên bản và cách phát hành thay đổi, không thêm tính năng nào. Gói được đưa lên npm với tag `latest`.

Từ 1.0.0, BieberKit theo Semantic Versioning: thay đổi phá vỡ API công khai cần bản major, tính năng mới cần bản minor, và bản sửa lỗi là bản patch. Một API công khai được đánh dấu lỗi thời ở một bản minor trước khi bị gỡ ở bản major kế tiếp. Các bản trước 1.0 là beta, và bản minor của chúng có thể phá vỡ tương thích. Dù vậy vẫn nên ghim phiên bản, và đọc changelog trước khi nâng cấp.

> **Ổn định không có nghĩa là mọi thứ dự kiến cho 1.0 đã xong.** Helm chart, `bieberkit docker:init`, bài test nâng cấp từ bản major trước, các kiểm tra tải, khả năng truy cập và Lighthouse của release candidate, cùng việc rà soát bảo mật và chạy thử ở production, chưa được ghi nhận là xong trong roadmap. Đọc [những việc chưa xong](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/1.0.0.md#what-is-not-done) trước khi bạn gọi một dự án của mình là ổn định.

## Bạn nhận được gì

| Mảng | Có sẵn |
| --- | --- |
| Dữ liệu | Entity trên MikroORM 7, chạy PostgreSQL, MySQL và SQLite, kèm migration |
| API | REST dưới `/api/v1`, lọc, sắp xếp, phân trang, khóa lạc quan, OpenAPI 3 |
| Bảo mật | Phiên đăng nhập, xác thực hai lớp, role và permission, che field, điều kiện theo dòng, đa tenant, audit log |
| Quản trị | Admin React (Ant Design) có sẵn màn danh sách, form, chi tiết; tiếng Anh, Việt, Trung |
| Xử lý nền | Job, lịch chạy, transactional outbox, workflow |
| Dịch vụ | Cache, email, lưu tệp, tìm kiếm, tín hiệu realtime, webhook |
| Nội dung | Trang, menu, SEO và website công khai render phía server (template `cms`) |
| Vận hành | Docker image, file compose production, sao lưu, health check, metrics |

## Khi nào nên dùng

Chọn BieberKit khi hệ thống của bạn chủ yếu là bản ghi, quy tắc và màn hình cho nhân viên, và bạn muốn phần bảo mật, vận hành đã làm sẵn.

Nên chọn thứ khác nếu bạn làm game, dịch vụ phát video, website giới thiệu gần như tĩnh, hoặc cần tự chọn ORM, web framework, thư viện admin. BieberKit đã chọn sẵn những thứ đó (nguyên tắc P1: mỗi việc chỉ có một cách làm).

## Những gì chưa có

Đọc phần này trước khi lên kế hoạch dự án:

- **Chưa có đăng nhập máy-với-máy.** Code đã có API key, OAuth và magic link, nhưng server chưa bật. Xem [Tích hợp hệ thống](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng).
- **Chưa có route tìm kiếm và ô tìm kiếm.** Search engine và index đã có; route bạn tự viết. Xem [Cache, email và tìm kiếm](Cache,-email-v%C3%A0-t%C3%ACm-ki%E1%BA%BFm).
- **Admin chưa hỗ trợ nhiều công ty.** Đa tenant dùng được qua API; admin không chọn được tenant. Xem [Phân quyền và tenant](Ph%C3%A2n-quy%E1%BB%81n-v%C3%A0-tenant#tenant).
- **Chỉ có hai template:** `blank` và `cms`.
- **Chưa có Helm chart.**

## Cách tổ chức tài liệu

1. **Bắt đầu:** [Cài đặt](C%C3%A0i-%C4%91%E1%BA%B7t), [Cấu trúc dự án](C%E1%BA%A5u-tr%C3%BAc-d%E1%BB%B1-%C3%A1n), [Cấu hình](C%E1%BA%A5u-h%C3%ACnh), [Xây hệ thống đầu tiên](X%C3%A2y-h%E1%BB%87-th%E1%BB%91ng-%C4%91%E1%BA%A7u-ti%C3%AAn).
2. **Khái niệm cốt lõi:** [Kiến trúc](Ki%E1%BA%BFn-tr%C3%BAc), [Entity và dữ liệu](Entity-v%C3%A0-d%E1%BB%AF-li%E1%BB%87u), [Module, service và route](Module,-service-v%C3%A0-route), [Transaction và sự kiện](Transaction-v%C3%A0-s%E1%BB%B1-ki%E1%BB%87n), [Xử lý lỗi](X%E1%BB%AD-l%C3%BD-l%E1%BB%97i), [API REST](API-REST), [Xác thực](X%C3%A1c-th%E1%BB%B1c), [Phân quyền và tenant](Ph%C3%A2n-quy%E1%BB%81n-v%C3%A0-tenant), [Giao diện quản trị](Giao-di%E1%BB%87n-qu%E1%BA%A3n-tr%E1%BB%8B).
3. **Làm tính năng:** [Tệp và thư viện media](T%E1%BB%87p-v%C3%A0-th%C6%B0-vi%E1%BB%87n-media), [Tác vụ nền](T%C3%A1c-v%E1%BB%A5-n%E1%BB%81n), [Cache, email và tìm kiếm](Cache,-email-v%C3%A0-t%C3%ACm-ki%E1%BA%BFm), [Thời gian thực và thông báo](Th%E1%BB%9Di-gian-th%E1%BB%B1c-v%C3%A0-th%C3%B4ng-b%C3%A1o), [Chứng từ PDF và quy trình](Ch%E1%BB%A9ng-t%E1%BB%AB-PDF-v%C3%A0-quy-tr%C3%ACnh), [Nhập và xuất dữ liệu](Nh%E1%BA%ADp-v%C3%A0-xu%E1%BA%A5t-d%E1%BB%AF-li%E1%BB%87u), [Nội dung và website công khai](N%E1%BB%99i-dung-v%C3%A0-website-c%C3%B4ng-khai), [Kiểm thử](Ki%E1%BB%83m-th%E1%BB%AD), [Viết plugin](Vi%E1%BA%BFt-plugin), [Tích hợp hệ thống](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng).
4. **Vận hành:** [Triển khai](Tri%E1%BB%83n-khai), [Nâng cấp](N%C3%A2ng-c%E1%BA%A5p), [Checklist bảo mật](Checklist-b%E1%BA%A3o-m%E1%BA%ADt), [Gỡ lỗi thường gặp](G%E1%BB%A1-l%E1%BB%97i-th%C6%B0%E1%BB%9Dng-g%E1%BA%B7p), [Danh mục plugin](Danh-m%E1%BB%A5c-plugin), [Tham chiếu CLI](Tham-chi%E1%BA%BFu-CLI).

Mới tiếp cận BieberKit? Đọc nhóm 1 rồi đến [Kiến trúc](Ki%E1%BA%BFn-tr%C3%BAc).

## Tài liệu tham chiếu (tiếng Anh)

Đặc tả là nguồn chuẩn: [docs/spec/SPEC.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md). Các quyết định thiết kế nằm ở [docs/adr/](https://github.com/kieutrongthien/bieberkit/tree/main/docs/adr), đặc tả từng module ở [docs/modules/](https://github.com/kieutrongthien/bieberkit/tree/main/docs/modules), tình trạng công việc ở [docs/ROADMAP.md](https://github.com/kieutrongthien/bieberkit/blob/main/docs/ROADMAP.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
