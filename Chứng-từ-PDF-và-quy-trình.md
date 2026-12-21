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

### Giới hạn ở 0.7.0: chờ sự kiện

Trong dự án một công ty (`tenancy.mode: 'single'`, mặc định), `waitForEvent` và `waitForTransition` **không tự chạy tiếp**: run vẫn `waiting` sau khi đã duyệt. `waitForTimer` chạy bình thường. Cho đến khi có bản sửa, hãy đánh thức run từ route hoặc service của bạn, sau khi thay đổi đã commit:

```ts
import { DEFAULT_TENANT } from '@bieberkit/data/orm';

await ctx.services.workflows.wake({
  name: 'sales.order.approve',
  tenantId: DEFAULT_TENANT,
  payload: { id: orderId },
});
```

`wake` tin vào dữ liệu bạn đưa: hãy đọc bản ghi trước và kiểm tra là nó đã được duyệt. Chưa thử với `shared-schema`.

Chuyển trạng thái một bản ghi cũng cần `If-Match`, giống mọi lần sửa: xem [API](API-REST).

Một bước có thể chạy hai lần sau khi sập, nên hãy dùng `ctx.idempotencyKey` khi gọi hệ thống khác. Plugin `workflows` thêm màn hình theo dõi, thử lại và hủy.

Tham chiếu: [documents](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/documents.md), [workflows](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/workflows.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
