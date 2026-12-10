# Complete IEEE TGRS Manual for Methodology Abstraction, Experimental Design, Figures & Color Palettes, Tables, Discussion, Conclusion, and References

> **Empirical Basis**: Every standard below is grounded in **260 full-text IEEE TGRS papers** and **vector-graphic color extraction from 85 published TGRS PDFs**, equipping even complete newcomers to construct the hardcore middle and back halves of a top-tier TGRS paper with precision.

---

## Part I: Methodology Abstraction Level & Writing Standards

Beginners writing Methodology (Section III) routinely veer to one of two extremes: either writing a "code-comment log" (*"First we apply a 3×3 convolution, followed by ReLU, then BatchNorm..."*), leaving reviewers unimpressed by the lack of theoretical depth; or dumping 50 obscure symbols without physical intuition, leaving readers lost.

### 1. Empirical Profile of Methodological Rigor Across 260 TGRS Papers

| Methodology Element | Empirical Statistics (n = 258–260) | Direct Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 15.0** (mean 16.2; **golden zone 10–21**; P10–P90: 6–29) | TGRS strongly values **clear, self-consistent, reproducible mathematical formulation**—pure diagram-only papers with just 2 equations almost never pass; yet never pad numbers by numbering trivial lines like `y = ReLU(x)`. |
| **Algorithm Pseudocode Blocks** | **25.4%** (~1/4 of papers) | For Track B (iterative inversion, ADMM, tensor optimization, filtering algorithms) and complex multi-stage training/inference pipelines, **putting 1 Algorithm box is strongly recommended** for instant clarity! |
| **Theorem / Lemma / Proof** | **Only 2.3% / 1.9%** | **Major Style Contrast**: Unlike IEEE TSP (heavy theorem proving), TGRS **does not demand forced mathematical theorems**! Reviewers care far more about **physical/geometric intuition + clean operator/loss formalization + computational complexity derivation**. |
| **Complexity / Efficiency Analysis** | **55.8%** | Over half of TGRS papers report theoretical $O(\cdot)$ complexity or `Params (M)` / `FLOPs (G)` / `Inference Time (ms)` / `FPS` in Methodology or Experiments. |

### 2. The "Golden 5-Part Abstraction Structure" for TGRS Methodology

No matter how intricate your method is, organizing Section III into these 5 subsections immediately lifts clarity and rigor to top-journal standard:

1. **`A. Problem Formulation / Preliminaries` (Optional, but strongly recommended!)**
   - Strictly define input tensors/signals (e.g., hyperspectral cube $\mathbf{X} \in \mathbb{R}^{H \times W \times B}$, bitemporal images $(\mathbf{I}_1, \mathbf{I}_2)$, observed seismogram $\mathbf{y} = \mathbf{W}\mathbf{r} + \mathbf{n}$) and target outputs in 2–3 core equations.
   - **Iron Rule for Newcomers**: **Notation must be 100% consistent paper-wide** (bold uppercase for matrices/tensors $\mathbf{X}$, bold lowercase for vectors $\mathbf{x}$, italic for scalars $x$, calligraphic for sets $\mathcal{D}$), and **every symbol must be defined in `where ... denotes ...` immediately upon first appearance!**
2. **`B. Overall Architecture / Overview` (Give the Map Before Entering the Alleyways!)**
   - Must pair tightly with the **overall architecture diagram (typically Fig. 2, or Fig. 1)**;
   - Explain the **Data Flow** from left to right in 150–250 words: how inputs enter the backbone/branches → how core modules collaborate in sequence → what final predictions emerge. Let the reader see the "forest" before entering the "trees."
3. **`C. [Core Innovation Module 1]` & `D. [Core Innovation Module 2]` (Locked to Intro Pain Points!)**
   - **Three-Step Concise Writing Formula for Each Subsection**:
     1. **Motivational Bridge (2 sentences)**: Remind the reader, "To resolve [Pain Point X] raised in the Introduction, this module designs..."
     2. **Condensed Math (3–6 core equations)**: Write key transforms, attention/scanning/filtering/regularization mechanics cleanly in matrix form; **condense standard routine layers (e.g., plain Conv+BN+ReLU) into compact operators like `Conv_{3×3}(\cdot)`—never write code-level prose**;
     3. **Intuition & Complexity Wrap-up (1–2 sentences)**: State why this formulation outperforms prior designs physically, geometrically, or computationally (e.g., reducing complexity from $O(N^2)$ to $O(N)$).
