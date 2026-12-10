# Complete IEEE TPAMI Manual for Methodology Distillation, Experimental Design, Figure & Table Construction, Color Palettes, Discussion, Conclusion, and References

> **Empirical Basis**: Every empirical standard, math/theorem proportion, figure/table scale, tabular convention, and vector color value below is extracted strictly from **219 IEEE TPAMI full-text statistics** and **vector-graphics color parsing across 53 authentic published TPAMI PDFs** (see `corpus_stats/corpus_summary.json` for full details).

---

## Part 1: Methodology — Striking the Right Balance Between Conceptual Generality, Mathematical Elegance, and Modularity

Many beginners fall into one of two traps when writing a TPAMI Methodology section: either rushing through a conference-style network diagram with 3 loose equations (criticized as *lacks mathematical rigor and archival depth*), or exploding a simple network into 40 subscript-choked redundant equations that leave reviewers lost in a fog.

### 1. Hardcore Empirical Profile of Methodology Across 219 TPAMI Papers

| Methodology Element | Empirical Statistics (`n = 213–219`) | Direct Operational Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 13.0** (Mean 16.8, **Golden Zone 8–21**, P10–P90: 4–31) | Architecture / foundation-model papers typically use **6–16 clean core equations**; algorithm / theory papers can reach **20–80+**. Core principle: number only key definitions, core operators, objective functions, and theoretical propositions; summarize routine layers compactly! |
| **Algorithm Pseudocode Blocks** | **34.7%** (Over one-third of all papers!) | When involving iterative optimization, camera trajectory planning (e.g., `ViewCrafter`), optimizer updates (e.g., `Adan`), adaptive pruning/coding (e.g., `HAC++`), or conformal selection procedures (e.g., `PH-CS`), **strongly recommended to include 1 Algorithm box**, dramatically boosting reproducibility! |
| **Theorem / Lemma** | **19.6%** (43 papers; **median 2.0**, mean 3.2 when present, Q1–Q3: 2–4, max 14) | **Significantly higher than engineering journals!** Roughly one-fifth of TPAMI papers include formal mathematical theorems or lemmas (e.g., convergence rate bounds, error upper bounds, equivariance/invariance propositions, finite-sample FDR guarantees). |
| **Formal Proofs** | **10.0%** (Proofs directly in main text; others placed in Supplementary/Appendix) | **Practical Rule**: Keep short core lemmas in the main text; move long technical derivations exceeding half a page to `Appendix / Supplementary Material`, leaving intuitive explanations and core conclusions in the main body to preserve reading flow! |
| **Complexity / Efficiency Analysis** | **63.5%** (Nearly two-thirds of papers!) | TPAMI cares deeply about algorithmic scalability: place an **asymptotic time/space complexity $O(\cdot)$ comparison** at the end of Methodology, and supplement **Params / FLOPs / Latency / FPS / VRAM / Throughput** measurements in Experiments! |

### 2. The "Golden Five-Stage Distillation Architecture" for TPAMI Methodology
1. **`3.1 Problem Formulation & Preliminaries`**:
   - First rigorously define the input space, output space, core observation/optimization objective, and notation conventions in 1–3 equations (bold uppercase matrices/tensors $\mathbf{X}$, bold lowercase vectors $\mathbf{x}$, italic scalars $x$, calligraphic sets $\mathcal{X}$). If the paper builds on heavy prior theory (e.g., diffusion SDE/ODE, 3DGS rendering equations, conformal e-variables), give a crisp 150–250-word recap and **immediately pinpoint which term of the old formulation hits the bottleneck**.
2. **`3.2 Overview / Unified Principle` (See the Forest Before the Trees!)**:
   - Pair tightly with a **two-column overall architecture diagram (Fig. 2)**, tracing the data flow and inter-module synergy in 150–250 words to tell the reader explicitly: "Module A resolves Root Cause 1; Module B resolves Root Cause 2."
3. **`3.3 [Core Mechanism 1]` & `3.4 [Core Mechanism 2]` (Orthogonal Modules, Locked Onto Intro Pain Points)**:
   - Structure every subsection strictly as: **"Motivation callback (1–2 sentences) → Core mathematical derivation (3–6 clean equations) → Fundamental difference from prior work & intuitive insight (2 sentences)."**
   - **If Sub-Genre C (Theory) or carrying a theoretical bonus**: Follow the mechanism derivation immediately with **`Proposition / Theorem 1`**, rigorously proving the design's theoretical properties (e.g., gradient variance reduction, $O(\epsilon^{-3.5})$ convergence rate, distribution-free finite-sample coverage guarantee, scale-decoupling invariance).
