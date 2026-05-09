# Methods

The analysis pipeline combines weather stress indices, soil-proxy features, and
regional yield observations into explainable risk-zone artifacts.

Canonical method lineage:

- ingest and profile weather, soil, and yield inputs
- compute seasonal rainfall, temperature, growing degree day, and dry-spell
  features
- join regional soil and yield features
- fit explainable models and interaction diagnostics
- publish generated marts, figures, and map layers as evidence artifacts

Final public prose is generated downstream from typed publication briefs, not
directly from notebook narrative.
