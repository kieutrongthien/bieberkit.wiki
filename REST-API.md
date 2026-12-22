🌐 [Tiếng Việt](API-REST)

Every entity with `api` gets REST routes under `/api/v1/<module>/<resources>`.

| Request | Does | Answer |
| --- | --- | --- |
| `GET /api/v1/inventory/products` | list | `200 { data: [...], meta }` |
| `GET /api/v1/inventory/products/:id` | one record | `200 { data }` with `ETag` |
| `POST /api/v1/inventory/products` | create | `201 { data }` |
| `PATCH /api/v1/inventory/products/:id` | change; needs `If-Match` | `200 { data }` |
| `DELETE /api/v1/inventory/products/:id` | delete; needs `If-Match` | `204` |
| `POST .../:id/actions/:name` | state transition; needs `If-Match` | `200 { data }` |
| `POST .../bulk` | many records | `200` or `202` |
| `GET .../aggregate` | counts and sums | only for entities with `.aggregatable()` fields |

The full document is at `GET /api/v1/openapi.json`. Write it to a file with `bieberkit openapi --out openapi.json`, and list routes with `bieberkit routes`.

## Lists

| Parameter | Example | Notes |
| --- | --- | --- |
| `pageSize` | `pageSize=50` | default 25, at most 100 |
| `cursor` | `cursor=...` | from `meta.nextCursor`; use it for large tables |
| `page` | `page=3` | not together with `cursor`; only the first 10 000 rows |
| `sort` | `sort=name,-createdAt` | `-` is descending; the field needs an index |
| `filter[field][op]` | `filter[direction][eq]=in` | `eq ne in lt lte gt gte null`; the field needs an index |
| `q` | `q=tea` | search in `.searchable()` fields, without accents too |
| `include` | `include=product` | embeds a related record |
| `fields` | `fields=sku,name` | only these fields |
| `withTotal` | `withTotal=true` | adds `meta.total`; costs a count |
| `locale` | `locale=vi` | language of localized fields |

Unknown parameters are refused, so a typo does not silently return everything.

## Changing records safely

Read the record, keep its `version` (also in `ETag`), and send it back:

```sh
curl -X PATCH -H 'If-Match: 3' -H 'content-type: application/json' \
  -d '{"name":"Green tea 100g"}' .../api/v1/inventory/products/ID
```

| Answer | Meaning |
| --- | --- |
| `428 HTTP_PRECONDITION_REQUIRED` | you sent no `If-Match` |
| `412 DATA_VERSION_STALE` | somebody was faster: read again |

## Bulk

```json
POST /api/v1/inventory/products/bulk
{
  "operation": "update",
  "items": [{ "id": "…", "version": 1 }, { "id": "…", "version": 4 }],
  "data": { "reorderLevel": 10 }
}
```

`operation` is `update`, `delete` or `transition` (with `transition` and `input`). At most 500 items. Each row is checked and reported (`ok`, `conflict`, `not_found`, `invalid`). Above 100 rows the call answers `202` with a job id; read the result at `GET /api/v1/_jobs/:id`. An `Idempotency-Key` header makes a repeated call safe.

## Formats

- Times are UTC, ISO 8601.
- Ids are UUID strings.
- Money is `{ "amount": "45000", "currency": "VND" }`. The amount is a string; a number is refused.
- Errors: see [Errors](Errors).

## Typed client

`bieberkit generate` writes a typed client in `packages/client`. `bieberkit client:generate --check` fails CI when it is out of date.

Reference: [specification, section 13](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
