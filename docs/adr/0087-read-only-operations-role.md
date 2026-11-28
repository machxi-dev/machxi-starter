# ADR-0087: A read-only operations role across tenants (supersedes ADR-0083, 0067 and 0061 in part — deltas)

- Status: proposed
- Date: 2026-11-28
- Supersedes: [ADR-0083](0083-row-level-security-without-widenings.md) §1 (delta: the owner is no longer the only reader of every tenant; each tenant-owned table carries one read policy addressed to a role, admitted by no setting), §2 (delta: a staff surface outside `/admin/organizations/:id` may read across tenants through that role, and a write it makes resolves the row's organization before placing it) and §4 (delta: the boot refusal is asked of a second connection and gains the reasons of §6 below); [ADR-0067](0067-organizations.md) §1 (delta: a tenant-owned table declares a bare `(column, id)` pair for each order a cross-tenant grid offers) and §5 (delta: a second sanctioned class of repository that takes no organization); [ADR-0061](0061-database-roles-and-append-only-enforcement.md) §1 (delta: a third role, its connection strings, and no default privilege for it). Every parent stands for everything not named here.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1007 at `ce5499b5` with its amendments folded in, rewritten as the starter's own: the role is required (the plan's decision A) and its grants open on the two tenant-owned tables the starter ships. `proposed` at writing; accepted at the head of step 4, the step that builds every section, where each parent's status line moves.

## Context

A product on this starter soon has staff screens over every organization's rows — a grid, an inbox, a queue — and background jobs ([ADR-0088](0088-background-jobs-and-the-worker.md)) that find work across tenants or look a row up by a reference that names no organization. The starter gives no such read. Under ADR-0083 a staff request that names no organization reads no tenant-owned row, no setting widens a policy, and §2 says a staff surface elsewhere "places the organization it names, as this guard does, or takes a record of its own. It never brings back a widening." This is that record.

ADR-0083 weighed a second role and declined it: staff would still see every tenant, and every deployment would gain a role to provision. The role decided here is narrower than the one declined. It reads and never writes, and named repositories hold it, not the staff segment. It is required rather than opt-in, so a project built on the starter provisions it from its first deployment instead of discovering it at its first cross-tenant screen.

Two facts of the code shape the decision. The boot refusal counts a role one `SET ROLE` away as held: it refuses a member of a bypassing role, and a connection whose running role is not its login. And there is no shared policy helper: each tenant-owned table declares its policies by hand, and the widening test refuses any policy that reads no admitting setting.

## Decision

### 1. One more role, with a login, a URL and a pool of its own

```
machxi_ops                       LOGIN; no superuser, no BYPASSRLS, member of no role, owner of nothing
DATABASE_URL_OPERATIONS          → the operations role (the API and the worker)
DATABASE_URL_TEST_OPERATIONS     → the operations role, test database (apps/api and packages/db)
DB_OPERATIONS_POOL_MAX           the pool's bound, 5 by default
DB_OPERATIONS_APPLICATION_NAME   the pool's application_name, machxi-operations by default
```

The role is created where ADR-0061 §1 creates roles: by the local init directory, CI's replay of it, and a deployment's provisioning. Its statements are a file of their own, `docker/local/postgres/init/02-operations-role.sql`, every one safe to run again; the two existing init files are not edited. `pnpm db:roles` (`scripts/db-roles.mjs`) applies that file through the superuser URL in `packages/db/.env.test`, as `pnpm db:lane` reads it, to a volume that already exists, and prints the role and each grant it added, read from the catalogs before and after — never a statement. The migration that grants refuses to run without the role. The name is a literal in the init file, the connection strings and the two migrations.

The API and the worker each open a second pool on that URL. All five variables are required or defaulted in every environment: neither process starts without `DATABASE_URL_OPERATIONS`. The schema refuses it equal to `DATABASE_URL`, and ADR-0083 §5 reaches it: a committed password, or none, is refused in production. The application role is never a member of the operations role and never switches to it, since a membership would put every tenant one `SET ROLE` from an injected statement on the application pool. The integration harness runs operations reads on the test operations role, so a missing grant is found by a machine.

### 2. `SELECT`, per table, by a helper

The role holds `USAGE` on the schema and `SELECT` on each tenant-owned table, nothing else, and **no default privilege**. Migration `0024_operations_role_grants` grants on `organization_memberships` and `organization_invitations`, then fails unless each grant took, the role holds nothing else on any relation or column of the schema, and no default privilege names it. **A tenant-owned table a later migration creates carries its own grant in that migration.** A platform table a read joins enters by grant in the step whose read first joins it, on `OPERATIONS_READABLE_PLATFORM_TABLES` beside `TENANT_OWNED_TABLES` in `@repo/db`'s test lists, which opens empty; one holding a credential enters by column grant, without the credential.

Migration `0025_operations_read_policies` adds the read policy to both tables. Every tenant-owned table declares its tenant policy and its read policy through one helper in `packages/db/src/schema/_shared.ts`, and states any further branch beside it:

```ts
export const operationsRole = pgRole("machxi_ops").existing();
export const tenantPolicies = (table: string) => [
  pgPolicy(`${table}_tenant`, { for: "all", using: byOrganization }),
  pgPolicy(`${table}_operations`, { for: "select", to: operationsRole, using: sql`true` }),
];
```

The literal `true` lets Postgres drop the branch before a subquery in another branch is checked against a table the role cannot read. The tests hold it: **declared** (every listed table carries the read policy, with a negative case); **not a widening** (the widening test's one exception is a `select` policy addressed to the operations role alone); **held** (the role's table privileges equal the tenant-owned list plus the readable list, so a hand grant or a missing one fails). The generator's tenant-owned template emits the helper.

### 3. It never writes, and an operations repository is what holds it

No write privilege and no write policy. An integration case attempts each write as the role and expects `42501`. The surface is typed to reads, so a write is a type error first:

```ts
// apps/api/src/core/db/operations.ts — not re-exported by core/db's barrel
export type OperationsExecutor = Pick<DbExecutor, "select"> & { readonly [operations]: true };
export const createOperationsDb: (deps) => { read: OperationsExecutor; ping; describeRole; close };
// apps/api/src/modules/<feature>/<feature>.operations.repository.ts — the only kind of file that takes `read`
```

An operations repository takes no organization (the delta on ADR-0067 §5), holds lists, queues and lookups, builds each query inside the method that runs it, and never holds the application pool or a transaction helper. **The executor and the lint rule that confines it land in the same commit**: the module is importable, for a type as for a value, only by `*.operations.repository.ts`, a module's wire file, the composition root and the two processes' entries (`main.ts`, and the worker's `core/jobs/worker.ts` of ADR-0088). At run time the executor refuses a call inside a request whose principal is not staff — anonymous, a customer, an impersonated session — as a defect: the generic `500`, logged at error with the principal, the impersonating actor and the route. A call outside any request, as the worker makes, is admitted. Its reads open no transaction; ADR-0078 §4's rule that a tenant repository never runs on the bare pool stands for the application pool.

### 4. A write resolves the organization, then places it

A write never crosses tenants. The route or job reads the row's organization through an operations repository, opens a transaction in that organization's scope on the application role, and **re-reads the row under that scope** before writing; a row not there is `404`. A job does this through ADR-0088's job scope. A staff record route outside `/admin/organizations/:id` does it through a guard that sets the field `placeRouteOrganization` sets, so no opener changes; a malformed id places nothing and passes on:

```ts
export const createResolveRouteOrganization: (deps: {
  organizationOf: (id: string) => Promise<string | undefined>; notFound: () => AppError; param?: string;
}) => RequestHandler;
```

The guard is written by the first such route; the starter mounts none.

### 5. Cross-tenant grids declare their own indexes

The delta on ADR-0067 §1: a tenant-owned table declares a bare `(column, id)` pair for each order or filter a cross-tenant grid offers, in the step that builds the grid, beside the tenant-led composite. `indexCoverage` checks an operations repository's claims without `scopedBy`.

### 6. The boot refusal covers the operations connection

Both processes probe the operations pool at boot in every environment. In production, `assertRoleBoundByRowLevelSecurity` is given both connections and refuses when the operations role fails any reason ADR-0083 §4 gives, is the application role or a member of it, holds any membership at all, or holds a privilege other than `SELECT` on a relation outside the system schemas — directly, through a role or through `PUBLIC`, on the relation or a column. The application role's refusal gains one reason: it is a member of the operations role, whatever the membership's options, so an application role that created the operations role through `CREATEROLE` is refused until that grant is revoked. [`docs/deploy.md`](../deploy.md) states the role, the refusals, and that both roles are provisioned from a role neither process connects as.

### 7. What this record does not open

No cross-tenant write; no use from the customer or public segment; no widening setting; no read of `audit_events` ([ADR-0058](0058-append-only-audit-log.md)'s no read surface stands); no audit row for a read — the request's log line and the pool's `application_name` name it.

## Consequences

- Staff grids and the worker read across tenants without the owner's connection and without a setting an injected statement could place. An injected statement on the application pool still reaches one organization. Staff see every tenant's rows again, for reading — the half of ADR-0083's declined alternative this record accepts.
- Every deployment provisions one more role and one more secret, and an existing local volume takes the role from `pnpm db:roles`. An environment file without the URL stops both processes at boot.
- A new tenant-owned table writes its grant in its migration; the helper brings the policy, the held-privileges test catches a missing grant.
- The role reads every column of a tenant-owned table, hashes included; a table that must keep a column from it says so in its own record.
- Each process holds a second pool, so cross-tenant reads do not compete with requests. A staff write costs one extra read, and a row moved in between is a `404`.

## Alternatives considered

- **`SET ROLE` from the application role.** Needs the membership §1 refuses.
- **The owner's connection in the API.** It writes and runs DDL; ADR-0061 keeps its URL out of the API.
- **A read-only role with `BYPASSRLS`, or default privileges.** Either reads every future table, credentials included; a policy and a grant per table are tested per table.
- **A read-only widening setting.** Settable by an injected statement; ADR-0083 §1 removed the last one.
- **Owner-rights views or `SECURITY DEFINER` functions.** ADR-0083 §4's schema test refuses both.
- **The role opt-in.** A project would meet the provisioning at its first cross-tenant screen, and every boot path would carry two shapes. Declined at scoping (decision A).
