🌐 [English](Cache,-mail-and-search)

## Cache

```ts
const cache = ctx.services.cache.tenant;

const prices = await cache.tags(['sales.prices']).remember('list', 60_000, () => loadPrices());

// bên trong transaction thay đổi giá
cache.tags(['sales.prices']).flushAfterCommit();
```

| Phương thức | Làm gì |
| --- | --- |
| `get`, `set`, `has`, `forget` | thao tác cơ bản |
| `remember(key, ttlMs, factory)` | đọc, hoặc tính một lần trong khi người khác chờ |
| `tags([...])` | nhóm key và xóa cùng lúc |
| `lock(key, ttlMs)` | khóa giữa các tiến trình; `undefined` nếu đã bị giữ |

Dùng `cache.tenant` cho mọi thứ thuộc về tenant. Không ghi cache trong transaction; hãy dùng `flushAfterCommit`.

`CACHE_DRIVER` là `memory`, `file`, `database` hoặc `redis`. Nhiều máy chủ thì dùng `redis` hoặc `database`. Với `file`, cache bắt đầu trống sau mỗi lần khởi động lại, nên giá trị đã bị flush không thể quay lại.

## Email

```ts
await ctx.services.mail.send({
  to: 'customer@example.com',
  subject: 'Your order',
  text: 'Thank you. Your order was approved.',
});
```

- `send` đưa thư vào hàng đợi; `sendNow` chờ máy chủ mail.
- **Không có tệp đính kèm.** Hãy gửi link, ví dụ địa chỉ đã ký từ storage.
- `MAIL_DRIVER=log` (mặc định) chỉ ghi log. `smtp` cần `SMTP_URL` và `MAIL_FROM`.
- Gửi mail từ job hoặc sau commit, không bao giờ trong transaction.

Kiểm tra cấu hình SMTP ở màn **System** của admin (gửi thư thử).

## Tìm kiếm

Đánh dấu field:

```ts
name: f.string({ max: 200 }).searchable().index(),
```

Bạn được hai thứ:

1. `?q=` trên route danh sách của entity, không phân biệt hoa thường và dấu.
2. Một index từ khóa do worker cập nhật, để tìm **xuyên nhiều** entity bằng `ctx.services.search.query({ text, tenantId, entities, limit })`.

**Chưa có route hay ô tìm kiếm xuyên entity.** Nếu tự làm, chỉ truyền những entity người đó được đọc, và đọc từng kết quả qua đường đọc thông thường để quyền của họ được áp dụng.

Mỗi từ của câu tìm phải là phần đầu của một từ trong bản ghi; bản ghi mới nhất đứng trước.

Tham chiếu: [cache](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/cache.md), [mail](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/mail.md), [search](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/search.md).

---

<sub>BieberKit 1.0.0. Wiki này được sinh tự động: sửa trực tiếp ở đây sẽ bị ghi đè ở lần đăng sau.</sub>
