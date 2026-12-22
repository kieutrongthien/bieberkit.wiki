🌐 [Tiếng Việt](T%C3%ADch-h%E1%BB%A3p-h%E1%BB%87-th%E1%BB%91ng)

How BieberKit works with other systems: mobile apps, ERPs, payment services, AI agents.

## What another system can use today

| Need | State |
| --- | --- |
| Call the API from a script or service | with a **session cookie** of a dedicated user |
| API keys for machines | **not available**: the server does not turn them on |
| OAuth / OpenID Connect sign in | **not available**: the server does not turn it on |
| Be told about changes | webhooks |
| Call an external system | a job |
| AI coding agents | bundled docs, Agent Skills, MCP server |

## Call the API

Make a user for the other system, give it a role with only the permissions it needs, and sign in:

```sh
curl -c jar -H 'content-type: application/json' \
  -d '{"email":"erp@example.com","password":"..."}' https://app.example.com/api/auth/sign-in/email

curl -b jar -H 'sec-fetch-site: same-origin' -H 'content-type: application/json' \
  -d '{...}' https://app.example.com/api/v1/sales/orders
```

From Node.js, `fetch` also needs an `origin` header on sign in:

```ts
const signIn = await fetch(`${base}/api/auth/sign-in/email`, {
  method: 'POST',
  headers: { 'content-type': 'application/json', origin: base },
  body: JSON.stringify({ email, password }),
});
const cookie = signIn.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ');
// every later request: { cookie, 'sec-fetch-site': 'same-origin' }
```

Sign in again when the answer is `401`. Protect the cookie file like a password. If the account must use two-factor sign in, it cannot work this way.

Use the OpenAPI document (`/api/v1/openapi.json`) to generate a client in another language. In TypeScript, `packages/client` is already typed. Send an `Idempotency-Key` header on routes that accept it, such as bulk, so that a retry does not repeat the work.

## Receive calls from another system

For a system that calls **you** (a payment callback, for example), write a `public: true` route and check the caller yourself:

- verify the signature that the other system sends, over the raw content where it asks for it, with a constant-time comparison;
- refuse old timestamps, and remember ids already handled;
- answer fast: write what arrived, emit an event, and do the work in a job.

A public route is rate limited. Never trust the content before the signature is checked.

## Webhooks from BieberKit to another system

Add the plugin (`pnpm bieberkit add @bieberkit/plugin-webhooks`). An administrator registers an endpoint: name, address and events. The secret is shown once.

Each delivery carries:

| Header | Content |
| --- | --- |
| `X-BieberKit-Event` | the event name |
| `X-BieberKit-Delivery` | id of this delivery: use it to ignore repeats |
| `X-BieberKit-Signature` | `t=<unix seconds>,v1=<HMAC-SHA256 of "<t>.<body>">` |

An endpoint chooses its events: `*`, a full name such as `sales.order.created`, or `sales.*`. The body is `{ id, event, tenantId, createdAt, record, data }`.

The receiver verifies the signature with `verifySignature({ secret, header, body })` of the plugin, or computes the HMAC itself. Deliveries are retried up to 8 times, so the receiver must handle repeats. Addresses must be `https`; private networks are refused unless the host is listed in `WEBHOOKS_ALLOW_HOSTS`.

## Call an external system

Do it in a [job](Background-jobs), started by an event. Set a timeout, let the job retry, and send an idempotency key to the other side.

## AI agents

- The package ships its documentation for agents: `node_modules/@bieberkit/core/docs/llms.txt`.
- A project has `AGENTS.md` and Agent Skills in `.agents/skills/`.
- `bieberkit mcp` is an MCP server with read-only tools: modules, entities, permissions, routes, workflows, recent logs, validation of an entity file and checks. It serves stdio, or HTTP on `127.0.0.1` with `--port`, and refuses to start in production. It helps an agent **develop** the project; it is not an API for your users.

Reference: [webhooks](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/webhooks.md), [MCP](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/mcp.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
