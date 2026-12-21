🌐 [English](Deployment)

Dự án nào cũng có sẵn `Dockerfile`, `compose.prod.yaml`, cấu hình Caddy và script sao lưu.

> Trang này mô tả các file được sinh ra. Bộ compose production chưa được chạy thử khi viết tài liệu, nên hãy tập dượt trên máy chủ thử trước.

## Một image, bốn role

| Role | Lệnh | Số bản |
| --- | --- | --- |
| web | `web` | 1 trở lên |
| worker | `worker` | 1 trở lên |
| scheduler | `scheduler` | đúng 1 |
| migrate | `migrate` | một lần mỗi bản phát hành, trước các role khác |

`compose.prod.yaml` chạy chúng cùng Caddy (HTTPS), hai server Valkey (queue và cache), database với dự án PostgreSQL và MySQL, job sao lưu và job tải bản sao lưu lên. Template `cms` có thêm service `site`.

## Triển khai lần đầu

1. Chép `.env.production.example` thành `.env.production` trên máy chủ và điền vào. Thay mọi `change-me`.

   | Key | Giá trị |
   | --- | --- |
   | `APP_ENV` | `production` |
   | `APP_URL`, `SITE_ADDRESS` | địa chỉ `https` và tên miền của bạn |
   | `APP_KEY`, `AUTH_SECRET` | giá trị ngẫu nhiên dài, khác nhau |
   | các key database | tài khoản ứng dụng, và `MIGRATE_DATABASE_URL` có quyền DDL |
   | `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD` | quản trị viên đầu tiên |
   | `BACKUP_PASSPHRASE`, `BACKUP_BUCKET`, `BACKUP_S3_*` | sao lưu được mã hóa, lưu ở nơi khác |

2. Trỏ DNS về máy chủ, mở cổng 80 và 443.
3. Khởi động:

   ```sh
   docker compose --env-file .env.production -f compose.prod.yaml up -d --build
   ```

   Nhớ giữ `--env-file`: file compose lấy tên miền và giới hạn bộ nhớ từ đó.

4. Tạo quản trị viên đầu tiên, một lần. **Không có bước nào tự làm việc này**, và image không có CLI, nên gọi hàm seed bằng `node`:

   ```sh
   docker compose --env-file .env.production -f compose.prod.yaml run --rm \
     --workdir /app/apps/server --entrypoint node web \
     --input-type=module -e "const { seed } = await import('@bieberkit/server'); console.log(await seed());"
   ```

   Lệnh seed các plugin (role, và tài khoản `USERS_ADMIN_EMAIL`), chạy lần hai thì không làm gì. File `apps/server/src/seed.ts` của bạn không chạy theo cách này. Hàm seed đã được thử trên database mới ngoài Docker; riêng lệnh container này chưa được chạy.

5. Kiểm tra `https://ten-mien/health/ready` và đăng nhập.

Bước build image chạy `bieberkit build`: kiểm tra kiểu, sinh validator và build admin. Image chạy là Node.js đã được làm cứng từ `dhi.io`, không có shell, chạy bằng user không phải root. Chạy `docker login dhi.io` trước: chưa đăng nhập thì registry trả `401`.

**Server từ chối khởi động khi thiết lập production không an toàn** và liệt kê từng lỗi kèm cách sửa. Đọc log của container đã dừng.

Cất passphrase sao lưu ở nơi khác ngoài máy chủ. Mất nó thì bản sao lưu vô dụng.

## Phát hành bản mới

Thứ tự: **migrate, rồi web và worker, rồi site.** Dừng scheduler cũ trước khi bật scheduler mới.

Bản cũ và bản mới có lúc chạy song song, nên thay đổi database phải theo expand, migrate, contract (xem [Entity và dữ liệu](Entity-v%C3%A0-d%E1%BB%AF-li%E1%BB%87u)). Đặt `DEPLOY_ID` bằng id của bản phát hành, để chạy lại migration vẫn được tính là cùng một lần triển khai.

Sao lưu trước mỗi bản phát hành có migration.

## Health check và tắt máy

| Địa chỉ | Dùng để |
| --- | --- |
| `/health/live` | tiến trình còn chạy |
| `/health/ready` | phục vụ được request: dùng cho load balancer |
| `/health/startup` | đã khởi động xong |

Khi nhận `SIGTERM`, server xả kết nối vài giây và dừng trong tối đa 20 giây.

## Sao lưu

Service sao lưu tạo bản dump mã hóa hằng ngày và tải lên bucket, giữ 7 bản ngày, 4 bản tuần, 6 bản tháng. Bản sao lưu chưa từng khôi phục thử thì chỉ là hy vọng:

```sh
pnpm exec bieberkit backup:verify --dir ./backups
```

Lệnh này khôi phục bản dump mới nhất vào một database tạm. Tệp người dùng tải lên (volume `storage`) cần sao lưu riêng nếu dùng đĩa `local`.

## Nhiều máy chủ

Dùng S3 cho tệp (`STORAGE_DISK=s3`), Valkey dùng chung, database được quản lý, và đặt `APP_SINGLE_NODE=false`. SQLite chỉ dùng cho một máy. Đặt `TRUST_PROXY` cho đúng, nếu không địa chỉ client trong giới hạn tần suất và audit log sẽ sai.

## Giám sát

Log là JSON trên stdout. Metrics cho Prometheus ở `METRICS_PORT` (9464); đừng mở cổng này ra internet. Trace gửi tới `OTEL_EXPORTER_OTLP_ENDPOINT`, lỗi gửi tới `ERROR_REPORTER_DSN`.

Tiếp theo: [Checklist bảo mật](Checklist-b%E1%BA%A3o-m%E1%BA%ADt).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
