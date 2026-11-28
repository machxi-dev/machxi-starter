# ADR-0088: Background jobs on Postgres and the worker (supersedes ADR-0059, 0078 and 0083 in part — deltas)

- Status: proposed
- Date: 2026-11-28
- Supersedes: [ADR-0059](0059-ci-containers-and-deployment.md) §6 as carried by [ADR-0073](0073-review-hardening.md) and [ADR-0078](0078-backend-closing-wave.md) (delta: the reference deployment gains a `worker` service, the API image with `dist/worker.js`, a second entry of the API's bundle, as its command); [ADR-0078](0078-backend-closing-wave.md) §4 and [ADR-0083](0083-row-level-security-without-widenings.md) §6 (delta: the composition root's opener places a job's scope on a transaction opened inside a job, and the request's otherwise). Every parent stands for everything not named here.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1006 at `ce5499b5` with its amendments folded in, rewritten as the starter's own: one runner, the configuration and the container's keys at the root, and the staff routes over failed jobs built with the queue. `proposed` at writing; accepted at the head of step 5, the step that builds §1–§4 and §6–§7, where each parent's status line moves; §5 is built at step 6.

## Context

A product needs work outside a request: a step that resumes after the API has answered, a poller, a nightly sync, retention. The starter has no runner. [ADR-0066](0066-infrastructure-seams.md) §4 names background jobs as a later tenant of its Redis seam and decides nothing; ADR-0078 §7 leaves the scheduler seam and the mail outbox on the ledger's D24 row and ships `prune`, a sleep loop, as a second long-lived command of the API image. Four facts shape the answer.

- **A transaction may run more than once.** The helper re-runs a deadlock victim, which is safe because nothing inside a transaction has an effect outside the database (ADR-0078 §3). An enqueue to Redis inside one fires for work that rolls back; one after commit is lost when the process dies between the two. A row on the caller's transaction has neither failure.
- **Tenant isolation is placed per transaction, from the request** (ADR-0083 §2). A transaction opened outside a request places nothing, and a system context carries no organization, so a job that acts for one has no way to say so.
- **The roster test decides what is tenant-owned**: a column declared `organizationId` or a foreign key to `organizations` demands a policy. A worker claims with nothing placed, so a tenant-owned queue could not be claimed.
- **An app cannot import an app, and the reference deployment is three images** (ADR-0059 §4, §6). A worker is the API's code under another command, as `migrate` and `prune` are.

## Decision

### 1. One `jobs` table, platform-owned — migration `0026_jobs`

```
jobs                                -- no policy; not in TENANT_OWNED_TABLES
  id                  uuid pk
  kind                text not null       -- a registry key (§3)
  payload             jsonb not null      -- identifiers only, as the kind's schema returned them
  for_organization_id uuid null           -- the organization it runs for; no foreign key (§2)
  actor_staff_id      uuid null → staff, on delete set null   -- who started it; both null when scheduled
  actor_user_id       uuid null → users
  dedupe_key          text null           -- unique per kind among pending rows
  state               job_state           -- pending | failed, from JOB_STATES in @repo/contracts
  run_after           timestamptz not null, no default; leased_until null when free
  attempts integer · last_error · failed_at · created_at · updated_at
  -- the claim reads a partial index on (run_after, id) over pending rows
```

It is the queue and the outbox at once, an ordinary migration under the hash runner (ADR-0078 §1), on the truncate list and the import ban beside the other tables. A payload never holds tenant content or a secret: the table carries no policy, so every transaction on the application role can read it. `running` is not a state but a lease that has not lapsed, so a crash leaves no state that lies; the lease column does not end `expires_at`, which would put it on the session prune's roster. `run_after` has no default because §4 compares against the application's clock, not the database's.

### 2. A job names its organization without the table becoming tenant-owned

