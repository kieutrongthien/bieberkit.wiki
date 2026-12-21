🌐 [English](Upgrading)

Mọi package `bieberkit` và `@bieberkit/*` dùng chung một phiên bản. Hãy nâng cấp cùng lúc.

## Các bước

1. Đọc changelog của những bản từ phiên bản hiện tại đến bản đích. Trong giai đoạn 0.x, bản minor có thể phá vỡ tương thích.
2. Commit công việc và tạo nhánh.
3. Chạy:

   ```sh
   pnpm exec bieberkit upgrade --to 0.8.0 --dry-run    # xem trước thay đổi
   pnpm exec bieberkit upgrade --to 0.8.0
   ```

   Lệnh chuyển mọi phiên bản đã ghim và chạy codemod của các bản ở giữa. (`0.8.0` chỉ là ví dụ; hãy dùng bản có thật.)

4. Sinh lại và kiểm tra:

   ```sh
   pnpm exec bieberkit generate
   pnpm exec bieberkit migrate:make upgrade
   pnpm check && pnpm test && pnpm build
   ```

5. Ở từng môi trường, **sao lưu**, rồi `pnpm exec bieberkit migrate`. `upgrade` không bao giờ đụng vào database. Sau đó chạy `db:seed` (ở production là lệnh seed trong [Triển khai](Tri%E1%BB%83n-khai)), để `admin` nhận các quyền mà bản mới thêm vào.
6. Triển khai như trong [Triển khai](Tri%E1%BB%83n-khai).

## Bản phát hành chưa đủ 7 ngày

`minimumReleaseAge` trong `pnpm-workspace.yaml` cố ý từ chối nó. Hãy chờ. Bản vá bảo mật không chờ được là một quyết định phải cân nhắc kỹ, không phải cái cớ để quen tay hạ thiết lập.

## Thay đổi database giữa các phiên bản

Plugin mang theo các bước migration riêng, `migrate` chạy chúng theo thứ tự. Bước xóa bị từ chối nếu nằm trong cùng lần triển khai với bước thêm thứ thay thế. Nếu bạn nhảy qua nhiều phiên bản, có thể phải migrate và triển khai hai lần.

Coding agent có skill `upgrade` trong `.agents/skills/`.

Tham chiếu: [đặc tả, phần nâng cấp](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
