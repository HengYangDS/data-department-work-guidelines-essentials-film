## 1. The moves

- [ ] 1.1 Move the npm pins and the `undici` override the proposal names and re-resolve
      `package-lock.json` with `npm install --package-lock-only` and
      `npm update --package-lock-only`. Done when the lock diff holds only version moves, every
      `resolved` URL is on `registry.npmjs.org` and every entry keeps its integrity.
- [ ] 1.2 Move `coverage` in `pyproject.toml` and re-resolve `uv.lock` with `uv lock --upgrade`.
      Done when `uv lock --check` passes and the lock's only move is that pin.
- [ ] 1.3 Move Node and uv with `mise upgrade --bump node uv`. Done when the Mise configuration and
      its lock name Node 26.14.0 and uv 0.13.13 and `mise lock` checks every target.
- [ ] 1.4 Move `[supply] mise_version` to 2026.12.4 and apply exactly the patch that
      `ethos lane project --json` previews. Done when `ethos lane project --check --json` reports
      the projections conforming, the patch changes only the GitHub job's Mise line and
      `.gitlab-ci.yml` is byte-identical.

## 2. Checks at the moved supply

- [ ] 2.1 Run `mise install --locked`, `mise run bootstrap` and `mise run check` in the lane. Done
      when each passes.
- [ ] 2.2 **Heavy.** Build both editions with `mise run film:build` on the lane's head as the child
      of one host ticket, then run `mise run film:compare`. Done when the build and its verification
      pass and the comparison with the released 1.0.2 is recorded.
- [ ] 2.3 Record the move under Changed in the Changelog's Unreleased section, with the holds and
      the result of task 2.2. Done when the Markdown format check and
      `openspec validate move-supply-to-latest-stable --strict` pass.

## Workflow follow-up

- The full ETHOS proof runs on the archived head under one host ticket, and the hosted runs on both
  Forges qualify the head before it lands.
