# ADR-0094: Record tabs, a stacked grid cell, and forms from a JSON Schema document — `@repo/schema-form`, a ninth platform package (supersedes ADR-0051 in part — delta)

- Status: proposed
- Date: 2026-11-28
- Supersedes (at the step that makes the delta true): [ADR-0051](0051-platform-extraction.md) as carried by [ADR-0062](0062-frontend-build-and-shared-composition.md) and [ADR-0077](0077-shared-composition-second-wave.md). The delta: a ninth platform package, `@repo/schema-form`. The rest stands: the door rule and its invariant, the downward-only direction, the router and `react-hook-form` as peers, and each app's dictionary, policy data and config. [ADR-0047](0047-ui-package-scope.md) as carried by [ADR-0074](0074-review-follow-ups.md) is applied, not changed. The `tabs` primitive falls under its regenerate-and-diff regime, `RecordTabs` under its composition rule, and neither opens a new export path. ADR-0047 stands as written.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)) from machxi-ship's records of its admin app's tabbed records (§1) and its schema-rendered forms (§5) at `ce5499b5`, together with that repository's move of the `stacked` renderer into the grid. Each is re-stated for the starter without its screens. `proposed` at writing, accepted at the head of `D37.12`, the step that builds it, where ADR-0051's status line names this record. Amendable in place, labelled, while D37 is `in progress` ([the ledger](../plan/README.md#the-window)).

## Context

Three pieces are generic, but their first consumers live in another repository.

1. **Tabbed records.** A record with more sections than one page reads well is drawn as a page of tabs.
2. **Two-line grid cells.** A grid cell sometimes needs two lines and a mark, for example a status above its reason.
3. **Forms rendered from a schema.** Some forms have fields that the wire describes, not the screen. A module can store a JSON Schema document that something else publishes, and the form is rendered from that document. Some fields in such a form are secrets: they are shown as set or not set and are never filled.

No starter screen uses any of the three. Each piece arrives as package code with its tests, and with no door line, route or navigation entry. The rules behind that are the plan's decision C, ADR-0047's door inventory (a door line lands with its consumer) and [ADR-0055](0055-customer-app.md) §3.

## Decision

### 1. `tabs` and `RecordTabs` in `@repo/ui`

`packages/ui/src/components/tabs.tsx` is the CLI's primitive. It has one divergence, and per ADR-0047 a comment at the point of change names it. The CLI writes `import { cn } from "cn"` and installs an unrelated npm package. The file imports `@repo/ui/lib/utils` instead, as every other primitive does.

`packages/ui/src/compositions/record-tabs.tsx` is a presentation-only composition built on the primitive's `line` variant, so the keyboard and the roles come from radix:

```ts
export interface RecordTab { readonly value: string; readonly label: ReactNode; readonly count?: ReactNode }
export const RecordTabs: (props: {
  readonly tabs: readonly RecordTab[]; readonly value: string;
  readonly onValueChange: (value: string) => void; readonly label: string;
  readonly children: ReactNode; readonly className?: string }) => JSX.Element;
export const RecordTabPanel: (props: { readonly value: string; readonly children: ReactNode; readonly className?: string }) => JSX.Element;
```

The composition is controlled only. It has no default value and no state of its own. The caller supplies every word, with `label` as the strip's accessible name, so it adds no `UiStrings` key. It knows nothing of routes, roles or what a tab holds. A tab that a role is not offered is one the caller leaves out of `tabs`. Where the open tab lives (in a record's address, for instance) is decided by the first record that uses it, and a URL-held tab hook waits for that record.

### 2. A `stacked` cell in the grid's vocabulary

`CellRendererKey` in `@repo/resource` gains `stacked`. `@repo/grid`'s `cells` gains the renderer, and `gridRegistry` gains the entry. This follows [ADR-0035](0035-config-driven-resource-ui.md)'s named registry: one more named, unit-tested function.

The cell reads a value `{ text, detail?, tone?, mark? }`. It draws `text` with a quieter `detail` line beneath it, and before them either a dot in one of the design system's state tones or a `mark`. A mark is an image URL, or the initials shown where no image is set. The dot and the mark are decorative and hidden from assistive technology. Every word is the value's, and a value of any other shape renders the empty cell.

### 3. `@repo/schema-form`

```
packages/schema-form/
  package.json   # deps: @repo/ui, zod · peers: react, react-hook-form · dev: @repo/form, @repo/app-kit (tests)
  src/schema.ts         # readSchema, defaultValuesOf, valuesSchemaOf, readableName, the types
  src/schema-fields.tsx # SchemaFields
  src/__tests__/        # over a neutral fixture document
```

`SchemaFields({ document, name, secrets?, strings, labels? })` draws a document's fields inside a `react-hook-form` provider, which in an app is `@repo/form`'s frame. The field values live under `name`. A form starts from `defaultValuesOf` and is validated by `valuesSchemaOf`.

- **What it draws.** It draws an object whose properties are strings, numbers, integers, booleans and string enums, each required or optional, with their bounds. `readSchema` names everything else in its `unsupported` list, and the renderer draws none of it. A caller that ships documents holds that list empty in its own tests, so an unsupported construct fails a test, never a screen.
- **Secret fields are shown as stored.** A property marked `secret: true` is a password control. It is never filled from a stored value, whatever `defaultValuesOf` is handed. Beside it, the form shows whether the secret is set and its hint, read from `secrets: Readonly<Record<string, { set: boolean; hint: string | null }>>`. The package owns that type, and it is structural, so a resource that answers it ([ADR-0092](0092-data-encryption-at-rest.md) §5's hint) needs no dependency between the two.
- **The caller supplies the strings.** The package ships no copy. `strings` carries its own words: secret set, secret not set, optional, choose, and none. `labels` replaces a property's label and hint, by property name. With no copy of its own, the package is outside [ADR-0046](0046-interface-localization.md) §13's namespace rule.
- **A server's field error lands on its field.** A field's path is `<name>.<property>`, which is the path a `VALIDATION_ERROR` detail names, so `@repo/form`'s mapping of a detail onto the form reaches it. A detail whose path is `name` itself is shown above the fields.

It is a ninth platform package, the delta above, with one identity. ADR-0051 rejected one package holding several identities, and `@repo/form` stays the form machinery and nothing more.

### 4. No doors yet

Neither app lists `@repo/schema-form` as a dependency, gains a `shared/` door for any of the three pieces, or adds the package to its `no-restricted-imports` groups. Each of those arrives with the first screen that uses the piece, in the same change, per ADR-0047's and ADR-0051's door rules. `RecordTabs` and `stacked` reach no app until then either.

## Consequences

- The first record screen, two-line grid column or schema-described form in a project is a door line and a screen, not a design.
- `@repo/ui`'s composition count and the platform package roster each grow by one. Upgrade coupling widens as ADR-0051 accepted.
- Nothing in either SPA's bundle changes, so the size budgets do not move for this record.
- A schema construct the renderer cannot draw is a test failure in whoever ships the document. Supporting it is a change to this package.

## Alternatives considered

- **A renderer in each app.** Two copies of one rule about secret fields, which would drift apart.
- **The renderer inside `@repo/form`.** It would give the form machinery a second identity, JSON Schema reading, that most of its consumers never use.
- **A JSON Schema form library.** A runtime dependency with its own widgets instead of `@repo/ui`'s, and its own idea of a secret.
- **Tabs per app.** Two strips drift exactly the way ADR-0047 shared the shell to prevent.
- **Porting with doors.** A door line with no consumer is the defect ADR-0047's inventory rule names.