`for_organization_id` has no foreign key, so the table matches neither half of the roster predicate. An integration case holds the reason, not the spelling: a claim on the application role with nothing placed returns a job that names an organization. No cascade reaches the table, and a soft-deleted organization's rows stay readable in its scope ([ADR-0067](0067-organizations.md) §3), so a handler that must not act for a deleted organization reads whether it is live.

### 3. The registry, and an enqueue that takes the caller's transaction

```ts
type JobDefinition<P> = {
  readonly kind: string; readonly scope: "organization" | "platform"; readonly payload: z.ZodType<P>;
  readonly handle: (ctx: RequestContext, job: ClaimedJob<P>) => Promise<void>; // ClaimedJob carries an AbortSignal
  readonly schedule?: (after: Date) => Date; readonly maxAttempts?: number; readonly leaseMs?: number;
};
const createJobRegistry: (definitions: readonly AnyJobDefinition[]) => JobRegistry;
const createJobs: (deps: { repository: JobsRepository; registry: JobRegistry }) => {
  enqueue: <P>(tx: DbExecutor, job: EnqueueInput<P>) => Promise<{ id: string; created: boolean }>;
}; // EnqueueInput: kind, payload, organizationId?, runAfter?, dedupeKey?, actor?: { kind: "staff" | "user"; id }
```

Functional, per [ADR-0009](0009-api-modular-layering.md): a module's `wire` returns its definitions, each `handle` closing over its services. The composition root builds `jobs` over a registry resolved when read, then the modules, then the registry from their definitions and the runner over it, exposed as the root keys `container.jobs`, `container.jobRegistry` and `container.jobRunner`. The registry refuses a duplicate or unnamed kind, non-positive attempts or lease, and a recurring kind that is organization-scoped or whose schema refuses `{}`. `ctx` is a system context ([ADR-0010](0010-request-context.md)); the actor is data, never a principal. `tx` is required, which makes the table an outbox: the job commits and rolls back with its work and is written once however often the transaction ran. A taken `dedupe_key` returns the pending row and `created: false`, whether or not it is leased. An unknown kind, a refused payload or a contradicted scope is an `internal()` error whose cause names the issue's path and code, never a value.

### 4. Claiming, the lease, retries and recurrence

