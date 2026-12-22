🌐 [Tiếng Việt](Th%E1%BB%9Di-gian-th%E1%BB%B1c-v%C3%A0-th%C3%B4ng-b%C3%A1o)

## Signals, not data

The web role keeps a server-sent events stream at `GET /api/v1/events`. It sends short **signals** ("this record changed", "you have a notification"). The client then reads the data again through the normal API, so permissions apply as always.

The admin refreshes lists and records when somebody else changes them. A person gets the signal about a record only if they may read that kind of record.

**Only in 0.7.0 this did not happen in a single-company project** (`tenancy.mode: 'single'`, the default): the permission check dropped the signals about records, so the page had to be reloaded to see what others changed. Signals about notifications did arrive. 0.7.1 and later, 1.0.0 included, fix this; you change nothing in your project.

It needs Valkey (`REDIS_URL`). Without it the stream is off, and clients ask from time to time instead. Behind a reverse proxy, turn off response buffering for this address.

## Notifications

The `notifications` plugin gives each person an inbox in the admin, and optionally mail.

```ts
await ctx.services.notifier.send({
  to: userId,                      // a user id, a list of ids, or { role: 'sales-manager' }
  title: 'Order waiting for approval',
  body: 'Order SO-2026-00001',
  level: 'info',                   // info, success, warning, error
  category: 'sales.approval',
  link: '/sales/orders',
  channels: ['in-app', 'mail'],
  dedupeKey: `approve-${orderId}`,
});
```

The service is typed when your file imports `@bieberkit/plugin-notifications`.

- A second send with the same `dedupeKey` to the same person does nothing.
- People choose per category whether they get the inbox entry and the mail.
- Read notifications are deleted after `NOTIFICATIONS_RETENTION_DAYS` (90).

## Webhooks

To tell **another system** about events, use the `webhooks` plugin: see [Integration](Integration#webhooks-from-bieberkit-to-another-system).

Reference: [realtime](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/realtime.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
