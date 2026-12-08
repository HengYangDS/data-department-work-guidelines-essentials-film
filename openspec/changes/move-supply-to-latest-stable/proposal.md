## Why

On 8 December 2026 the owner asked that every repository ETHOS governs move its third-party
supply to the latest stable release, under the 24-hour release age each resolver already holds.
This repository's supply last moved on 29 November 2026; since then Prettier, `puppeteer-core`,
the `undici` override, `coverage`, the Node and uv releases and the hosted job's Mise have newer
stable releases. The move changes no source the film is built from, so it lands now in a Change of its
supply alone and the next edition builds on it.

## What Changes

- Move the exactly pinned npm packages to their latest stable releases at the 24-hour age:
  Prettier 3.10.2 instead of 3.10.1, `puppeteer-core` 25.19.0 instead of 25.17.0, and the `undici`
  override to 7.30.5 instead of 7.30.2; re-resolve `package-lock.json` with npm. 29 entries move,
  none added or removed, among them `sharp` 0.35.6 with its platform packages and `source-map-js`
  1.3.0.
- Move the development pin `coverage` to 7.18.0 and re-resolve `uv.lock` with `uv lock --upgrade`.
  It is the lock's only move.
- Move Node to 26.14.0 and uv to 0.13.13 in the Mise configuration and its lock.
- Run the hosted jobs with Mise 2026.12.4 from `[supply] mise_version`, through the pipelines ETHOS
  generates.

Held, each with the condition that lifts it:

- HyperFrames stays at 0.9.46: the engine v0.22.3 renders only with the HyperFrames its
  `RENDERER_VERSION` names and refuses a film that installs another (`require_renderer`), so a
  build with 0.10.17 stops at `stage-picture`. HyperFrames moves with the engine.
- `puppeteer-core` 26.0.0 and `@puppeteer/browsers` 3.3.1 stay held: HyperFrames 0.9.46 requires
  `puppeteer-core` ^25.10.0, and `puppeteer-core` 25.19.0 pins `@puppeteer/browsers` 3.3.0. Both
  move with HyperFrames, that is with the engine.
- Python stays at 3.12.16, the newest patch of the line this repository declares.
- The `filmkit` engine stays at its pinned release: it is this project's own engine, not
  third-party supply, and the next edition moves it.
- `jdx/mise-action` keeps its commit: ETHOS's CI model names it, and it moves with the next ETHOS
  binding.

Out of scope: the film's content, picture and sound sources, a new edition, a tag or a release, the
Mise floor `min_version`, and the GitLab guest's Mise.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The repository's checks, its production and its publication behave as before, so
`.openspec.yaml` sets `skip_specs: true`.

## Impact

`package.json`, `package-lock.json`, `pyproject.toml`, `uv.lock`, `.config/mise/config.toml`,
`.config/mise/mise.lock`, `.config/ci/verification.toml` and the generated `.github/workflows/ci.yml`.
`.gitlab-ci.yml` is generated again with the same bytes. The film of 1.0.2 stays as it is; a later
build renders with the moved supply. `tasks.md` is the sole progress ledger.
