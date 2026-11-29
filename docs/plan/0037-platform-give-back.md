# D37 — The platform give-back, and Slipway

- Status: **opened 2026-11-29** on `lane/D37`, alone, as one pull request (ledger §How D37 opened); **scoped in full 2026-11-28 by `/scope`**, from machxi-ship's give-back inventory and on the operator's decisions of the same day (ledger §How D37 was scoped). The starter's last lane on its own process skills, and the first one shipped with `/slipway:ship`.
- Records: [ADR-0085](../adr/0085-lf-checkout-and-scripts-that-run-on-windows.md), [ADR-0086](../adr/0086-streamed-responses.md), [ADR-0087](../adr/0087-read-only-operations-role.md), [ADR-0088](../adr/0088-background-jobs-and-the-worker.md), [ADR-0089](../adr/0089-object-storage-and-file-transfer.md), [ADR-0090](../adr/0090-rate-limiting-per-organization.md), [ADR-0091](../adr/0091-platform-settings.md), [ADR-0092](../adr/0092-data-encryption-at-rest.md), [ADR-0093](../adr/0093-money.md), [ADR-0094](../adr/0094-record-tabs-stacked-cells-and-schema-forms.md) and [ADR-0095](../adr/0095-the-starter-is-copied-not-forked.md), each written `proposed` at scoping and accepted at the head of its step; the process record that `slipway init` writes takes 0096 at step 15. The parents these records supersede in part: [ADR-0012](../adr/0012-response-envelope.md), [ADR-0020](../adr/0020-security-baseline.md), [ADR-0033](../adr/0033-browser-api-client-and-session.md), [ADR-0051](../adr/0051-platform-extraction.md), [ADR-0059](../adr/0059-ci-containers-and-deployment.md), [ADR-0061](../adr/0061-database-roles-and-append-only-enforcement.md), [ADR-0067](../adr/0067-organizations.md), [ADR-0073](../adr/0073-review-hardening.md), [ADR-0078](../adr/0078-backend-closing-wave.md), [ADR-0083](../adr/0083-row-level-security-without-widenings.md), [ADR-0065](../adr/0065-starter-lifecycle.md), [ADR-0082](../adr/0082-lanes-on-one-machine-and-one-main.md) and [ADR-0084](../adr/0084-fork-readiness.md). The process chain that the process record supersedes whole at step 15: [ADR-0025](../adr/0025-deliverables.md), [ADR-0050](../adr/0050-adr-lifecycle-and-verification.md), [ADR-0068](../adr/0068-behaviour-specs-and-plan-notes.md) and [ADR-0079](../adr/0079-parallel-lanes.md), with 0065, 0082 and 0084. Amends none. **Adds four migrations, `0024`–`0027`.**
- Schema: yes
- Tier: schema (migrations `0024`–`0027`, the operations role, the worker and the storage server in the gate)
- Source: `mowkdev/machxi-ship` at `ce5499b5` (tag `machxi-ship-D47`), read with `git -C ../machxi-ship show ce5499b5:<path>` and `git diff 93dead45..ce5499b5 -- <path>`; the inventory is the session notes' copy of `starter-sync-inventory.md`. That checkout is read-only here: never edit, check out, stash or switch it.
- Ledger: [`docs/plan/README.md`](README.md)
- Notes: [`0037-platform-give-back.notes.md`](0037-platform-give-back.notes.md)

## Goal

The generic platform that machxi-ship built as a fork comes back to the starter as the starter's own: fixes and bumps, LF and Windows tooling, streamed responses, a read-only operations role, background jobs and a worker, object storage, per-organization rate limiting, platform settings, sealed secrets, money, and three UI pieces. Each piece is written as if it had been designed here, with no fork namespace, domain noun or fork record number. Then the starter stops being a fork base: it is copied, not merged from, and its process moves to the Slipway plugin. This lane is the first that `/slipway:ship` ships.

## Constraints