4. **`E. Loss Function / Optimization Strategy`**
   - Write out the composite objective $\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{main}} + \lambda_1 \mathcal{L}_{\text{aux1}} + \lambda_2 \mathcal{L}_{\text{aux2}}$ (or ADMM update steps), clarifying the physical role of each supervision term and weighting hyperparameter $\lambda$ (to be echoed by sensitivity analysis in Experiments!).

---

## Part II: Experimental Design System — Making Your Evidence Airtight

The median TGRS paper spans **15 pages**, with **35%–45% of total length devoted to Experiments and Analysis**! Weak or incomplete experiments are the #1 cause of TGRS rejection.

### 1. Standard Experimental Checklists for Both Sub-Tracks

| Experimental Component | Track A (RS Vision / AI / Multimodal) Standard | Track B (Geophysics / Inversion / Imaging Physics) Standard |
| :--- | :--- | :--- |
| **1. Datasets / Test Scenarios** | **2–4 recognized public benchmarks** (e.g., HSI: Indian Pines / PaviaU / Houston; CD: LEVIR-CD / WHU-CD / SYSU-CD; IRSTD: NUAA-SIRST / NUDT-SIRST / IRSTD-1K), accompanied by a dataset split summary table | **Mandatory Dual-Track Validation**: at least **1–2 synthetic/numerical simulation datasets (Synthetic Data with exact ground truth for SNR/RMSE/CC)** + **1–4 real field/spaceborne datasets (Field/Actual Data verifying geological/physical plausibility and downstream gains such as first-arrival picking/localization)** |
| **2. Baselines** | **8–14 comparison methods**, spanning classic representatives (CNN/U-Net/ResNet) + recent Transformer/Mamba strong baselines + **at least 3–5 recent SOTAs from the past 1–2 years in TGRS / CVPR / TPAMI** | **5–8 comparison methods**, spanning classical physical/signal-processing approaches (filtering/wavelet/curvelet/Radon/low-rank/sparse inversion) + recent DL or physics-guided baselines |
| **3. Implementation Details** | GPU model, PyTorch version, optimizer (AdamW/SGD), LR schedule, Batch Size, Epochs, crop size, augmentation policy, random seed count | Sampling rate, dominant wavelet frequency, SNR sweep levels (e.g., −5 dB to +10 dB), convergence tolerance, regularization selection rule, runtime hardware |
| **4. Ablation Studies (78.8% mandatory!)** | **Component-wise add/remove table** (Baseline → +M1 → +M2 → +M1+M2 = Full) + **key internal design variants** (e.g., scan path, fusion placement, loss weights) | Removal of key regularization/prior terms, sensitivity across basis functions (e.g., wavelet families) or degradation curves across noise levels |
| **5. Efficiency & Boundary Tests (55.8%)** | `Params (M)`, `FLOPs (G)`, `FPS / Latency (ms)`, GPU memory comparison + **hyperparameter sensitivity curves** + cross-region / domain-shift / degradation robustness tests | Compute runtime comparison, noise-resistance tests, parameter sensitivity analysis, well-seismic tie / downstream localization error comparisons |

---

## Part III: Presenting Results — Figure Design & Authentic Color Standards from 85 Published TGRS PDFs

### 1. Figure Count & Composition Statistics Across 235 TGRS Papers
- **Total Figures**: Median **9.0 figures** (mean 9.2; **golden zone 6–12 figures**; P10–P90: 3–16 figures; Track B often uses 12–20 figures).
- **Multi-Panel Usage**: **67.2%** of papers heavily employ composite `(a), (b), (c), (d)...` multi-panel layouts (maximizing information density while conserving page space).
- **Caption Length**: Mean **34.5 words** (IQR **31–39 words**), emphasizing **high self-containment**—even without reading the body text, a reader can understand every column, colored box, and sub-panel from the figure and caption alone!

### 2. The "7 Core Figure Types" in IEEE TGRS and Their Golden Ordering

