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

- Every released notebook should map to one blog post plus LinkedIn and X copy.
- Every released project should map to a project page, blog post, slide deck,
  social posts, and either a research paper or a formal whitepaper/report.
- `llms.txt` stays site-level in the public site repo.
