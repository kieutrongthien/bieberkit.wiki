🌐 [English](Upgrading)

Mọi package `bieberkit` và `@bieberkit/*` dùng chung một phiên bản. Hãy nâng cấp cùng lúc.

## Các bước

1. Đọc changelog của những bản từ phiên bản hiện tại đến bản đích. Từ 1.0.0, chỉ bản major mới phá vỡ API công khai; bản minor và patch thì không. Các bản beta 0.x có thể phá vỡ ở bản minor.
2. Commit công việc và tạo nhánh.
3. Chạy:

   ```sh
   pnpm exec bieberkit upgrade --to 1.1.0 --dry-run    # xem trước thay đổi
   pnpm exec bieberkit upgrade --to 1.1.0
   ```

   Lệnh chuyển mọi phiên bản đã ghim và chạy codemod của các bản ở giữa. (`1.1.0` chỉ là ví dụ; hãy dùng bản có thật.)

4. Sinh lại và kiểm tra:

   ```sh
   pnpm exec bieberkit generate
   pnpm exec bieberkit migrate:make upgrade
   pnpm check && pnpm test && pnpm build
   ```

5. Ở từng môi trường, **sao lưu**, rồi `pnpm exec bieberkit migrate`. `upgrade` không bao giờ đụng vào database. Sau đó chạy `db:seed` (ở production là lệnh seed trong [Triển khai](Tri%E1%BB%83n-khai)), để `admin` nhận các quyền mà bản mới thêm vào.
6. Triển khai như trong [Triển khai](Tri%E1%BB%83n-khai).

## Từ 0.7.x lên 1.0.0

1.0.0 có code giống hệt 0.7.2. Không có migration database và không có codemod: chuyển mọi dependency BieberKit sang `1.0.0`, hoặc chạy `pnpm exec bieberkit upgrade --to 1.0.0`. Dự án cài bằng `@beta` đã ghim phiên bản trong manifest, nên không cần đổi gì khác. Tag npm `beta` vẫn trỏ tới bản beta cuối cùng.

Nếu bạn đang ở một bản 0.7 cũ hơn, hãy làm thêm các bước mà ghi chú 0.7.1 và 0.7.2 nêu:

- **Dự án một công ty có workflow** (từ 0.7.0): bước giờ có role và setting như một request, và `ctx.tenantId` trống; `nextSequence` từng dùng nó sẽ chạy tiếp ở bộ đếm khác, nên hãy kiểm tra trùng số **trước khi** nâng cấp; run đang chờ vẫn kẹt cho đến khi bạn đánh thức nó một lần. Xem [Chứng từ PDF và quy trình](Ch%E1%BB%A9ng-t%E1%BB%AB-PDF-v%C3%A0-quy-tr%C3%ACnh#dự-án-một-công-ty-ở-070).
- **Client đọc ảnh của giao diện** (`settings.site.logo`, `logo-dark`, `favicon`) nay nhận một địa chỉ từ `GET /api/v1/settings/look` và `/settings/public`, không còn là giá trị `data:`: dùng địa chỉ đó làm `src` của ảnh.
- **Truy vấn riêng trên `bk_auth_verifications`** tra link đặt lại hoặc lời mời bằng `reset-password:<token>` phải dùng mã băm SHA-256.
- **Bước workflow chạy lâu** có thể cần `timeoutMs` lớn hơn (mặc định 5 phút, tối đa 1 giờ).
- **`CACHE_DRIVER=file`** bắt đầu với cache trống sau mỗi lần khởi động lại.
- **Website nhiều ngôn ngữ** liệt kê chúng trong `locales.supported` của `bieberkit.config.ts` và trong `apps/site/src/locales.ts`.

Từ trước 0.7.0, hãy làm theo các bước của [0.7.0](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.0-beta.md#upgrade), [0.7.1](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.1-beta.md#upgrade) và [0.7.2](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.2-beta.md#upgrade) trước. [Ghi chú phát hành 1.0.0](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/1.0.0.md) nói số phiên bản này đổi gì.

## Bản phát hành chưa đủ 7 ngày

`minimumReleaseAge` trong `pnpm-workspace.yaml` cố ý từ chối nó. Hãy chờ. Bản vá bảo mật không chờ được là một quyết định phải cân nhắc kỹ, không phải cái cớ để quen tay hạ thiết lập.

## Thay đổi database giữa các phiên bản

Plugin mang theo các bước migration riêng, `migrate` chạy chúng theo thứ tự. Bước xóa bị từ chối nếu nằm trong cùng lần triển khai với bước thêm thứ thay thế. Nếu bạn nhảy qua nhiều phiên bản, có thể phải migrate và triển khai hai lần.

Coding agent có skill `upgrade` trong `.agents/skills/`.

Tham chiếu: [đặc tả, phần nâng cấp](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
