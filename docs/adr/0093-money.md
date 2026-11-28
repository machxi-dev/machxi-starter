# ADR-0093: Money — an integer amount with its currency, basis points, exact rates and rounding named once

- Status: proposed
- Date: 2026-11-28
- Supersedes: none. The helpers sit in `@repo/contracts` with zod as its only runtime dependency, as [ADR-0023](0023-shared-contracts-package.md) keeps it. The column helper is a schema file under [ADR-0006](0006-database-postgres-drizzle.md). Both stand as written.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)) from machxi-ship's money record at `ce5499b5`, re-stated for the starter without its callers. `proposed` at writing, accepted at the head of `D37.11`, the step that builds it. Amendable in place, labelled, while D37 is `in progress` ([the ledger](../plan/README.md#the-window)).

## Context

The starter has no column that holds money, and the first project that needs one would otherwise invent the convention table by table. Without one fixed convention, money drifts in predictable ways:

- a bare amount with an implied currency;
- three spellings of the same pair;
- a percentage stored as a float;
- a converted amount recomputed from a rate on every read.

Three mechanics shape the rest of this record. A JavaScript number is exact for integers only inside the safe-integer range. Postgres returns `bigint` and `numeric` as strings unless told otherwise. And a convention that holds no column yet must add no migration. Nothing in the starter holds money yet, so the pieces arrive with their tests and no caller (the plan's decision C).

## Decision

### 1. Money is a pair

Money is an integer amount in the currency's minor units, together with an ISO 4217 alphabetic code. An amount never travels or rests without its currency: not in a column, a wire field or a jsonb snapshot.

The accepted currencies, and the number of minor-unit digits each one has, are one table, `CURRENCY_MINOR_UNIT_DIGITS`, in `packages/contracts/src/money.ts` at the root of contracts, one code per line. The table includes a currency with no minor unit and one with three digits, so the helpers' suites prove the rule against the real table. A code outside the table is refused at a boundary and throws in a helper. No code divides by a hundred; it reads the table.

### 2. The shapes in contracts and on the wire

```ts
export const moneySchema = z.strictObject({ amount: z.int(), currency: currencySchema });
export const basisPointsSchema = z.int();   // signed: a discount is a negative rate
export const fxRateSchema = …;              // a positive decimal string, bounded
export const ROUNDING_MODES = [ … ] as const;
```

On the wire, a money field is that object, named for what it is, and `amount` is a JSON number. A fraction, a string or an integer outside the safe range is refused as `VALIDATION_ERROR`. The base shape admits a negative amount. A field that must not be negative, or that must hold one currency, narrows the base shape. The starter names no such currency: which currency a project charges in is that project's decision.

### 3. The column pair

`packages/db/src/schema/_money.ts` provides three functions:

- `moneyColumns(prefix)` declares a `<prefix>_amount` `bigint`, read in number mode, and a `<prefix>_currency` `char(3)`, both `not null`.
- `nullableMoneyColumns(prefix)` declares the same pair, nullable.
- `moneyChecks(tableName, prefix, table)` emits the pair's named checks: `<table>_<pair>_amount_safe`, `<table>_<pair>_currency_code` and, for a nullable pair only, `<table>_<pair>_both_or_neither`.

`moneyChecks` refuses a prefix the table does not carry, a half-nullable pair, a wrong table name and a name longer than Postgres's 63 bytes. A sign rule, or a rule that two pairs share a currency, is a check the table names itself.

The currency column is not a `pgEnum`. Zod holds membership in the table at the boundary, so accepting a new currency means editing contracts, not writing a migration. The helper declares no type and no table, so it adds no migration. Its unit tests read the SQL it emits.

### 4. A percentage is integer basis points

A markup, surcharge, discount or tax rate is an integer number of basis points. Its column is named `<x>_bps` and its field `<x>Bps`. `BASIS_POINTS_PER_UNIT` is the only place the ten thousand is written.

### 5. An exchange rate is exact, applied once, and stored with both amounts

A rate is a `numeric` column and a decimal string, never a float. It is stored with its date and its source, as `<x>_fx_rate`, `<x>_fx_date` and `<x>_fx_source`. The rate is the number of units of the original currency that one unit of the converted currency buys, so `converted = original ÷ rate`. That is the form a central bank publishes, and the stored figure is the published one.

A conversion happens at one named moment, and its result is stored. The row keeps the original pair, the converted pair and the rate's three fields. Nothing recomputes the converted amount on a read. Where no conversion took place, the three fields are null together, enforced by a check.

### 6. Arithmetic goes through pure helpers

The helpers are `addMoney`, `subtractMoney`, `multiplyMoney` (by a whole factor), `compareMoney`, `applyBps`, `convertMoney`, `moneyFromDecimal` and `moneyToDecimal`. They are pure and live beside the schemas, so the database package, the API and both apps reach them.

Mixing currencies is a defect and throws. It is not a validation result. The helpers compute in integers and throw rather than return a result outside the safe range. Some details settle edge cases:

- `applyBps` returns the part, not the total, so a markup is written `addMoney(x, applyBps(x, bps, mode))`.
- `convertMoney` refuses the amount's own currency.
- `moneyFromDecimal` is exact or it throws.
- `moneyToDecimal` is a wire format, not a display format.

### 7. Rounding is explicit and happens once

Every helper that divides takes a mode from `ROUNDING_MODES` as a required argument: half away from zero, half to even, up or down. An unknown mode throws even when the division is exact. The mode with no business rule behind it has a name, `UNGOVERNED_ROUNDING` (half away from zero), so a caller with no rule says so instead of leaving the argument out. Rounding is applied once, to the final amount, at the minor unit.

### 8. Direct arithmetic is a lint error

`noAmountArithmetic`, exported by `@repo/eslint-config`, is a list of `no-restricted-syntax` selectors. It refuses a binary operator, a compound assignment, an increment and a sign on a member named `amount`, whether the member is bare or behind `?.`, `!`, a cast or a `??` default. It lets a presence check against `null` or `undefined` through. Every shared config block that sets `no-restricted-syntax` spreads it, so the rule holds in the source of every workspace that extends them.

### 9. No display helper until a screen needs one

Neither SPA gains a `shared/lib/money.ts` door. A money formatter arrives with the first screen that shows an amount, and it formats from the table.

## Consequences

- A currency with no minor unit, or with three digits, needs no special case.
- The database refuses a malformed currency code, but not an unknown one. A well-formed code outside the table fails loudly in the helpers.
- A raw SQL read of an amount returns a string and must go through the same number mapping.
- The lint cannot see an amount taken out of its pair first, a truthiness test, or `+` building a string. Review covers those.
- Follow-ups belong to the first deliverable that stores a rate: the rates table, the accepted sources, and how a grid sorts and filters a money field.

## Alternatives considered

- **Decimal major units.** These are exact in Postgres but a string everywhere else, and nothing ties the number of fraction digits to the currency.
- **The amount as a string or a `bigint` on the wire.** This buys range nobody needs, at the cost of a parse in every client.
- **A `pgEnum` for the currency.** Accepting a currency would then need a migration.
- **Converting on read.** A corrected rate would rewrite an amount that was already agreed.
- **A money library.** It would add a runtime dependency to contracts, which ADR-0023 keeps to zod.