4. **`3.5 Training Objective, Inference & Complexity Analysis`**:
   - State the total loss function and key hyperparameters; attach **Algorithm 1** for non-trivial training/inference pipelines; close with a **Complexity Analysis** paragraph comparing computational and memory complexity against mainstream SOTA.

---

## Part 2: Experimental Design System — How to Deliver TPAMI-Grade Ironclad Evidence That Stands a Three-Year Test

With a median of **18.0 pages** and **10 figures + 8 tables**, TPAMI devotes **40%–50% of the entire manuscript** to deep experiments and multi-dimensional validation. Compared with top conferences, the single most common TPAMI rejection line is: *"Experimental validation is too narrow for a TPAMI archival paper."*

### The "Six-Dimensional Ironclad Standard" for TPAMI Experimental Design
1. **Dimension 1: Breadth Across Benchmarks & Tasks**
   - Never evaluate on just 1–2 toy datasets! Mainstream TPAMI papers routinely cover **4–10+ recognized benchmarks** (e.g., `PROOF` tests 9 benchmarks + non-overlapping dataset + cross-modal retrieval; `Metric3D v2` tests 16 benchmarks; `FreqFusion` spans 4 major tasks: semantic segmentation, object detection, instance segmentation, and panoptic segmentation; `Adan` spans CV, NLP, and RL).
2. **Dimension 2: Generality Across Backbones & Scales**
   - Prove your method is not coupled to a single backbone! Demonstrate consistent gains across CNNs (ResNet/ConvNeXt), ViTs (Swin/DINOv2/SAM/MiT/BEiT), and varying model scales (Tiny/Small/Base/Large or 2B–34B) (see `UniMatch V2`, `Mini-Gemini`, `Hyper-YOLO`).
3. **Dimension 3: Dissecting Ablation Studies (73.1% Corpus-Wide, ~90%+ Among Regular Method Papers)**
   - Go beyond coarse "drop module A / drop module B" ablations: evaluate **internal alternative designs** (e.g., why ALPF+AHPF instead of standard conv? why Complementary Dropout instead of random augmentation?), **hyperparameter sensitivity curves**, and a **Conference V1 → Journal V2 item-by-item upgrade breakdown table** (mandatory for Sub-Genre B!).
4. **Dimension 4: Zero-Shot / Out-of-Distribution (OOD) Generalization & Stress Tests**
   - Probe true stress boundaries on unseen in-the-wild domains, distribution shifts (OOD), noise/occlusion/extreme resolutions, or ultra-large batch sizes (e.g., 1k–32k).
5. **Dimension 5: Real Downstream Utility & Efficiency–Accuracy Trade-off (63.5%)**
   - Report `Params (M)`, `FLOPs (G)`, `Latency (ms)`, `FPS`, `Peak GPU Memory (GB)`, or compressed storage (`MB`), and demonstrate tangible gains on real downstream tasks (e.g., `Metric3D v2` empowering monocular SLAM; `ViewCrafter` enabling real-time single-image 3D-GS rendering).
6. **Dimension 6: Statistical Rigor & Honest Failure Cases**
   - **21.5%** of the corpus report multi-seed `mean ± std`, **7.3%** run formal significance tests (t-test / Wilcoxon), and **45.2%** include real hardware / physical-platform verification; pairing this with a visual **Failure Cases** analysis displays flagship scholarly integrity!

---

## Part 3: Figure Construction & Authentic Vector Color Standards Extracted From 53 Real TPAMI PDFs

### 1. Figure Volume and Composition Statistics Across 218 TPAMI Papers
- **Figure Count**: Median **10.0 figures** (Mean 10.8, **Golden Zone 7–13**, P10–P90: 5–17).
- **Multi-Panel Layout**: **61.9%** widely adopt compact multi-panel `(a), (b), (c)...` layouts.
- **Caption Length**: Median **33.7 words** (Mean 33.7, **Golden Zone 30–38 words**, P10–P90: 26.6–40.4 words)—concise yet **highly self-contained**, focusing on explaining each subfigure, color/line encodings, and core visual takeaways.

