# Dataset Catalog

## Active Canonical Datasets

| Dataset | Version | Domain | Canonical Path | Contract | Metadata |
| --- | --- | --- | --- | --- | --- |
| `centroid_dynamic` | v1_0 | centroid | `data/canonical/centroid/centroid_dynamic.csv` | `contracts/centroid/centroid_dynamic_contract_v1_0.json` | `metadata/datasets/centroid_dynamic_v1_0.yaml` |
| `geoanalis_reference` | v1_0 | reference | `data/canonical/reference/geoanalis_reference/v1_0/json` | `contracts/reference/geoanalis_reference_contract_v1_0.json` | `metadata/datasets/geoanalis_reference_v1_0.yaml` |
| `geotrade_s2` | v5_0 | trade | `data/canonical/trade/geotrade_s2/v5_0/parquet` | `contracts/trade/geotrade_s2_contract_v5_0.json` | `metadata/datasets/geotrade_s2_v5_0.yaml` |
| `historical_blocks_geospatial` | v1_0 | geospatial | `data/canonical/geospatial/historical_blocks/v1_0` | `contracts/geospatial/shapefiles_contract_v1_0.json` | `metadata/datasets/historical_blocks_geospatial_v1_0.yaml` |

## Controlled Reference Artifacts

| Artifact | Path | Purpose |
| --- | --- | --- |
| Historical jurisdiction centroid rules | `data/canonical/reference/geoanalis_reference/historical_geography/historical_jurisdiction_centroid_rules_v1_0.json` | Documents historical mappings used by `centroid_dynamic`. |
| ISO geospatial source decisions | `data/canonical/geospatial/historical_blocks/v1_0/iso_geospatial_sources.json` | Documents one geospatial sourcing decision per ISO in `centroid_dynamic`. |

## Known Exceptions

- `centroid_dynamic` has 10 missing coordinate rows for `ANS` in 2015-2024, documented in its metadata and contract.
