# geodatarep

`geodatarep` is the canonical, version-controlled geodata repository for approved trade, reference, and geospatial datasets used by downstream analytical projects.

This repository is a production data layer, not an analysis workspace. Its purpose is to centralize approved datasets, enforce data contracts and metadata standards, preserve provenance, and provide read-only inputs to downstream projects.

## Scope

This repository contains:

- Approved canonical trade data snapshots.
- Canonical reference definitions used across projects.
- Approved geospatial source snapshots and standardized geospatial releases.
- Canonical dynamic centroid outputs for country and historical jurisdiction analysis.
- Dataset metadata, provenance records, and data contracts.
- Validation expectations for published datasets.

This repository does not contain:

- Exploratory notebooks.
- Project-specific analysis.
- Temporary files, scratch files, or sandbox folders.
- Derived figures, reports, dashboards, or model outputs.
- Unapproved transformations that have not passed validation.

## Folder Structure

```text
geodatarep/
|-- README.md
|-- .gitattributes
|-- .gitignore
|-- contracts/
|   |-- centroid/
|   |   `-- centroid_dynamic_contract_v1_0.json
|   |-- geospatial/
|   |   `-- shapefiles_contract_v1_0.json
|   |-- reference/
|   |   `-- geoanalis_reference_contract_v1_0.json
|   `-- trade/
|       `-- geotrade_s2_contract_v5_0.json
|-- data/
|   |-- raw/
|   |   |-- reference/
|   |   |   `-- geoanalis_reference/
|   |   |       `-- 2026_04_27/
|   |   |           `-- original/
|   |   `-- geospatial/
|   `-- canonical/
|       |-- centroid/
|       |   |-- centroid_dynamic.csv
|       |   `-- centroid_dynamic_metadata.yaml
|       |-- trade/
|       |   `-- geotrade_s2/
|       |       `-- v5_0/
|       |           `-- parquet/
|       |-- reference/
|       |   `-- geoanalis_reference/
|       |       |-- historical_geography/
|       |       |   `-- historical_jurisdiction_centroid_rules_v1_0.json
|       |       `-- v1_0/
|       |           `-- json/
|       |               |-- codes.json
|       |               |-- country_code_iso.json
|       |               |-- data_dictionary.ai.json
|       |               |-- descripcion_tabla_blocks.json
|       |               |-- sitc2-2digit.json
|       |               |-- sitc2-3digit.json
|       |               |-- sitc2-4digit.json
|       |               |-- trade_blocks_01.json
|       |               |-- trade_blocks_02_historic.json
|       |               `-- UN-Regions.json
|       `-- geospatial/
|           `-- historical_blocks/
|               `-- v1_0/
|                   |-- iso_geospatial_sources.json
|                   |-- metadata.json
|                   |-- cshapes_standard/
|                   |-- cshapes_cow/
|                   |-- ne_countries_10m/
|                   |-- ne_countries_110m/
|                   `-- ne_map_subunits/
|-- metadata/
|   |-- datasets/
|   |   |-- centroid_dynamic_v1_0.yaml
|   |   |-- geotrade_s2_v5_0.yaml
|   |   |-- geoanalis_reference_v1_0.yaml
|   |   `-- geolocks_external_pending.yaml
|   |-- provenance/
|   |   `-- source_mapping_2026_04_27.md
|   `-- templates/
|       `-- dataset_metadata_template.yaml
|-- docs/
|   |-- dataset_catalog.md
|   |-- data_governance.md
|   |-- naming_conventions.md
|   `-- publication_checklist.md
`-- validation/
    `-- README.md
```

## Naming Conventions

All names must be lowercase ASCII except where preserving an original filename is required for traceability.

- Directory names use `snake_case`.
- Dataset identifiers use `domain_dataset`.
- Canonical versions use `vMAJOR_MINOR`, for example `v5_0`.
- Date-based source snapshots use `YYYY_MM_DD`.
- Metadata files use `{dataset_id}_{version}.yaml`.
- Contracts use `{subject}_contract_vMAJOR_MINOR.json`.
- Original source filenames may be preserved inside `data/raw` when the files are retained as evidence.

