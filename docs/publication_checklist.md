# Publication Checklist

Use this checklist before publishing or replacing a canonical dataset.

1. Confirm source path and publication decision.
2. Place approved files under `data/canonical`.
3. Retain raw evidence under `data/raw` only when it adds provenance value.
4. Add or update the dataset contract under `contracts`.
5. Add or update dataset metadata under `metadata/datasets`.
6. Record source mapping in `metadata/provenance`.
7. Update `README.md` and `docs/dataset_catalog.md`.
8. Validate required file inventory, parseability, schema, primary keys, and known exceptions.
9. Confirm large binary files are covered by `.gitattributes`.
10. Treat the published version as immutable after release.
