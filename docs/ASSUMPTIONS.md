# Assumptions

This project treats weather, soil, and yield signals as explanatory regional
drivers rather than causal proof.

- Regional joins are only as precise as the source geography and temporal
coverage allow.
- Notebook outputs are generated artifacts under `outputs/`; they are not
tracked in Git.
- Publishing validation must use regenerated or attached artifacts for the
specific source SHA.
