🌐 [Tiếng Việt](N%C3%A2ng-c%E1%BA%A5p)

All `bieberkit` and `@bieberkit/*` packages have one version. Upgrade them together.

## Steps

1. Read the changelog of the releases between your version and the target. During 0.x, a minor release can break things.
2. Commit your work and make a branch.
3. Run:

   ```sh
   pnpm exec bieberkit upgrade --to 0.8.0 --dry-run    # what would change
   pnpm exec bieberkit upgrade --to 0.8.0
   ```

   It moves every pinned version and runs the codemods of the releases in between. (`0.8.0` is an example; use a release that exists.)

4. Regenerate and verify:

   ```sh
   pnpm exec bieberkit generate
   pnpm exec bieberkit migrate:make upgrade
   pnpm check && pnpm test && pnpm build
   ```

5. On each environment, **back up**, then `pnpm exec bieberkit migrate`. `upgrade` never touches the database. Then run `db:seed` (in production, the seed command of [Deployment](Deployment)), so that `admin` gets the permissions that the release added.
6. Deploy as in [Deployment](Deployment#releases).

## A release younger than 7 days

`minimumReleaseAge` in `pnpm-workspace.yaml` refuses it on purpose. Wait. A security fix that cannot wait is a decision to make knowingly, not a setting to lower out of habit.

## Database changes across versions

Plugins bring their own migration steps, and `migrate` runs them in order. A step that removes something is refused in the same deployment as the step that added its replacement. If you skip several versions, you may need to migrate and deploy twice.

Coding agents have an `upgrade` skill in `.agents/skills/`.

Reference: [specification, upgrades](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 0.7.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
