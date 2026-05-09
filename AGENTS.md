# AGENTS.md

## Purpose

This repository is a source-of-truth project repo in the publishing platform.

It owns:

- notebooks and analytical code
- outputs, figures, and source datasets
- evidence packs and internal milestone artifacts
- the external publication contract under `publish/`

It does not own:

- publication briefs
- audience-platform briefs
- styled public candidates
- final site-native MDX or TSX

## Publishing boundary

- `content_artifacts/` remains the internal evidence store during migration.
- `publish/` is the stable external contract consumed by `content-ops`.
- `blog-astro-react` owns the final rendered representation.
