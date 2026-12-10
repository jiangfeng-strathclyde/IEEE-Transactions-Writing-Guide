# Complete Manual for IEEE TIM Methodology Condensation, Experimental Design, Figure/Table Construction, Color Palettes, Discussion, Conclusion & References

> **Empirical Basis**: All quantitative benchmarks in this manual are drawn from `corpus_stats/corpus_summary.json` (exact statistics across **220 full-text IEEE TIM papers**), and all HEX color codes were **directly extracted from vector drawings in 40 published IEEE TIM PDFs**.

---

## Part 1: Condensing Methodology & Engineering-Grade Mathematical Exposition

Outsiders drafting TIM's Methodology section (Section II or Section III) most often make one of two mistakes: either writing a shallow "module-stacking laundry list" (a flashy block diagram with only two or three equations, looking completely lightweight), or blindly copying pure-math journals by padding meaningless `Theorem / Lemma / Proof` blocks that detach from physical measurement reality.

### 1. Empirical Rigor Profile of Methodology Across 220 TIM Papers

| Methodology Element | Empirical Statistic (`n = 211–220`) | Direct Actionable Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 15.0** (mean 18.8, **golden zone 9–24**, P10–P90: 6–36) | **Pragmatic engineering math density!** Express the physical measurement model, error terms, core operators, calibration equations, and loss functions cleanly in numbered equations—neither hollow nor bloated with trivial math |
| **Contains Theorem / Lemma** | **Only 1.8% (4/220 papers)** | **Unmistakable TIM style signal!** Unless you are genuinely proving a tight estimation-theory bound or convergence upper bound, **never force fake Theorems just to "look rigorous"!** |
| **Contains Proof** | **Only 0.9% (2/220 papers)** | TIM reviewers value **self-consistent physical measurement principles + transparent error propagation + reproducible algorithmic derivations**, not long stretches of pure mathematical proofs |
| **Contains Algorithm Pseudocode** | **22.7% (50/220 papers)** | When your method involves **iterative calibration, alternating optimization, Kalman/particle filter updates, or two-stage/federated training**, a clean `Algorithm 1` block adds substantial clarity (e.g., `TIM_006`, `TIM_207`, `TIM_210`) |
| **Contains Complexity / Real-Time Analysis** | **49.1% (108/220 papers)** | **Nearly half of all TIM papers report time/space complexity or on-device latency!** Whenever online measurement, SLAM, visual inspection, wearable sensing, or fault monitoring is involved, you must provide `Params / FLOPs / Latency (ms) / FPS` or $O(\cdot)$ analysis |

### 2. The "Four-Layer TIM Methodology Condensation Structure" for Outsiders (Eliminating Hollow Math & Code Laundry Lists!)

For both Sub-Genre A and Sub-Genre B, structuring your Methodology in these 4 layers immediately signals "solid, rigorous, and reproducible" to reviewers:

1. **Layer 1: Physical Measurement Principle & Error-Inclusive Forward Model (`Measurement Principle & Sensor Error Model`)**
   - **Mandatory for Sub-Genre B / calibration / signal papers!** Write out the ideal measurement equation first, then explicitly inject the **real-world error terms** you critiqued in the Introduction!
   - *Exemplars*: `TIM_199 (SDOA-Net)` first formulates a received signal model containing antenna position perturbations $\Delta\mathbf{p}$, mutual coupling matrix $\mathbf{C}$, gain–phase mismatch $\boldsymbol{\Gamma}$, and nonlinear amplifier function $g(\cdot)$; `TIM_200` explicitly relates soil volumetric water content (VWC) to complex permittivity $\varepsilon_m = \varepsilon'_m - j\varepsilon''_m$; `TIM_132` explicitly writes the scale-factor matrix, non-orthogonality misalignment, and bias equations for a triaxial MEMS gyroscope.
   - **Newcomer Iron Rule**: Every newly introduced symbol must be defined immediately below the equation in a `where ... denotes ...` clause specifying its **physical dimension/units** (e.g., $\mathbf{x} \in \mathbb{R}^{N \times C}$, units `rad/s`, `N`, `mm`).
