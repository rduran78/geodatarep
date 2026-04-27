# Validation

This folder is reserved for validation scripts, reports, and release check outputs.

## Current Validation Status

Validation evidence is currently recorded in:

- dataset metadata under `metadata/datasets/`
- contracts under `contracts/`
- provenance under `metadata/provenance/source_mapping_2026_04_27.md`

Future validation scripts should check:

- required file inventories from contracts
- JSON/YAML parseability
- canonical schema and key uniqueness
- geospatial sidecar completeness
- centroid coordinate ranges and source values
- parquet readability and annual file coverage