| Recommended Slot | Figure Type | Frequency in 260 Papers | Key Construction Tips (Follow to Look Publication-Grade!) |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Motivation / Intuitive Contrast / Real-Scene Teaser** | Top #1 opening figure | **The paper's most eye-catching "first-glance hook"!** Three common forms: (1) Minimalist schematic contrasting old paradigm flaws vs. your idea (e.g., `MambaHSI` comparing CNN vs. Transformer vs. MambaHSI); (2) Empirical dataset/physics pain-point evidence (e.g., `TGRS_004` showing 100% post-event cloud occlusion + dual-orbit SAR + DEM; `TGRS_060` plotting UAV small-target scale statistics); (3) Visual teaser (e.g., `EdgeRefNet` placing blurry Baseline edges vs. crisp Ours edges right on Page 1). |
| **Fig. 2** | **Overall Network Architecture / Method Pipeline** | 465 figures | **Must span double columns (`figure*`) centered!** Clearly depict tensor dimension flow (e.g., $H \times W \times C$) left-to-right (or top-to-bottom); group core modules in dashed containers labeled `(a) Overall Framework`, `(b) Module 1`, `(c) Module 2`; **strictly use low-saturation pastel fills (see Palette 1 below)** with clean orthogonal connectors. |
| **Fig. 3** | **Detailed Internals of Core Modules** (if too dense for Fig. 2) | Common in complex methods | Detail tensor Reshape, matrix multiply $\otimes$, element-wise sum $\oplus$, Softmax, skip connections, and direct equation labels beside blocks (e.g., `Eq. (5)`—reviewers love this!). |
| **Fig. 4–5** | **Dataset / Study Area Samples or Synthetic Models** | 232 figures | Display RS false/true-color composites + Ground Truth (GT) with clear legends/colorbars; for Track B / geoscience, always include geographic coordinates, north arrow, and scale bar! |
| **Fig. 6–8** | **Qualitative Visual Comparison Maps** | **466 figures (#1 experimental figure type!)** | **The signature trump card of TGRS!** Lay out baselines + Ours + GT horizontally across 3–5 representative hard samples vertically; **always mark key discrepancy areas with high-contrast red/yellow boxes accompanied by zoom-in insets**; change detection/segmentation often overlays **TP (white/green), FP (red), FN (blue/cyan) error-coded maps** for instant readability! |
| **Fig. 9** | **Parameter Sensitivity / Ablation / Convergence / Efficiency Trade-off Curves** | 165 figures | Line charts (with data-point markers and error bands/bars), dual-Y-axis plots, or scatter-bubble plots (x-axis FLOPs/Params, y-axis mIoU/OA, bubble size = GPU memory, **placing Ours in the top-left "fast & accurate" corner marked with a red star!**). |
| **Fig. 10** | **Interpretability / Mechanism-Diagnosis Visualizations** | 74 figures | Grad-CAM / attention heatmaps, t-SNE feature-clustering scatter plots, seismic denoising residual profiles (`Noisy - Denoised` to check for signal leakage!), and time-frequency spectra (STFT / F-K spectra). |

---

### 3. "Top-Journal Color Specification" Extracted from Vector Graphics in 85 Real TGRS PDFs (With HEX Palettes & Python Code)

Using PyMuPDF, we directly parsed vector fill and stroke colors across 85 real TGRS PDFs (filtering out raster satellite background pixels), yielding the three most authentic, ready-to-reuse scientific color systems in TGRS:

#### Palette 1: Architecture / Flowchart Box Fills (Low-Saturation Soft Morandi Academic Style — Never Harsh Neon!)
> **Empirical Measurement**: The top 6 box-fill colors across 85 vector PDFs are overwhelmingly **high-lightness, low-saturation pastel tones** paired with thin dark-gray or dark-blue borders (`0.75–1.0 pt`)—delivering both visual polish and crisp black-text legibility!

| Visual Role | Measured Real HEX (Top Frequency in 85 Papers) | Recommended Dark Border HEX | Typical Usage |
| :--- | :---: | :---: | :--- |
| **Soft Academic Blue** | `#DCE4F4` / `#DCECF4` | `#4474C4` / `#142C54` | Backbone encoder, main data stream, standard Conv/Transformer blocks |
| **Soft Cream / Amber** | `#FCF4CC` | `#C48C14` / `#C45C14` | Attention mechanisms, gating weights, physics-prior modules |
| **Soft Mint / Sage** | `#E4F4DC` | `#548434` / `#2CA42C` | Decoder, multi-scale fusion modules, feature-refinement modules |
| **Soft Peach / Apricot** | `#FCE4D4` / `#F4B484` | `#EC7C34` / `#C45C14` | **Highlight fill for your core novel modules**, loss functions / supervision branches |
| **Soft Lavender** | `#E8E0F4` | `#6A51A3` | Text branches / cross-modal prompts / auxiliary branches |
| **Neutral Group Box** | `#F5F6F8` | `#8C96A5` (dashed) | Background dashed container grouping major stages |

#### Palette 2: High-Contrast Line / Bar / Scatter Plot Colors (Empirically Dominant Strokes + Colorblind-Friendly)
> **Iron Rule**: Across all comparison curves and bar charts, **reserve the most prominent crimson red (`#C40404` / `#D62728`) or classic IEEE deep blue (`#4474C4` / `#142C54`) exclusively for "Ours," with a thicker line width (`2.0–2.5 pt`) and solid circle/star markers; differentiate baselines using slightly thinner lines (`1.2–1.5 pt`), varied line styles (dashed/dash-dot), and distinct markers!**

| Curve / Bar Rank | Recommended HEX | Color Name | Suggested Visual Role |
| :---: | :---: | :--- | :--- |
| **1 (Primary Highlight)** | **`#C40404`** (or `#D62728`) | **Crimson Red** | **Ours (empirically the #1 primary curve color in TGRS!)** |
| **2** | **`#4474C4`** (or `#1C74B4`) | **IEEE Classic Steel Blue** | Strongest SOTA baseline 1 / primary bar color |
| **3** | **`#EC7C34`** (or `#FC7C0C`) | **Vibrant Warm Orange** | Strong baseline 2 |
| **4** | **`#548434`** (or `#2CA42C`) | **Academic Forest Green** | Baseline 3 |
| **5** | **`#142C54`** | **Deep Navy** | Borders / reference lines / theoretical upper bound |
| **6** | **`#7B52AB`** | **Steady Indigo Purple** | Baseline 4 |
| **7** | **`#FCC404`** (use `#D9A404` for darker contrast) | **Amber Gold** | Baseline 5 / local highlight callout box |
| **8** | **`#7F8C8D`** | **Neutral Slate Gray** | Classic weak baseline / grid lines (grid `alpha=0.25`) |

#### Palette 3: Colormap Selection for RS/Geoscience Heatmaps, Error Maps, and Seismic Profiles
- **Continuous Intensity / Probability / Attention Heatmaps**: Prefer perceptually uniform, colorblind-safe, grayscale-printable colormaps: **`viridis`**, **`cividis`**, **`plasma`**, **`inferno`**, or **`magma`** (avoid dated rainbow `jet` unless matching traditional hyperspectral/physics conventions).
- **Symmetric Signed Error Maps / Seismic Wave Amplitudes / Residual Profiles / Dual-Orbit SAR Differences**: Must use a **Diverging Colormap**—strictly white or pale gray at zero with symmetric positive/negative ends: classic red-white-blue **`RdBu_r` / `seismic` / `coolwarm`**, or seismic-industry standard `gray` / `seismic`.
- **Binary Change Detection / Segmentation Error Coding (Strongly Recommended!)**: `TP = white/pale green`, `TN = black/dark gray`, `FP (false alarm) = bright red (#E41A1C)`, `FN (miss) = bright cyan/blue (#377EB8)`, explicitly documented in the caption!

#### Non-Negotiable Plotting Formatting Details (Copy Straight into Python / Matplotlib!)
- **Width**: Single-column width **`3.5 inch` (8.89 cm)**; double-column width **`7.16 inch` (18.19 cm)**.
- **Font**: Uniform **`Times New Roman`** (matching IEEE TGRS body text) or clean sans-serif **`Arial / Helvetica`** (common in architecture diagrams); all in-figure text at final print scale must be **at least 7–8 pt** (recommended: axis labels 9 pt, ticks 8 pt, legend 8 pt).
- **Resolution & Format**: Export **all** architecture diagrams, line charts, and bar charts as **vector `.pdf` / `.eps`**; export figures containing raster RS/seismic imagery at **300–600 DPI** lossless—never blurry screenshots!

```python
# Ready-to-reuse IEEE TGRS top-journal Matplotlib global style configuration
import matplotlib.pyplot as plt
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 8.5,
    "axes.labelsize": 9,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.8,
    "xtick.labelsize": 8,
    "ytick.labelsize": 8,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.3,
    "savefig.dpi": 600,
    "savefig.bbox": "tight",
})
TGRS_COLORS = ["#C40404", "#4474C4", "#EC7C34", "#548434", "#7B52AB", "#142C54", "#7F8C8D"]
```

---

## Part IV: Presenting Results — Table Construction Standards

### 1. Empirical Table Statistics Across 251 TGRS Papers
- **Total Tables**: Median **7.0 tables** (mean 6.9; **golden zone 5–9 tables**; P10–P90: 3–11 tables).
- **5 Essential Table Types (Ranked by Actual Frequency Across 260 Papers)**:
  1. **Dataset Statistics & Split Table** (595 tables) — sensor, resolution, bands, sample counts, train/val/test splits;
  2. **Ablation Study Table** (414 tables) — module-by-module causal verification;
  3. **Main Quantitative SOTA Comparison Table** (334+ tables, including per-dataset / per-class tables) — core scorecard of the paper;
  4. **Computational Complexity & Efficiency Table** (171 tables) — `Params (M)`, `FLOPs (G)`, `FPS / Inference Time (ms)`, `GPU Mem (GB)`;
  5. **Hyperparameter Sensitivity / Implementation Setup Table** (32+ tables).

### 2. How Should Information Inside Tables Be Structured? (Step-by-Step Rules Anyone Can Copy!)

| Standard Dimension | Empirical Practice Across 260 Papers | Standard Construction Rule (Follow Directly) |
| :--- | :---: | :--- |
| **Caption Format & Placement** | 100% placed **above the table** | Official IEEE format: `TABLE I` (centered Roman numeral) followed on the next line by an uppercase/small-caps title, e.g., `QUANTITATIVE COMPARISON ON LEVIR-CD AND WHU-CD DATASETS. BEST RESULTS ARE IN BOLD, AND SECOND-BEST ARE UNDERLINED.` |
| **Best / Second-Best Highlighting** | **49.6%** use **bold best + underlined second-best**; 3.8% use red/blue dual colors | **Golden Standard**: Best in **Bold**, second-best <u>Underlined</u> (optionally shading the Ours row very pale gray `#F2F2F2` or pale blue `#EEF4FA`), and explicitly state the convention in the caption or footnote! |
| **Metric Direction Arrows** | **34.2%** explicitly mark `↑ / ↓` | **Strongly recommend marking all of them!** e.g., `mIoU (%) ↑`, `F1 (%) ↑`, `PSNR (dB) ↑`, `RMSE ↓`, `Fa (10⁻⁶) ↓`, `FLOPs (G) ↓`—reviewers immediately see whether higher or lower is better. |
| **Statistical Robustness (Multi-Seed)** | **16.2%** report `mean ± std` | In hyperspectral random sampling, few-shot tasks, or hazard forecasting, **reporting `mean ± std` over 3 or 5 independent random seeds (e.g., `94.82 ± 0.31`)** dramatically boosts reviewer trust! |
| **Row Ordering Logic** | Grouped by "paradigm + chronological year" | **Never scramble baseline order!** Group strictly as: (1) Traditional/classic methods → (2) CNN methods → (3) Transformer methods → (4) Mamba/Foundation Model methods → (5) **Horizontal rule, bottom row `Ours` (even better with a `Δ vs. 2nd Best` gain row)**; label each row with `Method` and `Venue/Year` (e.g., `TGRS'24`, `CVPR'24`)! |
| **Track-Specific Metric Suites** | 4 dominant empirical metric clusters | • **Semantic Segmentation / Change Detection (54.6%)**: `Pre (%) ↑`, `Rec (%) ↑`, `F1 (%) ↑`, `IoU / mIoU (%) ↑`, `OA (%) ↑`<br>• **Denoising / Super-Resolution / Fusion / Reconstruction (41.9%)**: `PSNR (dB) ↑`, `SSIM ↑`, `SNR (dB) ↑`, `SAM ↓`, `ERGAS ↓`, `RMSE ↓`<br>• **Object Detection / Infrared Small Target (26.2%)**: `mAP@0.5 ↑`, `IoU ↑`, `nIoU ↑`, `Pd (%) ↑`, `Fa (10⁻⁶) ↓`, `AUC ↑`<br>• **Hyperspectral Classification (12.7%)**: `OA (%) ↑`, `AA (%) ↑`, `Kappa × 100 ↑` + per-class accuracy |
| **Ablation Matrix Design** | `✓ / ✗` (or `w/o`) matrix | Left columns show module toggles with `✓` and `✗` (or blanks), Row 1 = pure Baseline, middle rows progressively enable M1, M2, M3, bottom row = full Ours, while right columns report **accuracy metrics + Params/FLOPs deltas**, proving "minimal compute overhead buys a substantial accuracy leap"! |

---

## Part V: Writing High-Level Results Discussion (Discussion / Result Analysis)

The most common rookie mistake when writing experimental results is **"parroting numbers"**: *"From Table II, our method gets 91.2% F1, A gets 89.5%, B gets 88.1%, so our method is the best."*—reviewers find this irritating: *"I can read the numbers in the table myself; why are you reading them aloud to me?"*

### The High-Scoring "4-Step Attribution Discussion Formula" (Apply to Every Table and Figure!)

1. **Step 1: State the Core Takeaway Claim (1 sentence)**
   - Lead immediately with the highest-level conclusion proven by the table/figure (e.g., *"On the extreme heavy-cloud and steep-slope subset, our physics-guided mechanism achieves the most pronounced performance leap over all physics-blind baselines."*).
2. **Step 2: Anchor Key Comparative Numbers (1–2 sentences)**
   - Cite only the **2–3 most decisive numbers** (Ours vs. strongest recent SOTA, Ours vs. key ablated variant), giving both absolute values and **relative margins** (e.g., `+1.58 pp`, `64.1% lower AURC`, `8× faster`)—never recite the entire table!
3. **Step 3: Explain "Why?" at the Physical/Mechanistic Level (2–3 sentences — Where Skill Shows!)**
   - Connect the quantitative numbers back to the mechanisms designed in Methodology (e.g., *"This gain stems from our omnidirectional scan preserving cross-scale contextual continuity across elongated buildings at linear complexity, whereas patch-wise Transformers lose global semantic constraints at patch borders..."*).
   - Simultaneously **cross-reference the red zoom-in boxes in Fig. X**, pointing out exactly how specific false alarms or misses were eliminated!
4. **Step 4: Candidly Discuss Boundaries and Failure Cases (Standalone `Discussion` appears in 26.8% of papers)**
   - Dedicate a focused paragraph (or a standalone `V. DISCUSSION` / `LIMITATIONS` section) to objectively analyzing **under which extreme conditions your method still errs or yields diminishing returns** (e.g., slight phase lag on ultra-weak first arrivals at extreme low SNR, lack of explicit geometric regularization for building polygons, or parameter size constraints for onboard satellite deployment).
   - **Counter-Intuitive Bonus**: In TGRS peer review, **proactively, precisely, and quantitatively acknowledging 1–2 genuine limitations actually disarms nitpicking reviewers and substantially increases acceptance odds!**

---

## Part VI: How to Write the Conclusion

### 1. Exact Conclusion Statistics Across 232 TGRS Papers
- **Word Count**: Median **186.5 words** (mean 229 words; **golden zone 137–253 words**, slightly shorter than or comparable to the Abstract).
- **Sentence Count**: Median **8.0 sentences** (golden zone **6–11 sentences**).
- **Share Mentioning Future Work**: **42.2%**.
- **Share Mentioning Limitations**: **21.1%**.

### 2. Most Common Beginner Confusion: Abstract vs. Conclusion

| Comparison Dimension | Abstract (Opening Trailer) | Conclusion (Closing Summation) |
| :--- | :--- | :--- |
| **Reader State** | Reader knows zero details of your method yet | Reader has read every equation, figure, and experimental table |
| **Writing Focus** | **Sell the pain point + pitch the idea + headline the best results** (hook the reader to read on) | **Synthesize the paradigm contribution + distill core scientific insights + state boundaries & next steps** |
| **Tense Preference** | Mostly present tense (`we propose...`, `experiments demonstrate...`) | **Simple past / present perfect** for what this paper did (`In this article, we proposed/presented...`), present tense for scientific findings, future tense for future work (`Future work will focus on...`) |
| **Strictly Forbidden** | Citations `[1]`, undefined abbreviations | **Never copy-paste and synonym-paraphrase the Abstract!** |

### 3. Golden 4-Move TGRS Conclusion Structure (~180–220 words, 6–8 sentences)
1. **High-Level Closure (1–2 sentences)**: `In this article, we proposed [MethodName], a ... framework designed to address [Core Scientific Problem].`
2. **Synthesized Mechanism Recap (2–3 sentences)**: Do not re-list equations; summarize from a higher vantage point how your 2–3 mechanisms jointly resolved the pain points (`By integrating [M1] and [M2], our approach effectively bridges/overcomes ...`).
3. **Key Empirical Verdict & Generalizable Insight (1–2 sentences)**: Summarize cross-benchmark/field performance and what ablations revealed for the field (`Experimental evaluations across N benchmarks confirm ... Notably, ablation studies reveal that ...`).
4. **Restrained Limitations & Concrete Future Work (1–2 sentences)**: Precisely note 1 current boundary (e.g., extreme regimes / geometric priors / onboard lightweighting) and transition naturally to 1–2 concrete, actionable Future Work directions (avoid hollow clichés like *"In the future, we will keep improving accuracy"*).

---

## Part VII: References — How Many to Cite and How to Curate Them

### 1. Exact Reference Count & Recency Statistics Across 247 TGRS Papers

| Metric | Min | P10 | Q1 | **Median (Sweet Spot)** | Mean | Q3 | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Total References** | 14 | 40 | **48** | **59.0** | **60.9** | **69** | 85 | 243 (surveys / large foundation models) |
| **Past-3-Year Share** | 5.1% | 22.8% | **32.8%** | **43.9%** | 44.4% | **56.2%** | 67.0% | 86.7% |
| **Past-5-Year Share** | 17.6% | 41.3% | **51.6%** | **64.2%** | 63.5% | **75.8%** | 83.3% | 93.3% |

- **Golden Rules (Curate Your Bibliography Directly to These Ratios!)**:
  1. **Keep total references between 50 and 70** (never drop below 40, or reviewers suspect superficial literature coverage; regular research papers rarely need over 85).
  2. **Hard Recency Threshold**: **Past-5-year references must exceed 60%, and past-3-year references must reach 40%–55%!** If over half your bibliography predates 2018, reviewers immediately judge your work disconnected from the current frontier.
  3. **Journal Engagement & Venue Balance (Unwritten Rule!)**:
     - Cite at least **10–20 directly relevant papers published in *IEEE TGRS* within the past 3 years** (proving your work sits squarely inside the TGRS community—and Associate Editors frequently pick reviewers from the TGRS authors you cite!);
     - Balance with top RS/geoscience journals (`IEEE GRSL`, `IEEE JSTARS`, `ISPRS JPRS`, `RSE`, `Geophysics`) and top AI/CV venues (`IEEE TPAMI`, `CVPR`, `ICCV`, `ECCV`, `NeurIPS`, `ICLR`).

### 2. Section-by-Section Reference Allocation & 4 IEEE Citation Red Lines
- **Recommended Allocation by Section (for a 60-reference budget)**:
  - `I. Introduction`: **~20–25 refs** (4–6 domain surveys/context + 15–19 classic lineage & pain-point evidence);
  - `II. Related Work`: **~25–30 refs** (core prior art and recent SOTAs across 2–3 threads, partly overlapping with Intro);
  - `III. Methodology`: **~5–8 refs** (sources of borrowed operators, losses, physical models, or pretrained backbones);
  - `IV. Experiments`: **~10–15 refs** (primary citations for every public dataset + **every single comparison Baseline in your tables must carry an explicit citation `[x]`!**).
- **4 Non-Negotiable IEEE Citation Rules**:
  1. Number strictly sequentially from `[1]` in order of first appearance in the text;
  2. **Official IEEE Multi-Citation Format**: Use `[1]–[5]` for contiguous ranges or `[1], [2], [3]` (current IEEE editorial style prefers separate brackets `[1], [2], [3]` and en-dash ranges `[1]–[5]`; **never write `[1, 2, 3]`!**);
  3. **Never use a citation number as a grammatical subject** (Wrong: `[12] proposed a network.` → Correct: `Zhang et al. [12] proposed a network.` or `The method in [12] ...`);
  4. **Purge Stale arXiv Preprints**: If a paper originally appeared on arXiv and has since been formally published in TGRS / CVPR / TPAMI, **update it to the formal journal/conference volume, issue, pages, and DOI before submission**!

---

> **Next Manual**: Turn all empirical rules from these 260 papers into a ready-to-fill drafting tool and a razor-sharp revision audit! Open [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md).