2. **Layer 2: System Overview Diagram & Signal/Data Flow (`System Overview`)**
   - Pair tightly with your **System Overview Diagram (Fig. 2)**, using 150–220 words to trace the complete pipeline: "raw sensor acquisition → preprocessing/denoising → core compensation/calibration/feature extraction modules → physical measurand output / uncertainty estimation."
3. **Layer 3: Deep Dive Into Core Modules / Calibration Algorithm / Hardware Sub-Units (1-to-1 Match With Intro Pain Points!)**
   - Every subsection follows strictly: **"Link back to pain point (1–2 sentences) → Core equations (3–6 equations; summarize standard Conv/MLP layers via compact operators, never number a standalone ReLU!) → Physical intuition & error-suppression summary (1–2 sentences)."**
   - If error propagation or uncertainty combination applies (GUM Type A / Type B combined standard uncertainty $u_c$), provide clean partial-derivative sensitivity coefficients or Monte Carlo propagation formulas here—TIM metrology reviewers award top marks for this!
4. **Layer 4: Optimization Objective, Calibration Solver, or Inference Deployment Protocol (`Optimization / Loss & Complexity`)**
   - Present the total objective function (including physics-constraint or evidential uncertainty loss terms), explain the role of every hyperparameter weight, and close with a **computational complexity or real-time feasibility analysis**.

---

## Part 2: Experimental Design System — The Absolute Ballast of IEEE TIM

Across 220 TIM papers, **experimental validation is the #1 differentiator between "Accept / Minor Revision" and "Major Revision / Reject."** Memorize these four **hard-core TIM experimental DNA numbers** from our 220-paper corpus:

- **`56.8%` (125/220 papers) include real hardware prototypes, physical testbeds, or real-device deployment!**
- **`38.2%` (84/220 papers) explicitly report repeatability / multi-run variability (`Mean ± Std`)!**
- **`19.1%` (42/220 papers) include Monte Carlo simulations or Cramér–Rao Bound (CRB) analysis!**
- **`14.5%` (32/220 papers) include statistical significance tests (e.g., Wilcoxon / t-test / ANOVA / p-value)!**

### 1. Specification Standard for Hardware Testbeds & "Reference Ground Truth" (Where Newcomers Slip Most!)

When TIM reviewers inspect Section A of Experiments (`A. Experimental Setup / Testbed`), they examine the following **5 hard items** under a magnifying glass—missing even one triggers *"How was the ground truth obtained? What is the accuracy of the reference sensor?"*:

1. **Exact Model & Key Specs of Tested Sensor / Custom Prototype**: Exact commercial model (e.g., Velodyne VLP-16, RealSense D435i, MPU6050, TI AWR1843 mmWave radar, custom 3-CSR microwave probe), sampling rate (Hz / kHz / MSPS), resolution, dynamic range, and power/excitation conditions.
2. **High-Precision Reference Instrument for Ground Truth**: You must state that **ground truth was measured by a standard instrument at least one order of magnitude more accurate than your system under test**! Examples:
   - Pose / trajectory measurement → optical motion capture (Vicon/OptiTrack, sub-millimeter), laser tracker, RTK-GNSS, or Google ARCore (`TIM_197`);
   - Force / torque / tactile measurement → commercial high-precision 6-axis force/torque sensor (e.g., ATI Nano17) + precision translation stage (`TIM_202`);
   - RF / dielectric / impedance measurement → calibrated Vector Network Analyzer (VNA) + standard dielectric liquids/blocks (`TIM_200`);
   - Temperature measurement → metrologically calibrated standard blackbody furnace or precision thermocouple (`TIM_003`);
   - Vital-sign measurement → clinical-grade fingertip pulse oximeter / multi-lead ECG (plus an explicit declaration of **IRB ethics approval and informed subject consent**!).
3. **Test Environment & Sample Coverage**: Ambient temperature/humidity, illuminance (lux), SNR sweep levels (e.g., -5 dB to 20 dB), participant count/age/sessions, and machine speed/load combinations.
4. **Repeatability Protocol**: Repeat each measurement point $N$ times (e.g., 5–10 trials) or run 3–5 random seeds in deep learning to report `Mean ± Std`; for physical sensors, include static repeatability, hysteresis, linearity ($R^2$), and zero-drift tests.
5. **Compute Hardware & Edge Benchmarking Platform**: Specify both training GPUs and **real edge deployment platforms** (e.g., `TIM_002` benchmarks inference latency on both **Jetson AGX Xavier** and **Jetson AGX Orin**; `TIM_197` benchmarks on a real **Android smartphone**).

