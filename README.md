# MiniProject 1 — Neural Spike Modeling & Laptop Market Analysis

This repository contains two Python data-analysis and modeling notebooks developed for MiniProject 1:

1. **`Q1_neural_spikes.ipynb`** — Stochastic simulation, statistical/visual comparison, and `unittest` verification of three neuronal firing patterns (**Regular**, **Irregular**, and **Bursting**).
2. **`Q2_laptop_analysis.ipynb`** — Data audit, cleaning, feature engineering, and exploratory analysis of laptop hardware specifications and prices using **`laptop_price_dataset .csv`**.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `Q1_neural_spikes.ipynb` | Question 1 notebook (Sections A–D): neural spike-train models, raster & ISI analysis, black-box unit tests, and multi-seed realizations. |
| `Q2_laptop_analysis.ipynb` | Question 2 notebook (Sections A–E): data quality audit, cleaning/standardization, configuration deduplication, price/spec analysis, outlier sensitivity check, and scientific interpretation. |
| `laptop_price_dataset .csv` | Input dataset for Question 2 (1,275 laptop listings across 15 hardware, software, and price columns). |
| `figures/` | Extracted PNG visualizations from `Q1_neural_spikes.ipynb` (`q1_*.png`) and `Q2_laptop_analysis.ipynb` (`q2_*.png`). |
| `requirements.txt` | Pinned Python dependencies required to run and execute both notebooks. |

---

## Notebooks Overview

### Question 1: Modeling and Analyzing Neural Spike Patterns (`Q1_neural_spikes.ipynb`)
- **Parameter source:** Firing rates (~12.5 Hz) and burst timescales (`< 4 ms` intra-burst ISIs after `>= 100 ms` silence at ~2.49 bursts/s) are grounded in thalamic LGN recordings from *Weyand, Boudreaux, & Guido (2001), Journal of Neurophysiology, 85(3), 1107–1118*.
- **A. Constructing the Models:** Sequential ISI generators (`simulate_regular`, `simulate_irregular`, `simulate_bursting`) over a 5-second window `[0, 5.0)` s with refractory constraints and validity checks.
- **B. Investigating the Firing Patterns:** Comparison via a 5-second raster plot, shared-axis ISI histograms, and summary statistics (`Mean Rate`, `Mean/Median/SD ISI`, `ISI CV`, `% ISI <= 4 ms`).
- **C. Verification Checks:** Black-box `unittest` suite testing chronological order, statistical scale invariance across recording durations (`5 s` vs. `10 s`), and non-empty boundary windows.
- **D. Investigating New Realizations:** Comparison of irregular spike trains across multiple random seeds (`43`, `44`, `45`).

### Question 2: Laptop Dataset Audit and Investigation (`Q2_laptop_analysis.ipynb`)
- **A. Data Audit & Preparation:** Inspection of schema, data types, missing values, exact vs. specification-level duplicates (excluding `Price (Euro)`), value ranges, and text inconsistencies (`OpSys`, `Product` casing, `Memory` spacing).
- **B. Data Cleaning & Feature Construction:** Non-destructive transformation on `df_clean`, standardizing `OpSys_clean`, normalizing `Product_clean`, parsing `Storage type` (`SSD`, `HDD`, `Flash Storage`, `Hybrid`, and dual-drive combinations), and collapsing identical hardware configurations while preserving `Min_Price` and `Max_Price`.
- **C. Data Investigation:**
  1. **RAM vs. Price:** Group summaries, Pearson correlation, and price distributions across RAM tiers.
  2. **CPU Speed vs. Weight:** Performance-portability relationship (`CPU_Frequency (GHz)` vs. `Weight (kg)`) with price context.
  3. **Price Differences & Outliers by Company:** Brand-level price distributions, box plots, and within-company z-score outlier identification.
- **D. Investigate Unusual Observations:** Screens numerical features and `Price (Euro)` using Tukey's `1.5 × IQR` rule, inspects high-priced gaming/workstation configurations, and runs a sensitivity comparison (`All configurations` vs. `Excluding IQR price outliers`) on mean/median price and the RAM–price relationship.
- **E. Scientific Interpretation:** Summarizes observed findings, what the descriptive evidence supports, and what cannot be concluded (observational vs. causal limits, confounding hardware/brand factors, screening thresholds, and dataset scope).

---

## Setup & Usage

1. **Create and activate a virtual environment** (tested with Python 3.14):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Standard-library modules `sys` and `unittest` used in `Q1_neural_spikes.ipynb` are built into Python.)*
3. **Run the notebooks:**
   Launch Jupyter Lab / Notebook (or open the `.ipynb` files in VS Code with `.venv` selected as the kernel) from the repository root so `Q2_laptop_analysis.ipynb` can locate `laptop_price_dataset .csv`:
   ```bash
   jupyter lab
   ```
