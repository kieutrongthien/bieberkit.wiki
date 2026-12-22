🌐 [English](Integration)

BieberKit làm việc với hệ thống khác ra sao: ứng dụng di động, ERP, cổng thanh toán, AI agent.

## Hệ thống khác dùng được gì hôm nay

| Nhu cầu | Tình trạng |
| --- | --- |
| Gọi API từ script hay dịch vụ | dùng **cookie phiên** của một người dùng riêng |
| API key cho máy | **chưa dùng được**: server không bật |
| Đăng nhập OAuth / OpenID Connect | **chưa dùng được**: server không bật |
| Được báo khi có thay đổi | webhook |
| Gọi ra hệ thống ngoài | job |
| AI coding agent | tài liệu đi kèm, Agent Skill, MCP server |

## Gọi API

Tạo một người dùng cho hệ thống kia, gán role chỉ có đúng quyền cần thiết, rồi đăng nhập:

```sh
curl -c jar -H 'content-type: application/json' \
  -d '{"email":"erp@example.com","password":"..."}' https://app.example.com/api/auth/sign-in/email

curl -b jar -H 'sec-fetch-site: same-origin' -H 'content-type: application/json' \
  -d '{...}' https://app.example.com/api/v1/sales/orders
```

Đăng nhập lại khi nhận `401`. Bảo vệ file cookie như mật khẩu. Nếu tài khoản bắt buộc xác thực hai lớp thì không dùng cách này được.

Từ Node.js, `fetch` còn cần header `origin` khi đăng nhập:

```ts
const signIn = await fetch(`${base}/api/auth/sign-in/email`, {
  method: 'POST',
  headers: { 'content-type': 'application/json', origin: base },
  body: JSON.stringify({ email, password }),
});
const cookie = signIn.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ');
// mọi request sau đó: { cookie, 'sec-fetch-site': 'same-origin' }
```

Dùng tài liệu OpenAPI (`/api/v1/openapi.json`) để sinh client cho ngôn ngữ khác. Với TypeScript, `packages/client` đã có kiểu sẵn. Gửi header `Idempotency-Key` ở những route hỗ trợ, ví dụ bulk, để gửi lại không làm việc hai lần.

## Nhận cuộc gọi từ hệ thống khác

Với hệ thống gọi **vào bạn** (ví dụ callback thanh toán), viết route `public: true` và tự xác minh người gọi:

- kiểm tra chữ ký bên kia gửi, trên nội dung thô nếu họ yêu cầu, bằng phép so sánh thời gian hằng;
- từ chối timestamp cũ, và nhớ id đã xử lý;
- trả lời nhanh: lưu thứ nhận được, phát sự kiện, rồi làm việc trong job.

Route công khai bị giới hạn tần suất. Không tin nội dung trước khi chữ ký được kiểm tra.

## Webhook từ BieberKit sang hệ thống khác

Thêm plugin (`pnpm bieberkit add @bieberkit/plugin-webhooks`). Quản trị viên đăng ký endpoint: tên, địa chỉ, sự kiện. Secret chỉ hiện một lần.

Mỗi lần giao mang theo:

| Header | Nội dung |
| --- | --- |
| `X-BieberKit-Event` | tên sự kiện |
| `X-BieberKit-Delivery` | id của lần giao: dùng để bỏ qua bản lặp |
| `X-BieberKit-Signature` | `t=<giây unix>,v1=<HMAC-SHA256 của "<t>.<body>">` |

Mỗi endpoint chọn sự kiện của nó: `*`, tên đầy đủ như `sales.order.created`, hoặc `sales.*`. Nội dung gửi đi là `{ id, event, tenantId, createdAt, record, data }`.

Bên nhận kiểm tra chữ ký bằng `verifySignature({ secret, header, body })` của plugin, hoặc tự tính HMAC. Việc giao được thử lại tối đa 8 lần, nên bên nhận phải xử lý được bản lặp. Địa chỉ phải là `https`; mạng nội bộ bị từ chối trừ khi host nằm trong `WEBHOOKS_ALLOW_HOSTS`.

## Gọi ra hệ thống ngoài

Làm trong [job](T%C3%A1c-v%E1%BB%A5-n%E1%BB%81n), khởi động bằng sự kiện. Đặt timeout, để job thử lại, và gửi idempotency key cho phía bên kia.

## AI agent

- Package kèm tài liệu dành cho agent: `node_modules/@bieberkit/core/docs/llms.txt`.
- Dự án có `AGENTS.md` và Agent Skill trong `.agents/skills/`.
- `bieberkit mcp` là MCP server với các tool chỉ đọc: module, entity, permission, route, workflow, log gần đây, kiểm tra file entity và chạy check. Phục vụ qua stdio, hoặc HTTP trên `127.0.0.1` với `--port`, và không chịu khởi động ở production. Nó giúp agent **phát triển** dự án; không phải API cho người dùng của bạn.

Tham chiếu: [webhooks](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/webhooks.md), [MCP](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/mcp.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
