## Context

See [proposal.md](proposal.md). Each resolver already holds the 24-hour release age in its own
configuration: Mise's `minimum_release_age = "24h"`, npm's `min-release-age=1` in
`.config/npm/npmrc` and uv's `exclude-newer = "24 hours"`. Each direct dependency is pinned exactly,
so a newer release enters only when a pin changes; the two locks hold the transitive packages.
`.config/ci/verification.toml` holds the hosted jobs' Mise in `[supply] mise_version`, and ETHOS's
common model generates the pipelines from it.

The supply reaches the film in two places: HyperFrames renders every picture through
`puppeteer-core` and its browser, and `sharp` reads images; the narration runs the `filmkit` engine,
whose own pins are exact, so in this repository's lock no engine package moves with this Change.

## Goals / Non-Goals

**Goals:**

- Every third-party pin and every locked package at its latest stable release that is at least 24
  hours old when the resolvers run, except the holds the proposal names.
- A rebuild of both editions at the moved supply, so that a change in the picture chain is seen
  before the next edition builds on it.

**Non-Goals:**

- Moving the `filmkit` engine, the Python line or any gate, check or runner declaration.
- Re-releasing the film: the rebuild describes the moved supply, it does not replace 1.0.2.

## Decisions

1. **Each resolver writes its own lock.** npm writes `package-lock.json` from the moved pins with
   `npm install --package-lock-only` and then `npm update --package-lock-only`, uv writes `uv.lock`
   with `uv lock --upgrade`, and `mise upgrade --bump node uv` writes the Mise configuration and its
   lock. Each resolver's own age refuses a younger release. Compared: a version list applied by
   hand, which could not be trusted to satisfy the locks' integrity fields.
2. **`puppeteer-core` follows HyperFrames.** HyperFrames 0.9.46 declares `puppeteer-core`
   ^25.10.0; a direct 26.0.0 would install a second copy beside the one HyperFrames drives. The film
   keeps one browser driver at 25.19.0, the newest 25 release, and the 3.3.0 of
   `@puppeteer/browsers` that it pins. Compared: taking 26.0.0, which the owner's direction would
   otherwise ask for, at the cost of two drivers of different majors in one picture build.
3. **HyperFrames stays with the engine, and `undici` stays on HyperFrames' line.** The engine
   v0.22.3 renders only with the HyperFrames its `RENDERER_VERSION` names, 0.9.46, and refuses a
   film that installs another (`require_renderer`); the first build of the sibling film's lane
   stopped at `stage-picture` with 0.10.17 installed. HyperFrames 0.9.46 pins `undici` 7.30.1, and
   the override selects 7.30.5, the newest 7 release at the 24-hour age. Compared: HyperFrames
   0.10.17 with `undici` 8.14.1, which the engine refuses; and moving the engine, which the
   Non-Goals exclude.
4. **The hosted Mise moves through the projection.** Only `[supply] mise_version` changes by hand;
   the generated workflow takes exactly the patch that `ethos lane project` previews.
5. **The film is built with the moved supply.** `mise run check` runs the picture and Python tests
   without rendering; `film:build` renders and verifies both editions, and `film:compare` states
   what the build shows against the released 1.0.2.

## Risks / Trade-offs

- [`puppeteer-core` 25.19 or `sharp` 0.35.6 changes a frame] → the rebuild's picture validation names every
  changed file, and the comparison with 1.0.2 states the difference before the next edition.
- [Mise 2026.12.4 changes the hosted bootstrap] → the hosted runs on both Forges qualify it before
  landing.

## Migration Plan

The Change lands on `dev` in its own lane and ships with the next edition. Rollback is the revert of
its commits; no stored state changes.
