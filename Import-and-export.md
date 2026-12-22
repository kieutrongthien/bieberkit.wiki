🌐 [Tiếng Việt](Nh%E1%BA%ADp-v%C3%A0-xu%E1%BA%A5t-d%E1%BB%AF-li%E1%BB%87u)

Every entity with a list route can be exported to CSV or XLSX from its screen. Entities with create can be imported.

## Update existing records

Name a unique field as the key:

```ts
defineEntity({
  name: 'inventory.Product',
  fields: { sku: f.string({ max: 40 }).unique(), /* ... */ },
  importKey: 'sku',
});
```

When a row has a key that exists, the person chooses: skip, overwrite or fail. Without `importKey` an import only creates.

## What happens

1. Upload the file; headers are matched to columns.
2. **Check**: a dry run of every row, with the same rules as the real write.
3. **Run**: each row in its own transaction. Failed rows come back as a file with the reason.

A job that runs twice does not import twice.

## Rules

- Exports and imports run in the worker **as the person who asked**: their permissions, tenant and field masks apply.
- CSV is UTF-8, divided by commas or semicolons.
- Cells that look like formulas are escaped, to protect spreadsheet programs.
- Limits: `TRANSFER_MAX_ROWS`, `TRANSFER_MAX_FILE_MB`; a person has at most 5 imports that are not done. Files are removed after `TRANSFER_RETENTION_HOURS`.
- Who exported what, and how many rows, is in the audit log.

## Through the API

| Route | Does |
| --- | --- |
| `GET /api/v1/transfers/definitions` | what you may export or import |
| `POST /api/v1/transfers/exports` | `{ definition, format, query?, ids? }` → `202` |
| `POST /api/v1/transfers/imports` | `{ definition, filename, size }` → upload address |
| `POST /api/v1/transfers/imports/:id/uploaded` | the file is there |
| `POST /api/v1/transfers/imports/:id/check` | `{ mapping, policy }` → the dry run |
| `POST /api/v1/transfers/imports/:id/run` | writes the rows that passed |
| `GET /api/v1/transfers/:id` | state and result |

Each step is asynchronous: wait until `state` of `GET /api/v1/transfers/:id` is `uploaded`, then `checked`, then `done`. That answer also suggests the `mapping` (`{ "code": 0, "customer": 1 }`: a field and the position of its header, from 0). `policy` is `skip`, `overwrite` or `fail`.

For your own shape of data (a report, a file with two entities), define a transfer with `defineTransfer` and add it to `transfers` of the module.

Reference: [transfer](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/transfer.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
