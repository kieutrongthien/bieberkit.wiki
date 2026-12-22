🌐 [Tiếng Việt](Ki%E1%BA%BFn-tr%C3%BAc)

## One codebase, four process roles

The same code and the same image run as different processes. The command of the container picks the role.

```mermaid
flowchart LR
  B[Browser and API clients] --> P[Reverse proxy]
  P --> W[web x N]
  W --> DB[(Database)]
  W --> V[(Valkey)]
  K[worker x M] --> DB
  K --> V
  S[scheduler x 1] --> V
  M[migrate, once per release] --> DB
  K --> E[Mail, storage, webhooks]
```

| Role | Does | How many |
| --- | --- | --- |
| `web` | serves the API, the admin and the sign in | as many as the traffic needs |
| `worker` | runs jobs and workflows, sends outbox events | as many as the queue needs |
| `scheduler` | starts scheduled jobs | **exactly one** |
| `migrate` | changes the database schema | once, before a release |

In development, `pnpm dev` runs web, worker and scheduler in one process.

## Layers

Packages only import downwards.

| Layer | Packages |
| --- | --- |
| Tools | `bieberkit` (CLI), `create-bieberkit`, `@bieberkit/mcp` |
| Product | admin, site kit, tokens, content, testing |
| Contracts | http, data, auth, queue, cache, storage, mail, search, log |
| Foundation | core (Node.js built-ins only) |

A driver library (Valkey client, S3 SDK, SMTP library) lives behind an adapter of a contract package. Your code talks to the contract, so you change a driver with an environment variable.

## Four ways to extend

| Unit | Is | Use it for |
| --- | --- | --- |
| **Module** | a folder of your project | your business areas |
| **Plugin** | an npm package with its own entities, routes, migrations and screens | features you reuse in several projects |
| **Block** | source code copied into your project (`bieberkit add <block>`) | a starting point you will change |
| **Recipe** | written instructions | things too specific to package |

## The path of a write

Understanding this path explains most of the rules.

```mermaid
sequenceDiagram
  participant C as Client
  participant R as Route
  participant S as Service
  participant D as Database
  participant O as Worker
  C->>R: POST (session or token)
  R->>R: tenant, permission, validation
  R->>S: call the service
  S->>D: begin, write rows, outbox record, audit entry, commit
  S-->>R: result
  R-->>C: response (only the fields of the schema)
  O->>D: read the outbox
  O->>O: run jobs, send mail, webhooks, signals
```

The rules that follow from it:

1. Only **services** open transactions.
2. **Nothing external happens inside a transaction**: no HTTP call, no queue push, no mail, no cache write. Write an outbox record; the worker acts after the commit.
3. The outbox delivers **at least once**, so jobs must give the same result when they run twice.
4. Errors are objects with a stable code, never strings.

Next: [Entities and data](Entities-and-data). Reference: [specification, sections 4 and 7](https://github.com/kieutrongthien/bieberkit/blob/main/docs/spec/SPEC.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
