🌐 [Tiếng Việt](Checklist-b%E1%BA%A3o-m%E1%BA%ADt)

The framework does much of the work. These are the parts that are yours. Go through the list before you go live, and again after large changes.

## Access

- [ ] Every entity has `permissions`; every custom route has a `permission`, or `public: true` on purpose.
- [ ] Roles hold only what people need. Few people are `admin`.
- [ ] Two-factor sign in is required for administrators.
- [ ] Row conditions cover **every** action the role has, not only reading.
- [ ] Custom routes apply row conditions and field masks themselves.
- [ ] Tenant tests exist if you use tenancy.
- [ ] Session limits are set in **Settings**, if your policy needs them.
- [ ] Accounts of people who left are disabled.

## Input and output

- [ ] Body and response schemas are strict (`additionalProperties: false`).
- [ ] Public routes return only public data, and check signatures of callbacks.
- [ ] No raw SQL built from input; raw statements name the tenant.
- [ ] No secrets or personal data in logs, errors or the audit data.

## Secrets and configuration

- [ ] `.env` files are not in git.
- [ ] `APP_KEY` and `AUTH_SECRET` are random, long, different, and differ per environment.
- [ ] The application database role has no DDL rights; only `migrate` uses `MIGRATE_DATABASE_URL`.
- [ ] Database, Valkey and metrics are not reachable from the internet.
- [ ] `TRUST_PROXY` matches your proxy.
- [ ] HTTPS everywhere.

## Data

- [ ] Personal fields are marked `.pii()`, the most sensitive `.encrypted()`.
- [ ] Retention is decided for data that must not be kept forever.
- [ ] Backups are encrypted, stored elsewhere, and a restore was tried.
- [ ] You know your legal duties, for example the Vietnamese personal data protection law. BieberKit gives building blocks, not compliance.

## Supply chain

- [ ] `pnpm-lock.yaml` is committed and CI installs with it.
- [ ] `minimumReleaseAge` and the allowed build scripts are unchanged.
- [ ] Each plugin was reviewed: a plugin has all the rights of your server.
- [ ] Security releases of BieberKit are applied.

Report a vulnerability in BieberKit privately, as [SECURITY.md](https://github.com/kieutrongthien/bieberkit/blob/main/SECURITY.md) says. Do not open a public issue.

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