A claim is one statement: a common table expression selects due pending rows of the registry's kinds whose lease is absent or lapsed, `FOR UPDATE SKIP LOCKED`, and the update stamps the lease (the kind's own `leaseMs`) and counts the attempt, at a time the runner passes in. No transaction stays open across a handler. Delivery is **at least once**, so every handler is idempotent; finishing is conditional on the claimed attempt. Success deletes the row. A throw clears the lease, records `last_error` (at most 500 characters: a statement's SQLSTATE or driver code, an `AppError`'s code, never a statement's message) and backs off from thirty seconds, doubling, capped at an hour; defaults are five attempts and a five-minute lease. Out of attempts the row is `failed` and stays, and so is a row claimed beyond its attempts, one whose payload its schema refuses, and one whose scope contradicts its kind. **Recurring work is a scheduled row, not a timer**: its dedupe key is its kind, `start` writes a missing row due when its schedule says, and the transaction that finishes an occurrence enqueues the next; a schedule that throws or answers no later time is put one backoff out and logged.

### 5. Staff see failed jobs

`modules/jobs/*` mounts a list of failed jobs, a requeue (pending, attempts reset) and a discard on the admin segment, `authorize("admin")` on all three, since a payload names identifiers across every organization; requeue and discard are audited ([ADR-0058](0058-append-only-audit-log.md)). A job that is not failed is `404` with `JOB_NOT_FOUND`, in the root error codes. The requests sit in the main Postman collection. No admin screen is decided here.

### 6. A job's scope is placed on its transactions

```ts
// apps/api/src/core/jobs/job-scope.ts
type JobScope = { readonly organizationId: string | null };
const runInJobScope: <T>(scope: JobScope, fn: () => Promise<T>) => Promise<T>;
const openInScope: (db: Db) => <T>(fn: (tx: DbExecutor) => Promise<T>) => Promise<T>;
```

The container hands `openInScope` to `createTransaction`: inside a job it calls `replaceTenantScope` with the job's organization alone, otherwise it is `openInRequestScope`. The scope lives in storage of its own; the request context's type is unchanged. `runInJobScope` refuses inside a request or another job, is absent from the barrel, and a unit case names any file but the runner that mentions it; `openInScope` refuses a request context found inside a job. ADR-0083 §6's twin holds: no work started in a job outlives it, and an integration case runs two jobs for two organizations concurrently through the root's memberships repository, each reading only its own rows, a platform job none.

### 7. One runner, the worker entry and the reference deployment

```ts
const createJobRunner: (deps: { repository; registry; logger; now?: () => Date }) => {
  runUntilIdle; start: (o: { pollIntervalMs; concurrency }) => void; stop: (deadlineMs: number) => Promise<void>;
};
```

The worker starts **one runner over every registered kind**. The API never starts it; the integration tier drives `runUntilIdle()` on `buildContainer({ db, … })`. `apps/api/src/worker.ts`, a second entry of the bundle with `dev:worker` beside `dev`, turns a signal into an `AbortSignal` for `runWorker` (`core/jobs/worker.ts`). It repeats `main.ts`'s boot through the same functions — configuration, the database, the probe, the production role refusal, and the operations pool of [ADR-0087](0087-read-only-operations-role.md) with its probe and refusal — and opens no port, no Redis and no hasher warm-up. A claim takes as many jobs as slots are free. On stop it claims nothing more and aborts the handlers; one that throws after the abort is given back with its attempt uncounted, one still running at the deadline keeps its lease, and the pool then has five seconds to close. `JOBS_CONCURRENCY` (4), `JOBS_POLL_INTERVAL_MS` (1000) and `JOBS_SHUTDOWN_DEADLINE_MS` (10000) are in `envSchema`: whole numbers above zero, the two waits an hour at most. The reference compose's `worker` runs `node dist/worker.js` on the application and operations URLs, after `migrate`, `restart: unless-stopped`, with the limits and log anchor every service states, the image's health check disabled as `prune`'s is, no `container_name`, and a `stop_grace_period` above the deadline and the pool's wait; it may run as more than one replica.

### 8. What stays out

Redis is not required: the runner polls, and `LISTEN`/`NOTIFY` is out because a transaction-mode pooler does not carry it. `prune` and mail sent after commit stand. The starter registers no kind.

## Consequences

- Work and the job that follows it commit together, and a deadlock retry enqueues once. Every handler pays for idempotency, and one that calls out records what it attempted first. A job starts within a poll interval of `run_after`.
- The worker loads the API's whole configuration, so its service states variables only a listener reads: one schema, one set of refusals. The dev stack gains a process, which is the operator's to run.
- `@repo/db`'s schema integration suite lists `jobs` and `job_state`; the container's surface test names the three keys.
- **D24's remainder is scoped over this runner.** The scheduler seam is a recurring kind and the mail outbox is an enqueue on the caller's transaction drained by a kind; `prune` may become one. Its scoping reads this record first.

## Alternatives considered

- **BullMQ on Redis.** The two failures of §Context, and Redis required everywhere. **A queue library with its own schema** needs DDL the application role lacks and sits outside the runner and the roster tests.
- **An `apps/worker`.** It could not import the API's modules, and it is a fourth image.
- **A tenant-owned jobs table.** Unclaimable without a widening ADR-0083 §1 refuses; claiming as the owner puts a long-lived process on the connection that drops tables. **The organization inside `payload` only** is untyped and unindexed.
- **The row lock held while the handler runs.** A transaction open across an outside call, which the idle-in-transaction timeout ends.
- **A second transaction helper for handlers.** A service run by both processes holds one helper, so the scope follows where it runs.
- **A runner per group of kinds, each with its own concurrency.** A split by workload is the product's; a kind that needs one says so in its own record.
