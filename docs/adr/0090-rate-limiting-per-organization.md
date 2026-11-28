# ADR-0090: Rate limiting per organization (supersedes ADR-0020 in part — delta)

- Status: proposed
- Date: 2026-11-28
- Supersedes (at the step that builds it): [ADR-0020](0020-security-baseline.md) §Decision, the rate-limiting row, as carried by [ADR-0059](0059-ci-containers-and-deployment.md), [ADR-0066](0066-infrastructure-seams.md), [ADR-0069](0069-development-rate-limit-profile.md) and [ADR-0073](0073-review-hardening.md) (delta: one more limiter category, keyed on the organization a membership resolved, and the global limiter gives an address its count back for a request that category admitted — a deliberate loosening of the per-address backstop for authenticated tenant traffic; the global maximum, its window and key, every other limiter, the store, the development profile and the key's fallback stand). Every parent stands for everything not named here.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1010 at `ce5499b5`, rewritten as if decided here. `proposed` at writing; accepted at the head of step 8, the step that builds it, where ADR-0020 moves to `superseded by` for the rate-limiting row.

## Context

[ADR-0020](0020-security-baseline.md) puts one global budget on `/api`, keyed on the client address: 300 requests per fifteen minutes by default, and more in the committed development profile ([ADR-0069](0069-development-rate-limit-profile.md)). It is a backstop against one client hammering any endpoint, and it assumes an address is roughly a person.

A tenant breaks that assumption in normal use. The members of one organization work from one office egress, or one integration drives the organization's routes, and the window is spent; the refusal then lands on every colleague and on every other tenant behind that address. Raising the global maximum would loosen the one aggregate bound an unauthenticated address has (ADR-0069 §4) for the benefit of traffic that is authenticated.

The code decides where the fix can go. `routes/index.ts` mounts the global limiter on `/api/v1` above the segment routers, so it counts before `authenticate` and `requireMembership` ([ADR-0067](0067-organizations.md) §4), when the organization is not known. It cannot skip organization paths either: a path is what the caller typed, and skipping `/user/orgs/:orgId/…` at the door would leave token verification and the membership read with no budget for anybody who can type a uuid.

Both halves of an answer are already here. A limiter keyed on something a guard resolves mounts after that guard, [ADR-0057](0057-impersonation-sessions.md) §1's refinement of [ADR-0011](0011-middleware-pipeline.md)'s order, reused by [ADR-0073](0073-review-hardening.md) §1. And a limiter can count at the door and give the count back when the response finishes, as the refresh limiter does through `skipSuccessfulRequests`.

The give-back has a hazard of its own. `express-rate-limit` returns a count after the response, in a promise nothing awaits. Before 8.7.5 its `decrementKey` has no catch, and with the Redis client's `enableOfflineQueue: false` ([ADR-0066](0066-infrastructure-seams.md) §4) a give-back made after Redis drops is an unhandled rejection, which ends the process on Node 24. The tree resolved 8.7.0 when this was written, which already left the two limiters that give back exposed: the refresh limiter (`skipSuccessfulRequests`) and the email-change mailbox limiter (`skipFailedRequests`).

## Decision

A delta on ADR-0020's rate-limiting row. Every limit, key and window that row and its successors decided stands.

### 1. A category keyed on the organization

```ts
// core/middleware/rate-limit.ts, beside the other factories; built once in
// createRateLimiters under the store name `organization`
export const createOrganizationRateLimiter = (config: AppConfig, store: RateLimitStore): RequestHandler;
// key: `org:${ctx.organization.id}`; `anon:${ipKey(req)}` when no membership was resolved
```

The key is `ctx.organization.id`, which only `requireMembership` writes, after it has resolved the caller's membership of a live organization. It is never a header, a body field or the path parameter read on its own. The fallback is the address, unreachable by construction and written for ADR-0073 §2's reason, and a request counted under it leaves no mark for §3: a mount that got the order wrong degrades to a budget per address and is not a way off the address budget. There is one instance, so an organization has one counter across its members, sessions and routes. An impersonated session spends the organization's budget like any other.

### 2. It covers every route that resolves a membership

The predicate is the guard, not a list of routes. The composition root composes one guard, `requireMembership(...roles)` and then this limiter when the guard admitted the request, and the container carries it under the name `requireMembership` with the type it had; the bare guard is reachable from neither the container nor a router. A refusal by the guard never reaches the limiter. The limiter is in the named set as `organization`, and no router mounts it on its own. It runs above `validate`, so a body a schema will refuse still counts.

An integration case holds the predicate. It finds, in the app it built, the router that holds routes on the organization parameter and fires each of its routes, so a route added later is walked with no edit to the case.

### 3. The address gets its count back for an admitted request

The global limiter is unchanged at the door: it counts every `/api/v1` request against the address and refuses at its maximum. When the response finishes, the count is given back if, and only if, the organization's limiter admitted the request. **This is a deliberate loosening of ADR-0020's backstop**: for authenticated tenant traffic the bound is the organization's budget, and the per-address maximum no longer bounds the total an address sends.

- **The mark is a weak set of requests in the factory file**, written by the organization's limiter and read by the global one through `skipSuccessfulRequests`, with a predicate that reads the mark and never the status. Nothing a client sends can set it.
- **A request the organization's limiter refuses keeps its address count.** An organization over its budget falls back on the address's budget and is then refused at the door, before a token is verified or a membership read.
- **The count is held while the request is in flight**, a streamed response ([ADR-0086](0086-streamed-responses.md)) included, so the global maximum bounds how many admitted requests one address has open at once. A response that never finishes keeps its count, since the library gives back on `finish` alone; giving back on `close` would let a caller open and drop requests at no cost.
- **The mark is the limiter's last word.** A limiter run twice on one request that admits and then refuses it withdraws the mark.

### 4. A give-back cannot end the process

The repository's floor is `express-rate-limit` `^8.7.5`, which catches a rejected decrement and logs it. The global limiter is also handed its store behind `withSafeGiveBack`, whose decrement cannot reject and logs what the store refused, because §3 puts a give-back on every admitted organization request, the busiest path a store outage meets. It stays as defence in depth against a library that regresses. Counting is untouched and still fails closed.

```ts
export const withSafeGiveBack = (store: RateLimitStore, logger: Logger): RateLimitStore;
```

### 5. What a caller without a membership still cannot do

- **Escape the address budget.** No token, the wrong population, a malformed id, an organization the caller is not in, a role too low: none reaches the limiter, so none is given back.
- **Spend an organization's budget.** The guard refuses a non-member with `404` before the limiter counts.
- **Choose the key.** Nothing in the request is read to build it.

### 6. Configuration, the store and the refusal

`RATE_LIMIT_ORGANIZATION_MAX`, default `3000`, per `RATE_LIMIT_ORGANIZATION_WINDOW`, default `15m`, read into the root config as `config.rateLimit.organizationMax` and `organizationWindowSec`. The default is ten times the global one: a team of ten behind one address each gets what one address gets alone. It is a capacity number, as `RATE_LIMIT_MAIL_SOURCE_MAX` is, and a deployment sizes it to its largest tenant. The window is a `durationSchema` with a ceiling of `24h`, because the memory store resets its counters on a timer, and a timer's delay past about 24.8 days fires after a millisecond. Each is [ADR-0004](0004-configuration-and-environment.md)'s change in its places. `.env.example` states `3000` so there is a line to refresh under ADR-0069's rule, the test profile sizes it to the tier, and the production template leaves it commented out.

The counter lives in ADR-0066 §4's store under its own prefix and fails closed like every limiter. The refusal is the one every limiter gives, `429 RATE_LIMITED` with `Retry-After` and the standard headers. No error code is added.

### 7. A bulk action is one request and one count

A bulk action is one request carrying its items, counted once. A client never fans a selection out into a request per item, and the limiter never weighs a request by what it carries.

### 8. What stays on the address

Everything that resolves no membership: the public segment, both segments' `auth` routes, the self-scoped user routes (listing and creating organizations among them) and the whole admin segment. Staff hold no membership (ADR-0067 §3), so staff traffic has no organization to key on.

## Consequences

- A tenant's traffic is bounded by its organization's budget and no longer by its egress address. Two tenants behind one address stop spending each other's budget, until one overruns its own.
- One member, or one runaway integration, can spend the organization's window, and every member is refused until it turns.
- **An organization is a budget, and an account can create organizations.** Nothing caps how many an account creates (ADR-0067 §2), so one account can mint budgets as fast as the address budget lets it create them, and the global limiter no longer bounds that address's admitted traffic. Accepted for now: creation needs a proven address ([ADR-0071](0071-mail-flows.md)) and stays on the address key. The fix when it matters is a ceiling keyed on the principal across organizations, or a cap on teams per account, each a record of its own.
- Staff behind one office egress share the address budget as before; a support desk that outgrows it raises `RATE_LIMIT_GLOBAL_MAX` (ADR-0069 §3).
- One store operation is added per organization request, after the membership read the guard already makes. The behaviour is `docs/specs/organization-rate-limit.md`'s, and `docs/deploy.md` gains a section on sizing it.

## Alternatives considered

- **Raise the global maximum.** It loosens the only aggregate bound on an unauthenticated address to serve authenticated traffic, and tenants behind one address still share it.
- **The organization limiter without the give-back.** Honest to ADR-0020's backstop, and it leaves the problem standing: a tenant's members are still refused by the address budget first.
- **Skip the global limiter by path.** The path is caller-typed, so authentication and the membership read would run unbudgeted for anyone.
- **Mount the global limiter inside each segment, after authentication.** The `auth` routes sit above `authenticate`, so the limiter would be mounted in several places per router, and a route added later could miss all of them.
- **Key on the principal.** A tenant is one account or twenty; the tenant is what is budgeted. A principal ceiling is the residual's fix, not this category.
- **Give the count back for every request that resolved a membership, refused ones included.** An organization over budget would then cost its address nothing, and one member could keep the membership read busy with no bound.
- **Rely on the library floor alone.** Correct today, and a regression in a minor release would end every instance on the first store outage.