### 2. The "6 Classic Core Figures" of IEEE TPAMI & Fig. 1 Golden Aesthetics

Based on the **empirical distribution of Fig. 1 types across 218 papers** (Architecture/Workflow: 71; Domain-Specific Diagnostic/Radar/Conceptual: 66; Qualitative Visual Comparison Teaser: 39; Feature/Error Analysis: 13; Benchmark/Dataset Overview: 11; Trade-off/Efficiency Curve: 13):

| Recommended Slot | Figure Type | Total Count Across 219 Papers | TPAMI-Grade Composition Secrets |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Page-1 Teaser / Radar Chart / Performance–Efficiency Frontier / Paradigm Contrast** | 218 Page-1 Aces | **Shapes the reviewer's first impression!** TPAMI's 4 favorite Fig. 1 archetypes: ① **Multi-benchmark radar chart or Pareto frontier** (e.g., `Metric3D v2` 16-benchmark radar, `Hyper-YOLO` Params–AP curve); ② **Ultra-clean paradigm contrast** (old paradigm vs. unified paradigm, e.g., `End-to-End Autonomous Driving`, `FreqFusion`); ③ **High-impact qualitative capability panorama** (e.g., `Mini-Gemini`, `ViewCrafter`, `MotionDiffuse`); ④ **Intuitive conference-vs.-journal leap visual** (e.g., `HAC++` 122.5× compression contrast). |
| **Fig. 2** | **Overall Framework & Data-Flow Diagram (Overall Architecture)** | 544 figures | Two-column `figure*` span, dashed boxes separating stages, annotated with key tensor shapes and equation numbers, **filled using the soft academic palette measured below**, orthogonal straight connectors with generous breathing room. |
| **Fig. 3** | **Fine-Grained Dissection of Core Innovation Module** | Optional by complexity | Clearly visualizes internal tensor flow for matrix operations, frequency filtering, hash-grid interpolation, or gated attention. |
| **Fig. 4–7** | **Qualitative Visual Comparisons** | **535 figures** | The visual showcase of CV TPAMI papers! Columns for SOTA baselines + Ours + GT, rows for diverse scenes/hard cases, **always adding red/gold zoom-in insets or error residual heatmaps** so superiority is unmistakable at a glance. |
| **Fig. 8–9** | **Parameter Sensitivity / Convergence / Efficiency–Accuracy Curves** | 323 figures | Line plots with markers and shaded error bands; scatter trade-off plots highlighting **Ours with a deep crimson star / bold solid line** in the Pareto-optimal corner. |
| **Fig. 10** | **Interpretability Diagnostics / Failure Case Analysis** | 126 figures | Spectral heatmaps, t-SNE feature clusters, attention maps, plus 1 honest group of Failure Case visualizations. |

---

### 3. "Top-Journal Color Standards" Extracted From Vector Graphics in 53 Real TPAMI PDFs (Authentic HEX + Python Code)

Using PyMuPDF, we directly parsed **53 TPAMI PDFs containing native vector graphics**, separately tabulating cross-paper frequencies of **diagram box Fill colors** and **plot/border Stroke colors** to distill two flagship palettes completely faithful to TPAMI's visual aesthetic:

#### Palette 1: Architecture / Workflow Diagram Box Fill Colors (Measured Top-Frequency Fills Across 53 TPAMI Vector PDFs!)
> **Core Aesthetic Rule**: The top 7 fill colors in TPAMI architecture diagrams are almost uniformly **high-lightness, low-saturation Pastel Academic Tones**, paired with thin dark-blue or dark-gray borders (`0.75–1.0 pt`) so black text inside every box stays razor-sharp in both print and digital viewing!

