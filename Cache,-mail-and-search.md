🌐 [Tiếng Việt](Cache,-email-v%C3%A0-t%C3%ACm-ki%E1%BA%BFm)

## Cache

```ts
const cache = ctx.services.cache.tenant;

const prices = await cache.tags(['sales.prices']).remember('list', 60_000, () => loadPrices());

// inside the transaction that changes prices
cache.tags(['sales.prices']).flushAfterCommit();
```

| Method | Does |
| --- | --- |
| `get`, `set`, `has`, `forget` | the basics |
| `remember(key, ttlMs, factory)` | read, or compute once while others wait |
| `tags([...])` | group keys and drop them together |
| `lock(key, ttlMs)` | a lock across processes; `undefined` when taken |

Use `cache.tenant` for anything that belongs to a tenant. Never write the cache inside a transaction; use `flushAfterCommit`.

`CACHE_DRIVER` is `memory`, `file`, `database` or `redis`. With several servers use `redis` or `database`. With `file`, the cache starts empty after each restart, so a value that a flush had made unreadable cannot come back.

## Mail

```ts
await ctx.services.mail.send({
  to: 'customer@example.com',
  subject: 'Your order',
  text: 'Thank you. Your order was approved.',
});
```

- `send` queues the message; `sendNow` waits for the server.
- There are **no attachments**. Send a link, for example a signed address from storage.
- `MAIL_DRIVER=log` (default) writes to the log. `smtp` needs `SMTP_URL` and `MAIL_FROM`.
- Send mail from a job or after a commit, never inside a transaction.

Test the SMTP setup with the **System** screen of the admin (send a test mail).

## Search

Mark the fields:

```ts
name: f.string({ max: 200 }).searchable().index(),
```

This gives two things:

1. `?q=` on the list route of the entity, without regard to case or accents.
2. An index of words that the worker keeps up to date, for searching **across** entities with `ctx.services.search.query({ text, tenantId, entities, limit })`.

There is **no search route or search box across entities** yet. If you build one, pass only the entities the person may read, and load each hit through the normal read path, which applies their permissions.

Each word of a query must start a word of the record; newest records come first.

Reference: [cache](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/cache.md), [mail](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/mail.md), [search](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/search.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
