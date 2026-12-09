## Context

- ddwg-essentials-film declares `requires-python = ">=3.12,<3.15"`, pins Python 3.12.16 in the Mise toolchain,
  and names `--python 3.12` in its tasks and in three gate commands.
- It binds ETHOS 0.2.0-beta.14, whose repository paradigm reads the Python version each repository
  declares instead of fixing one floor.
- It installs the filmkit engine from a release tag; that release declares `>=3.12,<3.15`, so 3.14
  lies inside it.

## Goals / Non-Goals

- **Goal**: the floor is 3.14 and 3.15 is not supported; the Mise pin lies inside the range and
  every task and gate runs it; both locks are regenerated; the resolved package versions stay.
- **Non-goal**: dmgr, which the owner keeps at 3.12; Python 3.15; moving the engine's tag.

## Decisions

### 3.14.10, not 3.14.11

- **Decision**: pin Python 3.14.10.
- **Why**: 3.14.11's tag was created 2026-12-08T12:24:15Z, less than 24 hours before this change,
  and Mise lists no build for it yet; 3.14.10 is the release the other repositories pin.

### The tasks and gates keep naming the interpreter

- **Decision**: replace `--python 3.12` with `--python 3.14` and keep the flag.
- **Why**: the pin stays explicit, so a later toolchain change cannot silently run another minor.

### The lock keeps its package versions

- **Decision**: regenerate the lock without upgrading.
- **Why**: this Change moves the interpreter, not the supply.

## Risks / Trade-offs

- The film's suite and gates must pass on 3.14; the proof runs them.