| Visual Role | Authentic Fill HEX Measured in 53 PDFs (Paper Count) | Recommended Dark Border Stroke HEX | Typical Module Usage |
| :--- | :---: | :---: | :--- |
| **Soft Mint** | **`#E4F4DC`** (19 papers, **Top 1!**) / `#C4E4B4` (13 papers) | `#548434` (10 papers) / `#04B454` (8 papers) | Feature fusion, decoders, lightweight / refinement modules |
| **Soft Cream** | **`#FCF4CC`** (17 papers, **Top 2!**) / `#FCE49C` (10 papers) | `#FCC404` (14 papers) / `#BC9404` (7 papers) | Attention mechanisms, gating, positional encoding, prompt modules |
| **Soft Ice Blue** | **`#DCECF4`** (16 papers, **Top 3!**) / **`#DCE4F4`** (14 papers) | **`#4474C4`** (8 papers) / **`#142C54`** (11 papers) | Backbone encoders, ViT/CNN/Mamba base blocks, main data stream |
| **Soft Peach** | **`#FCE4D4`** (15 papers, **Top 5!**) / `#FCCCAC` (11 papers) | **`#EC7C34`** (7 papers) / `#C45C14` (5 papers) | **Highlight fill for our core proposed module**, loss functions & supervision heads |
| **Solid Accent Blue** | **`#4474C4`** (16 papers) / `#5C9CD4` (10 papers) | `#142C54` (11 papers) | Primary bar-chart color, header ribbons, dark badges for core operators |
| **Muted Slate Purple / Auxiliary** | `#B4C4E4` (10 papers) / `#F4B484` (10 papers) | **`#7434A4`** (10 papers) | Cross-modal / text encoder branches, auxiliary context modules |

#### Palette 2: High-Contrast Stroke & Curve Colors for Line, Radar, and Bar Charts (Measured Top-Frequency Strokes Across 53 TPAMI Vector PDFs!)
> **Core Golden Rule**: In line charts, radar plots, and ablation bar charts, reserve high-saturation Crimson Red **`#C40404`** (observed in 11 papers as high-frequency Stroke) for **Ours (`2.0–2.4 pt` linewidth + solid marker)**, assigning remaining SOTA baselines sequentially to steel blue, royal purple, forest green, warm orange, deep ochre gold, and cerulean blue paired with distinct linestyles (`--`, `-.`, `:`) so every curve stays distinguishable even in grayscale print!

| Priority Order | Authentic Stroke HEX Measured in 53 PDFs (Paper Count) | Color Name | Recommended Data Role |
| :---: | :---: | :--- | :--- |
| **1 (Hero Highlight)** | **`#C40404`** (11 papers) | **Deep Crimson Red** | **Ours (proposed method curve / radar contour / key zoom-in box)** |
| **2** | **`#142C54`** (11 papers) / **`#4474C4`** (8 papers) | **Deep Navy / Academic Steel Blue** | Strongest recent SOTA baseline 1 / axis spines & reference line |
| **3** | **`#7434A4`** (10 papers) | **Royal Purple** | Strong baseline 2 / theoretical curve comparison |
| **4** | **`#548434`** (10 papers) / `#04B454` (8 papers) | **Academic Forest Green / Emerald** | Baseline 3 / ablation variant |
| **5** | **`#FC7C0C`** (7 papers) / **`#EC7C34`** (7 papers) | **Warm Orange** | Baseline 4 / conference V1 comparison curve |
| **6** | **`#FCC404`** (14 papers, **Stroke Top 1!**) | **Golden Amber** | Local zoom-in bounding box / key region callout (avoid pure light yellow on white-background curves; darken slightly to `#D9A404` or `#BC9404` for lines) |
| **7** | **`#0474C4`** (8 papers) / `#2C74B4` (7 papers) | **Cerulean Blue** | Baseline 5 / auxiliary comparison group |

#### Ready-to-Reuse Matplotlib Global Styling Code for IEEE TPAMI
- **Standard Dimensions**: Single-column width **`3.5 inch` (8.89 cm)**, double-column span **`7.16 inch` (18.19 cm)**;
- **Typography Standard**: Use **`Times New Roman`** for plot text and axes (or crisp sans-serif **`Arial / Helvetica`** inside architecture diagrams), ensuring minimum font size after final scaling is **≥ 7.5–8 pt**; export pure vector plots as `.pdf` / `.eps`, and figures containing natural/rendered images at **≥ 300–600 DPI**.

