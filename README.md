# 🐔 Poultry Abnormal Behavior Datasets

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/YOUR_USERNAME/poultry-behavior-datasets?style=flat-square)](https://github.com/YOUR_USERNAME/poultry-behavior-datasets/stargazers)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![Website](https://img.shields.io/badge/Website-Live-blue?style=flat-square)](https://YOUR_USERNAME.github.io/poultry-behavior-datasets/)

> A curated catalogue of publicly available datasets for intelligent detection of **abnormal and general behaviors in poultry**, maintained as a companion resource to the review paper:  
> **"Research Progress of Intelligent Detection Technologies for Abnormal Poultry Behaviors"** *(under review)*

---

## 📋 Quick Navigation

- [🔴 Abnormal Behavior Datasets](#-abnormal-behavior-datasets) — datasets with explicit abnormal behavior annotations
- [🟡 General Behavior Datasets](#-general-behavior-datasets) — datasets for normal/general behavior, useful for pretraining and transfer learning
- [📊 Dataset Statistics](#-dataset-statistics)
- [➕ Contributing](#-contributing)
- [📖 Citation](#-citation)

---

## Background

Despite rapid growth in poultry health monitoring research, **publicly available annotated datasets remain extremely scarce** — a critical bottleneck identified in our review. Among 152 papers surveyed (2008–2026), fewer than 5% made their data or code openly available.

This repository aims to:
1. **Aggregate** all known public datasets in one place
2. **Standardize** metadata using fields that align with minimum reporting standards (see our Table 7)
3. **Enable** cross-farm generalization studies and reproducible benchmarking
4. **Grow** via community contributions over time

---

## 🔴 Abnormal Behavior Datasets

> Datasets containing **explicit annotations of abnormal behaviors**: feather pecking, lameness, heat stress, panic/piling, disease signs, mortality, or feeding/drinking anomalies.

| ID | Year | Behavior Type | Species | Modality | Housing | Age (days) | Size | Annotation | Availability | Paper | Data |
|----|------|--------------|---------|----------|---------|-----------|------|------------|-------------|-------|------|
| [Mao22] | 2022 | Distress vocalization | Layer hens | Acoustic | Stacked cage | — | 5,336 clips | Audio labels | ✅ Open | [RSI](https://doi.org/10.1098/rsif.2021.0921) | [GitHub](https://github.com/AnimalBehaviourVideoProcess/Poultry-Distress-Vocalization-Analysis) |
| [Has24] | 2024 | Distress vocalization | Broiler | Acoustic | — | — | — | Audio labels | ✅ Open | [JBD](https://doi.org/10.1186/s40537-024-00985-8) | [Link](https://github.com/mhassan1900/poultry-audio) |
| [Li19] | 2021 | Feather pecking / fighting | Layer hens | RGB | Floor | — | Multi-class | BBox | ⚠️ Request | [HBND](—) | — |
| [Nas22] | 2022 | Lameness / gait | Broiler | RGB | Floor | — | 9,412 imgs / 400 videos | Keypoints + class | ⚠️ Request | [CEA](https://doi.org/10.1016/j.compag.2022.106931) | — |
| [Fod23] | 2023 | Lameness / gait kinematics | Broiler | RGB + Depth | Floor | — | — | Keypoints + gait score | ⚠️ Request | [PS](https://doi.org/10.1016/j.psj.2023.102787) | — |
| [Wu26] | 2026 | Mortality detection | Layer hens | RGB + Thermal | Commercial | — | 45,000 hens, 4 days | BBox | ⚠️ Request | [IF](https://doi.org/10.1016/j.inffus.2026.103787) | — |
| [Cua22] | 2022 | Disease signs (Newcastle) | Broiler | Acoustic | — | — | — | Audio labels | ⚠️ Request | [CEA](https://doi.org/10.1016/j.compag.2022.106740) | — |

**Legend:**  
✅ Open — freely downloadable  ⚠️ Request — available upon author request  ❌ Not available

> **Is your dataset missing?** Please [open an issue](https://github.com/YOUR_USERNAME/poultry-behavior-datasets/issues/new?template=add_dataset.md) or submit a PR!

---

## 🟡 General Behavior Datasets

> Datasets annotated for **normal/general poultry behaviors** (feeding, drinking, resting, locomotion, etc.). Useful as pretraining bases or for transfer learning to abnormal behavior detection.

| ID | Year | Behavior Types | Species | Modality | Housing | Age (days) | Size | Annotation | Availability | Paper | Data |
|----|------|---------------|---------|----------|---------|-----------|------|------------|-------------|-------|------|
| [Wan23] | 2023 | Multiple behaviors | Layer hens | RGB | Floor | — | — | BBox + class | ⚠️ Request | [FP](https://doi.org/10.3389/fphy.2023.1139976) | — |
| [Far21] | 2021 | Pose / behaviors | Broiler | RGB | Floor | — | — | Keypoints | ⚠️ Request | [CEA](https://doi.org/10.1016/j.compag.2021.106391) | — |
| [Zho26] | 2026 | Heat stress behaviors | Layer hens | RGB | Floor | — | 20,000 imgs, 300 hens | BBox + level | ⚠️ Request | [CEA](https://doi.org/10.1016/j.compag.2026.111433) | — |
| [Yin26] | 2026 | Multiple behaviors | Muscovy duck | RGB + IoT | Floor | — | — | BBox + class | ⚠️ Request | [CEA](https://doi.org/10.1016/j.compag.2026.111788) | — |
| [Bao21] | 2021 | Mortality / disease | Broiler | Wearable IMU | Floor | — | Large-scale leg ring | Sensor + class | ⚠️ Request | [MBE](https://doi.org/10.3934/mbe.2021365) | — |

---

## 📊 Dataset Statistics

| Attribute | Abnormal Behavior | General Behavior |
|---|---|---|
| Total datasets | 7 | 5 |
| Fully open | 2 (29%) | 0 (0%) |
| RGB visual | 4 | 4 |
| Acoustic | 3 | 0 |
| Wearable/IMU | 0 | 1 |
| Thermal/multimodal | 1 | 0 |
| With cross-farm validation | 0 | 0 |

> This table updates automatically. Last updated: **2026-07**.

### Coverage Gaps (What We Need Most)

Based on our review, the following combinations have **zero public datasets**:

- 🔴 Feather pecking with event-level temporal annotations
- 🔴 Lameness with multi-farm cross-validation splits
- 🔴 Panic/piling events (extremely rare, high welfare impact)
- 🔴 Feeding/drinking anomaly time-series
- 🔴 Any behavior dataset with leave-one-farm-out splits provided
- 🔴 Multimodal datasets (RGB + acoustic + thermal simultaneously)

---

## Metadata Schema

Each dataset entry follows this schema (aligned with our **Minimum Reporting Standards**, Table 7 in the review paper):

```yaml
id: Mao22                          # AuthorYY format
year: 2022
behavior_type:                     # from: feather_pecking | lameness | heat_stress |
  - distress_vocalization          #   panic_piling | disease_signs | mortality | feeding_anomaly
                                   #   | general_behavior
species: layer_hen                 # broiler | layer_hen | duck | turkey | other
modality:                          # rgb | acoustic | thermal | depth | imu | rfid | multimodal
  - acoustic
housing: stacked_cage              # floor | cage | stacked_cage | free_range | aviary
age_range: null                    # [start_days, end_days] or null
dataset_size:
  clips: 5336
annotation_type: audio_labels      # bbox | keypoint | segmentation | audio_label | timeseries
cross_farm_split: false            # whether pre-defined cross-farm splits are provided
code_available: true
data_url: "https://github.com/..."
paper_doi: "10.1098/rsif.2021.0921"
notes: "One of only two fully open datasets in the field."
```

The full machine-readable data lives in [`data/abnormal_datasets.tsv`](data/abnormal_datasets.tsv) and [`data/general_datasets.tsv`](data/general_datasets.tsv).

---

## ➕ Contributing

We welcome contributions! There are three ways to add a dataset:

### Option 1: Open an Issue (easiest)
Click [➕ Add a Dataset](https://github.com/YOUR_USERNAME/poultry-behavior-datasets/issues/new?template=add_dataset.md) and fill in the template.

### Option 2: Submit a Pull Request
1. Fork this repository
2. Edit `data/abnormal_datasets.tsv` or `data/general_datasets.tsv`
3. Follow the column schema exactly
4. Submit a PR with a brief description

### Option 3: Email
Contact us at `YOUR_EMAIL` with the subject line `[Dataset Submission] DatasetName`.

### Inclusion Criteria

**For the Abnormal Behavior table**, a dataset must:
- [ ] Contain at least one annotated abnormal behavior category (see behavior types above)
- [ ] Have a linked paper (preprint is acceptable)
- [ ] Be obtainable (open, or available upon reasonable request to authors)
- [ ] Involve poultry (chicken, duck, turkey, or similar)

**For the General Behavior table**, additionally:
- [ ] Annotations must go beyond simple presence/absence (e.g., bbox, keypoint, or temporal label)
- [ ] Dataset must be relevant to behavior monitoring (not pure counting or morphology)

---

## 📖 Citation

If you use this catalogue in your research, please cite our review paper:

```bibtex
@article{yourname2026poultry,
  title   = {Research Progress of Intelligent Detection Technologies for Abnormal Poultry Behaviors},
  author  = {Author1 and Author2 and Author3},
  journal = {Computers and Electronics in Agriculture},
  year    = {2026},
  note    = {Under review}
}
```

And if you find the dataset catalogue specifically useful, please also star ⭐ this repository so others can find it.

---

## Related Resources

- [SmartFarmingLab Field Dataset Survey](https://smartfarminglab.github.io/field_dataset_survey/) — RGB datasets for crop/field computer vision
- [Awesome Animal Behaviour](https://github.com/topics/animal-behavior) — broader animal behavior resources
- [FAANG Livestock Datasets](—) — general livestock monitoring datasets

---

## License

Dataset metadata in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual datasets retain their original licenses — please check each dataset's terms before use.

---

<p align="center">Maintained by [Your Lab Name] · Contributions welcome · Last updated July 2026</p>
