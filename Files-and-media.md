🌐 [Tiếng Việt](T%E1%BB%87p-v%C3%A0-th%C6%B0-vi%E1%BB%87n-media)

## On a record

```ts
contract: f.file({ accept: ['application/pdf'] }).optional(),
photo: f.image().optional(),
```

The admin draws an upload control, and the record keeps the id of the file in the media library (`media` plugin). `features: ['attachments']` gives each record a tab for any number of files.

## Upload through the API

Files do not pass through your route handlers. The client uploads to a signed address.

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant S as Storage
  C->>A: POST /api/v1/media/media {filename, contentType, size}
  A-->>C: 201 {data: {id}}
  C->>A: POST /api/v1/media/media/:id/upload-url
  A-->>C: {url, method, headers, expiresAt}
  C->>S: send the file to url, with method and headers
  C->>A: POST /api/v1/media/media/:id/confirm
  A-->>C: {id, status, size}
```

To read it: `GET /api/v1/media/media/:id/url` answers a short-lived address.

- `visibility` is `private` (default) or `public`, fixed at creation.
- `filename` may hold ASCII letters, digits, spaces, `.`, `_` and `-`, and needs an extension. Rename files with other characters before you send them.
- A record never confirmed is deleted after `MEDIA_PENDING_TTL_HOURS` (24).

## Limits

| Variable | Sets |
| --- | --- |
| `MEDIA_MAX_SIZE_MB` | largest file |
| `MEDIA_ALLOWED_TYPES` | accepted content types |
| `MEDIA_TENANT_QUOTA_MB` | space per tenant |
| `MEDIA_IMAGE_WIDTHS`, `MEDIA_IMAGE_FORMAT` | image variants; also `pnpm add sharp` in `apps/server` |
| `MEDIA_AUDIT_DOWNLOADS` | record downloads in the audit log |

`GET /api/v1/media/limits` tells a client the limits in force.

## Storage drivers

`STORAGE_DISK=local` writes under `STORAGE_LOCAL_ROOT`; with more than one server use `s3` (with the `S3_*` variables), which works with S3-compatible services.

From your code, `ctx.services.storage` offers `put`, `get`, `stream`, `stat`, `copy`, `move`, `delete`, `url`, `signedUrl` and `signedUploadUrl`. Use `storage.tenant` for tenant files.

Reference: [storage](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/storage.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