### 2. Core Quantitative Evaluation Metric Toolbox for TIM (Match Precisely to Your Task!)

| Task Category | Mandatory Primary Accuracy Metrics | High-Bonus TIM Signature Error / Stability / Efficiency Metrics |
| :--- | :--- | :--- |
| **Physical Quantity Regression / Calibration / Pose / RUL** | `RMSE`, `MAE`, `MAPE (%)`, `Max Error`, $R^2$ | **`Mean ± Std` (repeatability)**, rotation error (°) / translation error (mm/cm), **Bland–Altman 95% Limits of Agreement (LoA)**, NASA Score (RUL), CRB comparison curve |
| **Signal Denoising / Reconstruction (DOA / EIT / Radar ECG)** | `SNR / PSNR (dB)`, `RMSE`, `SSIM`, `Pearson r` | Noise-robustness degradation curves across input SNRs (e.g., -10 to 20 dB), frequency-spectrum / waveform fidelity residuals |
| **Defect Detection / Industrial Vision / Object Perception** | `mAP50`, `mAP50:95`, `Precision`, `Recall`, `F1` | Missed Detection Rate (MDR), False Alarm Rate (FAR), small-object AP, `Params (M)`, `FLOPs (G)`, **measured edge `FPS / Latency (ms)`** |
| **Fault Diagnosis / Bioelectric Classification / Anomaly Detection** | `Accuracy (%)`, `Macro-F1`, `AUROC / AUC` | **Cross-condition / inter-subject / inter-session transfer accuracy**, confusion matrices, statistical significance `p-value` |

### 3. Four Must-Have Extended Experiments (Making Reviewers Speechless!)
1. **Cross-Condition / Cross-SNR / Cross-Subject Robustness Tests**: Prove your method isn't a "greenhouse lab flower" (varying SNRs, loads/RPMs, illumination/weather, or single-trial cross-subject transfer).
2. **Ablation Study**: 35.5% across the full corpus, yet **>95% mandatory in Sub-Genre A (all AI/vision/diagnosis/calibration networks)!** Validate each core module's net gain on both accuracy and uncertainty sequentially (`Baseline → +M1 → +M2 → Full`), paired with key hyperparameter sensitivity curves.
3. **Agreement Against Reference Instrument / Error Distribution Analysis**: Plot predicted vs. ground-truth scatter fits (with $y=x$ line and $R^2$), **error histograms/boxplots**, or the metrology/medical gold-standard **Bland–Altman plot**.
4. **Edge Real-Time Feasibility & Deployment Cost**: Present a clean table of latency/Params/memory (`TIM_002` Tables VIII–IX), ideally accompanied by an accuracy-vs.-speed Pareto scatter plot placing your method in the top-left ("both fastest and most accurate") corner!

---

## Part 3: Figure Construction & Empirical Vector Color Standards From 40 Published TIM Papers

