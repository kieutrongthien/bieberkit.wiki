🌐 [Tiếng Việt](Danh-m%E1%BB%A5c-plugin)

First-party plugins are packages named `@bieberkit/plugin-<name>`.

```sh
pnpm exec bieberkit plugins                                   # installed, in boot order
pnpm exec bieberkit add @bieberkit/plugin-webhooks            # install
pnpm exec bieberkit remove @bieberkit/plugin-webhooks         # lists its data, asks, then removes
```

After `add`, run `bieberkit generate` and `bieberkit migrate`.

## In every new project

| Plugin | Gives | Variables |
| --- | --- | --- |
| `users` | accounts, invitations, sign in, password pages, two-factor, "My account" | `USERS_ADMIN_EMAIL`, `USERS_ADMIN_PASSWORD`, `USERS_INVITE_TTL_DAYS` |
| `roles` | roles, permission catalogue, assignment | |
| `settings` | settings stored in the database, system screen, test mail | |
| `audit-log` | read access to the audit log, filters, export, legal holds | `AUDIT_LOG_EXPORT_MAX_ROWS` |
| `notifications` | inbox and mail notifications | `NOTIFICATIONS_RETENTION_DAYS` |
| `media` | files, folders, upload and download | `MEDIA_*` |

## Added by the cms template

| Plugin | Gives |
| --- | --- |
| `pages` | localized block content and its addresses |
| `categories`, `tags` | classification of publications |
| `menus` | localized navigation of the site |
| `seo` | search metadata |
| `redirects` | redirects and retired addresses |
| `theme` | the default public layout and block renderers |
| `privacy` | consent for optional scripts on the public site |

## Optional

| Plugin | Gives |
| --- | --- |
| `webhooks` | signed, retried, logged delivery of events to other systems |
| `workflows` | a screen to follow, retry and cancel workflow runs |
| `custom-fields` | fields that an administrator adds to an entity without code |

Custom fields are enabled per entity:

```ts
defineModule({ name: 'sales', extends: { 'sales.Invoice': customFields({ entity: 'sales.Invoice' }) } });
```

To make your own, see [Writing a plugin](Writing-a-plugin).

Source: [plugins/](https://github.com/kieutrongthien/bieberkit/tree/main/plugins).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
