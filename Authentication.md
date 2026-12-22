🌐 [Tiếng Việt](X%C3%A1c-th%E1%BB%B1c)

Sign in is handled by [Better Auth](https://www.better-auth.com/) inside BieberKit. The `users` plugin adds the screens and the account management.

## What works today

| Method | State |
| --- | --- |
| Email and password | on |
| Two-factor with an authenticator app (TOTP) | on |
| Passkeys, magic link, OAuth / OpenID Connect | in the code, **not turned on by the server** |
| API keys for machines | in the code, **not turned on by the server** |

A request with an `x-api-key` header currently fails with `500 AUTH_CONFIG_INVALID`. Plan integrations with this in mind: see [Integration](Integration).

## Sessions

Sessions are stored on the server. The browser holds only a cookie named `__Host-bk_session`, which is `HttpOnly`, `Secure` and `SameSite=Lax`. Scripts cannot read it, and no token goes to `localStorage`.

```sh
# sign in
curl -c cookies.txt -H 'content-type: application/json' \
  -d '{"email":"admin@example.com","password":"..."}' http://localhost:3000/api/auth/sign-in/email

# who am I
curl -b cookies.txt http://localhost:3000/api/auth/get-session
```

## Cross-site requests

A request that changes something and carries the session cookie must come from your own site. Browsers prove this with the `Sec-Fetch-Site` header by themselves. A script that uses a cookie sends `sec-fetch-site: same-origin`.

`fetch` of Node.js adds a `Sec-Fetch-Mode` header by itself, and sign in then answers `403 MISSING_OR_NULL_ORIGIN`: send `origin` with your `APP_URL` on that request. `curl` does not need it. Sign in is rate limited (`429`), so sign in once and keep the cookie.

A front end on **another origin** is not the expected setup: serve it on the same origin behind the reverse proxy.

## Passwords and accounts

- At least 8 characters; no composition rules.
- Sign in and password reset are rate limited per address and per account.
- Setting a password through a link ends every session of the account.
- A reset or invitation link is stored as a SHA-256 hash (`reset-password:h:<hash>`), in the database and in Valkey, so a copy of either holds no live link. A link made before 0.7.2 works until it ends. A query of your own on `bk_auth_verifications` must look the link up by its hash.
- Administrators invite, disable and re-enable users, reset two-factor, and end sessions, on the **Users** screen.

## Security policy

Under **Settings** an administrator can set:

| Setting | Default |
| --- | --- |
| `security.session.idle-minutes` | 0 (no limit) |
| `security.session.absolute-hours` | 0 (no limit) |
| `security.session.max-concurrent` | 0 (no limit) |
| `security.mfa.required-for-all` | off |
| `security.mfa.grace-days` | 7 |
| `security.network.admin-allowlist` | empty |
| `security.sign-in.notify-new-device` | on |

A role can require two-factor sign in. Turn it on for administrators before you go live.

Reference: [auth module specification](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/auth.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
