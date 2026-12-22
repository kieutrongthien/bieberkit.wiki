🌐 [Tiếng Việt](X%E1%BB%AD-l%C3%BD-l%E1%BB%97i)

## The answer of the API

Errors follow RFC 9457 (`application/problem+json`):

```json
{
  "type": "urn:bieberkit:error:INVENTORY_STOCK_SHORT",
  "title": "Conflict",
  "status": 409,
  "detail": "There are only 7 in stock.",
  "code": "INVENTORY_STOCK_SHORT",
  "traceId": "264582b9800ef7a073248219db2c941d",
  "instance": "/api/v1/inventory/record-movement",
  "fix": "Take out less, or record the goods that came in first."
}
```

- **`code`** is stable. Programs decide by it.
- **`detail`** and **`fix`** are for people.
- **`traceId`** finds the matching log lines. Ask for it in bug reports.

## Throwing errors in your code

For a refusal with an HTTP status, use `HttpError` (code, status, message, fix):

```ts
import { HttpError } from '@bieberkit/http';

throw new HttpError('INVENTORY_STOCK_SHORT', 409, 'There are only 7 in stock.', 'Take out less.');
```

Outside HTTP (a job, a startup check), extend `BkError`:

```ts
import { BkError } from '@bieberkit/core';

throw new BkError('The price list is empty.', {
  code: 'SALES_PRICE_LIST_EMPTY',
  status: 409,
  fix: 'Add a price before you make an order.',
});
```

Rules:

- Codes are upper snake case and start with the owner: `SALES_`, `INVENTORY_`.
- Never throw strings.
- The message reaches the client unless you set `safeMessage`. Do not put internal details or personal data in it.
- Write the `fix`. It is the most useful line for the person who reads the error.
- An unexpected error answers `500` without details; the details are in the log under the `traceId`.

## Common codes of the framework

| Code | Status | Meaning |
| --- | --- | --- |
| `HTTP_VALIDATION_FAILED` | 400 | the request does not match the schema |
| `HTTP_CSRF_FAILED` | 403 | a cross-site request with a session cookie |
| `AUTHZ_DENIED` | 403 | the permission or the row condition refuses |
| `HTTP_PRECONDITION_REQUIRED` | 428 | `If-Match` is missing |
| `DATA_VERSION_STALE` | 412 | someone changed the record after you read it |
| `HTTP_CONFLICT` | 409 | for example, a record is still referred to |

See also [Troubleshooting](Troubleshooting).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
