# Alzheimer's Disease Analysis & MRI Preprocessing (OASIS)

An end-to-end exploratory data analysis (EDA) and adaptive 3D MRI preprocessing pipeline for Alzheimer's Disease (AD) classification using the **OASIS Cross-Sectional** dataset.

---

## Overview

This project combines clinical metadata with structural brain MRI scans (`Analyze`/`NIfTI` format) to prepare clean, model-ready inputs for Alzheimer's Disease detection:

- **Clinical & MRI Alignment:** Automatically matches clinical records (Age, Gender, MMSE, CDR) with corresponding subject MRI directories (`OAS1_*`).
- **Binary Classification Target:** Maps Clinical Dementia Rating (`CDR > 0`) to **AD (1)** and `CDR == 0` to **Healthy Control / HC (0)**.
- **Exploratory Data Analysis:** Generates demographic distributions, MMSE vs. Age clinical profiles, Pearson correlation heatmaps, and split violin plots.
- **Adaptive 3D MRI Slice Extraction:** Replaces arbitrary center-slice selection with an information-maximizing slice selector (`tissue_ratio × variance`) and outputs normalized `(3, 224, 224)` tensors ready for 2D vision backbones.

---

## Dataset Summary

- **Source:** OASIS Cross-Sectional (`oasis_cross-sectional`)
- **Matched Subset:** 25 unique subjects
  - **Healthy Control (`target = 0`):** 13 subjects
  - **Alzheimer's Disease (`target = 1`):** 12 subjects
- **Clinical Features:** `Subject`, `ID`, `Age`, `Gender`, `MMSE` (Mini-Mental State Examination), `CDR` (Clinical Dementia Rating), `mri_folder`
- **Raw MRI Volume Shape:** `(256, 256, 128, 1)`

---

## MRI Preprocessing Pipeline

The `get_improved_brain_slices()` function transforms raw 3D/4D `.img` / `.nii` volumes into `(3, 224, 224)` tensors:

1. **Adaptive Slice Selection:** Scans the middle 50% of the z-axis (`25%` to `75%`) and scores each slice by `tissue_ratio * variance` to locate the most informative anatomical slice (`best_z`), then extracts a 3-slice stack: `[best_z - 4, best_z, best_z + 4]`.
2. **Percentile Normalization:** Clips voxel intensities between the 5th and 95th percentiles and scales values to `[0.0, 1.0]`.
3. **Foreground Cropping:** Removes empty background margins around the brain tissue.
4. **Standardized Output:** Formats the 3 selected slices into a `(3, 224, 224)` `float32` tensor compatible with standard pretrained CNN/ViT models.

---

## Tech Stack

- **Python** (Google Colab)
- **Neuroimaging:** `nibabel`
- **Data & Math:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/k1krrish/](https://github.com/k1krrish/)<your-repo-name>.git
cd <your-repo-name>
