# ADR-0089: Object storage and file transfer (supersedes ADR-0073 in part — a delta)

- Status: proposed
- Date: 2026-11-28
- Supersedes (at the step that builds it): [ADR-0073](0073-review-hardening.md) §9 as carried by [ADR-0074](0074-review-follow-ups.md) (delta: each SPA image's Content-Security-Policy names the storage origin in `connect-src` and `img-src`, from a build argument of its own under the API origin's refusal, and an empty value adds no source; every other directive, the `__API_ORIGIN__` mechanism and the proof on the built page stand). Every parent stands for everything not named here.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1008 at `ce5499b5`, rewritten as if decided here. `proposed` at writing; accepted at the head of step 7, the step that builds it, where ADR-0073 moves to `superseded by` for §9.

## Context

The starter has nowhere to put a file. The index lists file storage under Planned, [ADR-0066](0066-infrastructure-seams.md) decided four seams and not this one, and the API parses JSON under one body limit, with `app.ts` deferring a per-route override to "the first upload endpoint" ([ADR-0020](0020-security-baseline.md)'s body-limits row). Every answer is the envelope ([ADR-0012](0012-response-envelope.md)).

Three forces shape the answer. Bytes through the API cost process memory and a body limit per route, so the transfer belongs between the browser and an S3-compatible store, which every host offers. Storage has no adapter that does nothing: a mail can be a log line, but a file that was not stored cannot be read back. And the starter stores no file of its own, so a store required at boot would be a dependency every deployment carries with no caller. A browser that writes to a second origin also meets the policy [ADR-0073](0073-review-hardening.md) §9 fixed, which names the API's origin alone.

## Decision

### 1. A port in `core/storage`, one adapter, one fake

Functional style ([ADR-0009](0009-api-modular-layering.md)), in the shape of `core/mail`.

```
apps/api/src/core/storage/
├── storage.types.ts          # the port
├── s3-object-storage.ts      # createS3ObjectStorage(deps) — the one module that imports the vendor client
├── memory-object-storage.ts  # createMemoryObjectStorage() — tests only
├── keys.ts                   # the key builders of §5
└── transfer.ts               # createFileTransfer(deps) — §6 and §7
docker/local/storage/         # the server's identities and bucket definition, run by compose and the gate (§3)
```

```ts
type ObjectLocator = { bucket: "private" | "public"; key: string };
type Presigned = { url: string; expiresAt: Date };
type ObjectStorage = {
  put: (at: ObjectLocator, body: Uint8Array, contentType: string) => Promise<void>;
  head: (at: ObjectLocator) => Promise<{ size: number; contentType: string } | undefined>;
  copy: (from: ObjectLocator, to: ObjectLocator) => Promise<void>;
  delete: (at: ObjectLocator) => Promise<void>;
  presignRead: (at: ObjectLocator, opts: { expiresInSec: number; fileName?: string }) => Promise<Presigned>;
  presignWrite: (at: ObjectLocator, opts: { expiresInSec: number; size: number; contentType: string }) => Promise<Presigned & { method: "PUT"; headers: Record<string, string> }>;
};
```

The client is the AWS SDK's (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`), built inside the adapter's `create*` with the SDK's optional checksums off, which a server other than AWS's may not answer. A lint rule refuses either import anywhere else. A presigned write signs `content-length` and `content-type`, which is what makes storage refuse a write that differs. Server calls use the server-facing endpoint, and presigning is a local computation over the public one. The port takes no request context: a request and a job call it alike, and the caller that holds a context logs the failure. It has no server-side read of an object's bytes; that operation arrives with its first caller. The fake is for tests only, never chosen from configuration, and lint holds that no module outside a test imports it.

### 2. Storage is opt-in, and refused where it is needed

The `STORAGE_*` group is optional and all-or-nothing: unset, the API boots with no store; partly set, the schema refuses it. The container takes the port as an optional dependency, as it takes `oidc`. A module that stores files names the port as a required dependency of its `wire<Module>`, and the composition root obtains it through one function that refuses at boot, naming the module and the group, when configuration holds no store and no test supplied one:

```ts
const requireStorage = (config: AppConfig, supplied: ObjectStorage | undefined, module: string): ObjectStorage;
```

The starter wires no such module, so a default deployment needs no store. Readiness is unchanged ([ADR-0016](0016-health-checks.md)): the API does not reach storage at startup, and an unreachable store fails the request that needed it as `503 SERVICE_UNAVAILABLE`.

### 3. SeaweedFS locally and in the gate

`pnpm docker:up` runs SeaweedFS in one container beside Postgres and Mailpit, with both buckets, the public bucket's anonymous read and §7's expiry rule already made, so the first-run sequence gains no command. Its files live in a named volume that `pnpm docker:reset` wipes with the database, because rows name keys. Its ports are on loopback, as Mailpit's are, because its credentials are committed. The gate's job brings the same compose services up in a step and waits for them, since a job's `services:` entry cannot pass the server its command: one definition, no CI-only script.

Only the adapter's own integration file reaches the server: a round trip, a presigned read and a presigned write fetched over HTTP, and storage refusing a write whose length or type differs from what was signed, under a key prefix unique to the run so lanes sharing one server never meet. Every other file takes the fake, which passes the same port-contract suite. The decision is the S3 protocol, not the product: another server that passes the adapter's file replaces the image without a new record. MinIO no longer publishes its community image, which is why the server is SeaweedFS.

### 4. Configuration

| Variable | Meaning | In production |
| --- | --- | --- |
| `STORAGE_ENDPOINT` | the endpoint the API and the worker call | may be plain http inside a private network |
| `STORAGE_PUBLIC_ENDPOINT` | the origin a browser reaches; unset means `STORAGE_ENDPOINT` | the effective value is https and not loopback |
| `STORAGE_REGION`, `STORAGE_BUCKET_PRIVATE`, `STORAGE_BUCKET_PUBLIC` | the signing region and §5's two buckets | stated |
| `STORAGE_ACCESS_KEY_ID`, `STORAGE_SECRET_ACCESS_KEY` | the credentials | a committed value is refused |
| `STORAGE_READ_URL_TTL`, `STORAGE_WRITE_URL_TTL` | a presigned URL's life: `5m` and `15m`, at most `1h` | the default unless stated |

Each is [ADR-0004](0004-configuration-and-environment.md)'s change in its places, `turbo.json` `env` included. `.env.example` and `apps/api/.env.test` state the local server's values, so a clone that wires a storage module edits nothing, and `docker/prod/.env.example` leaves the group commented out. The credential refusal is by enumeration, [ADR-0078](0078-backend-closing-wave.md) §2's rule, with the unit test that reads every committed env file. Addressing is path-style, so a presigned URL's origin is the public endpoint and one value fills §8's policy; a unit test holds the equality. In the reference deployment storage is external, as Postgres and Redis are ([ADR-0059](0059-ci-containers-and-deployment.md) §6).

### 5. Two buckets, and keys led by the owner

```
private   org/<organizationId>/<kind>/<id>          a tenant's file — a document a member uploaded
          platform/<kind>/<id>                      a platform file no page reads unsigned — a document staff attached
          pending/org/<organizationId>/<uploadId>   an upload not yet committed (§7); pending/platform/<uploadId> for staff
public    platform/<kind>/<id>                      a platform file a page shows by a stable URL — an image
```

`keys.ts` builds a key from the owner and an id the server generated, never from a file name or any string a request supplied. The owning row stores the key, the size and the content type; the name a person sees travels as the presigned read's content disposition. Public and private are separate buckets, not prefixes: anonymous read is a per-bucket setting on several services, and a prefix policy is one typo from exposing a tenant. No builder yields a tenant key in the public bucket.

### 6. A download is a short-lived URL in the envelope

A download route reads the owning row in the request's scope ([ADR-0083](0083-row-level-security-without-widenings.md)), so another organization's row is a `404` before any URL exists. It takes the key from that row and answers a `FileDownload`, `{ url, expiresAt }`, with `expiresAt` an ISO-8601 string. `createFileTransfer` refuses to sign a tenant key that does not lead with the organization in scope, a second check held by a unit test. The URL is a bearer credential in an address, so it lives `STORAGE_READ_URL_TTL`, and the answer is already `no-store`. The browser follows it as a navigation.

### 7. An upload is issued, written by the browser, and committed

1. **Issue.** A JSON route of the feature, guarded as its writes are, checks the declared size and content type against the feature's bounds and answers an `UploadIssue`, `{ uploadId, url, method, headers, expiresAt }`: a presigned write to the owner's pending key, signed for that length and type.
2. **Write.** The browser sends the bytes to storage, with no session credential.
3. **Commit.** A JSON call names the `uploadId`. The API derives the pending key from its own scope, reads `head`, checks the bounds again, copies the object to its final key, writes the owning row and deletes the pending object. An absent or out-of-bounds object is `409 UPLOAD_INVALID`, a root error code ([ADR-0013](0013-error-model.md)), and the client's answer to either is to upload again. The copy precedes the row and the delete follows it, so a failure leaves an object without a row, never a row without an object.

An upload never committed is expired by storage: a lifecycle rule on the private bucket clears `pending/` after a day, with no table and no job. A server-side write uses the same port: a job ([ADR-0088](0088-background-jobs-and-the-worker.md)) `put`s at a final key derived from its row, so a retry overwrites.

The browser half is `@repo/api-client`'s, beside `stream.ts`, with its tests. No SPA gains a `shared/` door for it before a page consumes it.

```ts
export const uploadFile = <T>(
  deps: { issue: (declared: { size: number; contentType: string }) => Promise<UploadIssue>; commit: (uploadId: string) => Promise<T> },
  file: Blob,
  opts?: { signal?: AbortSignal },
): Promise<T>;
```

`issue` and `commit` are the feature's calls through the client, carrying what [ADR-0033](0033-browser-api-client-and-session.md) decides for a request to the API. The write is a `fetch` with `credentials: "omit"` and exactly the signed headers, never through the client's instance, so no bearer token, CSRF header or cookie reaches storage. A refused write rejects, and nothing is committed. `FileDownload` and `UploadIssue` are root contracts, and `@repo/contracts` gains no runtime dependency.

### 8. The storage origin joins each SPA's policy

Each `nginx.conf` gains `__STORAGE_ORIGIN__` in `connect-src`, for the write, and in `img-src`, for an image from the public bucket. The Dockerfile's runtime stage substitutes it from a build argument the bundle never reads, since every storage URL comes from the API. The refusal is `__API_ORIGIN__`'s, anything but `scheme://host[:port]`, with one difference: an empty value is admitted and adds no source, which is the image of a deployment with no store. The reference compose fills it from `STORAGE_PUBLIC_ENDPOINT`, so one fact has one variable, ADR-0073 §9's amended reason. A download is a navigation, which `connect-src` does not govern.

### 9. What this record declines

A multipart parser and a per-route body limit: the body limit stays one number, and `app.ts`'s comment is answered by never taking bytes. Proxying bytes through the API in either direction, and a `302` to storage. A server-side read of an object, export, a readiness probe of storage, upload scanning, and what removing an owner does to its objects each wait for their first caller.

## Consequences

- Nothing in the starter stores a file yet. The first module that does composes `createFileTransfer`, adds its routes, a row and a kind, and takes no transport decision.
- `pnpm test` and the gate need the storage service, as they need Postgres, because the adapter's file is in the integration tier. The operator's running stack gains the service at a restart the operator owns.
- `apps/api` gains one runtime dependency group, the SDK's client and presigner. No SPA gains a package, and `@repo/api-client` gains a function and no dependency.
- A deployment that turns storage on owns three things the API neither sets nor checks, which `docs/deploy.md` names: the bucket's CORS rule admitting each SPA origin for the write, the `pending/` expiry rule and the public bucket's anonymous read. An object can outlive its row after a failed commit or job, and nothing sweeps final keys.

## Alternatives considered

- **Storage required at boot.** Honest about what a file needs, and a server every deployment runs with no module that uses it.
- **A Postgres-backed default behind the same port.** Inert in a clone, at the price of bytes through the API both ways, a database that grows by every file, and presign operations one adapter cannot honour.
- **A filesystem or in-memory adapter chosen from configuration.** A clone would run a transfer flow no browser can complete, and the real one would first run in production.
- **An uploads table and a sweeping job in place of the lifecycle rule.** Exact where the rule is coarse, at the price of a migration and a job kind. The pending prefix leaves room for it.
- **The upload flow as a `shared/upload/` slice in one SPA.** A door with no consumer, and the flow is the same in both apps, so it belongs to the package both are built from.
