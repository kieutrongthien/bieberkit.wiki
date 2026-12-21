🌐 [English](Transactions-and-events)

## Transaction

```ts
import { runInTransaction } from '@bieberkit/data/orm';

await runInTransaction(db, async (em) => {
  // đọc và ghi qua em
});
```

Mọi thứ bên trong cùng thành công hoặc cùng thất bại. Giữ transaction ngắn, và chỉ mở trong service.

**Không** gọi hệ thống bên ngoài trong transaction. Transaction có thể rollback; email đã gửi thì không.

## Ghi đồng thời

Bản ghi nào cũng có `version`. Khi hai transaction sửa cùng một bản ghi, cái sau thất bại thay vì ghi đè cái trước. Qua API, điều này hiện ra là `412 DATA_VERSION_STALE`.

Cơ chế này bảo vệ bản ghi bạn **ghi**. Quy tắc phụ thuộc vào dòng khác (tồn kho tính từ phiếu, hạn mức công nợ) chỉ được bảo vệ nếu mọi transaction như vậy cùng ghi một bản ghi chung. [Bài hướng dẫn](X%C3%A2y-h%E1%BB%87-th%E1%BB%91ng-%C4%91%E1%BA%A7u-ti%C3%AAn) minh họa việc này.

## Sự kiện và outbox

```ts
import { emitEvent } from '@bieberkit/data/orm';

emitEvent(em, {
  name: 'inventory.movement.recorded',
  payload: { productId, stock },
  record: { entity: 'inventory.Movement', id },
});
```

Sự kiện là một dòng được ghi trong cùng transaction. Sau khi commit, worker đọc nó và khởi động những gì đã đăng ký:

```ts
export const subscriptions: readonly QueueSubscription[] = [
  { event: 'inventory.movement.recorded', job: reportLowStock },
];
```

Entity tự phát sự kiện `created`, `updated`, `deleted`. Chuyển trạng thái phát sự kiện mang đúng tên của bước chuyển: `sales.order.approve`, không phải `approved`.

**Giao ít nhất một lần.** Worker có thể dừng sau khi làm xong nhưng trước khi báo đã xong, và sự kiện được giao lại. Viết job sao cho chạy hai lần vẫn vô hại: kiểm tra trạng thái hiện tại trước, hoặc lưu khóa của việc đã làm.

## Audit

```ts
import { recordAudit } from '@bieberkit/data/orm';

recordAudit(em, { action: 'inventory.movement.recorded', entity: 'inventory.Movement', data: { stock } });
```

Audit log chỉ ghi thêm, không sửa xóa. Đăng nhập, đổi role, export, in chứng từ và request bị từ chối được framework tự ghi. Đừng đưa bí mật hay dữ liệu cá nhân vào `data`.

## Việc nhỏ sau commit

`afterCommit(callback)` chạy callback sau khi transaction hiện tại commit. Nếu tiến trình dừng đúng lúc đó thì callback mất, nên chỉ dùng cho việc như xóa cache. Việc bắt buộc phải xảy ra thì đưa vào outbox.

Tham chiếu: [đặc tả, mục 7](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
