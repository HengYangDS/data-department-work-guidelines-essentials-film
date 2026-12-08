Every command named here is light, except the repository's check and the full proof at the archived
head: each of those runs as the child of a host ticket. No task changes a film source, script, cast,
manifest, picture, test or gate.

## 1. Supply

- [x] 1.1 Replace the 0.2.0-beta.12 rows of the `http:ethos` declaration with the `linux-arm64`,
      `linux-x64` and `macos-arm64` rows of `ethos-0.2.0-beta.14.mise.toml`, under a comment that
      names the release and the rows it takes, and lock again with native `mise lock http:ethos`.
      Done when each row equals the published row byte for byte, each archive checksum equals that
      archive's published digest, the lock holds 0.2.0-beta.14 for every platform entry for which it
      held 0.2.0-beta.12, its diff changes only `http:ethos`, and it keeps `lockfile_version = 3`.
- [x] 1.2 Install the locked supply with `mise install --locked`, compare the installed runtime's
      files with its manifest's inventory, and bind the repository family to the 0.2.0-beta.14
      runtime with the locked console's `hook install`, keeping 0.2.0-beta.12 as the rollback. Done
      when CURRENT names the 0.2.0-beta.14 runtime and ROLLBACK the 0.2.0-beta.12 runtime, and
      `ethos status --json` in the lane reports the lane ready.

## 2. CI

- [x] 2.1 Check the generated CI files against their projections under 0.2.0-beta.14, and apply
      exactly the patch that `ethos lane project --json` previews. Done when the patch changes only
      the `jdx/mise-action` line of `.github/workflows/ci.yml` and
      `ethos lane project --check --json` reports both projections conforming.

## 3. Record and check

- [x] 3.1 In the Changelog's `Unreleased` section, name ETHOS 0.2.0-beta.14 instead of
      0.2.0-beta.12, OpenSpec 2.3.0 and `jdx/mise-action` v5.3.0 in the line that records the ETHOS
      release. Done when the Markdown format check passes.
- [x] 3.2 Run the repository's check on the lane head. Done when `mise run check` passes.
      At `51e8f8a` it passes: 39 Node tests, 13 Python tests and the Markdown check.

## Workflow follow-up

- Archive this Change and prove the archived head once.
- Publish the proposal, wait for both forges' review jobs (the GitLab pipeline as the child of one
  host ticket until its last guest job ends), land, publish `dev` and `main`, and read the protected
  jobs back; then retire the lane.
