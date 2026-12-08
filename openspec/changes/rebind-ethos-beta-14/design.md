## Context

See [proposal.md](proposal.md). The rebind follows ETHOS's successor-first adopter cutover: bind the
release in the lane, prove, publish for review, land, and publish the accepted head. The runtime
selection lives in the Git common directory, so binding in the lane moves the whole repository
family at once, and the predecessor stays as the rollback until the landing is accepted.

## Goals / Non-Goals

**Goals:**

- Run every gate and lifecycle command of the repository, locally and in the hosted jobs, on
  0.2.0-beta.14, and so run OpenSpec 2.3.0.
- Keep the 0.2.0-beta.12 runtime as the rollback until the landing is accepted.

**Non-Goals:**

- Changing any film source, script, cast, manifest, picture, test or gate.
- Moving other supply; the weekly fleet wave carries supply moves.
- Releasing the films or creating a tag.

## Decisions

1. **The declaration rows come from the release.** The three rows equal those of
   `ethos-0.2.0-beta.14.mise.toml`, whose bytes are checked against the asset's published digest,
   and each archive checksum equals that archive's published digest. Alternative considered: copying
   the rows from another governed repository that already binds 0.2.0-beta.14; rejected as the
   source, and used only as a cross-check.
2. **The installed runtime must equal its manifest.** `hook install` refuses with
   `hook_runtime_payload_mismatch` when the installed runtime holds a file its manifest does not
   list, which a run of its interpreter without `-B` can leave. The lane compares the installed
   files with the manifest's inventory before it binds, and its own previews run that interpreter
   with `-B`.
3. **The Changelog names the bound release.** The repository's Changelog records each ETHOS rebind
   in its `Unreleased` line about the ETHOS release, as the earlier rebinds did.

## Risks / Trade-offs

- [A gate that passed under 0.2.0-beta.12 fails under 0.2.0-beta.14] → The lane runs the
  repository's check and the full proof before it proposes. A failure is repaired at its owner, or
  the family binds the retained 0.2.0-beta.12 runtime again.
- [The CI model's move to `jdx/mise-action` v5.3.0 changes the generated workflows] → The change
  enters only as the exact patch that `ethos lane project` previews.

## Migration Plan

Move the declaration, lock, install and bind; check the projections, run the repository's check and
prove the archived head; then propose, read both forges' review runs, land and publish `dev` and
`main`. To roll back, bind the retained runtime from a Work Lane with the current console's
`hook install --runtime <0.2.0-beta.12 runtime> --reason <text>` and restore the declaration rows.