No directory may be named `sandbox`, `temp`, `tmp`, or `analysis`.

## Versioning Logic

Canonical dataset versions are immutable.

- `MAJOR` changes indicate schema, grain, methodology, or meaning changes.
- `MINOR` changes indicate backward-compatible corrections, documentation additions, or coverage updates.
- Source snapshots use ingestion date when the upstream source does not already provide a stable version.
- Existing canonical versions are never overwritten. A replacement must be published as a new version.

## File Placement Mapping

| Provided source | Repository placement | Treatment |
| --- | --- | --- |
| `C:\Python\Geoanalis_Data\canonicalization\outputs\approved\version_5_0\parquet` | `data/canonical/trade/geotrade_s2/v5_0/parquet/` | Copied without modifying originals. Published as canonical trade dataset `geotrade_s2`, version `v5_0`. No duplicate raw copy is kept because the source is already an approved canonical export. |
| `C:\Python\Geoanalis_Data\reference\json` | `data/canonical/reference/geoanalis_reference/v1_0/json/` | Copied without modifying originals. Published as canonical reference definitions `geoanalis_reference`, version `v1_0`. |
| `C:\Python\Geoanalis_Data\reference\original` | `data/raw/reference/geoanalis_reference/2026_04_27/original/` | Copied as raw source evidence only. Canonical reference publication uses the JSON definitions. |
| `C:\Python\Geoanalisis\data\incoming\trade_s2_v001\raw\reference\codes.csv` | `data/canonical/reference/geoanalis_reference/v1_0/json/codes.json` | Converted from CSV to JSON records. Published as part of canonical reference definitions `geoanalis_reference`, version `v1_0`. |
| `C:\Python\Geoanalisis\data\incoming\trade_s2_v001\raw\reference\descripcion_tabla_blocks.csv` | `data/canonical/reference/geoanalis_reference/v1_0/json/descripcion_tabla_blocks.json` | Converted from CSV to JSON records. Preserves source columns and block descriptions. |
| `C:\Python\Geoanalis_Data\historical_blocks\data\external` | `data/canonical/geospatial/historical_blocks/v1_0/` | Copied without modifying originals. Published as canonical geospatial layer package `historical_blocks_geospatial`, version `v1_0`. |
| `C:\Python\common\data_contracts\shpfiles_contract.json` | `contracts/geospatial/shapefiles_contract_v1_0.json` and `data/canonical/geospatial/historical_blocks/v1_0/metadata.json` | Refactored so reusable shapefile rules live in the contract and dataset-specific paths live with the canonical geospatial package metadata. |
| `C:\Python\Geoanalis_Data\Centroids\data\ready\centroid_dynamic.csv` | `data/canonical/centroid/centroid_dynamic.csv` | Copied without modifying the frozen output. Published as canonical centroid dataset `centroid_dynamic`, version `v1_0`. |
| `C:\Python\Geoanalis_Data\Centroids\metadata\centroid_dynamic_v1_0.yaml` | `data/canonical/centroid/centroid_dynamic_metadata.yaml` and `metadata/datasets/centroid_dynamic_v1_0.yaml` | Copied as dataset metadata for the frozen centroid publication. |
| Historical jurisdiction centroid rules | `data/canonical/reference/geoanalis_reference/historical_geography/historical_jurisdiction_centroid_rules_v1_0.json` | Published as canonical reference rules documenting historical mappings such as `SUN -> RUS`, `ANT -> ANS`, and direct historical `ETH`/`SDN`. |
| ISO-level geospatial source decisions | `data/canonical/geospatial/historical_blocks/v1_0/iso_geospatial_sources.json` | Published as the controlled ISO-to-geometry sourcing specification for all ISO codes in `centroid_dynamic`. |

## Data Lifecycle

