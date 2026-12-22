🌐 [Tiếng Việt](Transaction-v%C3%A0-s%E1%BB%B1-ki%E1%BB%87n)

## Transactions

```ts
import { runInTransaction } from '@bieberkit/data/orm';

await runInTransaction(db, async (em) => {
  // read and write through em
});
```

Everything inside succeeds or fails together. Keep transactions short, and open them only in services.

Do **not** call an external system inside one. A transaction can roll back; an email that was sent cannot.

## Concurrent writes

Every record has a `version`. When two transactions change the same record, the second one fails instead of overwriting the first. Over the API this appears as `412 DATA_VERSION_STALE`.

This protects the record you **write**. A rule that depends on other rows (stock computed from movements, a credit limit) is only protected if every such transaction also writes a common record. The [tutorial](Build-your-first-system#3-write-the-business-rule) shows this.

## Events and the outbox

```ts
import { emitEvent } from '@bieberkit/data/orm';

emitEvent(em, {
  name: 'inventory.movement.recorded',
  payload: { productId, stock },
  record: { entity: 'inventory.Movement', id },
});
```

The event is a row written in the same transaction. After the commit a worker reads it and starts what subscribed to it:

```ts
export const subscriptions: readonly QueueSubscription[] = [
  { event: 'inventory.movement.recorded', job: reportLowStock },
];
```

Entities emit `created`, `updated` and `deleted` events by themselves. A state transition emits an event named after the transition: `sales.order.approve`, not `approved`.

**Delivery is at least once.** A worker can stop after it did the work and before it said so, and the event comes again. Write jobs so that running twice is harmless: check the current state first, or keep a key of what was done.

## Audit

```ts
import { recordAudit } from '@bieberkit/data/orm';

recordAudit(em, { action: 'inventory.movement.recorded', entity: 'inventory.Movement', data: { stock } });
```

The audit log is append-only. Sign ins, role changes, exports, printed documents and refused requests are recorded by the framework. Do not put secrets or personal data in `data`.

## Small work after a commit

`afterCommit(callback)` runs a callback after the commit of the current transaction. It is lost if the process stops at that moment, so use it only for things like clearing a cache. Anything that must happen belongs in the outbox.

Reference: [specification, section 7](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
