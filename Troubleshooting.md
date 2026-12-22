🌐 [Tiếng Việt](G%E1%BB%A1-l%E1%BB%97i-th%C6%B0%E1%BB%9Dng-g%E1%BA%B7p)

Start with:

```sh
pnpm exec bieberkit doctor      # database, Valkey, mail, storage answer?
pnpm exec bieberkit env:check   # configuration valid?
pnpm check                      # project rules
```

Every framework error has a `code` and a `fix`. Read the `fix` first.

## Install and create

| Symptom | Cause and fix |
| --- | --- |
| The created folder is empty or the command does nothing | you got the empty placeholder `0.0.1`, which was the npm tag `latest` before 1.0.0. Check `npm view bieberkit dist-tags`: `latest` must be 1.0.0 or later. If it is not, or a cache serves the old answer, run `pnpm create bieberkit@1.0.0` |
| A new version "does not exist" | it is younger than `minimumReleaseAge` (7 days) |
| Errors about syntax or `node:sqlite` | Node.js is older than 24.12 |

## Development

| Symptom | Cause and fix |
| --- | --- |
| Warnings about Valkey or realtime | no Valkey is running; fine for development, or `docker compose up -d` |
| "The services of compose.yaml did not start" | Docker is not running or a port is taken. SQLite projects can use `pnpm dev --no-services` |
| Table does not exist | run `bieberkit migrate:make` and `bieberkit migrate` |
| A new entity is missing in the admin | is it in `entities` of `module.ts`? does it have `api`? does your role hold its permission? |
| `BK_HEADER_MISSING` | the file has no header comment |
| `BK_GENERATED_STALE` | run `bieberkit generate` |
| `DATA_FIELD_INVALID` on a sequence | tokens are lower case: `{yyyy}`, `{yy}`, `{mm}`, `{seq:5}` |
| `BK_ADMIN_TWO_COPIES` | match the React and Ant Design versions of plugins and `apps/admin` |

## API

| Answer | Cause and fix |
| --- | --- |
| `400` on money | the amount is a string: `{"amount":"45000","currency":"VND"}` |
| `400` on a query parameter | unknown parameter, or filtering on a field without an index |
| `400` when changing a state | use `POST .../actions/<name>`, not `PATCH` |
| `403 HTTP_CSRF_FAILED` | a script with a cookie must send `sec-fetch-site: same-origin`. The error text mentions `/api/v1/csrf`; the API server of 1.0.0 does not serve that route |
| `403` for the administrator on a new entity or plugin | run `bieberkit db:seed` again |
| `403 MISSING_OR_NULL_ORIGIN` on sign in | a script with `fetch` must send `origin` with `APP_URL` |
| A workflow stays `waiting` after the approval | the project still runs 0.7.0 (single company): upgrade to 0.7.1 or later, or [wake it yourself](Documents-and-workflows#single-company-projects-on-070). A run that was stuck before the upgrade needs that once |
| `NOTIFICATIONS_ROLE_UNKNOWN` in a workflow step, though the role exists | the project still runs 0.7.0 (single company): a step has no roles. Upgrade to 0.7.1 or later, or [send to user ids](Documents-and-workflows#single-company-projects-on-070) |
| A list does not show what another person changed | is Valkey running (`REDIS_URL`)? In a single-company project on 0.7.0 it is a [limit](Realtime-and-notifications): upgrade to 0.7.1 or later, or reload the page |
| `403 AUTHZ_UNSUPPORTED_CONDITION` | a row condition names `createdBy`, a dotted path or an unsupported operator |
| `412 DATA_VERSION_STALE` | read the record again and retry |
| `428 HTTP_PRECONDITION_REQUIRED` | send `If-Match` with the version |
| `500 AUTH_CONFIG_INVALID` "API keys are not turned on" | the request has an `x-api-key` header; remove it (see [Integration](Integration)) |

## Background work

| Symptom | Cause and fix |
| --- | --- |
| Jobs do not run in production | is a `worker` running? does it serve that queue? |
| Scheduled jobs do not run | is the `scheduler` running (exactly one)? |
| Jobs disappear | the queue Valkey must use `noeviction` |
| A job ran twice | delivery is at least once; make the handler safe to repeat |

## Still stuck?

Take the `traceId` of the error, search the logs for it, and open an issue on [GitHub](https://github.com/kieutrongthien/bieberkit/issues) with the code, the version (`bieberkit --version`) and the steps. Remove secrets first.

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
