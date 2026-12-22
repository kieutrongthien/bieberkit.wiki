🌐 [Tiếng Việt](N%C3%A2ng-c%E1%BA%A5p)

All `bieberkit` and `@bieberkit/*` packages have one version. Upgrade them together.

## Steps

1. Read the changelog of the releases between your version and the target. From 1.0.0 only a major release breaks a public API; a minor or a patch does not. The 0.x betas could break things in a minor.
2. Commit your work and make a branch.
3. Run:

   ```sh
   pnpm exec bieberkit upgrade --to 1.1.0 --dry-run    # what would change
   pnpm exec bieberkit upgrade --to 1.1.0
   ```

   It moves every pinned version and runs the codemods of the releases in between. (`1.1.0` is an example; use a release that exists.)

4. Regenerate and verify:

   ```sh
   pnpm exec bieberkit generate
   pnpm exec bieberkit migrate:make upgrade
   pnpm check && pnpm test && pnpm build
   ```

5. On each environment, **back up**, then `pnpm exec bieberkit migrate`. `upgrade` never touches the database. Then run `db:seed` (in production, the seed command of [Deployment](Deployment)), so that `admin` gets the permissions that the release added.
6. Deploy as in [Deployment](Deployment#releases).

## From 0.7.x to 1.0.0

1.0.0 has the same code as 0.7.2. There is no database migration and no codemod: move every BieberKit dependency to `1.0.0`, or run `pnpm exec bieberkit upgrade --to 1.0.0`. A project that installed with `@beta` has pinned versions in its manifests, so nothing else changes. The npm tag `beta` keeps pointing at the last beta.

If you come from an older 0.7 release, also do these steps, which the 0.7.1 and 0.7.2 notes give:

- **A single-company project with workflows** (from 0.7.0): a step now has the roles and settings of a request and an empty `ctx.tenantId`; a `nextSequence` that used it continues in another counter, so check for duplicate numbers **before** you upgrade; a run that is waiting stays so until you wake it once. See [Documents and workflows](Documents-and-workflows#single-company-projects-on-070).
- **A client that read a picture of the look** (`settings.site.logo`, `logo-dark`, `favicon`) gets an address from `GET /api/v1/settings/look` and `/settings/public`, no longer a `data:` value: use it as the `src` of an image.
- **A query of your own on `bk_auth_verifications`** that looks a reset or invitation link up by `reset-password:<token>` must use the SHA-256 hash.
- **A workflow step that takes long** may need a larger `timeoutMs` (5 minutes by default, 1 hour at most).
- **`CACHE_DRIVER=file`** starts with an empty cache after each restart.
- **A site with more than one language** lists them in `locales.supported` of `bieberkit.config.ts` and in `apps/site/src/locales.ts`.

From before 0.7.0, follow the steps of [0.7.0](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.0-beta.md#upgrade), [0.7.1](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.1-beta.md#upgrade) and [0.7.2](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/0.7.2-beta.md#upgrade) first. The [1.0.0 release notes](https://github.com/kieutrongthien/bieberkit/blob/main/docs/releases/1.0.0.md) say what the number changes.

## A release younger than 7 days

`minimumReleaseAge` in `pnpm-workspace.yaml` refuses it on purpose. Wait. A security fix that cannot wait is a decision to make knowingly, not a setting to lower out of habit.

## Database changes across versions

Plugins bring their own migration steps, and `migrate` runs them in order. A step that removes something is refused in the same deployment as the step that added its replacement. If you skip several versions, you may need to migrate and deploy twice.

Coding agents have an `upgrade` skill in `.agents/skills/`.

Reference: [specification, upgrades](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
