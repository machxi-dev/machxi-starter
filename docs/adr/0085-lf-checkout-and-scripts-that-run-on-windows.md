# ADR-0085: The tree is checked out with LF, the repository's scripts run on Windows, and the lock is bounded by its caller and released on a kill

- Status: proposed
- Date: 2026-11-28
- Supersedes: none. Additive: [ADR-0082](0082-lanes-on-one-machine-and-one-main.md) §2's lock stands as decided, and §3 below adds how a wait is bounded and how a lock is let go when its holder is stopped.

> Written 2026-11-28 by `/scope` for D37 ([`docs/plan/0037-platform-give-back.md`](../plan/0037-platform-give-back.md)), from machxi-ship's ADR-1012 at `ce5499b5`, rewritten as if decided here. `proposed` at writing; accepted at the head of step 2, the step that builds it.

## Context

A step ends green on the step check ([ADR-0082](0082-lanes-on-one-machine-and-one-main.md) §2), whose first link runs the script tests and `docs:check`. On a Windows clone with git's installer default, `core.autocrlf=true`, that link is red on an untouched `main`, so no step can end there.

- **A checkout writes CRLF.** `.gitattributes` pins three places to LF, each after the failure it prevents: the generated digests, `CLAUDE.md`, and the migrations ([ADR-0078](0078-backend-closing-wave.md) §1). Everything else follows the clone's setting, while generated blocks are compared byte for byte against LF output and the router plugin rewrites each SPA's route tree with LF, which git then reports as modified. A path-by-path list finds the next byte-compared file the same way, after it lands.
- **Script tests hand git the null device as its global config**, so that no global configuration reaches a test. Git for Windows refuses that path.
- **A failed file is named with the platform's separator** and passed on in that form.
- **Scripts spawn through a shell on Windows with an argument array.** The shell joins the arguments unquoted, so a path with a space arrives as two, and Node prints a deprecation warning that a caller reads as the command's output.
- **The lock cannot be bounded by its caller, and a kill leaves its command running.** A package script hands `scripts/with-lock.mjs` no flag, so a caller that may itself wait only so long is cut off from outside with nothing said. A `SIGTERM` reaches the direct child alone, not the runner's own children. A stop the process cannot hear — a kill, and on Windows every stop — ends the holder and leaves its command running outside the lock, beside the next waiter that takes the lock over.

The scripts were built and gated on Linux, so nothing reported any of it.

## Decision

### 1. Every text file is checked out with LF, on every platform

```
# .gitattributes — above the path-specific lines
* text=auto eol=lf
```

Git decides what is text, stores it with LF as it already does, and writes LF into the working tree whatever a clone's `core.autocrlf` says. The path-specific pins stay with their reasons: they name files whose bytes something compares, and they outlive this line if it is ever narrowed. Prettier's `endOfLine` stays `auto`; with LF on disk it writes LF.

### 2. The repository's scripts run on Windows as they do on Linux

A script under `scripts/`, and its test, keeps four rules. `scripts/portable.mjs` holds the helpers, and a script reaches them rather than restating them.

- **No path that exists on one platform only.** A test that keeps global git configuration out names an empty file in its own temporary directory. A test that runs a documented shell command takes the POSIX shell from git's own layout (`posixShell()`), since a PowerShell session has `git` on its `PATH` and not `sh`.
- **A file is named with forward slashes** wherever it is printed, compared or passed to another tool (`toPosix()`).
- **A child is spawned without a shell** (`spawnCommand(command, args, options)`). The command is resolved along `PATH` first. An executable is spawned directly with its arguments as an array; a batch file — `pnpm`, `turbo` — through the command interpreter, on a command line quoted by the helper. `shell: true` is not used.
- **A directory is compared in the operating system's own spelling of it**, resolved natively on both sides, since git answers with a long name where Windows hands out a short one.

### 3. The lock's wait is the caller's to bound, and a stopped holder releases it

- **The wait limit is read from the environment** — `MACHXI_LOCK_TIMEOUT=<seconds> pnpm test`, beside the script's `MACHXI_LOCKS_HELD` and renamed with the brand by `scripts/rename.mjs`, — and `--timeout` wins over it. A value that is not a number of seconds above zero is refused, not read as no limit. A wait that reaches the limit fails naming the holder and whose limit it was, and the command does not run.
- **A signal the process hears ends the command's whole tree**, read from the process table before anything in it is ended, and the lock is released once the command has gone.
- **A stop it cannot hear is seen by a guard.** Taking a lock starts a second, detached, silent process that watches the holder. When the holder is gone and the lock is still its, the guard ends the command's tree, waits a grace period, kills what is left, and only then releases the lock in the holder's name. On Windows the tree is read with each process's creation time, since a process keeps the id of a parent that has gone and ids are given out again. The guard leaves when the lock is released or taken over. A nested call under a lock its tree already holds starts none.

### 4. What holds it

`scripts/portable.test.mjs` reads `git ls-files --eol` and fails on a tracked text file that is not LF, and on a text file that no `eol=lf` attribute reaches — a Linux runner checks out LF whatever `.gitattributes` says, so it would not notice §1's line going. The same case proves the line end to end in a temporary repository whose `core.autocrlf` is `true`. `scripts/with-lock.test.mjs` proves §3: the caller's limit, and a command stopped from outside taking its children with it and releasing the lock. `gate.yml` has no Windows job, so the Windows half is proved on the operator's machine, at the step that builds this record and at every ship's run of the gate there (ADR-0082 §2).

## Consequences

- A clone made before this record keeps its CRLF files until they are checked out again: `git rm --cached -r -q . && git reset --hard` on a clean tree, stated beside the line in `.gitattributes`. The step that builds it renormalises the index in the same commit.
- An editor that writes CRLF produces a diff `git add` normalises away. The generated route trees stop appearing as modified after a dev server starts.
- A command killed from outside no longer runs on beside the next lane's under the same lock. Each held lock costs one idle process that polls.
- Nothing proves Windows on a push. A script change that breaks it is found at the next step on a Windows machine, not in the pull request's run.

## Alternatives considered

- **A pin per path, as before.** Each new byte-compared file is a new red check on Windows, found after it lands.
- **`core.autocrlf=false` in each clone.** A setting per machine that the repository cannot state or check; a new worktree or clone starts without it.
- **Building on Linux only**, in cloud sessions or WSL. It leaves a Windows operator unable to close a step on the machine that runs the dev stack.
- **A Windows job in `gate.yml`.** It would prove §4's second half on every push, at the price of a second runner for the whole gate. Deferred, not declined: the first regression that reaches `main` unnoticed is the argument for it.
- **Leaving a killed holder to the next waiter's takeover.** The lock is freed, and the command it guarded runs on beside the one that took it.