```python
# Copy directly into Python: Matplotlib style built from vector color palettes across 53 IEEE TPAMI PDFs
import matplotlib.pyplot as plt

plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 8.5,
    "axes.labelsize": 9.0,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.8,
    "xtick.labelsize": 8.0,
    "ytick.labelsize": 8.0,
    "axes.linewidth": 0.8,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "grid.linestyle": "--",
    "grid.alpha": 0.28,
    "savefig.dpi": 600,
    "savefig.bbox": "tight",
})

# Vector curve/bar palette from 53 TPAMI papers (reserve first Crimson Red slot for Ours)
TPAMI_PLOT_COLORS = [
    "#C40404",  # Ours: Deep Crimson Red
    "#4474C4",  # SOTA 1: Academic Steel Blue
    "#7434A4",  # SOTA 2: Royal Purple
    "#548434",  # SOTA 3: Academic Forest Green
    "#EC7C34",  # SOTA 4: Warm Orange
    "#142C54",  # Baseline / Reference: Deep Navy
    "#0474C4",  # Baseline 5: Cerulean Blue
    "#BC9404",  # Baseline 6: Deep Ochre Gold
]

# Soft Pastel diagram fill palette from 53 TPAMI papers (Fill -> Border pairs)
TPAMI_DIAGRAM_FILLS = {
    "mint":  ("#E4F4DC", "#548434"),
    "cream": ("#FCF4CC", "#BC9404"),
    "blue":  ("#DCECF4", "#4474C4"),
    "peach": ("#FCE4D4", "#EC7C34"),
    "slate": ("#DCE4F4", "#142C54"),
}
```

---

## Part 4: Table Construction Standards — How to Deploy a Median of 8 Tables Strategically

### 1. Hardcore Table Statistics Across 217 TPAMI Papers
- **Total Tables**: Median **8.0 tables** (Mean 9.6, **Golden Zone 5–12**, P10–P90: 3–17; multi-benchmark or per-scene detailed tables such as `Octree-GS` reach 15–31 tables).
- **6 Core Table Archetypes (Ranked by Total Occurrences Across 219 Papers)**:
  1. **Multi-Benchmark Quantitative SOTA Main Comparison Tables** (752 tables — the absolute core!);
  2. **Per-Task / Per-Scene / Extended Breakdown Tables** (381 tables);
  3. **Component & Internal-Variant Ablation Matrix Tables** (358 tables);
  4. **Dataset / Benchmark Statistics & Evaluation Protocol Tables** (347 tables);
  5. **Computational Complexity, Memory, Throughput & Compression Efficiency Tables** (135 tables);
  6. **Notation / Hyperparameter & Training Configuration Tables** (101 tables).

### 2. 7 Golden Rules for TPAMI Table Typesetting and Information Design (Empirically Backed!)
1. **Top Captions + Roman Numerals**: Follow IEEE format by placing captions above the table, e.g., `TABLE I` (centered) + concise title in uppercase or title case (some `compsoc` preprints use `Table 1:`, standardized to `IEEEtran` upon acceptance).
2. **Metric Direction Arrows `↑ / ↓` (Used in 54.3%!)**: Over half of TPAMI papers explicitly annotate headers with `mIoU (%) ↑`, `PSNR (dB) ↑`, `LPIPS ↓`, `RMSE ↓`, `Storage (MB) ↓`, `FPS ↑`—**strongly recommended for 100% consistency!**
3. **Bold Best + Underline Second-Best (Used in 47.5%!)**: Format best as **Bold** and second-best as <u>Underline</u> (optionally tint the Ours row with subtle light gray/blue `#F2F5FA`), and state the convention in the table caption so reviewers spot your lead in 2 seconds.
4. **Group by Architecture / Paradigm / Training Protocol**: Never dump methods in a flat unsorted list! Use horizontal rules (`\midrule`) to group methods clearly by **Backbone Architecture (ResNet / ViT / DINOv2)**, **Training Paradigm (Supervised / Zero-Shot / Semi-Supervised)**, or **Model Scale (Tiny / Small / Base / Large)**, noting `Venue/Year` on each row (e.g., `CVPR'24`, `ECCV'24`, `TPAMI'25`) to guarantee **Apple-to-Apple Comparison**!
5. **Ablation Tables Must Include Compute Cost Columns**: Use `✓ / ✗` to toggle each module alongside `Params (M) / FLOPs (G) / Latency (ms)` and core accuracy metrics, proving visually that "performance gains do not come from brute-force parameter inflation."
6. **Statistical Stability Reporting (21.5% Report `mean ± std`)**: Whenever randomness is involved (sampling, semi-supervised splits, RL, few-shot, statistical inference), report `mean ± std` across multiple independent runs.
7. **Handling Oversized Per-Scene Tables**: If you need to report 15+ individual scene breakdowns like `Octree-GS` (`TPAMI_005`), keep the "all-benchmark summary main table + key ablation/efficiency tables" in the main text, and place exhaustive per-scene tables cleanly in the Appendix or Supplementary Material so they never drown the core narrative.

