🌐 [English](CLI-reference)

Trong dự án, chạy `pnpm exec bieberkit <lệnh>` (hoặc `pnpm bieberkit <lệnh>`).

## Dự án

| Lệnh | Làm gì |
| --- | --- |
| `create <name>` | tạo dự án (giống `pnpm create bieberkit`) |
| `upgrade [--to <v>] [--dry-run] [--no-install]` | chuyển mọi package sang một phiên bản |

## Phát triển

| Lệnh | Làm gì |
| --- | --- |
| `dev [--no-services] [--admin-port <n>]` | chạy tất cả ở chế độ watch |
| `build` | sinh code, kiểm tra kiểu, build validator, admin và site |
| `start <role>` | chạy `web`, `worker`, `scheduler` hoặc `migrate` từ bản build |
| `test [filter] [--watch] [--coverage]` | chạy test |
| `check [rule]` | kiểm tra quy tắc dự án (`check custom-fields` cảnh báo entity bật custom field mà không có permission `read`) |
| `doctor` | database, Valkey, mail, storage có trả lời không? |

## Database

| Lệnh | Làm gì |
| --- | --- |
| `migrate:make [name]` | viết migration từ thay đổi của entity |
| `migrate` | áp các migration đang chờ (`--status`, `--rollback`, `--deploy-id`, `--allow-destructive`) |
| `db:seed` | seed dữ liệu của plugin, rồi `apps/server/src/seed.ts` |
| `backup:verify [--dir] [--passphrase-file]` | khôi phục bản sao lưu mới nhất vào database tạm |
| `audit:prune --before <date> --yes` | xóa audit cũ (không có `--yes` thì chỉ đếm) |

## Tạo mới

| Lệnh | Làm gì |
| --- | --- |
| `make:module <name>` | một module |
| `make:entity <module>.<Name> [--tenant]` | một entity, đã đăng ký |
| `make:job <module>.<name>` | một job, đã đăng ký |
| `make:plugin <package-name>` | một plugin trong `plugins/` |

## Plugin và công cụ

| Lệnh | Làm gì |
| --- | --- |
| `plugins` | plugin đã cài |
| `add <plugin hoặc block> [--dry-run] [--list] [--overwrite]` | cài plugin, hoặc chép block từ registry |
| `remove <plugin>` | gỡ plugin và, sau khi xác nhận, dữ liệu của nó |
| `generate` | ghi `.bieberkit/` và `packages/client` |
| `client:generate [--check]` | client có kiểu |
| `openapi [--out <file>]` | tài liệu OpenAPI |
| `routes` | route kèm permission |
| `mcp [--port <n>]` | MCP server cho coding agent |
| `env:check`, `env:example [--write] [--check]` | biến môi trường |

## Cờ chung

`--json` (kết quả cho máy đọc trên stdout), `--cwd <dir>`, `--help`, `--version`.

Mã thoát: `0` thành công, `1` thất bại, `2` dùng sai lệnh, `3` check phát hiện vi phạm.

## Trong CI

```sh
pnpm install --frozen-lockfile
pnpm exec bieberkit generate
pnpm check
pnpm exec bieberkit client:generate --check
pnpm exec bieberkit env:example --check
pnpm test
pnpm build
```

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
