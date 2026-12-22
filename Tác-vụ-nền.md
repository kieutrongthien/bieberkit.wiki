🌐 [English](Background-jobs)

## Khai báo job

```ts
import * as z from 'zod/mini';
import { defineJob } from '@bieberkit/queue';
import type { JobDef } from '@bieberkit/queue';

export const sendReminder: JobDef<{ orderId: string }> = defineJob({
  name: 'sales.send-reminder',       // module.job, chữ thường
  queue: 'default',                  // critical, default hoặc reports
  input: z.object({ orderId: z.string() }),
  attempts: 3,
  timeoutMs: 30_000,
  handler: async (data: { orderId: string }, context) => {
    context.log.info('Reminder', { orderId: data.orderId, attempt: context.attempt });
  },
});
```

Thêm vào `jobs` của module, hoặc tạo bằng `bieberkit make:job sales.send-reminder`. Dữ liệu vào được kiểm tra ngay lúc đưa vào hàng đợi.

`context` có `jobId`, `attempt`, `tenantId`, `userId`, `requestId` và `log`. Job chạy dưới đúng tenant đã đưa nó vào hàng đợi.

## Khởi động job

**Sau khi dữ liệu thay đổi: đăng ký theo sự kiện.** Đây là cách an toàn, vì outbox chỉ gửi khi thay đổi đã commit.

```ts
subscriptions: [{ event: 'sales.order.approve', job: sendReminder }]
```

**Gọi trực tiếp**, khi không có gì đang được ghi:

```ts
await ctx.services.queue.dispatch(sendReminder, { orderId }, { delayMs: 60_000, jobId: `reminder-${orderId}` });
```

Không bao giờ gọi `dispatch` trong transaction. Cùng một `jobId` không bị đưa vào hai lần.

## Lịch chạy

```ts
defineModule({
  name: 'sales',
  jobs: [dailyReport],
  schedules: [{ job: dailyReport, cron: '0 1 * * *', input: {} }],
});
```

Chỉ role `scheduler` khởi động job theo lịch, và chỉ chạy một bản. Khóa trong database ngăn bản thứ hai chạy cùng một nhịp hai lần. Mỗi job chỉ được lên lịch tối đa một lần.

## Thử lại và thất bại

Job ném lỗi sẽ được thử lại. Sau lần cuối, nó thành **dead letter** và nằm đó đến khi ai đó thử lại hoặc bỏ đi.

Job được giao ít nhất một lần. **Viết handler sao cho chạy hai lần vẫn vô hại.**

## Driver

| `QUEUE_DRIVER` | Job chờ ở đâu | Dùng cho |
| --- | --- | --- |
| `sync` | chạy ngay trong cùng tiến trình | phát triển, test |
| `database` | database của bạn | cài đặt nhỏ không có Valkey |
| `redis` | Valkey | production |

Valkey cho queue phải dùng chính sách `noeviction`, nếu không sẽ mất job. Tách nó khỏi Valkey làm cache, như `compose.yaml` đã làm.

Chạy worker cho một số hàng đợi: `worker --queues=critical,default`.

Tham chiếu: [queue](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/queue.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
