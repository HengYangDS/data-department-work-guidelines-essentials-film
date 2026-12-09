## Why

ddwg-essentials-film declares Python `>=3.12,<3.15` and pins 3.12.16. On 2026-12-09 the owner asked that the
repositories still on 3.12 follow Symphron to 3.14, with dmgr alone staying at 3.12. This repository
already binds ETHOS 0.2.0-beta.14, whose paradigm lets each repository declare its own Python
version, so only its own declaration and toolchain move.

## What Changes

- `pyproject.toml` declares `requires-python = ">=3.14,<3.15"`, and `uv.lock` is regenerated for it.
- The Mise toolchain pins Python 3.14.10 and `mise.lock` is regenerated; every task calls
  `uv … --python 3.14` where it called 3.12.
- The gate commands in `system/gates.toml` call `--python 3.14`.

**BREAKING**: the supported range narrows; an install on 3.12 or 3.13 is refused.

## Capabilities

### New Capabilities

- `toolchain`: the supported interpreter range is declared once, and the pinned interpreter lies in
  it.

### Modified Capabilities

None.

## Impact

- `pyproject.toml`, `.config/mise/config.toml`, `.config/mise/mise.lock`, `system/gates.toml`,
  `uv.lock`.
- Out of scope: dmgr, which the owner keeps at 3.12; Python 3.15; the filmkit engine and its tag.