- **Hunks, never whole files.** machxi-ship's bootstrap rename `78763fa0` (`machxi` → `machxiship`) rewrote cookie names, `DEFAULT_APP_ID`, `Symbol.for("…appError")`, fixtures, workflows and docker. A diff that contains `machxiship` anywhere is wrong (`git grep machxiship` finds nothing on every step).
- **The fork namespaces are lifted into the starter's own lists.** `config.fork.*` becomes the root config, `@repo/contracts/fork` becomes the root contracts, `container.fork.*` becomes a root key, and `FORK_*` spreads become entries in the list they spread into. No `fork/` folder, `(fork)` group or `FORK_` name is created (decision D).
- **Migrations are renumbered from `0024`, and their snapshots are regenerated.** The operations grants are `0024`, the operations read policies `0025`, jobs `0026` and platform settings `0027`. Each `meta/*_snapshot.json` is produced by drizzle-kit from the generic schema, never copied (the fork's snapshots hold the domain tables). The journal's `when` values stay monotonic. The migrations run by hash (ADR-0078 §1), so a committed migration is never edited.
- **Domain stays behind.** No carrier, quote, shipment, tracking, rate-sheet or connection word reaches code, tests, fixtures or comments. Of machxi-ship's error codes only `JOB_NOT_FOUND` and `UPLOAD_INVALID` come, into the root `ERROR_CODES`.
- **Required or opt-in config (decision A).** `DATABASE_URL_OPERATIONS` and `DATABASE_URL_TEST_OPERATIONS` are required, with a boot refusal. `STORAGE_*` and `DATA_ENCRYPTION_KEYS` are optional. Boot refuses when a module that needs one of them is wired without it, and the starter wires none. Each new variable gets an entry in its record, `.env.example`, `docker/prod/.env.example`, `turbo.json` `env` and the committed-value refusals (ADR-0004 as carried).
- **No door line without a consumer (decision C; the per-app door rule of ADR-0051 as carried by 0077 §3).** Platform settings, sealed secrets, money and the UI pieces arrive as modules and packages with their tests. No SPA `shared/` door, route or nav entry is added for them.
- **The envelope and error shape do not change.** A stream's events carry the envelope's existing shapes (ADR-0086, a delta on ADR-0012). Nothing is added to `@repo/contracts`' runtime dependencies.
- **The operator's dev stack is never started, stopped or restarted.** A step that adds a compose service, a role or an env var writes the files. The operator brings the stack up, and the notes say what they owe.
- Each step is one commit that ends green on `pnpm step:check`. The whole gate runs once, at ship (ADR-0082). `--force` is never passed.

## Decisions taken at scoping (operator, 2026-11-28)

- **A. The operations role is required; storage and data-encryption keys are opt-in**, refused at boot only when a module that needs them is wired. Declined: everything opt-in, or everything required as in the fork.
- **B. The rate-limit give-back is taken, under its own record** (ADR-0090). A request that the organization limiter admitted gets its per-IP count back, a deliberate loosening of ADR-0020's backstop, and the record says so. `withSafeGiveBack` comes with it. Declined: the limiter without the give-back, and leaving bundle 6 out.
- **C. The platform pieces with no caller (bundles 7–10) are ported without doors.** Declined: leaving sealed secrets and money out, and porting platform settings alone.
- **D. The fork-seam model is not adopted.** None of machxi-ship's `FORK_*` spread edits to the shell, navigation, i18n, eslint or vitest are ported.
- **E. Slipway now, in this lane's last steps**, pinned to v0.3.0, following Slipway's own brownfield path (its design §13.5). The platform steps are built with the starter's `/step`, and the lane ships with `/slipway:ship`. Declined: adopting first and building with `/slipway:build`, and a deliverable of its own.
- **The fork lifecycle is retired** (ADR-0095). `docs/forking.md`, `docs/upstreaming.md`, the scripted bootstrap, the rehearsal, the merge-attributes test, `/bootstrap` and `merge=ours` all go. A project made from the starter is a plain copy. Declined: keeping the guides and swapping the reset for `slipway init`, and leaving them to break.

`/scope` also made the following calls, and the operator may overturn any of them before its step:

- **The Redis give-back hazard is real in the starter and is fixed at step 1.** The starter's lockfile resolves express-rate-limit 8.7.0, whose `decrementKey` has no catch. With ioredis's `enableOfflineQueue: false`, a decrement made after Redis drops is an unhandled rejection that ends the process, through the refresh limiter (`skipSuccessfulRequests`) and the email-change mailbox limiter (`skipFailedRequests`). Version 8.7.5 catches the rejection and logs it. machxi-ship resolves 8.7.5 and is not exposed.
- **No `staffOnlyPolicies`, `core/outbound-http` or customer grid door.** Each serves only a domain caller (the inventory's "only with a consumer" list).
- **Background jobs run on one runner.** machxi-ship's second runner for its tracking kinds is a domain split.
- **The browser upload flow goes into `@repo/api-client`** beside `stream.ts`, as a package with its tests, not as machxi-ship's admin `shared/upload/` door (decision C).
- **Platform settings ship their API without the admin editor.** An editor over an empty registry is a screen with no rows, so it waits for the first key.
- **`scripts/rename.mjs` and `docs/rebranding.md` stay.** A plain copy still renames itself; only the merge-from machinery goes.
- **New rule lines follow today's generator** until step 14. Each accepted record's lines go into `scripts/rules-digest.mjs`. Step 14 moves every line into its record's `## Rules` section.

## Steps

Each step: read the last push's run, implement, `pnpm step:check` green, one bounded review in a fresh context, one commit pushed to the lane's pull request (ADR-0082 §1–§2). ADRs listed are what the builder reads first, beside machxi-ship's source for the bundle. A step that accepts a record does so at its head: the record's index row moves to `accepted`, its topic-table row is written, and each parent's status line names it.

- [ ] **1. Fixes and bumps (bundle 0).**
  - `packages/account`'s profile form resets with `{ keepDirtyValues: false }`.
  - `packages/crypto`'s password test reads the PHC parameters by name.
  - Bump express 5.3.0, express-rate-limit `^8.7.5`, coverage-v8, nginx 1.31, Mailpit 1.34, pnpm 12.21.0 and the action pins to machxi-ship's versions.
  - Re-measure the size budgets on this tree. machxi-ship's ceilings are not copied.

  **ADRs:** 0073 §7 as carried, 0062 (budgets), 0020 and 0066 §4 (the store).
  **Done when:** `packages/account`'s profile-form test case "a saved field is not dirty after the save" green; `packages/crypto`'s password test green; `apps/api/src/core/middleware/__tests__/rate-limit.test.ts` case "a give-back the store rejects is logged and leaves the process up" green; `pnpm size` green under the re-measured `size-budget.json`; `pnpm step:check` green.

- [ ] **2. Accept ADR-0085; LF and Windows (bundle 1).** `.gitattributes` gains `* text=auto eol=lf`, and the tree is renormalised in this commit. Port `scripts/portable.mjs` and its test. Port `scripts/with-lock.mjs`'s timeout through the environment (`MACHXI_LOCK_TIMEOUT`, the starter's own prefix) and its detached guard that releases on kill; machxi-ship's ADR-1012 does not cover these, so the builder reads the script at `ce5499b5`. `scripts/step-check.mjs` takes `portable.mjs`'s hunks too, since it carries the same two Windows defects (`shell` on win32, `path.relative` names). The LF hygiene case, which reads `git ls-files --eol` and also fails a text file that no `eol=lf` attribute reaches, moves into `scripts/portable.test.mjs`, since `docs-hygiene` leaves at step 15.
      **ADRs:** 0085, 0082 §2 (the lock).
      **Done when:** `scripts/portable.test.mjs` green with machxi-ship's cases, plus "every tracked text file is checked out with LF"; `scripts/with-lock.test.mjs` cases "a wait is bounded by the caller's own limit and says so" and "a command stopped from outside takes its children with it and releases the lock" green; `pnpm step:check` green.
- [ ] **3. Accept ADR-0086; streamed responses (bundle 2).**
  - API: `core/http/stream.ts`, `app.ts`'s `failStream`, `server.ts`'s `beforeDrain`, and `error-handler.ts` split into `createFailureResolver` with its behaviour kept.
  - The `noRawStream` lint, and the contracts' `stream.ts` at the root.
  - `@repo/api-client`: `stream.ts`, `stream-frames.ts`, `client.ts`'s `streams`, and the shared helpers exported from `transport.ts`. `@repo/app-kit`: `testing/stream.ts`.
  - `HTTP_STREAM_*` in `envSchema`. `docs/specs/streamed-responses.md`, with the neutral `partsStream` fixture and no quote example.

  **ADRs:** 0086, 0012, 0013, 0033 as carried by 0051.
  **Done when:** `apps/api/test/streams.int.test.ts` green with machxi-ship's cases, among them "a failure after the opening is an error event carrying the error envelope, and the status stays 200" and "the client leaving aborts the handle's signal"; `@repo/api-client`'s stream tests green; `envelope-and-errors.md` and `streamed-responses.md` scenarios name their tests (`pnpm docs:check`); `pnpm step:check` green.

- [ ] **4. Accept ADR-0087; the read-only operations role (bundle 3), its security pieces together.**
  - `core/db/operations.ts`, the select-only typed executor, with the lint rule that confines it in the same commit.
  - `role-check.ts`'s boot refusals: an application role inside the operations role, including through `CREATEROLE`, and an operations role holding more than `SELECT`.
  - The second pool in `main.ts`, `docker/local/postgres/init/02-operations-role.sql`, and `scripts/db-roles.mjs`.
  - `db-lane.mjs`'s operations-role parts, `tenantPolicies()` into `schema/_shared`, and the generator's `tenantPolicies` hint.
  - Migrations `0024_operations_role_grants` and `0025_operations_read_policies`, covering `organization_memberships` and `organization_invitations` only. The role is `machxi_ops`.
  - `DATABASE_URL_OPERATIONS`, `DATABASE_URL_TEST_OPERATIONS` and `DB_OPERATIONS_*` are required.

  **ADRs:** 0087, 0083 §1, §2 and §4, 0067 §1 and §5, 0061 §1, 0078 §1.
  **Done when:** `apps/api/test/operations.int.test.ts` and `apps/api/test/database-role.int.test.ts` green, among them a case asserting that the role's grants equal the tenant-owned tables; a lint case refusing an import of the executor outside its sanctioned paths; `pnpm --filter @repo/db exec drizzle-kit check` clean; `pnpm step:check` green. The notes name `pnpm db:roles` on the operator's volume as owed.

- [ ] **5. Accept ADR-0088; background jobs and the worker (bundle 4, first half).**
  - `core/jobs/*` (the registry, enqueue, the leased runner and `openInScope`), on one runner.
  - `src/worker.ts` as a second entry of the API bundle, and `dev:worker`.
  - Migration `0026_jobs`, and `JOB_STATES` and `timestampSchema` into the root contracts.
  - `JOBS_*` in `envSchema`, and the reference deployment's `worker` service.
  - `docs/specs/background-jobs.md`, with no `reference.*` or `shipments.*` kind.

  **ADRs:** 0088, 0059 §6, 0078 §4, 0083 §6, 0087.
  **Done when:** `apps/api/src/core/jobs/__tests__/{registry,runner,job-scope,worker}.test.ts` and `apps/api/test/jobs.int.test.ts` green; `background-jobs.md`'s scenarios name their tests; `scripts/images.test.mjs` case "the reference compose runs the worker from the API image" green; `pnpm step:check` green.

- [ ] **6. The staff routes over failed jobs (bundle 4, second half).** `modules/jobs/*` holds list, requeue and discard, admin only and audited. `JOB_NOT_FOUND` joins the root error codes. The Postman requests sit in the main collection. The starter registers no kind, so the tests register a test-only kind, as step 9 does for a settings key.
      **ADRs:** 0088, 0009, 0019, 0058.
      **Done when:** `apps/api/test/jobs-admin.int.test.ts` cases "only an admin lists the failed jobs", "a requeue makes a failed job pending with its attempts reset, and is audited", "a discard removes a failed job, and is audited" and "a job that is not failed is not found" green; `pnpm test:postman`'s collection lints (`scripts/postman.mjs`); `pnpm step:check` green.
- [ ] **7. Accept ADR-0089; object storage and file transfer (bundle 5).**
  - `core/storage/*`: the S3 port, the AWS adapter, the in-memory fake, the key builders, presigned upload, commit and the short-lived download. The key examples are neutral.
  - `STORAGE_*`, optional, with a boot refusal when a module needing storage is wired without it.
  - SeaweedFS in `docker/local/storage/*` and the compose service, the gate's storage step, and the storage origin in both images' CSP.
  - The browser's issue → `PUT` → commit flow in `@repo/api-client`. `FileDownload`, `UploadIssue` and `UPLOAD_INVALID` go into the root contracts.
  - `docs/specs/file-transfer.md`.

  **ADRs:** 0089, 0073 §9 as carried by 0074 (the images' CSP; 0073's status line names 0089), 0059, 0004 as carried. The adapter's integration file needs the storage service in every `pnpm test`, even though storage is optional at boot.
  **Done when:** `apps/api/test/object-storage.int.test.ts` green against SeaweedFS in `gate.yml`, among its cases "an upload issued, written by a browser's request and committed is at its final key and gone from pending"; the fake passes the same port-contract suite as the adapter; `@repo/api-client`'s upload test green; a config case "storage unset boots, and a wired storage module without it is refused"; `pnpm step:check` green. The notes name the operator's stack restart with the storage service as owed.

- [ ] **8. Accept ADR-0090; per-organization rate limiting (bundle 6).** Port the organization-keyed limiter composed into `requireMembership` through the container's `followedBy` guard, `rate-limit.ts` and `rate-limiters.ts`'s hunks, and `withSafeGiveBack` on the global limiter, and on the refresh and email-change mailbox limiters too, since they also give counts back (`/scope`'s call; the `^8.7.5` floor alone already covers them). Add `RATE_LIMIT_ORGANIZATION_*` to the root config and write `docs/specs/organization-rate-limit.md`. machxi-ship's carrier-login limiter stays there.
      **ADRs:** 0090, 0020, 0066 §4, 0069, 0011.
      **Done when:** `apps/api/test/organization-rate-limit.int.test.ts` green with machxi-ship's cases, among them "a request the organization's limiter refuses keeps its address count, and the address is then refused at the door" and "an admitted request holds its address count until its response finishes"; `organization-rate-limit.md`'s scenarios name them; `pnpm step:check` green.
- [ ] **9. Accept ADR-0091; platform settings (bundle 7).** `modules/platform-settings/*` holds the typed registry (shipped empty), the audited update, and the effective value and reset. Migration `0027_platform_settings`, the contracts, the spec and the Postman requests come with it. A test-only key proves the registry.
      **ADRs:** 0091, 0009, 0058, 0045 (the user-settings precedent).
      **Done when:** `apps/api/test/platform-settings.int.test.ts` green over a registered test key; `platform-settings.md`'s scenarios name their tests; `pnpm step:check` green.
- [ ] **10. Accept ADR-0092; sealed secrets (bundle 8).** Port `packages/sealed/**` (AEAD under a key ring, on `node:crypto` only) without its fork eslint config. `DATA_ENCRYPTION_KEYS` is optional and refused at production boot when it holds a committed value. A guard names where the sealer may be imported, and names nothing yet. machxi-ship's guard was a script test over every way of naming the sealer (`sealerNamedOutsideItsHolders`), which is wider than a lint rule over imports, so the builder ports that test. Reviewer: `security-reviewer`.
      **ADRs:** 0092, 0004 as carried, 0078 §2 (committed values), 0005 (redaction).
      **Done when:** `packages/sealed`'s `sealer`, `keys`, `hint` and `manifest` tests green; the guard's case "the sealer is named nowhere outside its holders" green; a config case "a committed data-encryption key is refused in production"; `pnpm step:check` green.
- [ ] **11. Accept ADR-0093; money (bundle 9).** Port the contracts' `money.ts` at the root (minor units, the currency table, basis points and rounding), `schema/_money.ts`, and the no-arithmetic lint. Only `packages/config-eslint/api.js` sets `no-restricted-syntax` today, so the base config sets it too, to reach the packages and SPAs. The exchange-rate schema and `convertMoney` come with the module. `PRICE_CURRENCY` and `priceSchema` stay behind as a project's own choice. Neither SPA's `shared/lib/money.ts` is ported.
      **ADRs:** 0093, 0023.
      **Done when:** the money contract tests green; a lint case refusing `+` on a money value; `pnpm step:check` green.
- [ ] **12. Accept ADR-0094; the UI pieces (bundle 10).**
  - `@repo/ui`'s `tabs` primitive, with the CLI's `cn` import corrected, and the `RecordTabs` composition.
  - The `stacked` cell renderer in `@repo/grid`'s `cells`, and its key in `@repo/resource`'s `CellRendererKey`.
  - [ADR-0051](../adr/0051-platform-extraction.md)'s status line names 0094 for the ninth platform package.
  - `@repo/schema-form`: a generic sealed-fields type in place of machxi-ship's `SealedFields`, a neutral fixture schema in place of `shipped-schemas.json`, and rewritten doc comments.

  **ADRs:** 0094, 0047 as carried, 0051 as carried by 0062 and 0077 (§3, the doors).
  **Done when:** `packages/ui/src/__tests__/record-tabs.test.tsx` green; `@repo/grid`'s cells test case for `stacked` green; `packages/schema-form` cases "a secret field is never filled and shows its hint", "an enum is a choice and an optional field may be left empty", "a server error's path lands on its field" and "a caller's label and hint replace the schema's" green over the neutral fixture; `pnpm step:check` green.

- [ ] **13. Accept ADR-0095; the fork lifecycle retired.**
  - Delete `docs/forking.md`, `docs/upstreaming.md`, `scripts/bootstrap.mjs` and its test, `scripts/fork-rehearsal.test.mjs`, `scripts/merge-attributes.test.mjs` and `.claude/skills/bootstrap/`.
  - `.gitattributes` loses `merge=ours` and keeps `union` on the notes and the changelog.
  - `package.json` and `turbo.json` lose `bootstrap` and `test:fork`.
  - `CLAUDE.md` loses "merged from afterwards" and the fork-supersedes rule, and the README its fork paragraphs.
  - The frozen records' links to the two deleted guides are allowed by name in `docs:check`, as history. `CLAUDE.md`'s and the README's links go.
  - The status lines of 0065, 0082 (§4's starter merge) and 0084 name 0095.

  **ADRs:** 0095, 0065, 0082 §4, 0084; machxi-ship's ADR-1050 for what its own closing removed.
  **Done when:** the deleted files are absent; `git grep -e forking.md -e upstreaming.md -e test:fork -e 'merge=ours'` finds them in no tracked file but the records, the ledger and the plans; `pnpm docs:check`'s link check green, with each allowed record link named; `pnpm docs:check`, `pnpm test:scripts` and `pnpm step:check` green.

- [ ] **14. Slipway installed; rule lines into their records (Slipway design §13.5 steps 1–4).**
  - The two install commands, pinned to v0.3.0 in `.claude/settings.json`.
  - `slipway.config.json` with today's commands verbatim: check `pnpm check`, step-check `pnpm step:check`, the gate's line from `CLAUDE.md` §Commands, forge `github`, tag prefix `starter`, and `db-lane.mjs` as `lane.setup`.
  - Every line of `scripts/rules-digest.mjs` moves into its record's `## Rules` section, the words unchanged.
  - `slipway digest` writes `docs/rules/` and its loaders, which replace the hand-kept digests.

  **ADRs:** Slipway's `docs/design.md` §5.2 and §13.5 at v0.3.0; 0050 as carried.
  **Done when:** `slipway run check` and `slipway run step-check` pass the same as `pnpm check` and `pnpm step:check`; a word-tie check recorded in the notes shows that the rule lines' words before the move equal the words after; `slipway digest --check` and `slipway docs-check` clean; `pnpm step:check` green.

- [ ] **15. Slipway's ledger and process record; the old process goes (§13.5 steps 5–7).**
  - `/slipway:init --brownfield` splits this ledger into `README.md`, `SHIPPED.md` and `ROADMAP.md` and writes the process record as ADR-0096, which supersedes 0025, 0050, 0065, 0068, 0079, 0082 and 0084 whole, as they stand when the step starts.
  - Delete `.claude/skills/{scope,step,steps,ship,new-adr}`, the five agents that Slipway ships under the same names, `scripts/docs-hygiene.mjs`, `scripts/rules-digest.mjs`, `scripts/lanes.mjs` and their tests.
  - `.claude/README.md` shrinks to what is this repository's.
  - `CLAUDE.md`'s process lines name the `/slipway:*` commands.

  **ADRs:** 0096 and Slipway's §5.1, §12 and §13.5.
  **Done when:** `slipway docs-check` and `slipway ledger generate --check` clean; the deleted files are absent; `/slipway:scope`'s and `/slipway:build`'s preconditions hold on the tree, run once as `slipway lane` and recorded in the notes; `pnpm test:scripts` and `pnpm step:check` green.

## Definition of done

Run by `/slipway:ship` on the lane's head with `main` merged in, the first ship by the plugin (§13.5 step 8).

1. The gate green by `gate.yml` on the pull request's head, and on the machine once under the lock: `pnpm lint && pnpm check-types && pnpm test && pnpm size && pnpm format:check`.
2. `slipway digest --check`, `slipway docs-check` and `slipway ledger generate --check` write nothing; `git grep -i machxiship` and `git grep -E 'FORK_|config\.fork|contracts/fork|container\.fork'` find nothing.
3. `e2e.yml` dispatched on the lane's head, both apps green.
4. **Pending the operator, named:**
   - the dev stack restarted with the operations role (`pnpm db:roles`), the storage service and the new env vars;
   - `pnpm test:postman` against that stack for the jobs and platform-settings requests;
   - the tag `starter-D37` on `origin`.
5. A clean tree.

## Not in D37

- **Only with a consumer:** the customer grid door with its density reader, `table` chunk and grid-chunk test; `useRecordTab`; `features/organization-filter`; the customer drawer's Home-only `exact` match; `shared/lib/clock.ts`; the customer `Dialog` and `Switch` door lines; `core/outbound-http/*`; the admin upload slice; the platform-settings editor; both SPAs' `shared/lib/money.ts`; `staffOnlyPolicies`; the route-organization guard of ADR-0087 §4 (`createResolveRouteOrganization`), written by the first staff route that reads across tenants; the storage port's server-side `get`.
- **Never:** machxi-ship's domain records, migrations `0027`–`0042` and `0044`–`0060` in its numbering, `packages/carriers`, `packages/carrier-catalogue`, Leaflet and the domain error codes; the fork mechanics (ADR-1001, 1002, 1026 and 1050 as records, the seams, `scripts/fork/`, the fork generator); the brand rename.
- **D24's remainder** (the scheduler seam and the mail outbox) stays `planned`. Its scoping reads ADR-0088's runner first, since a scheduled drain is a job kind there.
- **The memory store's long windows.** ADR-0090 caps the organization window at 24h because the memory store's reset timer misfires past about 24.8 days (2³¹ ms). The starter's `RATE_LIMIT_PASSWORD_RESET_WINDOW` and `RATE_LIMIT_PRINCIPAL_HASH_WINDOW` accept up to 365d and carry the same hazard. That is a fix of its own, outside this lane.
- **The re-seal job** (machxi-ship's ADR-1003 §6) was never built. It would be a job kind under ADR-0088 with a caller of ADR-0092.
