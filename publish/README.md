# Publish Contract

This directory is the stable external publication contract for `content-ops`.

Use it for:

- project metadata
- evidence-pack entrypoints
- claim registry
- report pointers
- visual asset pointers

During migration, the canonical internal evidence remains under `content_artifacts/`.
`publish/` should reference those files rather than duplicate notebook-era material.

Generated outputs under `outputs/` are canonical artifact locations, but they are
not tracked in Git. Consumers must regenerate them for the requested `source_sha`
or read them from an attached artifact store before validating output-backed
claims.
