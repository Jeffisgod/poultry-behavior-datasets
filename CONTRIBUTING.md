# Contributing Guide

We welcome all contributions — new datasets, corrections to existing entries, and improvements to documentation.

## Before You Submit

1. **Search existing entries** — check both TSV files to avoid duplicates
2. **Verify availability** — confirm the dataset or paper is actually accessible
3. **Check inclusion criteria** — see the criteria in README.md

## Adding a Dataset via TSV (Recommended for PRs)

Edit `data/abnormal_datasets.tsv` or `data/general_datasets.tsv` directly.  
Add one row per dataset. Follow the column order exactly:

```
id | year | behavior_type | species | modality | housing | age_start | age_end | size_description | annotation_type | cross_farm_split | code_available | data_availability | data_url | paper_doi | notes
```

**Column values:**

| Column | Accepted values |
|--------|----------------|
| `behavior_type` | `feather_pecking`, `lameness`, `heat_stress`, `panic_piling`, `disease_signs`, `mortality`, `feeding_anomaly`, `distress_vocalization`, `multiple_behaviors`, `general_behavior` — separate multiple with `;` |
| `species` | `broiler`, `layer_hen`, `duck`, `turkey`, `muscovy_duck`, `other` |
| `modality` | `rgb`, `thermal`, `depth`, `acoustic`, `imu`, `rfid`, `multimodal` — separate multiple with `;` |
| `housing` | `floor`, `cage`, `stacked_cage`, `free_range`, `aviary`, `other` |
| `data_availability` | `open`, `request`, `unavailable` |
| `cross_farm_split` | `true` or `false` |
| `code_available` | `true` or `false` |

Use empty string (no characters between tabs) for unknown/not reported fields.

## Correcting an Existing Entry

Submit a PR or open an issue with:
- The dataset `id`
- Which field is incorrect
- The correct value with a source

## Questions?

Open a [Discussion](https://github.com/YOUR_USERNAME/poultry-behavior-datasets/discussions) or email `YOUR_EMAIL`.
