## Why

The repository declares and runs ETHOS 0.2.0-beta.12, which embeds OpenSpec 2.0.0. On 28 November
2026 the owner asked that every repository ETHOS governs run OpenSpec at its latest stable release.
The repository declares no OpenSpec of its own, so it runs the copy that its ETHOS release embeds.
0.2.0-beta.14, published on 7 December 2026, embeds OpenSpec 2.3.0, the latest stable release on npm
(published on 2 December 2026). On 28 November 2026 the owner exempted ETHOS's own releases from the
24-hour release age that third-party supply keeps.

The films stay as released in 1.0.2: this Change moves the ETHOS pin only, and changes nothing the
films are built from. The film maintainer agreed that this lane binds the release now.

What 0.2.0-beta.13 and 0.2.0-beta.14 change that bears on this repository (a selection; the
releases' changelog entries are the full lists):

- The `openspec` gate runs OpenSpec 2.3.0. From 2.2.0 on, a Change whose MODIFIED requirement grows
  past 500 characters fails OpenSpec's own validation; this Change modifies no requirement.
- **BREAKING** in ETHOS: ETHOS supports macOS and Linux only, and its distribution needs Python
  3.14. The repository's pin already takes only the Linux and macOS rows, and the runtime carries
  its own interpreter, so the repository keeps the Python 3.12.16 that the films select.
- **BREAKING** in ETHOS: `ethos land --release` derives its tag from `VERSION`. A closeout, which
  aligns `main` with `dev` under the repository's `accepted_ff` mirror, creates no tag. This Change
  releases nothing, and `VERSION` stays 1.0.2.
- The CI model that adopters render from pins `jdx/mise-action` v5.3.0 instead of v5.2.7. The
  repository's GitHub workflow is a projection of that model, so it takes the new pin.

## What Changes

- Replace the 0.2.0-beta.12 rows of the `http:ethos` declaration in `.config/mise/config.toml` with
  the `linux-arm64`, `linux-x64` and `macos-arm64` rows of the declaration published with
  0.2.0-beta.14, and lock again with native `mise lock`.
- Bind the repository family to the 0.2.0-beta.14 runtime with the locked console's `hook install`,
  keeping 0.2.0-beta.12 as the rollback.
- Apply the projection patch that `ethos lane project` previews: `.github/workflows/ci.yml` takes
  `jdx/mise-action` v5.3.0 by its commit; no other line of either workflow changes.
- Name 0.2.0-beta.14, OpenSpec 2.3.0 and `jdx/mise-action` v5.3.0 in the Changelog's `Unreleased`
  line that records the ETHOS release.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The bind changes the governance runtime, not the films or their build, so `skip_specs: true`
applies.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `.github/workflows/ci.yml`, `CHANGELOG.md` and
the repository-common runtime selection under the Git common directory. Out of scope: any film
source, picture, narration or content, any other supply, a release of the films, and whether the
repository is retired after the next edition of the DDWG film, which the owner decides.
