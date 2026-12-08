## Why

On 8 December 2026 the owner asked that every repository ETHOS governs move its third-party
supply to the latest stable release, under the 24-hour release age each resolver already holds.
This repository's supply last moved on 29 November 2026; since then HyperFrames, Prettier, the
`undici` override, `coverage`, the Node and uv releases and the hosted job's Mise have newer stable
releases. The move changes no source the film is built from, so it lands now in a Change of its
supply alone and the next edition builds on it.

## What Changes

- Move the exactly pinned npm packages to their latest stable releases at the 24-hour age:
  HyperFrames 0.10.17 instead of 0.9.46, Prettier 3.10.2 instead of 3.10.1, and the `undici`
  override to 8.14.1 instead of 7.30.2; re-resolve `package-lock.json` with npm. 31 entries move,
  none added or removed, among them `sharp` 0.35.6 with its platform packages and `source-map-js`
  1.3.0.
- Move the development pin `coverage` to 7.18.0 and re-resolve `uv.lock` with `uv lock --upgrade`.
  It is the lock's only move.
- Move Node to 26.14.0 and uv to 0.13.13 in the Mise configuration and its lock.
- Run the hosted jobs with Mise 2026.12.4 from `[supply] mise_version`, through the pipelines ETHOS
  generates.

Held, each with the condition that lifts it:

- `puppeteer-core` stays at 25.19.0 and `@puppeteer/browsers` at 3.3.0: HyperFrames 0.10.17
  requires `puppeteer-core` ^25.10.0, and `puppeteer-core` 25.19.0 pins `@puppeteer/browsers`
  3.3.0. Both move when a HyperFrames release accepts `puppeteer-core` 26.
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
