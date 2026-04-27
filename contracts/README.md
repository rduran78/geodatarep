# Contracts

Contracts are normative rules for canonical datasets. They define required files, schema expectations, key semantics, validation checks, and downstream access rules.

## Active Contracts

| Domain | Contract | Dataset |
| --- | --- | --- |
| centroid | `centroid/centroid_dynamic_contract_v1_0.json` | `centroid_dynamic` v1_0 |
| geospatial | `geospatial/shapefiles_contract_v1_0.json` | `historical_blocks_geospatial` v1_0 |
| reference | `reference/geoanalis_reference_contract_v1_0.json` | `geoanalis_reference` v1_0 |
| trade | `trade/geotrade_s2_contract_v5_0.json` | `geotrade_s2` v5_0 |

Contracts are read-only after publication. Any schema or semantic change requires a new contract version and corresponding metadata update.
