🌐 [English](Documents-and-workflows)

## Chứng từ PDF

Một document in một bản ghi: hóa đơn, phiếu giao hàng.

```ts
import { defineDocument } from '@bieberkit/documents';
import type { DocumentDef } from '@bieberkit/documents';

export const invoice: DocumentDef = defineDocument({
  name: 'sales.invoice',
  entity: 'sales.Invoice',          // cần api.get
  permission: 'sales.invoice.print',
  template: new URL('./services/invoice-template.ts', import.meta.url),
  label: { en: 'Invoice', vi: 'Hóa đơn' },
});
```

Thêm vào `documents` của module, và thêm package vào app server:

```sh
pnpm --filter ./apps/server add @bieberkit/documents react @react-pdf/renderer
pnpm --filter ./apps/server add -D @types/react
pnpm exec bieberkit db:seed
```

Ghim các package `@bieberkit/*` cùng một phiên bản. Thiếu `@types/react` thì build thất bại, còn `db:seed` cấp quyền mới cho role `admin`.

Đặt template trong `services/`. Module không có thư mục riêng cho chứng từ, và `pnpm check` cảnh báo `BK_LAYOUT_MISPLACED` nếu tệp nằm ngay gốc module. Địa chỉ `template` tính tương đối từ tệp khai báo document.

Template là module `.ts`, `.js` hoặc `.mjs` (không phải `.tsx`), export mặc định là hàm dựng trang:

```ts
import { createElement as h } from 'react';
import { Document, Page, Text } from '@react-pdf/renderer';

export default function invoice(data: Readonly<Record<string, unknown>>): ReturnType<typeof h> {
  return h(Document, null,
    h(Page, { size: 'A4', style: { fontFamily: 'Noto Sans', fontSize: 11, padding: 32 } },
      h(Text, null, String(data['customer'] ?? ''))));
}
```

`data` chứa các field mà người in được phép đọc. Font Noto Sans có sẵn và hiển thị được tiếng Việt; tiếng Trung cần font riêng.

In chạy bất đồng bộ: `POST /api/v1/documents/sales.invoice/:id` trả `202`, sau đó `GET /api/v1/documents/renders/:id` cho biết `state`; khi là `done`, `file.url` là link đã ký, chỉ sống ngắn. Tệp là riêng tư, thuộc về người yêu cầu, và bị xóa sau 24 giờ.

## Quy trình (workflow)

Dùng workflow cho công việc nhiều bước, có thể phải chờ vài giờ hay vài ngày, và phải sống sót qua khởi động lại. Chỉ một bước chạy nền thì dùng [job](T%C3%A1c-v%E1%BB%A5-n%E1%BB%81n).

```ts
import { defineWorkflow, waitForTransition } from '@bieberkit/workflows';
import type { WorkflowDef } from '@bieberkit/workflows';
import * as z from 'zod/mini';

interface In {
  readonly orderId: string;
}
const Input = z.object({ orderId: z.string() });

export const fulfil: WorkflowDef<In> = defineWorkflow({
  name: 'sales.fulfil',
  input: Input,
  steps: [
    { name: 'reserve', run: (ctx) => reserve(ctx.input.orderId), compensate: (ctx) => release(ctx.input.orderId) },
    waitForTransition<In>({ name: 'approval', entity: 'sales.Order', transition: 'approve',
      recordId: (ctx) => ctx.input.orderId, timeoutMs: 3 * 86_400_000 }),
    { name: 'ship', run: (ctx) => ship(ctx.input.orderId, ctx.idempotencyKey) },
  ],
});
```

Thêm package (`pnpm --filter ./apps/server add @bieberkit/workflows`), thêm workflow vào `workflows` của module, và khởi động bằng `ctx.services.workflows.start(fulfil, { orderId })`. (`reserve`, `release`, `ship` là service của bạn.)

| Hành vi | |
| --- | --- |
| Lưu sau mỗi bước | sập thì chạy tiếp từ bước đang dở |
| Thử lại | mặc định 3 lần mỗi bước, giãn dần |
| Thất bại | `compensate` của các bước đã xong chạy theo thứ tự ngược |
| Chờ | `waitForTimer`, `waitForEvent`, `waitForTransition` không giữ worker |

### Tenant bên trong một bước

Trong dự án một công ty (`tenancy.mode: 'single'`, mặc định), một bước có role và setting giống một request bình thường, và `ctx.tenantId` của bước để trống, như trong route. Đừng bắt buộc phải có nó. Với `shared-schema`, bước chạy với tenant của run. Hành vi này có từ 0.7.1; 0.7.0 chạy khác, xem bên dưới.

### Dự án một công ty ở 0.7.0

BieberKit 1.0.0 đã có các bản sửa dưới đây. Phần này dành cho dự án vẫn chạy 0.7.0, hoặc đang nâng cấp từ đó.

Ở 0.7.0 có hai việc không chạy được trong dự án một công ty. 0.7.1 sửa cả hai.

- Một bước không có role nào. Ví dụ `notifier.send` với `to: { role: 'sales-manager' }` trong bước sẽ lỗi `NOTIFICATIONS_ROLE_UNKNOWN`. Hãy gửi theo id người dùng.
- `waitForEvent` và `waitForTransition` **không tự chạy tiếp**: run vẫn `waiting` sau khi đã duyệt. `waitForTimer` chạy bình thường.

Ở 0.7.0, hãy đánh thức run đang chờ từ route hoặc service của bạn, sau khi thay đổi đã commit:

```ts
import { DEFAULT_TENANT } from '@bieberkit/data/orm';

await ctx.services.workflows.wake({
  name: 'sales.order.approve',
  tenantId: DEFAULT_TENANT,
  payload: { id: orderId },
});
```

`wake` tin vào dữ liệu bạn đưa: hãy đọc bản ghi trước và kiểm tra là nó đã được duyệt. Chưa thử với `shared-schema`.

Khi nâng lên 0.7.1:

- Bỏ lời gọi đó. Sự kiện mới sẽ tự đánh thức run.
- Run đang kẹt vẫn `waiting`, vì sự kiện của nó đã trôi qua. Đánh thức một lần bằng lời gọi trên, hoặc hủy rồi khởi động lại.
- `ctx.tenantId` của bước trở thành trống. Sửa bước nào bắt buộc phải có giá trị.
- Bước đọc và ghi setting như một request, không còn là setting của tenant mặc định.
- Bước nào truyền `ctx.tenantId` vào `nextSequence` giờ dùng chung bộ đếm với route. Bộ đếm đó không chạy tiếp từ bộ đếm của bước, nên hãy kiểm tra trùng số **trước khi** nâng cấp.

Chuyển trạng thái một bản ghi cũng cần `If-Match`, giống mọi lần sửa: xem [API](API-REST).

Một bước được giữ bằng lease trước khi chạy, nên hai worker, một job trùng hay lượt quét không chạy nó cùng lúc. Một bước có `timeoutMs` (5 phút nếu không khai báo, tối đa 1 giờ) và `ctx.signal`, bị hủy khi hết thời gian: hãy cho bước chạy lâu một `timeoutMs` lớn hơn, và dừng việc khi signal bị hủy. Lease mới được thử trên SQLite. Một bước vẫn có thể chạy hai lần sau khi sập, nên hãy dùng `ctx.idempotencyKey` khi gọi hệ thống khác. Plugin `workflows` thêm màn hình theo dõi, thử lại và hủy.

Tham chiếu: [documents](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/documents.md), [workflows](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/workflows.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
