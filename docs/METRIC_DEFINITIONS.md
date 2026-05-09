# Metric Definitions

- `rainfall_total`: seasonal rainfall aggregate for the selected region and
  season.
- `rainfall_deficit`: difference between observed rainfall and the rolling
  seasonal baseline.
- `gdd`: growing degree day proxy derived from daily mean temperature.
- `max_dry_spell_days`: longest consecutive dry period within the season.
- `risk_zone`: downstream categorical region assignment derived from weather,
  soil, and yield signals.

Metric formulas and coverage checks should be verified against the notebook
lineage before publication.
