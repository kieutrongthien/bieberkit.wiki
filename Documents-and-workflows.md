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

### A limit in 0.7.0: waiting for an event

In a single-company project (`tenancy.mode: 'single'`, the default), `waitForEvent` and `waitForTransition` **do not resume by themselves**: the run stays `waiting` after the approval. `waitForTimer` works. Until a release fixes this, wake the run from a route or service of your own, after the change is committed:

```ts
import { DEFAULT_TENANT } from '@bieberkit/data/orm';

await ctx.services.workflows.wake({
  name: 'sales.order.approve',
  tenantId: DEFAULT_TENANT,
  payload: { id: orderId },
});
```

`wake` believes what you give it: read the record first and check that it is approved. This was not tried with `shared-schema`.

A transition on a record also needs `If-Match`, like every update: see [API](REST-API).

A step can run twice after a crash, so use `ctx.idempotencyKey` when you call another system. The `workflows` plugin adds a screen to watch, retry and cancel runs.

Reference: [documents](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/documents.md), [workflows](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/workflows.md).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
