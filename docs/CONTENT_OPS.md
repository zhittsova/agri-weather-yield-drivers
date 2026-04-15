# Content Ops Handoff

This project repo is the evidence producer for the cross-repo publishing system.

## What this repo owns

- notebooks and reusable analytical code
- raw outputs, figures, chart specs, and citations
- evidence packs
- milestone reports
- final internal reports

## What this repo does not own

Public publishing state is no longer tracked in notebook prose or in ad hoc
social drafts. `content-ops` owns:

- publication briefs
- audience-platform briefs
- styled candidates
- approvals
- publish ledger records

`blog-astro-react` remains the public publishing surface.

## Legacy social drafts

`docs/LINKEDIN_CONTENT.md` remains available as a working draft reference, but it
is no longer the source of truth for release orchestration. The typed handoff
artifacts under `content_artifacts/` replace it for operational use.

## Release policy

- Release policy is scope-aware, not one-size-fits-all. The canonical source of
  truth is the `release_matrix` in `publish/project.yaml` and the corresponding
  `content-ops` manifest.
- Every released notebook should map to a dedicated blog post plus an
  infographic handoff packet, with one to two social posts per platform when
  the release wave includes social derivatives.
- Every released project should map to a project page, project overview blog
  post, project infographic, slide deck, project-level social packs, and a
  paper/whitepaper track when warranted by the evidence and review standard.
- Packages and apps are first-class release scopes. Each can produce a dedicated
  blog post plus one to two social posts per platform in the release matrix.
- `llms.txt` stays site-level in the public site repo.
