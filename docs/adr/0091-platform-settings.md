# ADR-0091: Platform settings — a typed registry of business values staff edit, shipped empty

- Status: proposed
- Date: 2026-11-28
- Supersedes: none. Additive: [ADR-0045](0045-user-settings.md)'s per-account settings and [ADR-0004](0004-configuration-and-environment.md)'s environment configuration stand as decided, and §1 below says which values belong to each and which to this table.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1011 at `ce5499b5`, rewritten as if decided here. `proposed` at writing; accepted at the head of step 9, the step that builds it.

## Context

A product built on the starter soon has values that are the same on every instance, that the business chooses and that staff should change without a deploy: a retention window, a threshold a page warns at, a contact address shown to customers. The starter has nowhere to put one. Its settings tables are per-account display state, one row per principal with a foreign key to it ([ADR-0045](0045-user-settings.md)). Configuration is the environment, validated once at boot in `core/config` ([ADR-0004](0004-configuration-and-environment.md)). [ADR-0067](0067-organizations.md) §7 leaves per-organization settings to a record of their own. No record decides a platform-wide value that staff edit.

"Settings" also tends to collect three different kinds of value under one name: secrets, operational knobs and business choices. Each has a different home, and putting all three in one editable table makes a knob changeable to a value that takes the service down and puts a secret where audit data copies it.

The starter itself has no such value yet. The mechanism is worth having before its first key, so that the first product to need one adds a line rather than a design.

## Decision

### 1. Three kinds, one test

Asked in this order; the first question answered yes decides.

1. **Is disclosure the harm?** A secret. It lives in the environment through `core/config`, or in a table sealed under [ADR-0092](0092-data-encryption-at-rest.md).
2. **Can a wrong value stop the process or a dependency, or does an operator size it to a deployment?** An operational knob: a timeout, a lifetime, a budget. It is environment configuration, validated at boot and changed by a deploy.
3. **Is it a choice the business makes, the same on every instance, where every value its schema admits leaves the system working?** A business setting, and a row of `platform_settings`.

A value that passes the third question only because nobody can write a schema that bounds it is a knob.

### 2. The table

```
platform_settings              -- migration 0027_platform_settings
-----------------
key         text primary key   -- a key of the registry (§3)
value       jsonb not null     -- that key's schema, on the way in and on the way out
created_at, updated_at         -- timestamps()
```

The table is platform-owned: it has no organization column, carries no policy, is not in `TENANT_OWNED_TABLES`, and is readable inside any request's scope and any job's. The operations role ([ADR-0087](0087-read-only-operations-role.md)) has no grant on it. It joins the enumerations [ADR-0061](0061-database-roles-and-append-only-enforcement.md) §4's test holds. It holds one row per key staff have set, and nothing seeds it. There is no `updated_by` column: who changed a value is the audit event's fact (§5).

### 3. A registry of keys in contracts, shipped empty

```ts
// @repo/contracts, at the root
export type PlatformSettingDefinition = { readonly schema: z.ZodType; readonly default: unknown };
export type PlatformSettingsRegistry = Readonly<Record<string, PlatformSettingDefinition>>;

export const PLATFORM_SETTINGS = {
  // <key>: { schema: z.…, default: … },
} as const satisfies PlatformSettingsRegistry;

/** Every key with its effective value. */
export const platformSettingsResource = <R extends PlatformSettingsRegistry>(registry: R) => z.ZodType;
/** Strict over the registry's keys: every key optional, `null` resets one. */
export const updatePlatformSettingsBody = <R extends PlatformSettingsRegistry>(registry: R) => z.ZodType;
```

- **One declaration, three consumers** ([ADR-0023](0023-shared-contracts-package.md)): the API validates a write and types a read from it, and an admin page will build its form from it.
- **The registry ships empty.** The starter has no business setting, and a key invented to fill it would be a decision nobody took. The schemas are built from a registry passed in, so the API's module takes its registry as a dependency, `PLATFORM_SETTINGS` by default, and the integration tier proves the module over a test-only key it registers itself.
- **An unknown key cannot be written.** The body is strict over the registry's keys, so a key the registry does not hold is refused at the edge; over the empty registry every key is.
- **No row means the default**, ADR-0045's rule taken per key. A deploy that adds a key ships its default in code and needs no data migration, and resetting a key deletes its row. A contracts unit case parses every default with its own schema.
- **A deploy that narrows a key's schema, renames a key or removes one carries the data migration.** The value is `jsonb` behind the registry rather than a column per setting so that a key is a line, not a schema change ([ADR-0079](0079-parallel-lanes.md) §3).

