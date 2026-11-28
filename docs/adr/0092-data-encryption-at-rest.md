# ADR-0092: Data encryption at rest — `@repo/sealed`, a ring of keys, and a variable that waits for its first caller

- Status: proposed
- Date: 2026-11-28
- Supersedes: none. `DATA_ENCRYPTION_KEYS` is a new variable under [ADR-0004](0004-configuration-and-environment.md)'s rule as carried, and a new secret under [ADR-0078](0078-backend-closing-wave.md) §2's production refusal of a committed value; both stand as written.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)) from machxi-ship's record of data encryption at rest at `ce5499b5`, re-stated for the starter without its callers. `proposed` at writing, accepted at the head of `D37.10`, the step that builds it. Amendable in place, labelled, while D37 is `in progress` ([the ledger](../plan/README.md#the-window)).

## Context

A module sometimes stores a secret it has to present again later, such as a key another service issued to one of the product's users. A hash cannot serve, because the API needs the secret itself. So the value is stored, and a read of the database must not yield it. That covers a backup, a replica, an injected query and the read-only operations role ([ADR-0087](0087-read-only-operations-role.md)).

The starter has nothing for this. `@repo/crypto` holds password hashing, a token digest and random tokens. The key ring of ADR-0078 §2 signs the access token and keys the OIDC codec. Neither of them encrypts.

Two further facts shape the design. A ciphertext outlives its key: an access token dies within one lifetime of a rotation, but a sealed row stays until something rewrites it. And a screen wants to show whether a secret is set and its last four characters, which cannot be read off a ciphertext.

