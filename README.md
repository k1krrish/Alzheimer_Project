# Alzheimer_Project

Clinical data analysis and adaptive 3D MRI preprocessing pipeline for Alzheimer's Disease (AD) classification using the **OASIS Cross-Sectional** dataset.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/k1krrish/Alzheimer_Project/blob/main/Alzheimer_Project.ipynb)

---

## Notebook Walkthrough

The entire workflow is contained in [`Alzheimer_Project.ipynb`](./Alzheimer_Project.ipynb) and is organized into the following stages:

| Stage | What Happens in the Notebook | Key Output |
| :--- | :--- | :--- |
| **1. Environment & File Discovery** | Mounts Google Drive (`/content/drive`) and scans `/content` to locate the OASIS clinical `.xlsx` files. | Verifies paths to `oasis_cross-sectional-5708aa0a98d82080.xlsx` and MRI folders. |
| **2. Clinical Data Loading & MRI Alignment** | Loads the OASIS clinical Excel sheet, extracts `OAS1_*` subject IDs, drops rows with missing values (`SubjectID`, `CDR`, `Age`, `M/F`, `MMSE`), and matches each subject to its corresponding MRI directory in `disc1`. Maps `CDR > 0` to `1` (AD) and `CDR == 0` to `0` (HC). | `master_df` with **25 unique matched subjects** (`13` Healthy Control, `12` Alzheimer's Disease). |
| **3. Exploratory Data Analysis (EDA)** | Visualizes clinical distributions and feature relationships across `master_df`. | 4 plots: **Age Distribution by Target Class**, **MMSE vs. Age by Gender & Dementia Status**, **Pearson Correlation Heatmap**, and **MMSE Split Violin Plot**. |
| **4. Adaptive 3D MRI Preprocessing** | Runs `get_improved_brain_slices()` on raw `.img`/`.nii` volumes via `nibabel` to replace arbitrary center-slice selection with an information-maximizing 3-slice stack. | Converts raw `(256, 256, 128, 1)` MRI volumes into normalized `(3, 224, 224)` `float32` tensors + side-by-side comparison plot for `OAS1_0003`. |

---

## Preprocessing Details (`get_improved_brain_slices`)

1. **4D to 3D Handling:** Extracts the primary 3D volume (`vol[:, :, :, 0]`) when a 4th dimension is present.
2. **Adaptive Slice Selection:** Evaluates slices across the middle 50% of the z-axis (`25%` to `75%`), scoring each slice by `tissue_ratio * variance` to find the most informative slice (`best_z`), then selects 3 slices: `[best_z - 4, best_z, best_z + 4]`.
3. **Intensity Normalization:** Clips each slice to its 5th–95th percentile range and scales intensities to `[0.0, 1.0]`.
4. **Foreground Cropping & Sizing:** Trims empty background borders around the brain tissue and fits each slice into a `(224, 224)` canvas, stacked into a `(3, 224, 224)` tensor ready for downstream 2D CNN/vision models.

---

## Dataset Summary

- **Dataset:** OASIS Cross-Sectional (`disc1` + clinical metadata `.xlsx`)
- **Matched Subjects:** 25 (`target = 0`: 13 HC, `target = 1`: 12 AD)
- **Columns in `master_df`:** `Subject`, `ID`, `Age`, `Gender`, `MMSE`, `CDR`, `target`, `mri_folder`

---

## Tech Stack

- **Environment:** Google Colab (Python)
- **Neuroimaging:** `nibabel`
- **Data Processing:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`

---

## How to Run

1. Open the notebook in Google Colab using the badge at the top.
2. Place the OASIS `disc1` MRI folder and clinical `.xlsx` file in your Google Drive under `/MyDrive/Alzheimer_Project/` (or update `drv_path` and `excel_path` in the notebook).
3. Run the cells to generate `master_df`, EDA plots, and preprocessed `(3, 224, 224)` MRI tensors.
