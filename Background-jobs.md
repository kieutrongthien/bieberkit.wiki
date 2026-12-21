🌐 [Tiếng Việt](T%C3%A1c-v%E1%BB%A5-n%E1%BB%81n)

## Define a job

```ts
import * as z from 'zod/mini';
import { defineJob } from '@bieberkit/queue';
import type { JobDef } from '@bieberkit/queue';

export const sendReminder: JobDef<{ orderId: string }> = defineJob({
  name: 'sales.send-reminder',       // module.job, lower case
  queue: 'default',                  // critical, default or reports
  input: z.object({ orderId: z.string() }),
  attempts: 3,
  timeoutMs: 30_000,
  handler: async (data: { orderId: string }, context) => {
    context.log.info('Reminder', { orderId: data.orderId, attempt: context.attempt });
  },
});
```

Add it to `jobs` of the module, or make it with `bieberkit make:job sales.send-reminder`. The input is checked when the job is queued.

`context` holds `jobId`, `attempt`, `tenantId`, `userId`, `requestId` and `log`. A job runs as the tenant that queued it.

## Start a job

**After a change of data: subscribe to an event.** This is the safe way, because the outbox sends it only when the change was committed.

```ts
subscriptions: [{ event: 'sales.order.approve', job: sendReminder }]
```

**Directly**, when nothing is being written:

```ts
await ctx.services.queue.dispatch(sendReminder, { orderId }, { delayMs: 60_000, jobId: `reminder-${orderId}` });
```

Never call `dispatch` inside a transaction. The same `jobId` is not queued twice.

## Schedules

```ts
defineModule({
  name: 'sales',
  jobs: [dailyReport],
  schedules: [{ job: dailyReport, cron: '0 1 * * *', input: {} }],
});
```

Only the `scheduler` role starts scheduled jobs, and only one of it runs. A lock in the database stops a second one from running the same tick twice. A job is scheduled at most once.

## Retries and failures

A job that throws is retried. After the last attempt it becomes a **dead letter** and stays until someone retries or discards it.

Delivery is at least once. **Write each handler so that running it twice is harmless.**

## Drivers

| `QUEUE_DRIVER` | Where jobs wait | For |
| --- | --- | --- |
| `sync` | run at once, in the same process | development, tests |
| `database` | your database | small installations without Valkey |
| `redis` | Valkey | production |

Valkey for queues must use the policy `noeviction`, or jobs are lost. Keep it apart from the cache Valkey, as `compose.yaml` does.

Run a worker for chosen queues with `worker --queues=critical,default`.

Reference: [queue](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/queue.md).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