No starter module stores such a secret yet. The package arrives with its tests and no caller (the plan's decision C).

## Decision

### 1. A package of its own

`packages/sealed` is `@repo/sealed`, source-only ([ADR-0002](0002-monorepo-layout-and-tooling.md)), written in the functional style of [ADR-0009](0009-api-modular-layering.md), and tested in the unit tier with no database. It imports `node:crypto` and nothing else, internal or external. It is Node-only and enters no browser bundle. It reads no environment, takes no logger and writes nothing: the keys are an argument. `@repo/crypto` is left as it is, because its identity is one-way derivation and it carries a native dependency the sealer does not need.

### 2. The envelope, and what it is bound to

Seal with AES-256-GCM, using a fresh random 12-byte nonce and the whole 16-byte tag, into one string: `v1.<kid>.<iv>.<ct>.<tag>`. Every segment after the version is base64url without padding, read strictly, so one sequence of bytes has one spelling. A caller stores the string in one column and never parses it. `v` names the whole format, so a change to the cipher, a derivation or the encoding is a new version that still opens the old one.

The associated data binds an envelope to where it is stored. It has five parts in a fixed order: `v`, `kid`, the table, the row's id and the field. Each part is written as its UTF-8 length in four big-endian bytes followed by its bytes, so two different contexts never produce the same associated data. A context part that is empty, or that is not well-formed Unicode, is refused. An envelope opened under any other context fails exactly as a tampered one does. `primaryId` generates the row's id in the driver, so the id exists before the insert.

A unit case opens a committed envelope that was built by hand from this section. A change to the format that keeps the name `v1` fails there.

### 3. The ring

`keys` is ordered: the current key first, then the previous ones. Sealing uses the current key. Opening uses the key the envelope's `kid` names, and an envelope that names no key in the ring is refused.

A key is 32 bytes, used directly as the AES key. Its id is derived from the key: sixteen base64url characters of an HMAC-SHA256 under the key, over the label `sealed-key-id`. That is ADR-0078 §2's scheme, under this package's own label, and nobody configures a key id. `createSealer` refuses an empty ring, a key of the wrong size and a key listed twice. It is built once, at the composition root, so each refusal is a startup failure.

### 4. The surface

```ts
export const createSealer = (deps: { readonly keys: readonly Uint8Array[] }) =>
  ({
    seal: (value: JsonValue, context: SealContext): string => …,
    open: (sealed: string, context: SealContext): unknown => …,
    needsReseal: (sealed: string): boolean => …,
  }) as const;
export type Sealer = ReturnType<typeof createSealer>;
export type SealContext = { readonly table: string; readonly rowId: string; readonly field: string };
export const decodeKey: (encoded: string) => Uint8Array; // unpadded base64url, a key's size only
export const keyIdOf: (key: Uint8Array) => string;
export const hintOf: (secret: string) => string | null;
export const isSealFailure: (e: unknown) => e is SealFailure; // e.reason: SealFailureReason
```

`open` returns `unknown`, and the caller parses the value with its own schema. `seal` refuses anything that JSON would drop or rewrite: `undefined`, a function, a symbol, a non-finite number, a cycle or a bigint. `needsReseal` reads only the header. It is true for an envelope that is not on the current key or the current version.

A failure is an `Error` with a brand and a closed `reason`, matched as the API's own error is ([ADR-0013](0013-error-model.md)) and never by `instanceof`. Only an `unknown_key` failure carries anything else, and that is the envelope's `kid`. Its message is one fixed sentence, and it has no `cause`.

### 5. The hint is captured when the secret is sealed

`hintOf` returns the last four code points of a secret that is at least sixteen code points long, and `null` for a shorter one. The caller stores the hint in a plain column beside the envelope, in the same write that seals the secret, and replaces both together. On the wire a sealed field is write-only. A response carries whether the secret is set and, where the surface allows it, the hint.

### 6. Rotation is a new first key, completed by a job

To rotate, put the new key first and keep the old ones after it. From that deployment every seal uses the new key, and every stored row still opens.

The rotation is complete once a re-seal job has walked every sealed column and opened and resealed each row under the same context. That job has not been built. It will be a job kind under [ADR-0088](0088-background-jobs-and-the-worker.md), written by the deliverable that adds the first sealed column. Its completion check opens every envelope it counts, because `needsReseal` reads only the header. A previous key leaves the ring only when no stored envelope names it.

### 7. `DATA_ENCRYPTION_KEYS` is optional until a caller is wired

The variable is a comma-separated list with the current key first. Each entry is decoded by `decodeKey`. When the variable is set, every environment refuses an entry that does not decode to a key and an entry listed twice. Production also refuses any entry, current or previous, whose value is committed in this repository, by the `KNOWN_PUBLIC_SECRETS` refusal and the unit case that reads the committed env files. A previous key is refused along with the current one, because anyone holding it could seal a value of their choosing.

Unset, the API boots. The composition root refuses to boot when a module that takes the sealer is wired and the variable is unset. The starter wires no such module. Messages name the variable and the constraint, never a value. The variable gets its entry in `.env.example`, `docker/prod/.env.example` and `turbo.json`'s `env`.

### 8. Plaintext stays inside the call that needs it

The package's errors carry no value, key or context, because the logger's redaction does not reach the `err` serialiser ([ADR-0005](0005-logging.md)). A unit case seals a marker value and asserts that no failure contains it. A caller keeps an opened value in a local variable for the one call it serves. It is never put on the request context, cached, logged or returned. A route or job that handles a plaintext adds its field names through `createLogger`'s `redact` option.

### 9. Where the sealer may be named

A lint rule lists the paths that may import `@repo/sealed`, and the list is empty. The deliverable that wires the first caller adds the composition root and that module's files to the list, in the same change.

## Consequences

- The starter ships a package that nothing calls. Its first caller wires the variable, the guard's entry and the redaction together.
- A sealed column cannot be filtered, sorted or constrained. A fact that a grid or a constraint needs goes in a plain column, as the hint does.
- Copying a sealed row by SQL produces a row that does not open. Moving a secret means opening it and sealing it again.
- A database backup is unreadable without the keys. That is the purpose, and it is also an operating cost. Encryption protects the database, not the process, which holds the keys in memory.
- An envelope carries no order. Whoever can write a column can put back an older envelope for the same place while its key is still in the ring. They can also rename an envelope's `kid`, so an `unknown_key` failure is not proof that a key was removed.

## Alternatives considered

- **Encryption in `@repo/crypto`.** It would mix one-way derivation with reversible sealing in one identity, beside a native dependency the sealer does not need.
- **`pgcrypto`.** The key would travel in the statement, into statement logs and query statistics.
- **A managed key service with a data key per row.** That means a vendor and a network call on every open. The `keys` argument is the seam a later record can put one behind.
- **Configured key ids.** One more value to mistype, and a mislabelled key makes a row unreadable.
- **No associated data.** A writer of one row could then substitute another row's secret.
- **Deriving the hint on read.** That is one open per row of a list, with plaintext in a grid's read path.
- **A current and a previous variable, as the signing secrets have.** A signing rotation is over within one token lifetime. This rotation is over only when a job finishes, and a second rotation may begin before then.