---

## Part 5: Complete Standards for Discussion, Limitations, Conclusion, and References

### 1. Result Discussion & Standalone `Discussion` Section (24.7% Include a Standalone Section)
When interpreting any table or figure group, never act as a "number-reading parrot." Progress strictly through four steps: **"Core Takeaway sentence (1 sentence) → Anchor 2–3 hardest comparative numbers & relative margins (1–2 sentences) → Trace causal attribution back to underlying math/frequency/geometry principles (2–3 sentences) → Cross-reference qualitative zoom-in visuals or ablation evidence (1 sentence)."**
- **On Standalone `Discussion / Limitations`**: **24.7%** of TPAMI papers in our corpus include a dedicated `Discussion` section (another **14.5%** explicitly discuss Limitations in Conclusion). TPAMI prizes intellectual breadth and boundary awareness—proactively discussing **Failure Cases, computational boundaries, assumption breakdown scenarios, and potential societal/ethical impacts (e.g., generative misuse, clinical compliance for medical models)** earns tremendous respect from senior reviewers!

### 2. Precision Standards for Conclusion (`n = 83`)
- **Empirical Volume**: Median **182.0 words** (Mean 222 words, **Golden Zone 130–262 words**), median **7.0 sentences** (Golden Zone **6–10 sentences**).
- **Core Elements**: **34.9%** explicitly outline Future Work, and **14.5%** mention Limitations.
- **Ironclad Distinction From Abstract**: **Never merely paraphrase your Abstract!** While the Abstract pitches the problem and framework (present tense), the Conclusion uses **past / present-perfect tense** to synthesize the paper's core paradigm contributions, distill **1–2 universal scientific insights worth remembering**, candidly state boundaries, and point to 1–2 concrete, high-value future directions.

### 3. References — Why Is TPAMI's Median Reference Count as High as **88**?

| Reference Metric | Valid Sample `n` | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total References** | 212 | 56 | **69** | **88.0** | 115.2 | **121.8** | 229 | Regular papers median **81 refs** (aim for **70–110 refs**); authoritative surveys/benchmarks median **205 refs** (often 170–370+ refs)! |
| **Share From Last 3 Years** | 217 | 21.3% | **31.5%** | **44.8%** | 45.4% | **58.0%** | 72.2% | Nearly half of all citations must cover cutting-edge work from the past 3 years! |
| **Share From Last 5 Years** | 219 | 46.3% | **56.5%** | **68.7%** | 66.2% | **78.0%** | 85.9% | Over two-thirds fall within the last 5 years, while retaining ~20%–30% foundational classics spanning a decade+! |

**The "Four Red Lines" for TPAMI References**:
1. **Substantial Volume & Comprehensive Scope**: Submitting a regular TPAMI paper with only 35 references signals shallow literature survey and narrow vision; target **70–110 references**, balancing foundational milestones (e.g., ResNet, Transformer, DDPM, NeRF, 3DGS) with cutting-edge advances.
2. **Never Omit Recent Direct Competitors or Prior TPAMI Papers**: Thoroughly audit related works from the past 2–3 years in **IEEE TPAMI, CVPR, ICCV, ECCV, NeurIPS, ICML, ICLR, and IJCV**, and verify you cite **10–15+ classic and recent *IEEE TPAMI* papers**.
3. **Scrub Outdated arXiv Citations Completely**: Many preprints have since been formally published at CVPR/ICCV/NeurIPS/TPAMI—audit every entry prior to submission and replace accepted arXiv preprints with official venue, year, and page numbers!
4. **Strict IEEE Numbered Citation Formatting**: Number sequentially by order of appearance `[1]`; use en-dashes for consecutive ranges `[1]–[5]` and separate non-consecutive citations as `[1], [3], [5]` (never `[1, 3, 5]`); never use `[12]` as a grammatical subject (write `Hu et al. [12]` or `Metric3D v2 [12]`).

---

> **Transition to Next Manual**: Now that you have mastered all principles, empirical benchmarks, figure/table standards, and color palettes, jump straight into execution—with complete fill-in-the-blank English templates and a 30-item TPAMI pre-submission red-line checklist! Open [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md).
