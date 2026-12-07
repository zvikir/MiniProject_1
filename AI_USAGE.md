# AI Usage Documentation (Q1 & Q2)

## 1. AI Tools Used

- **Antigravity IDE coding assistant**, using **Claude** and **Gemini** models.

## 2. Tasks Delegated to AI

- **Q1 notebook structure:** Restructuring and simplifying `Q1_neural_spikes.ipynb` (Parts A & B) and adding docstrings and comments.
- **Grounding Q1 in the literature:** Aligning Q1 firing rates and burst thresholds with a single published source, *Weyand, Boudreaux, & Guido (2001), Journal of Neurophysiology, 85(3), 1107–1118* (see Section 6).
- **Explanations:** Explaining code and statistical concepts (exponential vs. gamma ISI distributions, SD / CV, box plots).
- **Q2 data checks:** Checking the storage labels in `laptop_price_dataset .csv`.

## 3. Examples of Important AI-Generated Code / Suggestions

- **Sequential ISI simulation functions:** `simulate_regular`, `simulate_irregular` and `simulate_bursting`. All three are set to the same mean rate of about 12.5 Hz, so mean rate alone cannot tell them apart. The comparison has to use the *structure* of the intervals.
- **Minimal visual and numerical comparison:**
  - a raster plot of the three spike trains,
  - ISI histograms that share an axis,
  - a summary table with **ISI CV**, **Median ISI** and **% ISI ≤ 4 ms**. The 4 ms threshold is the intra-burst criterion from Weyand et al.

## 4. How Results Were Verified

- **Ran the full notebook from start to finish** and checked every printed table and generated plot.
- **Added assert checks** in the simulation code:
  - every spike time falls inside the `[0, 5.0)` s window;
  - spike times are in strict chronological order (`np.diff(times) > 0`).
- **Checked parameters against the source paper:** compared the parameter values with the Weyand et al. (2001) PDF itself rather than trusting the AI's description of the paper.
- **Checked Q2 assumptions against the data:** compared the Q2 storage categories with the actual value counts in the CSV.

## 5. Assumptions, Mistakes or Suggestions That Were Challenged, Modified or Independently Verified

### 5.1 Over-engineered output was simplified
The first AI draft of the Q1 notebook had **27 cells**, including Monte Carlo runs, return maps and autocorrelograms. I rejected it and had it cut down **twice**, ending with a minimal **11-cell** notebook that keeps only the plots the assignment needs.

### 5.2 Modeling assumptions were questioned
- **`START_TIME = 0.10` and the `[0, 5.0)` window:** I asked why these values were used instead of accepting them as given. The 5-second window is now justified by the 1–5 s burst episodes reported in the paper.
- **`quiet_std = 0.045` s:** I checked whether this value comes from the paper. **It does not.** It is an assumed jitter parameter, not a reported value, and the notebook treats it that way.
- **Exponential vs. gamma for irregular ISIs:** I compared the two before accepting the AI's choice of distribution.

### 5.3 Q2 storage assumptions were checked against the CSV
The AI assumed that "Flash Storage" means SSD and that "SSD + HDD" means Hybrid. I checked both against the CSV:
- **Hybrid** is its own drive type (e.g., `512GB SSD + 1.0TB Hybrid`). It is not a name for an SSD + HDD combination.
- **Flash Storage** covers both budget eMMC devices and Apple SSDs, so it cannot simply be merged into SSD.

## 6. Key Decision: Using One Valid Paper on Neurons From a Single Brain Area

The AI could easily have supplied "typical" firing parameters for each pattern without a source, or taken each pattern from a different neuron type or study. **I chose to take all three patterns from one real, peer-reviewed paper on neurons from a single brain area:** recordings from thalamic neurons in the cat lateral geniculate nucleus (LGN) in Weyand, Boudreaux, & Guido (2001).

**Why this matters:**
- **Biological coherence:** LGN relay neurons fire in a *tonic* mode (regular or irregular single spikes) and in a *burst* mode. These are the same cells in different states, such as wakefulness and sleep. Taking all three patterns from this one population means the comparison is between firing modes of a single neural system. It is not a mix of unrelated cells with incompatible timescales.
- **Parameters can be traced to a source:** The key values are tied to the paper:
  - tonic firing at or below 50 Hz;
  - intra-burst ISIs below 4 ms (above 250 Hz);
  - at least 100 ms of silence before a burst;
  - about 2.49 bursts/s;
  - 1–5 s burst episodes, which set the 5 s simulation window.
- **No made-up citations:** AI tools can invent or misattribute references. I therefore checked that the paper exists, read the PDF, and compared each parameter with it. Values that are *not* in the paper, such as `quiet_std` and the jitter widths, are documented as modeling assumptions and not as reported values.
