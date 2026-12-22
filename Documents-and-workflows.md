🌐 [Tiếng Việt](Ch%E1%BB%A9ng-t%E1%BB%AB-PDF-v%C3%A0-quy-tr%C3%ACnh)

## PDF documents

A document prints one record: an invoice, a delivery note.

```ts
import { defineDocument } from '@bieberkit/documents';
import type { DocumentDef } from '@bieberkit/documents';

export const invoice: DocumentDef = defineDocument({
  name: 'sales.invoice',
  entity: 'sales.Invoice',          // needs api.get
  permission: 'sales.invoice.print',
  template: new URL('./services/invoice-template.ts', import.meta.url),
  label: { en: 'Invoice', vi: 'Hóa đơn' },
});
```

Add it to `documents` of the module, and add the packages to the server app:

```sh
pnpm --filter ./apps/server add @bieberkit/documents react @react-pdf/renderer
pnpm --filter ./apps/server add -D @types/react
pnpm exec bieberkit db:seed
```

Pin `@bieberkit/*` packages to the same version as the others. Without `@types/react` the build fails, and `db:seed` gives the `admin` role the new permission.

Put the template in `services/`. A module has no folder for documents, and `pnpm check` warns `BK_LAYOUT_MISPLACED` for a file at the root of the module. The `template` address is relative to the file that defines the document.

The template is a `.ts`, `.js` or `.mjs` module (not `.tsx`) whose default export builds the page:

```ts
import { createElement as h } from 'react';
import { Document, Page, Text } from '@react-pdf/renderer';

export default function invoice(data: Readonly<Record<string, unknown>>): ReturnType<typeof h> {
  return h(Document, null,
    h(Page, { size: 'A4', style: { fontFamily: 'Noto Sans', fontSize: 11, padding: 32 } },
      h(Text, null, String(data['customer'] ?? ''))));
}
```

`data` holds the fields that the person may read. Noto Sans is included and covers Vietnamese; Chinese needs a font of your own.

Printing is asynchronous: `POST /api/v1/documents/sales.invoice/:id` answers `202`, then `GET /api/v1/documents/renders/:id` gives the `state`; when it is `done`, `file.url` is a short-lived signed link. The file is private, belongs to the person who asked, and is removed after 24 hours.

## Workflows

Use a workflow for work of several steps that may wait for hours or days, and must survive a restart. For one background step, use a [job](Background-jobs).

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

Add the package (`pnpm --filter ./apps/server add @bieberkit/workflows`), add the workflow to `workflows` of the module, and start it with `ctx.services.workflows.start(fulfil, { orderId })`. (`reserve`, `release` and `ship` are your services.)

| Behaviour | |
| --- | --- |
| Saved after every step | a crash resumes at the step that was running |
| Retries | 3 attempts per step by default, with growing delays |
| Failure | the `compensate` of the finished steps runs in reverse order |
| Waiting | `waitForTimer`, `waitForEvent`, `waitForTransition` hold no worker |

### The tenant inside a step

In a single-company project (`tenancy.mode: 'single'`, the default), a step has the roles and the settings of a normal request, and `ctx.tenantId` of the step is empty, as it is in a route. Do not require it. With `shared-schema`, a step runs as the tenant of its run. This is so from 0.7.1; 0.7.0 behaves differently, see below.

### Single-company projects on 0.7.0

BieberKit 1.0.0 has the fixes below. This part is for a project that still runs 0.7.0, or that upgrades from it.

Two things do not work in 0.7.0 in a single-company project. 0.7.1 fixes both.

- A step has no roles. For example, `notifier.send` with `to: { role: 'sales-manager' }` fails inside a step with `NOTIFICATIONS_ROLE_UNKNOWN`. Send to user ids instead.
- `waitForEvent` and `waitForTransition` **do not resume by themselves**: the run stays `waiting` after the approval. `waitForTimer` works.

On 0.7.0, wake a waiting run from a route or service of your own, after the change is committed:

```ts
import { DEFAULT_TENANT } from '@bieberkit/data/orm';

await ctx.services.workflows.wake({
  name: 'sales.order.approve',
  tenantId: DEFAULT_TENANT,
  payload: { id: orderId },
});
```

`wake` believes what you give it: read the record first and check that it is approved. This was not tried with `shared-schema`.

When you upgrade to 0.7.1:

- Remove that call. New events wake their runs.
- A run that is already stuck stays `waiting`, because its event has passed. Wake it once with the call above, or cancel it and start again.
- `ctx.tenantId` of a step becomes empty. Change a step that requires a value.
- A step reads and writes settings as a request does, no longer as settings of the default tenant.
- A step that passed `ctx.tenantId` to `nextSequence` now uses the same counter as your routes. That counter does not continue from the one of the step, so check for duplicate numbers **before** you upgrade.

A transition on a record also needs `If-Match`, like every update: see [API](REST-API).

A step is taken with a lease before it runs, so two workers, a duplicate job or the sweep do not run it together. A step has `timeoutMs` (5 minutes unless it says, 1 hour at most) and `ctx.signal`, which is aborted on the timeout: give a long step a larger `timeoutMs`, and stop its work when the signal aborts. The lease was tested on SQLite only. A step can still run twice after a crash, so use `ctx.idempotencyKey` when you call another system. The `workflows` plugin adds a screen to watch, retry and cancel runs.

Reference: [documents](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/documents.md), [workflows](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/workflows.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
