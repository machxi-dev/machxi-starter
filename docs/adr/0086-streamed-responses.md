# ADR-0086: Streamed responses (supersedes ADR-0012 and ADR-0033 in part — delta)

- Status: proposed
- Date: 2026-11-28
- Supersedes: [ADR-0012](0012-response-envelope.md) §Shapes and §Enforcement (delta: a response may be an event stream whose events carry the envelope's shapes, written by one stream responder in `core/http` beside `respond.*`; once its headers are sent, that responder and not the error middleware writes a failure, as a terminal event); [ADR-0033](0033-browser-api-client-and-session.md) §The axios instance and §401 and the single-flight refresh, as carried by [ADR-0051](0051-platform-extraction.md) for where the client lives (delta: the client gains a `fetch` stream reader beside the axios instance, sharing its store, its fences and its single-flight refresh). Every parent stands for everything not named here.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1009 at `ce5499b5`, rewritten as if decided here. `proposed` at writing; accepted at the head of step 3, the step that builds it, where ADR-0012 and ADR-0033 move to `superseded by` for the sections named above.

## Context

Some resources are assembled over seconds — a report whose rows arrive as each source answers, a batch whose items finish one by one — and a screen is better for showing each part as it arrives than for polling. The starter has no streamed response. A controller answers through `respond.*` alone ([ADR-0012](0012-response-envelope.md)); `core/http/send-text.ts` is the one body that is not the envelope, and its comment says a second caller needs its own decision. The lint rule that keeps body writes in `core/http` names the calls that send a whole body, not those that write a chunk or end a response.

The browser client holds its access token in memory and sends it as a header ([ADR-0033](0033-browser-api-client-and-session.md), [ADR-0029](0029-browser-token-transport.md)). `EventSource` cannot set a header, and [ADR-0020](0020-security-baseline.md) keeps a credential out of a URL. On the server, the request timeout ([ADR-0073](0073-review-hardening.md) §4) bounds a request's arrival, not a response's life; the shutdown drain waits on every response in flight; the error middleware hands a failure after the headers to Express, which destroys the socket; and a deployment runs several instances behind a proxy that closes idle connections ([`docs/deploy.md`](../deploy.md)). This record decides the transport for any resource. The envelope's shapes and the error shape do not change: a stream carries them.

## Decision

A **delta** on ADR-0012 and ADR-0033. Every other decision of both, as carried, stands and is in force as part of this record.

### 1. One stream responder, in `core/http`

`createStreamResponder(deps)` is built once at the composition root, since it holds the open streams ([ADR-0009](0009-api-modular-layering.md)), and is `container.streams`; a controller takes it as a dependency.

```ts
// apps/api/src/core/http/stream.ts
export const createStreamResponder = (deps: { config: AppConfig; logger: Logger; reporter?: ErrorReporter }) =>
  ({ open, failOpen, closeAll }) as const; // open<S>(res, contract: S): StreamHandle<S>; failOpen(res, error): boolean
interface StreamHandle<S extends StreamContract> {
  readonly signal: AbortSignal; // aborts however the stream ended
  readonly send: <K extends keyof S["events"]>(event: K, data: StreamEventInput<S, K>) => void;
  readonly done: (data: StreamDoneInput<S>) => void; // terminal
  readonly fail: (error: unknown) => void;           // terminal; never throws
}
```

Nothing else writes to a response. ADR-0012's lint rule gains a list of its own, `noRawStream` — `write`, `writeHead`, `flushHeaders` and `end` on a response, and a response handed to `pipe` or `pipeline` — with `core/http` exempt as today. A controller makes every check that can refuse before it calls `open`, so a refused token, a missing resource or a spent limiter is an ordinary response with its status and the error envelope ([ADR-0013](0013-error-model.md)). A failure thrown after the opening reaches the error middleware with the headers sent; the middleware takes `failStream` (`failOpen`) as an option and tries it first, so the failure is the `error` event whether it was handed to `fail` or thrown.

### 2. The wire: `text/event-stream`, the envelope in every event

Each event is a name and one `data` line holding the success envelope around its payload, or the error envelope, with `meta.requestId` the opening request's id. `success` stays the discriminator. `done` and `error` are reserved names; a reader ignores a name its contract does not declare, so adding one is additive ([ADR-0015](0015-route-segments-and-versioning.md)).

`@repo/contracts`' `stream.ts`, at the root, holds `defineStream`, `StreamContract`, the payload types on both sides of its schemas, the frame's data schema, and the one encoder (`encodeStreamFrame`, `encodeStreamComment`) that the responder, the test handler and the reader's parser are held to. `defineStream` refuses a reserved name or one holding a line break or colon. The encoder parses the envelope before writing and refuses what JSON cannot carry. A payload its contract refuses is the producer's defect: not written, and the stream fails as `INTERNAL_ERROR`.

```ts
export const partsStream = defineStream({ events: { part: partSchema }, done: partsSummarySchema });
```

### 3. How a stream ends, and resuming

- **`done`** ends a stream that finished; **`error`** one that failed after its headers. `createFailureResolver`, in the error middleware's file, is the one mapping, log line, report and body; the middleware writes its result as a response, `fail` as the event. `Retry-After` stays the middleware's.
- **Neither** means interrupted — a cut connection, the maximum life, a draining instance — and the reader opens again. A **heartbeat** comment is written every `HTTP_STREAM_HEARTBEAT` (default `15s`).
- **Resuming is opening again.** A stream sends the committed state first and what commits after it next: no cursor, no `Last-Event-ID`, no replay buffer; the `id` field is reserved. An event is safe to apply twice. Every stream route has a non-stream `GET` twin answering the same state in the envelope.

### 4. The reader, in `@repo/api-client`

`createApiClient(…).streams.read(path, contract, { onEvent, signal })` reads with `fetch`, credentialed as the axios instance is, with the `Authorization` header and no token in a URL. It resolves with the `done` payload and rejects with an `ApiClientError`. The package exports the reader's types, not its factory, so one store serves both transports.

- **The fences and the translation are `transport.ts` functions both transports call**: no absolute URL, no URL outside the segment as resolved, the error envelope into an `ApiClientError`. A redirect is not followed.
- **A `401` at an opening takes ADR-0033's rule**: the single-flight refresh, then one more opening; a `401` after that refresh ends the session. Any other refused opening is translated and not retried.
- **An interruption is answered by opening again** with a doubling delay from 500 ms, giving up at the fifth consecutive opening that delivers no event, with `status: 0`. An answer that is not this wire's is not retried. The caller's signal rejects with `status: 0` and leaves the session alone; what `onEvent` throws leaves as thrown.

### 5. Server limits, and what a producer owes

- **A stream lives at most `HTTP_STREAM_MAX_LIFE`** (default `60s`), then ends with no terminal event. Both keys are durations in the root `envSchema` ([ADR-0004](0004-configuration-and-environment.md) as carried); a heartbeat not shorter than the life, or either key above `24h`, is refused at boot.
- **Authorization is decided at the opening** and not again; the maximum life bounds how long a revoked session reads. A limiter counts an opening as one request.
- **The drain ends the streams first**: `startServer` takes `beforeDrain`, which `main.ts` gives `closeAll`, and a responder that is draining ends any later opening at once — as it does an opening whose client has gone and a `HEAD`.
- **Headers**: `text/event-stream`, `Cache-Control: no-store, no-transform`, `X-Accel-Buffering: no`, flushed at the opening.
- **A producer derives every event from committed rows** any instance can read, holds no transaction or pooled connection between reads ([ADR-0083](0083-row-level-security-without-widenings.md) §6), and stops when the handle's signal aborts.

### 6. Tests

The integration tier drives the responder over a probe route. The reader's suite scripts its wire through the shared encoder. `@repo/app-kit/testing` exports `stream(contract, script)` beside `ok`, `listOk` and `fail`, which parses each scripted payload with the contract when the handler is written, so a mock that drifts fails ([ADR-0036](0036-admin-testing-strategy.md)). `docs/specs/streamed-responses.md` states the behaviour.

## Consequences

- A screen can show a resource as it is assembled, and the token never leaves the header. The client gains a framing parser and a reopen loop; the fences, translation and refresh are shared.
- A stream's status says how it opened: a later failure counts as a success in the request metrics, and its `error` log line and report are the record of it.
- An open stream holds a socket and timers on one instance. A concurrency limit is a later decision, taken on a measurement; reopening resends the committed state, cheap at tens of parts.
- `connect-src` already covers a `fetch` to the API (ADR-0073 §9). The deploy guide gains two proxy requirements: no buffering of `text/event-stream`, and an idle timeout above the heartbeat. Each key gets its `.env.example`, `docker/prod` and `turbo.json` `env` entries.

## Alternatives considered

- **Polling the twin.** No new transport, and a request per tick per screen for a result arriving in a few uneven steps; the twin stays for clients that poll.
- **`EventSource`** with the token in the URL, a cookie, or a single-use ticket: a credential where ADR-0020 forbids it, a cookie made an access credential against ADR-0029, or a second credential kind to keep an API `fetch` makes unnecessary.
- **A WebSocket.** Two-way, which no stream needs, through an upgrade that bypasses the middleware chain.
- **An event-id cursor.** Needs an order over committed rows that holds as transactions commit out of order; it can be added later without breaking a reader.
- **Bare payloads in events.** Smaller frames, and a second parser on every client.
