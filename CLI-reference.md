🌐 [Tiếng Việt](Tham-chi%E1%BA%BFu-CLI)

Inside a project, run `pnpm exec bieberkit <command>` (or `pnpm bieberkit <command>`).

## Project

| Command | Does |
| --- | --- |
| `create <name>` | make a project (the same as `pnpm create bieberkit`) |
| `upgrade [--to <v>] [--dry-run] [--no-install]` | move all packages to one version |

## Develop

| Command | Does |
| --- | --- |
| `dev [--no-services] [--admin-port <n>]` | everything in watch mode |
| `build` | generate, type check, build validators, admin and site |
| `start <role>` | run `web`, `worker`, `scheduler` or `migrate` from the build |
| `test [filter] [--watch] [--coverage]` | tests |
| `check [rule]` | project rules (`check custom-fields` warns about an entity that opts in to custom fields with no `read` permission) |
| `doctor` | do database, Valkey, mail and storage answer? |

## Database

| Command | Does |
| --- | --- |
| `migrate:make [name]` | write a migration from the entity changes |
| `migrate` | apply pending migrations (`--status`, `--rollback`, `--deploy-id`, `--allow-destructive`) |
| `db:seed` | seed data of plugins, then `apps/server/src/seed.ts` |
| `backup:verify [--dir] [--passphrase-file]` | restore the newest backup into a throwaway database |
| `audit:prune --before <date> --yes` | delete old audit entries (without `--yes` only counts) |

## Make

| Command | Does |
| --- | --- |
| `make:module <name>` | a module |
| `make:entity <module>.<Name> [--tenant]` | an entity, registered |
| `make:job <module>.<name>` | a job, registered |
| `make:plugin <package-name>` | a plugin in `plugins/` |

## Plugins and tools

| Command | Does |
| --- | --- |
| `plugins` | installed plugins |
| `add <plugin or block> [--dry-run] [--list] [--overwrite]` | install a plugin, or copy a registry block |
| `remove <plugin>` | remove a plugin and, after confirmation, its data |
| `generate` | write `.bieberkit/` and `packages/client` |
| `client:generate [--check]` | the typed client |
| `openapi [--out <file>]` | the OpenAPI document |
| `routes` | routes with their permissions |
| `mcp [--port <n>]` | MCP server for coding agents |
| `env:check`, `env:example [--write] [--check]` | environment variables |

## Common to every command

`--json` (machine output on stdout), `--cwd <dir>`, `--help`, `--version`.

Exit codes: `0` success, `1` failure, `2` wrong use, `3` a check found violations.

## In CI

```sh
pnpm install --frozen-lockfile
pnpm exec bieberkit generate
pnpm check
pnpm exec bieberkit client:generate --check
pnpm exec bieberkit env:example --check
pnpm test
pnpm build
```

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
