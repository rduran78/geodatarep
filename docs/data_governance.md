# Data Governance Model

## Core Rules

`geodatarep` is append-only for published data. Existing raw evidence and canonical versions are immutable once committed.

Downstream users may read from `data/canonical` only. They must not write outputs, temporary data, or project-specific transformations back into this repository.

The canonical centroid publication `data/canonical/centroid/centroid_dynamic.csv` is frozen as `centroid_dynamic` version `v1_0`. It must be treated as immutable; corrections require a replacement version and metadata update.

## Versioning

Canonical versions use `vMAJOR_MINOR`.

- Increment `MAJOR` for schema changes, grain changes, methodology changes, or semantic changes.
- Increment `MINOR` for backward-compatible corrections, coverage additions, metadata improvements, or non-breaking contract refinements.
- Use date-based directories only for source snapshots when the source itself does not have a stable version.

## Immutability

Published canonical directories are never edited in place. If a defect is found, publish a replacement version and mark the older version as deprecated in metadata.

Raw evidence snapshots are copied only when they add provenance value beyond the canonical publication artifact. They must not be normalized, renamed internally, or manually edited after ingestion.

## Adding New Datasets

1. Decide whether a raw evidence copy is needed. If yes, create it under `data/raw/{domain}/{dataset_id}/{source_version_or_date}/`.
2. Add or update the relevant contract in `contracts/{domain}/`.
3. Create metadata in `metadata/datasets/{dataset_id}_{version}.yaml`.
4. Validate required fields, schema, row counts, encoding, and join keys where applicable.
5. Publish the approved dataset under `data/canonical/{domain}/{dataset_id}/{version}/`.
6. Record provenance in `metadata/provenance/`.

For unpartitioned canonical files with stable downstream paths, such as `data/canonical/centroid/centroid_dynamic.csv`, the dataset version must be recorded in metadata even when the path itself is not versioned.

## Deprecating Versions

Deprecated datasets remain in place. Their metadata status changes to `deprecated`, with:

- Replacement version.
- Deprecation date.
- Reason for deprecation.
- Known impact on downstream users.

## Contract Enforcement

Contracts are enforced before publication. A canonical dataset must declare:

- Dataset identifier and version.
- Owner or steward.
- Source location.
- Expected schema or file inventory.
- Required keys and semantic rules.
- Validation checks and pass/fail status.
- Known limitations.

Contract failures block publication unless an explicit exception is documented in metadata.

## Centroid Publications

Centroid datasets must document their coordinate source hierarchy, row grain, known missing rows, and any historical jurisdiction mappings. Historical geography rules used for centroid assignment are canonical reference data and must be stored under `data/canonical/reference/geoanalis_reference/historical_geography/`.
