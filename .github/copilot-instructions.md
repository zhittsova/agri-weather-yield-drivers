# Copilot Instructions for agri-weather-yield-drivers

## Repository Purpose

This repository builds an explainable weather to yield to soil risk pipeline and produces reporting outputs and map layers.

Primary artifacts:
- outputs/mart_yield_risk_by_region.csv
- outputs/map_layers/risk_zones.geojson
- outputs/figures/*.png

## Stack and Runtime

- Python 3.13
- uv workspace project with root orchestration and workspace members under packages/ and apps/
- Main package: packages/agri_yield_drivers
- CLI entrypoint: agri-yield (from agri_yield_drivers.cli:main)
- Quality tools: ruff, mypy (strict), pytest, pre-commit

## Important Repository Layout

- Makefile: canonical local command entrypoints
- pyproject.toml: workspace config, dependency groups, ruff/mypy/pytest settings
- .github/workflows/ci.yml: CI quality gate sequence
- .github/workflows/dispatch-content-handoff.yml: sends approved evidence metadata to `content-ops`
- publish/: stable external publication contract for control-plane intake
- content_artifacts/: internal evidence store retained during migration
- packages/agri_yield_drivers/src/agri_yield_drivers:
  - ingest/: data ingestion
  - features/: feature engineering
  - modeling/: model training and diagnostics
  - spatial/: geospatial outputs
  - pipeline.py: pipeline orchestration
  - cli.py: CLI command wiring
  - config.py: config and defaults
- tests/: root tests
- notebooks/: exploratory work only
- docs/: assumptions, methods, metrics, limitations, and data sources

## Command Contract (Always Follow)

Run commands from repository root.

Setup and dependency sync:
- make setup
- make sync

Quality checks:
- make format
- make lint
- make typecheck
- make test
- make check (runs format + lint + typecheck + test)

Pipeline commands:
- make demo
- make data
- make features
- make model
- make outputs

Use uv-managed commands only. Prefer make targets; otherwise use uv run.

## Required Validation Before Marking Work Complete

For most code changes, run:
- make lint
- make typecheck
- make test

For pipeline/data logic changes, also run:
- make demo

If any check is skipped, explicitly state what was skipped and why.

## Coding and Editing Conventions

- Keep changes minimal and scoped to the task.
- Preserve existing architecture (src layout, package boundaries, Makefile workflow).
- Maintain mypy strict compatibility: add type annotations for new or changed functions and avoid untyped defs.
- Follow ruff formatting defaults configured in pyproject.toml (double quotes, spaces).
- Respect configured line length (160) unless a narrower style already exists in a file.
- Prefer deterministic behavior in data/model logic; do not introduce hidden randomness.
- Keep reusable logic in packages/, not notebooks/.

## Dependency Rules

- Do not use pip install directly for project dependencies.
- Add dependencies with uv add in the correct scope:
  - Root group dependency: uv add --group <group> <package>
  - Package dependency: uv add --package <workspace-package> <package>
- After dependency changes, run make sync.

## CI Parity Requirements

CI currently executes:
1. make sync
2. make lint
3. make typecheck
4. make test

Keep local validation aligned with this order before proposing completion.

## Safety and Noise Reduction

- Do not edit generated or ephemeral directories unless the task explicitly requires it:
  - outputs/
  - _cache/
  - .venv/
  - .pytest_cache/
  - .ruff_cache/
  - .mypy_cache/
- Avoid broad refactors when a focused change is sufficient.
- When changing command behavior, update both Makefile and related documentation in README.md or DEVELOP.md.

## Publishing Contract

- Keep `publish/` aligned with the actual notebooks, docs, and outputs in this repo.
- During migration, `publish/` may reference files in `content_artifacts/` rather than duplicating them.
- Do not author final blog MDX or TSX here; this repo only exposes evidence and contract metadata.