1. Ingestion: approved publication artifacts are copied directly into `data/canonical`; unstandardized evidence is copied into `data/raw` only when it adds provenance value.
2. Registration: every dataset receives a metadata record in `metadata/datasets`.
3. Validation: files are checked against their declared contract, expected schema, naming rules, and provenance requirements.
4. Publication: approved datasets are copied or promoted into `data/canonical`.
5. Consumption: downstream projects read only from `data/canonical`.
6. Deprecation: obsolete versions remain available but are marked deprecated in metadata.

## Data Contract Philosophy

Data contracts define the expectations that make a dataset safe for reuse. A contract should specify schema, required fields, key semantics, allowed values where applicable, spatial join expectations, and validation diagnostics.

Contracts are normative. Metadata is descriptive. Provenance records are evidentiary. A canonical dataset is only complete when all three exist.

## Contributor Rules

- Never modify files in `data/raw` or any existing canonical version.
- Never overwrite a published version.
- Add new datasets through a new versioned directory.
- Add or update metadata before publication.
- Record source path, copy date, owner, validation status, and known limitations.
- Use Git LFS for binary data files listed in `.gitattributes`.
- Keep analytical code, notebooks, temporary exports, and project outputs outside this repository.
- Downstream projects must treat this repository as read-only.

## Downstream Usage

Python example:

```python
from pathlib import Path
import pandas as pd

repo = Path(r"C:\Python\geodatarep")
trade_dir = repo / "data" / "canonical" / "trade" / "geotrade_s2" / "v5_0" / "parquet"

df_2024 = pd.read_parquet(trade_dir / "S2_2024.parquet")
```

R example:

```r
library(arrow)

repo <- "C:/Python/geodatarep"
trade_dir <- file.path(repo, "data", "canonical", "trade", "geotrade_s2", "v5_0", "parquet")
df_2024 <- read_parquet(file.path(trade_dir, "S2_2024.parquet"))
```

Reference JSON example:

```python
from pathlib import Path
import json

path = Path(r"C:\Python\geodatarep\data\canonical\reference\geoanalis_reference\v1_0\json\UN-Regions.json")
regions = json.loads(path.read_text(encoding="utf-8"))
```

Dataset catalog:

`docs/dataset_catalog.md`

Country code reference example:

```python
from pathlib import Path
import json

path = Path(r"C:\Python\geodatarep\data\canonical\reference\geoanalis_reference\v1_0\json\country_code_iso.json")
country_codes = json.loads(path.read_text(encoding="utf-8"))
```

Reference code list example:

```python
from pathlib import Path
import json

path = Path(r"C:\Python\geodatarep\data\canonical\reference\geoanalis_reference\v1_0\json\codes.json")
codes = json.loads(path.read_text(encoding="utf-8"))
```

Trade block description example:

```python
from pathlib import Path
import json

path = Path(r"C:\Python\geodatarep\data\canonical\reference\geoanalis_reference\v1_0\json\descripcion_tabla_blocks.json")
block_descriptions = json.loads(path.read_text(encoding="utf-8"))
```

Dynamic centroid example:

```python
from pathlib import Path
import pandas as pd

path = Path(r"C:\Python\geodatarep\data\canonical\centroid\centroid_dynamic.csv")
centroids = pd.read_csv(path)
```

Historical geography rules example:

```python
from pathlib import Path
import json

path = Path(r"C:\Python\geodatarep\data\canonical\reference\geoanalis_reference\historical_geography\historical_jurisdiction_centroid_rules_v1_0.json")
rules = json.loads(path.read_text(encoding="utf-8"))
```

## Publication Standard

A dataset is publishable when:

- The source path, copy method, and publication decision are recorded in metadata.
- The canonical version exists under `data/canonical`.
- A metadata file exists under `metadata/datasets`.
- Applicable contracts exist under `contracts`.
- Provenance is recorded under `metadata/provenance`.
- Binary files are covered by `.gitattributes`.
- No temporary or analysis folders are introduced.
