# Naming Conventions

## Directories

- Use lowercase `snake_case`.
- Use stable domain names: `trade`, `reference`, `geospatial`, `centroid`.
- Use canonical versions in the form `vMAJOR_MINOR`.
- Use source snapshot dates in the form `YYYY_MM_DD`.

## Files

- Preserve original source filenames inside `data/raw` when raw evidence is retained.
- Canonical files may preserve original source filenames when downstream compatibility depends on them.
- Metadata files use `{dataset_id}_{version}.yaml`.
- Contract files use `{subject}_contract_vMAJOR_MINOR.json`.
- Centroid publications use descriptive lowercase filenames such as `centroid_dynamic.csv` with version recorded in metadata.

## Prohibited Names

The following directory names are not allowed:

- `sandbox`
- `temp`
- `tmp`
- `analysis`

These names indicate exploratory or temporary work and are outside the scope of a canonical repository.