### 1. Empirical Figure-Count & Composition Statistics Across 217 TIM Papers
- **Total Figures**: Median **9.0 figures**, mean **9.9 figures**, **golden comfort zone 7–12 figures** (P10–P90: 5–15 figures).
- **Multi-Panel Subfigure Rate**: **Up to 76.0%!** (Over three-quarters of TIM papers pack `(a), (b), (c), (d)` subfigures tightly—that is TIM's secret for packing ultra-high information density into 12 pages!)
- **Caption Length**: Median **34.4 words** (mean 33.8 words, golden zone **30–38 words**)—must be **highly self-contained**, explaining every subfigure label, axis meaning, error-bar definition, and color legend cleanly.

### 2. The "7 Signature Figure Types" of IEEE TIM & Their Golden Placement

Based on exact classification across all 2,157 figures and 217 Fig. 1 instances in `corpus_summary.json`:

| Recommended Slot | Figure Type | Corpus Frequency (220 Papers) | TIM-Specific High-Scoring Composition Details |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Motivation Pain-Point Figure / System Overview / Intuitive Comparison** | Architecture/system models account for **44.7% (97/217)** of Fig. 1; domain field/pain-point plots 31.8%; visual comparisons 10.6% | Put a show-stopping Fig. 1 on Page 1–2: either contrast **the sensing pain point vs. your idea** (like `TIM_006` global misalignment vs. stage-wise alignment, `TIM_002` normal vs. low-light traffic signs, `TIM_014` Rover-SLAM vs. ORB-SLAM3 trajectories with error colorbands), or lead with an **Accuracy-vs.-FLOPs tradeoff plot** (like `TIM_197` Fig. 1)! |
| **Fig. 2** | **Overall Measurement System / Network Architecture (`figure*` double-column)** | **456 figures** across corpus | Flow cleanly left-to-right: **Physical input signal / sensor data → Core processing blocks → Physical measurement output**; use soft low-saturation box fills + thin dark strokes, and annotate key equation numbers right next to modules! |
| **Fig. 3–4** | **Physical Hardware Prototype & Experimental Testbed Photos (Signature TIM Bonus!)** | **114 figures** across corpus (nearly 100% mandatory for hardware/testbed papers!) | **Shoot sharply with even lighting and a clean background (never show messy desks or tangled wire nests!)**; overlay **crisp vector arrows and rounded numbered/text callouts** identifying every key component (e.g., `① Laser Tracker (GT)`, `② Proposed Sensor Prototype`, `③ Precision Motorized Stage`, `④ Data Acquisition Unit`), plus a **physical scale bar (e.g., `10 mm` or coin/ruler reference)**! |
| **Fig. 5–6** | **Error Distribution / Calibration Curve / Bland–Altman / Boxplot / Residual Plot** | **192** (error analysis) + **62** (SNR/convergence curves) | The metrological soul of TIM! Include error bars (`±1 Std`) or 95% confidence bands, dashed lines for mean bias and 95% Limits of Agreement (LoA), and inset $R^2$ / RMSE stats boxes. |
| **Fig. 7–8** | **Qualitative Visual Comparison / Waveform Reconstruction / 3D Point Cloud or Heatmap** | **372 figures** across corpus | Visual inspection/segmentation/fusion/IR destriping/3D reconstruction MUST use **high-contrast red zoom-in inset boxes**; waveform/ECG/EIT/radar reconstruction overlays **ground truth (solid black or navy) against prediction (bright red/orange)** with a residual panel underneath! |
| **Fig. 9** | **Ablation, Hyperparameter Sensitivity, or Edge Efficiency Tradeoff Plot** | **108** (parameter tradeoff) + **110** (efficiency/scaling) | Show robustness curves across noise/operating conditions, or a `Latency/FLOPs vs. Accuracy/RMSE` Pareto bubble chart (highlighting Ours with a red star in the optimal corner!). |

---

### 3. Top-Journal HEX Color Specification Empirically Extracted From 40 Published TIM Vector PDFs

By parsing **40 published IEEE TIM PDFs containing high-quality vector graphics** in `corpus_stats/corpus_summary.json`, we extracted the highest-frequency Fill and Stroke colors into three ready-to-use TIM scientific palettes:

#### Palette 1: System Block / Architecture Box Fills (Empirical Top Soft Tints Across 40 TIM PDFs—Crisp & Non-Glaring!)

| Visual Role | Empirically Frequent TIM Fill HEX (With Paper Count) | Recommended Paired Stroke HEX (Empirical) | Typical Module Usage |
| :--- | :---: | :---: | :--- |
| **Soft Peach** | **`#FCE4D4`** (#1 most frequent overall, 10 papers!) / `#FCE4CC` (4) | `#C45C14` / `#EC7C34` | **Highlight fill for your core novel module / error-compensation block** |
| **Soft Cream** | **`#FCF4CC`** (#2 most frequent overall, 8 papers!) / `#FCE49C` (4) | `#BC9404` / `#FCA404` | Attention mechanisms, gating weights, iterative calibration modules |
| **Soft Ice Blue** | **`#DCECF4`** (4) / **`#DCE4F4`** (4) / `#BCD4EC` (4) | `#142C54` / `#1C74B4` / `#2C5494` | Sensor input front-end, standard backbone encoders, base data-flow blocks |
| **Warm Apricot** | **`#F4B484`** (6) / `#FCCCAC` (4) | `#C45C14` / `#EC7434` | Loss functions / evidential fusion / decision output blocks |
| **Fresh Mint** | Lightened `#04B454` → `#DFF4E8` | `#048404` / `#04B454` / `#548434` | Physics prior injection, feature fusion, hardware interface blocks |
| **Neutral Light-Gray Grouping Box** | `#F4F6F9` | `#5C6B7A` (dashed `0.8 pt`) | Macro-stage dashed containers (e.g., `Stage 1: Acquisition`, `Stage 2: Calibration`) |

#### Palette 2: High-Contrast Palette for Experimental Curves, Error Bars & Scatter Plots (Empirical Strokes & Fills From 40 TIM PDFs)

> **TIM Plotting Iron Rule #1**: Reserve the sharpest **TIM Crimson (`#D4242C` / `#C40404`)** or **TIM Metrology Navy (`#142C54` / `#1C74B4`)** exclusively for **Ours**, set linewidth to **`2.0–2.2 pt`** with solid circle/star markers; render competing baselines with slightly thinner lines (`1.2–1.5 pt`) + distinct line styles and markers so everything remains immediately distinguishable in grayscale print!

| Curve / Bar Order | Empirical TIM High-Frequency HEX (Verified) | Palette Name | Recommended Role |
| :---: | :---: | :--- | :--- |
| **1 (Primary Highlight)** | **`#D4242C`** (5 stroke / 4 fill) or **`#C40404`** (4) | **TIM Crimson** | **Ours (Proposed Method — #1 visual focal point!)** |
| **2** | **`#1C74B4`** (6 stroke / 5 fill) or **`#4474C4`** (8) | **IEEE Engineering Blue** | Strongest SOTA competitor 1 / primary bar color |
| **3** | **`#04B454`** (5 stroke / 6 fill) or **`#2CA42C`** (3) | **Instrument Green** | Strong baseline 2 / ideal reference |
| **4** | **`#FC7C0C`** (4) / **`#EC7C34`** (3) / **`#C45C14`** (6) | **Sensor Orange** | Baseline 3 |
| **5** | **`#142C54`** (6 stroke, tied #1!) / **`#2C5494`** (5) | **Metrology Navy** | **Reference Ground Truth / Theoretical CRB / Axes Frame** |
| **6** | **`#7434A4`** (5) / **`#A42C94`** (3) | **Muted Violet** | Baseline 4 |
| **7** | **`#FCC404`** (6) / **`#FCA404`** (3) | **Amber Gold** | Baseline 5 / highlight callout box |
| **8** | **`#8C544C`** (3) / `#7F8C8D` | **Earthy Brown / Neutral Gray** | Classical baseline / subtle gridlines (`alpha=0.25`) |

#### Palette 3: TIM-Tailored Publication Matplotlib Template (Copy-Paste Ready! Includes Error Bands & Two-Column Sizing)

```python
# Ready-to-use IEEE TIM publication Matplotlib configuration (based on 40 published TIM vector PDF HEX extractions)
import numpy as np
import matplotlib.pyplot as plt

# 1. Global journal typography & sizing (single-column 3.5 in, double-column 7.16 in)
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman", "DejaVu Serif"],
    "mathtext.fontset": "stix",
    "font.size": 9,
    "axes.labelsize": 9,
    "axes.titlesize": 9.5,
    "xtick.labelsize": 8,
    "ytick.labelsize": 8,
    "legend.fontsize": 7.8,
    "axes.linewidth": 0.8,
    "lines.linewidth": 1.5,
    "lines.markersize": 4.5,
    "xtick.direction": "in",
    "ytick.direction": "in",
    "grid.alpha": 0.25,
    "grid.linestyle": "--",
    "savefig.dpi": 600,
    "pdf.fonttype": 42,  # Ensures editable vector text in PDF without missing glyphs
})

# 2. Empirically verified high-contrast TIM palette
TIM_COLORS = {
    "ours":   "#D4242C",  # TIM Crimson (Proposed method)
    "gt_crb": "#142C54",  # Metrology Navy (Ground Truth / Theoretical CRB)
    "sota1":  "#1C74B4",  # IEEE Engineering Blue
    "sota2":  "#04B454",  # Instrument Green
    "sota3":  "#FC7C0C",  # Sensor Orange
    "sota4":  "#7434A4",  # Muted Violet
    "base":   "#8C544C",  # Classical baseline brown
}

# 3. Example: Measurement RMSE vs. SNR plot (with ±1 Std repeatability band + CRB dashed curve)
fig, ax = plt.subplots(figsize=(3.5, 2.55))  # Standard IEEE single-column width
snr = np.array([-5, 0, 5, 10, 15, 20])
ours_mean, ours_std = np.array([1.85, 1.12, 0.64, 0.38, 0.24, 0.18]), np.array([0.14, 0.09, 0.05, 0.03, 0.02, 0.015])
sota_mean, sota_std = np.array([2.95, 1.88, 1.15, 0.68, 0.46, 0.35]), np.array([0.22, 0.15, 0.10, 0.06, 0.04, 0.03])
crb = np.array([1.20, 0.72, 0.42, 0.25, 0.16, 0.11])

ax.plot(snr, sota_mean, "-s", color=TIM_COLORS["sota1"], label="Strong Baseline [12]")
ax.fill_between(snr, sota_mean - sota_std, sota_mean + sota_std, color=TIM_COLORS["sota1"], alpha=0.14)

ax.plot(snr, ours_mean, "-o", color=TIM_COLORS["ours"], linewidth=2.1, label="Proposed (Ours)")
ax.fill_between(snr, ours_mean - ours_std, ours_mean + ours_std, color=TIM_COLORS["ours"], alpha=0.16)

ax.plot(snr, crb, "--", color=TIM_COLORS["gt_crb"], linewidth=1.3, label="Theoretical CRB")

ax.set_xlabel("Input SNR (dB)")
ax.set_ylabel("Estimation RMSE (deg)")
ax.grid(True)
ax.legend(frameon=True, facecolor="white", framealpha=0.9, edgecolor="#CCCCCC")
plt.tight_layout(pad=0.4)
# plt.savefig("fig_snr_rmse.pdf", bbox_inches="tight")  # Always export as vector PDF!
```

---

## Part 4: Table Design Standards — Covering All Hard Proof in 5 Crisp Tables

### 1. Empirical Table Profile Across 197 TIM Papers
- **Table Count**: Median **5.0 tables**, mean **5.0 tables**, **golden zone 3–7 tables** (P10–P90: 2–9 tables)—leaner and more disciplined than TGRS (7 tables).
- **Empirical Distribution of Table Types (978 Tables Total)**:
  1. `Quantitative Comparison` (main SOTA benchmark tables): **333 tables** (#1 workhorse!)
  2. `Quantitative Results/Other` (per-condition / per-metric breakdown tables): **234 tables**
  3. `Dataset/Testbed Statistics` (hardware specifications / dataset stats): **171 tables**
  4. `Ablation Study` (ablation tables): **143 tables**
  5. `Notation/Parameters/Settings` (notation / experimental hyperparameter & sensor settings): **51 tables**
  6. `Complexity/Efficiency` (edge inference latency / parameter count): **46 tables**
- **Formatting Conventions**: **28.6%** use **Bold + Underline** (or blue/green dual-color, as in `TIM_002`) for best and second-best results; **15.5%** add `↑ / ↓` in column headers to mark optimization direction; **38.2%** report `Mean ± Std` inside cells to demonstrate repeatability!

### 2. Recommended "5 Golden Standard Tables" Configuration for IEEE TIM
1. **Table I: Hardware Platform Specs / Sensor Parameters & Dataset Statistics** (list sensor models, sampling rates, ranges, reference instrument accuracy, dataset splits, and condition counts—highly valued by TIM!).
2. **Table II: Main Quantitative Comparison (vs. Recent 2–3 Year SOTA / Commercial Standards)** (include physical units and `↑/↓`, `Mean ± Std`, bold best & underline second-best, and relative improvement row at the bottom).
3. **Table III: Ablation Study** (mandatory for Sub-Genre A! `Baseline → +M1 → +M2 → Full`, reporting parameter/latency deltas alongside error reductions).
4. **Table IV: Cross-Condition / Noise-Robustness / Cross-Subject Generalization OR Uncertainty Budget** (Sub-Genre A reports cross-condition/SNR sweeps; Sub-Genre B reports an **Uncertainty Budget** table or static/dynamic calibration error table).
5. **Table V: Computational Complexity & Edge Hardware Real-Time Benchmarks** (explicitly name test platforms such as `Jetson AGX Orin` / `Intel i7 CPU` / `STM32` / `Android`, comparing `Params (M)`, `FLOPs (G)`, `Latency (ms)`, and `FPS / Sampling Rate (Hz)`).

*(Strictly follow IEEE three-line table formatting: zero vertical borders, ALL-CAPS captions above the table starting with `TABLE I`, uniform decimal precision per column, and explicit physical units on every metric!)*

---

## Part 5: Standards for Discussion, Conclusion & References

### 1. Discussion (Result Analysis & Interpretation)
- **Standalone Section Rate**: **21.6% (45/208 papers)** include a standalone `Discussion` section (especially common in clinical biomedicine, precision-instrument error analysis, and complex industrial deployments); the remaining 78.4% weave mechanism interpretations, failure cases, and limitations into the end of `Experiments`.
- **Never Write "Laundry-List Plot Narration"!** Every table/figure discussion paragraph must execute the **"Four-Step Attribution Method"**: ① One sentence summarizing the core winning conclusion → ② Anchor 2–3 hardest physical numbers (including error reduction and repeatability) → ③ Return to sensing physics or module mechanisms to explain **why** baselines failed while yours succeeded → ④ Candidly analyze extreme failure boundaries (e.g., ultra-low SNR, heavy occlusion, out-of-range inputs, or sharp thermal swings).

### 2. Conclusion (`n = 202`)
- **Golden Volume**: Median **202.5 words** (golden zone **153–310 words**), median **9.0 sentences** (golden zone **6–13 sentences**).
- **Two Crucial Empirical Rates**: **50.0%** (exactly half!) explicitly state concrete, actionable **Future Work**; **19.3%** candidly acknowledge current **Limitations**.
- **Writing Iron Rule**: **NEVER copy-paste the Abstract with minor word swaps as your Conclusion!** Use past/present-perfect tense to elevate the physical measurement essence solved by your work, showcase 1–2 hard measured numbers (e.g., `TIM_199` cites `39.13% RMSE improvement at 10 dB SNR`; `TIM_202` cites `0.41° / 0.15 mm / 0.1 N`; `TIM_006` cites `16%, 42%, and 2%`), and close objectively with limitations and future engineering extensions (e.g., source-free domain adaptation, chip-level hardware integration, multi-interference joint compensation).

### 3. References (`n = 216`)
- **Golden Total Count**: Median **42.0 references**, mean **49.1 references**, **golden zone 35–53 references** (P10–P90: 28–69 references; surveys excepted, e.g., `TIM_004` has 220, `TIM_001` has 140, `TIM_003` has 109). Keeping regular papers within **38–55 references** is crisp and well-proportioned!
- **Recency Golden Ratio (Empirical Medians)**:
  - **Last 3 years share**: Median **31.4%** (Q1–Q3: **23.1%–42.1%**);
  - **Last 5 years share**: Median **52.0%** (Q1–Q3: **38.2%–65.4%**).
  - *Practical Rule*: Ensure **at least 35%–45% of your bibliography is from the last 3 years and 55%–65% from the last 5 years**, reserving older citations strictly for foundational theory, sensor principles, and canonical benchmark origin papers!
- **The "Hidden Journal-Mix Secret" for TIM Submissions**:
  - Since you are submitting to **IEEE TIM**, **consciously cite 6–12 highly relevant recent (2023–2026) IEEE TIM papers** (proving you know and advance the ongoing conversation inside the TIM community!), balanced naturally with neighboring top journals: **IEEE Sensors Journal, Mechanical Systems and Signal Processing (MSSP), IEEE TIE, IEEE TII, Measurement, IEEE TMI / TBME** (for biomedical sensing), plus essential frontier conference papers (**CVPR / NeurIPS / ICRA / IROS**).
  - **Zero-Tolerance Format Audit**: Strictly use IEEE numbered citations `[1]`, `[2]–[5]`; verify author spellings, standard journal abbreviations (e.g., *IEEE Trans. Instrum. Meas.*), volume, page numbers, year, and DOI 100% with zero hallucinations.
