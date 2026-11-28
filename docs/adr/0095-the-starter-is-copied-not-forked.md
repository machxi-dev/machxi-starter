# ADR-0095: The starter is copied, not forked — no starter remote, no merge, no upstreaming, no scripted bootstrap (supersedes ADR-0065, 0082 and 0084 in part — deltas)

- Status: proposed
- Date: 2026-11-28
- Supersedes (at the step that makes each delta true):
  - [ADR-0065](0065-starter-lifecycle.md) §1. The delta: a project made from the starter is a plain copy, with no `starter` remote and no merge from it. The rule that a fork never edits an inherited record goes, together with the reason it restored to [ADR-0050](0050-adr-lifecycle-and-verification.md) rule 5, and so does the registry question deferred to a third fork.
  - ADR-0065 §3. The delta: nothing is carried and nothing is journal for a downstream repository. `docs/plan/**` loses `merge=ours`, and `docs/forking.md` goes.
  - ADR-0065 §4. The delta: nothing is upstreamed, and `docs/upstreaming.md` goes with its generic test.
  - ADR-0065 §5's hygiene for the documents that travel. The delta: a step number, a date or a bare record range in `.claude/**` or `CLAUDE.md` is no longer refused, and the `/bootstrap` bullet goes.
  - [ADR-0082](0082-lanes-on-one-machine-and-one-main.md) §4's starter merge. The delta: the starter-merge command and `scripts/merge-attributes.test.mjs` go.
  - [ADR-0084](0084-fork-readiness.md) §1. The delta: no `pnpm bootstrap`, `/bootstrap`, rehearsal or `test:fork`.
  - ADR-0084 §2. The delta: there is no journal removal after a merge that no longer happens.

  Every parent stands for everything not named here, in particular:
  - ADR-0065 §2's tag and changelog per deliverable, as carried by [ADR-0081](0081-build-versions.md);
  - §5's single place for window state, and the digests;
  - §6's licence;
  - ADR-0082 §4's lane files and `union` merges;
  - ADR-0084 §1's link check, as amended at its D36.5;
  - ADR-0084 §3.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)) on the operator's decision of the same day that the fork lifecycle is retired, with machxi-ship's closing record at `ce5499b5` as the precedent for what goes. `proposed` at writing, accepted at the head of `D37.13`, the step that builds it, where each parent's status line names this record. Amendable in place, labelled, while D37 is `in progress` ([the ledger](../plan/README.md#the-window)).

## Context

ADR-0065 made this repository a fork base. A project was a clone with a `starter` remote. It merged `starter/main` from time to time, kept its own journal through merge attributes, and sent generic features back by re-implementation. ADR-0084 then scripted the journal reset and proved the merge with a rehearsal on every push.

The one project made that way has closed its side. machxi-ship's ADR-1050 removed its starter remote, its seams' tests, its bootstrap family and its merge attributes. It came back once by hand, as D37's inventory, and the operator decided that it would not happen again.

With no downstream repository merging from this one, what the machinery protects is gone. That machinery includes two guides, a bootstrap script with a skill, a rehearsal the gate runs uncached, a merge-attributes test, the `merge=ours` attribute on the journal, and hygiene that forbids step numbers and dates in the files that travel. It still has costs: an uncached root task in every gate, and two guides that every change to the journal's shape must keep true.

The starter's process is moving to the Slipway plugin in the same deliverable. A later step's process record will supersede the process chain whole. This record decides none of that.

## Decision

Deltas on the parents named above. Everything else each parent decides stands, and is in force as part of this record.

### 1. A project is a copy

A project made from the starter copies the tree, with or without its history, and renames itself with `scripts/rename.mjs` as `docs/rebranding.md` describes ([ADR-0064](0064-brand-seams.md)). From then on it is a separate repository. It adds no `starter` remote, merges nothing from this one, and owes it nothing.

The records it copied are its own corpus, amended or superseded under its own lifecycle. What it keeps of this repository's journal, records and process is its own decision. The starter writes no procedure for it.

### 2. Nothing is upstreamed

A change that a project made and the starter wants is the starter's own change. It is scoped here like any other, from whatever the project shows. There is no generic test, no "owed upstream" note and no `docs/upstreaming.md`.

### 3. The fork machinery goes

The following are deleted, together with their `package.json` scripts and `turbo.json` tasks:

- `docs/forking.md` and `docs/upstreaming.md`;
- `scripts/bootstrap.mjs` with its test, `/bootstrap` and `pnpm bootstrap`;
- `scripts/fork-rehearsal.test.mjs` with `pnpm test:fork` and the `test` task's dependency on it;
- `scripts/merge-attributes.test.mjs`.

`.gitattributes` drops `docs/plan/** merge=ours`. No repository defines its driver, so for a lane merge the attribute already behaves as a text merge, and removing it changes nothing a lane observes. `merge=union` on `docs/plan/*.notes.md` and `docs/CHANGELOG.md` stays, under ADR-0082 §4's rule: one writer each, appends only, and no driver defined in any clone.

`CLAUDE.md` loses "merged from afterwards" and the fork-supersedes rule. The README loses its fork paragraphs.

### 4. The hygiene that existed for travel goes

`pnpm docs:check` no longer refuses a step number, a date or a bare record range in `.claude/**` or `CLAUDE.md`. Its other rules stand:

- window state is stated in one place and linked everywhere else;
- the ledger's shape, the lane files, the specs and the digests are checked;
- a relative link to a missing file is refused, now because it is broken, not because a fork would carry it.

A frozen record that links to a deleted guide keeps the link as history, and the check names it in its list of allowed broken links, with this record as the reason.

## Consequences

- The gate loses its one uncached root task, and a change to the journal's shape no longer has two guides and a rehearsal to keep true.
- `scripts/rename.mjs` and `docs/rebranding.md` remain the one thing the starter gives a copy beyond its tree.
- The records that describe the fork lifecycle (ADR-0065, 0082 §4 and 0084) keep their text as history. Their status lines name this record.
- A project copied before this record keeps whatever machinery it copied. Nothing here reaches it.

## Alternatives considered

- **Keeping the guides, with the journal reset swapped for `slipway init`.** That keeps two documents and a procedure for a merge nobody runs. Declined by the operator.
- **Leaving the machinery to break.** A rehearsal that tests a dead path still costs every gate, and a guide that is wrong is worse than none. Declined by the operator.
- **Adopting machxi-ship's seam model as the starter's own.** No project merges from the starter, so a seam protects no merge (the plan's decision D).