### 4. The module, its routes and its reader

```
apps/api/src/modules/platform-settings/     -- ADR-0009's module shape, wired by wirePlatformSettings(deps)

GET   /api/v1/admin/platform/settings   authorize("admin", "manager") at the mount
PATCH /api/v1/admin/platform/settings   narrowed to authorize("admin") on the route
```

```ts
export const createPlatformSettingsService = <R extends PlatformSettingsRegistry>(deps: {
  readonly registry: R;
  readonly repository: PlatformSettingsRepository;
  readonly audit: Audit;
  readonly transaction: <T>(fn: (tx: DbExecutor) => Promise<T>) => Promise<T>;
}) => ({
  /** The request path's and the worker's reader. No `ctx`: it reads no tenant row. */
  get: <K extends keyof R & string>(key: K, tx?: DbExecutor): Promise<z.infer<R[K]["schema"]>> => …,
  read: (ctx: RequestContext): Promise<PlatformSettingsResource<R>> => …,
  update: (ctx: RequestContext, body: UpdatePlatformSettingsBody<R>): Promise<PlatformSettingsResource<R>> => …,
}) as const;
```

The role sits at the mount and narrows on the write ([ADR-0019](0019-authorization-guards.md)), and the router carries `no-store`. `PATCH` is a merge in one transaction: a key present replaces its value, `null` deletes its row, an absent key is untouched, and the answer is the resource after the write, every key at its effective value. `get` parses the stored value with the key's schema; a stored value the schema refuses is an internal error naming the key, never silently the default, because a default standing in for a value staff chose is a wrong value.

No admin page is added. An editor over an empty registry is a screen with no rows, so the page arrives with the first key, its policy a transcription of the two mounts ([ADR-0042](0042-client-side-authorization.md)).

### 5. Every write is audited

One `audit.record` per key changed, on the write's own transaction, under [ADR-0058](0058-append-only-audit-log.md)'s discipline: a change that cannot be audited does not happen. The actor comes from `ctx.principal`. The event's name lives with the service, and its data is the key, the previous value and the new one, `null` for a reset, which §1 makes safe to record.

### 6. A read goes through the repository, uncached

`get` is one primary-key read on the caller's executor, every time. With more than one instance a write reaches one process and nothing tells the others, so a cache bounded by a lifetime would make "staff changed it" true on some instances for some minutes. A cache waits for a measurement that asks for one, and is then a decision about staleness taken in a record.

### 7. What never goes in it

- An operational knob or a secret (§1).
- A reference to a row. A value in `jsonb` has no foreign key, so a choice among rows is a column on the table that holds them.
- A per-organization value, which is a column on a tenant-owned table under its policy (ADR-0067 §7).
- Per-account display state, which stays in ADR-0045's tables.

## Consequences

- The starter ships the table, the module, its routes, the spec and the Postman requests, and no key. `GET` answers an empty resource and `PATCH` refuses every key until a product adds one; the first key brings a registry line, its default and the admin page, and no migration.
- A value in `jsonb` has no database constraint; its schema is the only guard, applied in both directions. Each read on the request path is a query.
- An operational knob cannot be changed in admin: changing a lifetime is a deploy.

## Alternatives considered

- **Next to the per-account settings.** Those tables are keyed by a principal and hold display state by rule; a platform value has no principal.
- **A column per setting on a one-row table.** The database would type each value, and every setting would be a migration. ADR-0045 refused a key-value bag because nothing typed it; here the registry does, at the edge and on read.
- **Everything in the environment.** Staff could not change a business value without a deploy and a restart of every instance.
- **Everything in the table.** A timeout edited to zero would take the service down on every instance with no boot check, and a secret in `jsonb` would be readable by anything that reads the table and would land in audit data.
- **Shipping a sample key, or the admin editor now.** Either is a decision about a value the starter does not have; the test-only key proves the mechanism without one.
- **`PUT /:key` per setting.** The body's schema would depend on a path parameter, which `validate` takes no static schema for; the merge is ADR-0045's shape over one schema.
