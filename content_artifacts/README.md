# Content artifacts

Typed handoff assets for the cross-repo content pipeline.

Immutable stage order:

1. `evidence_pack`
2. `milestone_report`
3. `final_internal_report`

Downstream stages live in `content-ops`:

4. `publication_brief`
5. `audience_platform_brief`
6. `styled_candidate`
7. `approved_publish_record`

This repo should only publish evidence-grade artifacts. Public copy generation is
derived later from these files.
