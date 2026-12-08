## 1. The moves

- [x] 1.1 Move the npm pins and the `undici` override the proposal names and re-resolve
      `package-lock.json` with `npm install --package-lock-only` and
      `npm update --package-lock-only`. Done when the lock diff holds only version moves, every
      `resolved` URL is on `registry.npmjs.org` and every entry keeps its integrity. 29
      entries moved, none added or removed; HyperFrames stays at 0.9.46 and `undici` moves to
      7.30.5 because the engine refuses any other HyperFrames (`require_renderer`).
- [x] 1.2 Move `coverage` in `pyproject.toml` and re-resolve `uv.lock` with `uv lock --upgrade`.
      Done when `uv lock --check` passes and the lock's only move is that pin. `coverage`
      7.17.5 moved to 7.18.0; nothing else in the lock changed.
- [x] 1.3 Move Node and uv with `mise upgrade --bump node uv`. Done when the Mise configuration and
      its lock name Node 26.14.0 and uv 0.13.13 and `mise lock` checks every target. Node
      moved from 26.13.1 and uv from 0.13.10.
- [x] 1.4 Move `[supply] mise_version` to 2026.12.4 and apply exactly the patch that
      `ethos lane project --json` previews. Done when `ethos lane project --check --json` reports
      the projections conforming, the patch changes only the GitHub job's Mise line and
      `.gitlab-ci.yml` is byte-identical. The patch (SHA-256
      `d1951803d34bc220f03dea6eded1917757c8ae2667ff8c1a2d0d801b1c1698ce`) changes that line alone.

## 2. Checks at the moved supply

- [x] 2.1 Run `mise install --locked`, `mise run bootstrap` and `mise run check` in the lane. Done
      when each passes. `mise run check`'s parts pass: 39 picture tests, the Markdown format
      check and 13 Python tests.
- [x] 2.2 **Heavy.** Build both editions with `mise run film:build` on the lane's head as the child
      of one host ticket, then run `mise run film:compare`. Done when the build and its verification
      pass and the comparison with the released 1.0.2 is recorded. Build 13:17:30 exit=0 at
      e9e37ff7, technical verification pass for zh and en; the comparison is recorded in
      `build/evidence/reproduction/report.json` and fails on the audio layer of all eight films
      while every other layer holds: the container is identical, every frame is above the 45 dB
      floor (lowest 52.36 dB) and both editions' narration WAVs match `content/release.json` byte
      for byte. The audio difference is the host FFmpeg: the rebuild ran 9.1, and the 1.0.2
      clean-clone reproduction records 9.0.2 (`~/projects/ddwg-essentials-film/build/evidence/
reproduction/v1.0.2-clean-clone/report.json`); FFmpeg 9.1 was installed 2026-11-24 11:53,
      after the 1.0.2 release of 11-17. The move changes no film source.
- [x] 2.3 Record the move under Changed in the Changelog's Unreleased section, with the holds and
      the result of task 2.2. Done when the Markdown format check and
      `openspec validate move-supply-to-latest-stable --strict` pass. Both pass at 13:4x.

## Workflow follow-up

- The full ETHOS proof runs on the archived head under one host ticket, and the hosted runs on both
  Forges qualify the head before it lands.
