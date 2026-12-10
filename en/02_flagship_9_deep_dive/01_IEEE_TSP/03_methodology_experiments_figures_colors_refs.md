# Complete Manual for IEEE TSP Methodology, Experimental Design, Figure & Color Construction, Discussion, Conclusion, and References

> **Data Basis**: Every mathematical layout rule, experimental paradigm, figure/table specification, and HEX color palette below is extracted directly from **220 verified *IEEE Transactions on Signal Processing* (IEEE TSP) full-text statistics** and **empirical vector-graphics color parsing of 62 published regular-issue PDFs**, built specifically to help beginners conquer the hardcore middle and back halves of an IEEE TSP paper.

---

## Part 1: Methodology & Theory — How to Orchestrate 55 Equations and 6 Theorems Without Drowning the Reader

If vision/engineering flagships compete on network block diagrams and multi-dataset leaderboards, **IEEE TSP competes on mathematical rigor, structural elegance, and readable derivation flow**. Many beginners face a dilemma: too brief, and reviewers criticize *"lacks theoretical depth / skipped steps"*; dump every algebraic step into the main text, and it reads like dry scratch paper that exhausts reviewers by page 5.

### 1. Empirical Rigor Profile of 220 IEEE TSP Papers (Eye-Opening Benchmarks!)

| Theoretical & Methodological Element | Effective Sample `n` | Empirical Coverage / Median | Golden Zone (Q1–Q3) | Typical Range (P10–P90) | Non-Negotiable Requirement for Authors |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Numbered Equations** | 220 | **Median 55.0** (Mean 55.4) | **39–70 eqs.** | 26–95 eqs. | TSP derivations must be **verifiable step by step and self-consistent**; a manuscript with only a dozen equations is easily deemed lacking in depth |
| **Formal Theorem / Lemma / Prop.** | 220 | **85.9% contain theorems** (189/220!) | **3–9 items** (Median **6.0**) | 2–11 items | **Nearly 90% of TSP papers include formal theorems/lemmas/propositions**—even engineering- or learning-oriented manuscripts should distill 2–4 theoretical propositions! |
| **Formal Proof** | 220 | **73.2%** | — | — | Every Theorem/Lemma must have a matching proof; **never brush past core steps with *"It is easy to see..."*** |
| **Algorithm Pseudocode Blocks** | 220 | **73.2%** | 1–4 blocks | — | Whenever an iterative, search, optimization, or estimation procedure is proposed, wrap it in a formal `Algorithm 1` pseudocode block |
| **Complexity Analysis** | 220 | **72.7%** | — | — | Must provide exact Big-$\mathcal{O}(\cdot)$ computational (Flops) and/or communication overhead analyses, benchmarked side by side against baselines |

### 2. The "Six-Layer TSP Mathematical Architecture" for Master-Level Readability

How do you arrange 55 equations and 6 theorems so they flow effortlessly and delight reviewers? Follow this golden structural blueprint:

```
Layer 1: Section II — System/Signal Model & Problem Formulation (Physical Observation Model + Exact Problem (P1))
   • Open with Fig. 1 (system geometry / signal-flow diagram) to give abstract symbols an immediate physical picture;
   • Clearly define the observation model, constraints, and explicitly list `Assumption 1, Assumption 2` (put theoretical premises upfront!);
   • Explicitly dissect 2–3 mathematical obstacles in (P1) (nonconvexity, tight variable coupling, high-dimensional inversion, discrete combinatorics).
        │
Layer 2: Section III — Fundamental Limits / Structural Properties (Fundamental Bounds or Solution-Structure Theorems)
   • Derive the "soul theorem" first: e.g., CRB / FIM (Theorem 1), asymptotic scaling law (Corollary 1), uniqueness or low-dimensional subspace structure (Theorem 2);
   • ★ Key Craft: Follow every core theorem immediately with a `Remark 1` (3–5 sentences)—translating the cold formula into physical intuition and engineering implications!
        │
Layer 3: Section IV — Proposed Algorithm Design (Exploiting the Above Structure for Efficient Solving)
   • Progress cleanly via "variable splitting → subproblem relaxation/equivalence (Lemma 1) → closed-form updates → Algorithm 1 pseudocode";
   • Explicitly specify the Initialization strategy and Stopping Criterion (e.g., relative objective change < 10^-4).
        │
Layer 4: Theoretical Convergence / Optimality / Error Analysis (Closing the Theoretical Guarantee Loop)
   • Prove via formal Theorem: monotonic descent, convergence to stationary/global optima, convergence rate (e.g., O(1/√T) or linear rate), or estimation error upper bound.
        │
Layer 5: Computational Complexity & Implementation Analysis (Complexity & Scalability Verification)
   • Break down per-step matrix operations line by line for Algorithm 1, sum the total complexity, and compare against baselines (ideally with a Complexity Table).
        │
Layer 6: Appendix A / B / C — Graceful Offloading of Long Proofs (★ Supreme Technique to Keep Readers Above Water!)
   • Keep insightful 3–8 line proofs in the main text; for tedious matrix-calculus or inequality-bounding proofs exceeding ~15 lines, leave a crisp
     `Proof: See Appendix A.` (or a 2-sentence Proof Sketch) in the main text and place the full derivation neatly in the Appendices!
```

### 3. Four "Anti-Crash Iron Rules" for Mathematical Writing
1. **Respect the Hierarchy of `Assumption`, `Lemma`, `Proposition`, `Theorem`, and `Corollary`**:
   - `Assumption`: Explicit mathematical premises required for derivations (e.g., bounded channels, $L$-smoothness, strongly connected graphs);
   - `Lemma`: Intermediate technical helper results constructed solely to prove a main theorem;
   - `Proposition`: Useful standalone properties subordinate to the main theorems (e.g., closed-form solution of a subproblem, an equivalent reformulation);
   - `Theorem`: **The 1–3 heavyweight theoretical pillars of the entire paper** (e.g., universal LDS structure, general multi-target CRB, global/stationary convergence rate of the main algorithm);
   - `Corollary`: Direct physical insights specialized from a Theorem under limiting regimes (single target, high SNR, massive array $N \to \infty$, such as the `4.77 dB` gain ceiling).
2. **Use `Remark` as Your "Translator"**: Pure theorems are dense; TSP reviewers love seeing a concise, insightful `Remark` right beneath a `Theorem`—explaining *"what $1/N^3$ scaling as $N \to \infty$ physically means"* or *"how Eq. (15) reduces cleanly to classical benchmark [X] when parameter $\alpha \to 0$ (Sanity Check!)."*
3. **Integrate Equations Into Complete Grammatical Sentences**: Every displayed equation must carry proper English punctuation (period `.` at sentence end, comma `,` before `where`), and **`where` must immediately define every newly introduced symbol in that equation**!
4. **Algorithm Pseudocode Discipline**: Must specify `Input:`, `Output:`, `Initialize:`, `repeat / for t = 1, 2, ... do`, reference exact main-text equation numbers at each update step (e.g., `Update W^(t+1) via (18)`), and state `until convergence criterion is met`.

---

## Part 2: Experimental & Simulation Design System (`Numerical / Simulation Results`)

IEEE TSP's experimental philosophy differs fundamentally from vision/deep-learning venues—**TSP never cares about "cramming 15 networks onto 8 datasets to squeeze out 0.3%"; instead, every simulation figure must test a mathematical theorem, hug a theoretical bound, or scan a physical phase transition!**

### 1. Empirical Validation Statistics Across 220 TSP Papers

| Experimental / Validation Element | Empirical Rate (`n=220`) | Interpretation & Mandatory Checklist |
| :--- | :---: | :--- |
| **Monte Carlo Simulation / CRB Theoretical Bound Comparison** | **65.5% (144/220)** | **IEEE TSP's #1 core experimental paradigm!** Typical setup: average over `100–2,000` independent Monte Carlo trials and plot estimator RMSE/NMSE alongside the **theoretical CRB / CRLB or closed-form analytical expression** on the same log-scale figure to prove zero derivation bias and tight approach to physical limits! |
| **Hardware Testbed / Real-World Dataset Validation** | **33.2% (73/220)** | Roughly one-third of TSP papers complement synthetic simulations with real radar/array measurements, wireless channel measurements, real sensor/social graphs, or image/MNIST/CIFAR-10/financial data—dramatically strengthening credibility! |
| **Multi-Run `mean ± std`** | **20.0% (44/220)** | In stochastic optimization, graph learning, federated learning, and School C ML papers, reporting shaded error bands or `mean ± std` across multiple random seeds is a major plus. |
| **Conventional DL Ablation Tables** | **Only 5.0% (11/220)** | **Huge contrast!** Because TSP algorithms stem from theorems and derivations, you do not need artificial "remove Conv Block A/B" ablation tables; replace them with **key physical/optimization parameter sweeps, convergence verification, and robustness tests under channel/topology/model mismatch**! |
| **Open-Source Code Repository (Full Text)** | **29.5% (65/220)** | Rapidly growing in TSP (especially algorithm unrolling, graph learning, and complex optimization), strongly reducing reviewer skepticism about numerical reproducibility. |

### 2. The "Five Golden Experiment Suites" of Top IEEE TSP Papers
1. **Experiment 1: Algorithmic Convergence Verification (Mandatory for Optimization/Iterative Papers!)**
   - Plot "Objective Value / Gradient Norm / Constraint Violation vs. Iteration Index $t$ (or CPU Runtime)" (typically on a `semilogy` scale);
   - Verify monotonic descent, sensitivity to step sizes / initializations, and confirm empirical convergence order matches Theorem predictions.
2. **Experiment 2: Performance vs. SNR / Transmit Power (Mandatory for Estimation & Communications!)**
   - **Must overlay theoretical benchmarks**: overlay the **dashed CRB / CRLB** (or Oracle known-support / true-channel bound) for estimation, and the **global optimum (e.g., exhaustive / BT-BFS / branch-and-bound on small instances)** for optimization, showcasing that your low-complexity algorithm nearly coincides with theoretical limits!
3. **Experiment 3: Physical Dimension & Parameter Scaling-Law Sweeps (Parameter Sensitivity & Scaling Law)**
   - Sweep core physical dimensions: antenna count $N$, snapshots $L$, target range $r$, user count $K$, sparsity $s$, graph edge density, quantization bits $b$, privacy budget $\epsilon$, etc.;
   - **Directly verify asymptotic scaling theorems** (e.g., whether the slope matches theoretical $1/N^3$, the $4.77\text{ dB}$ ceiling, or the communication–sensing Pareto tradeoff frontier!).
4. **Experiment 4: Computational Complexity & Communication Overhead Validation (Runtime & Communication Overhead)**
   - Echoing the Big-$\mathcal{O}(\cdot)$ analysis, report actual CPU runtime (seconds/milliseconds) or total communicated bits as system scale $N$ grows, substantiating "low complexity / low overhead."
5. **Experiment 5: Model-Mismatch Robustness & Real-Data Testing (Mismatch Robustness / Real Data)**
   - Deliberately relax idealized simulation premises (non-Gaussian noise, unknown dynamics, imperfect CSI, time-varying unbalanced graphs, non-i.i.d. data), or evaluate on real datasets / hardware testbeds to prove practical resilience.

---

## Part 3: Figure Construction & Vector-Extracted HEX Color Standards From 62 Published TSP PDFs

### 1. Figure Count & Composition Statistics Across 218 TSP Papers
- **Total Figures**: Median **8.0 figures** (mean 8.1, **golden zone 6–10 figures**, P10–P90: 4–13 figures).
- **Multi-Panel Subfigure Rate**: **45.9%** of papers use `(a), (b), (c)` multi-panel layouts (arranging 2–3 coupled parameter curves side by side across two columns or stacked vertically).
- **Caption Length**: Median **34.5 words** (mean 34.5, Q1–Q3: **30–39 words**), concisely specifying **axis quantities, fixed simulation parameters (e.g., $M=64, K=8, \text{SNR}=10\text{ dB}$), and each subfigure's role**.

### 2. The "6 Classic Figure Types" and Layout Order in IEEE TSP

| Recommended Slot | Figure Type | Corpus Frequency (220 Papers) | Key Construction Essentials (Instant Professional Polish!) |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **System / Physical Geometry Model or Motivation Tradeoff** | **70 papers use directly as Fig. 1** (220 total in corpus) | Illustrate array geometry (spherical-wave range $r$, angles $\theta,\phi$, RIS/MA movement region), multi-cell topology, or signal-processing pipeline; **100% notation consistency with Section II equations!** |
| **Fig. 2** | **Algorithm Convergence Curves** | **265** performance/convergence figures total | X-axis: Iteration / Time; Y-axis: Objective Value or log-scale Gradient Norm / Residual (`semilogy`), demonstrating rapid, smooth convergence across scales or parameters. |
| **Fig. 3–5** | **Core Performance vs. SNR / Power (With CRB Reference)** | **The flagship soul figures of TSP!** | **Error metrics (MSE/RMSE/NMSE) MUST use a log Y-axis (`semilogy`)!** Plot theoretical CRB / CRLB as a **black or deep navy dashed/dash-dotted line (without cluttered markers)**, with your proposed method as a bold solid line + distinct solid/open markers hugging it closely! |
| **Fig. 6–7** | **Parameter Sweeps / Scaling Laws / Pareto Tradeoff Frontiers** | **Most frequent experimental class (366 figures!)** | E.g., "Communication Rate vs. Sensing CRB Tradeoff," "RMSE vs. Antennas / Range / Snapshots," "Quantization Bits vs. Accuracy"—clearly exposing physical knees and phase transitions! |
| **Fig. 8** | **Complexity / Runtime / Scalability or Physical Visualizations** | **92** efficiency + **270** qualitative/distribution figures | CPU time vs. dimension $N$ (often log-scale to highlight the dramatic scissors gap between $O(N)$ and $O(N^3)$), beampatterns, 3D/slice ambiguity functions, recovered graph topologies, or multi-target tracks. |

---

### 3. Complete "Published Color Palette Standards" Extracted From Vector Graphics of 62 Real IEEE TSP PDFs (Empirical HEX Codes!)

We directly parsed **62 IEEE TSP full-text PDFs containing pure vector graphics**, separating **curve stroke colors (Stroke, primarily from MATLAB / Matplotlib / TikZ plots)** and **block fill colors (Fill, primarily from system block diagrams, bar charts, confidence bands, and highlights)**. The result is striking: **IEEE TSP's visual DNA blends "modern MATLAB scientific color cycles + classic high-contrast Matplotlib cycles + soft Morandi system-diagram fills"!**

#### Palette 1: Simulation Curve / Line-Plot Stroke Palette (Top Empirical Stroke HEX From 62 Vector PDFs, Maximum Separability!)
> **Empirical Reality**: Most TSP curve plots contain 5–8 benchmark curves + 1 theoretical bound (CRB). Remarkably, the top 7 empirical stroke colors closely align with **modern MATLAB academic defaults** (deep blue, vermilion, amber gold, royal purple, sky cyan, olive green) and **classic Matplotlib red/blue/green**!
> **Golden Iron Law**: Never rely on color alone to distinguish curves! **Always pair distinct colors with distinct line styles (`-`, `--`, `-.`, `:`) AND distinct markers (`o`, `s`, `^`, `d`, `v`, `*`)**—ensuring 100% legibility even when a reviewer prints the paper in black and white!

| Priority Rank | Empirical Real HEX (Extracted From 62 Vector PDFs) | Empirical Frequency | Color Name | Recommended Curve Role (Copy Directly!) |
| :---: | :---: | :---: | :--- | :--- |
| **1 (Primary Line)** | **`#0474BC`** (or `#0474C4`) | **16 + 9 papers** | **TSP Classic Deep Blue (MATLAB Blue)** | **Primary showcase line**: proposed main algorithm (or top baseline), solid line `-` + circle/star marker, linewidth `1.8–2.0 pt` |
| **2 (High-Contrast Red/Vermilion)** | **`#DC541C`** (or `#D4242C` / `#C40404`) | **13 / 5 / 4 papers** | **Vermilion / Crimson** | **Most eye-catching highlight for Proposed Method** (especially when baselines use cool blues/grays, `#DC541C` or `#D4242C` pops immediately!) |
| **3** | **`#ECB424`** (or `#FCB404`) | **13 / 5 papers** | **Amber Gold (Academic Gold)** | Benchmark 2 (use slightly thicker `1.5 pt` + dark-edged markers so it stays crisp on white backgrounds) |
| **4** | **`#7C2C8C`** (or `#9464BC`) | **11 / 4 papers** | **Royal Purple** | Benchmark 3 (dashed `--` + upward triangle `^`) |
| **5** | **`#74AC34`** (or `#2CA42C`) | **9 / 5 papers** | **Scientific Olive / Forest Green** | Benchmark 4 (dash-dot `-.` + diamond `d`) |
| **6** | **`#4CBCEC`** | **9 papers** | **Sky Cyan** | Benchmark 5 (dashed `--` + downward triangle `v`) |
| **7** | **`#142C54`** (or near-black `#1A1A1A`) | **4 papers** | **Deep Navy / Black** | **Theoretical Benchmark Bound (CRB / CRLB / Global Optimal)**—must use dashed `--` or dotted `:` to signify a theoretical ceiling/floor! |
| **8** | **`#1C74B4`** / **`#FC540C`** | **5 / 6 papers** | **Matplotlib Steel Blue / Bright Coral Orange** | Extended Benchmarks 6–7 (ideal for unified Python Matplotlib styling) |

#### Palette 2: System Diagram / Flowchart / Shaded Region Fill Palette (Top Empirical Fill HEX From 62 Vector PDFs)
> **Empirical Reality**: System block diagrams (signal processing blocks, RIS/array nodes, iterative solver boxes) and error bands must avoid garish saturated fills; use **soft pale blue, soft peach-apricot, soft cream yellow, and soft sage green** for main containers, reserving the #1 empirical accent **`#A4CC3C`** or deep blue **`#0474C4`** strictly for small critical physical elements (transmit antennas, active RIS elements, focal targets)!

| Visual Role | Empirical Real HEX (Extracted From 62 Vector PDFs) | Empirical Frequency | Recommended Border HEX | Typical TSP Diagram Usage |
| :--- | :---: | :---: | :---: | :--- |
| **Soft Ice / Steel Blue Fill** | **`#DCECF4`** / **`#BCD4EC`** / **`#9CC4E4`** | 4 / 4 / 5 papers | `#0474BC` / `#142C54` | Standard signal processing blocks (FFT, matched filter, BS module), confidence-interval shading (`std` bands) |
| **Soft Peach / Apricot Fill** | **`#FCE4D4`** / **`#F4B484`** | **6** / 4 papers | `#DC541C` | **Highlight container for your core novel module** (e.g., LDS compression block, DRO regularizer, closed-form posterior module) |
| **Soft Cream / Pale Amber** | **`#FCF4CC`** / **`#FCE49C`** | **5** / 4 papers | `#C48C14` | Physical channel / constraint blocks (RIS phase shifts, random communication symbols, noise injection, quantizer) |
| **Soft Sage Green** | **`#ACD48C`** | 4 papers | `#548434` | Optimization solver / output layer / distributed neighbor node fills |
| **Vivid Lime Accent** | **`#A4CC3C`** | **20 papers (#1 Fill!)** | `#548434` | **Small-area element highlight**: key RIS elements, active targets, sensor nodes, or highlighted bar-chart items (never flood large backgrounds!) |
| **Deep Blue Solid Bar / Header** | **`#0474C4`** / **`#0474BC`** | **11 / 10 papers** | `#142C54` | Primary bar-chart bars, dark header strips on block diagrams (paired with bold white text) |

#### Copy-and-Run IEEE TSP Publication-Grade Matplotlib Script (Built for Log-Scale MSE/CRB vs. SNR Curves!)

```python
import numpy as np
import matplotlib.pyplot as plt

# 1. IEEE TSP publication-grade global typography (matches two-column Times New Roman)
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",        # Seamlessly blends LaTeX math with Times fonts
    "font.size": 8.5,
    "axes.labelsize": 9.5,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.5,
    "xtick.labelsize": 8.5,
    "ytick.labelsize": 8.5,
    "axes.linewidth": 0.8,
    "lines.linewidth": 1.6,
    "lines.markersize": 5.2,
    "grid.linestyle": "--",
    "grid.linewidth": 0.5,
    "grid.alpha": 0.35,
    "savefig.dpi": 600,
    "savefig.bbox": "tight",
})

# 2. Classic high-contrast palette extracted from 62 published TSP vector PDFs
TSP_STROKES = {
    "ours":      "#DC541C",  # Vermilion (#2 empirical frequency, highly prominent)
    "proposed2": "#0474BC",  # TSP Deep Blue (#1 empirical frequency)
    "base1":     "#7C2C8C",  # Royal Purple (#4 empirical)
    "base2":     "#74AC34",  # Scientific Olive Green (#7 empirical)
    "base3":     "#ECB424",  # Amber Gold (#3 empirical)
    "base4":     "#4CBCEC",  # Sky Cyan (#5 empirical)
    "crb":       "#142C54",  # Deep Navy (theoretical CRB dashed reference)
}

# 3. Demo: IEEE TSP classic single-column log-scale RMSE vs. SNR (with CRB baseline)
snr_db = np.arange(-10, 25, 5)
fig, ax = plt.subplots(figsize=(3.5, 2.65))  # IEEE single-column golden size: 3.5 inches

ax.semilogy(snr_db, 10**(-0.1*snr_db - 0.8), color=TSP_STROKES["crb"],
            linestyle="--", linewidth=1.6, label="Theoretical CRB (Theorem 1)")
ax.semilogy(snr_db, 10**(-0.1*snr_db - 0.76), color=TSP_STROKES["ours"],
            linestyle="-", marker="o", markerfacecolor="white", markeredgewidth=1.3,
            linewidth=1.9, label="Proposed Estimator (Alg. 1)")
ax.semilogy(snr_db, 10**(-0.085*snr_db - 0.45), color=TSP_STROKES["proposed2"],
            linestyle="-.", marker="s", label="Benchmark A [12]")
ax.semilogy(snr_db, 10**(-0.07*snr_db - 0.2), color=TSP_STROKES["base1"],
            linestyle=":", marker="^", label="Benchmark B [18]")

ax.set_xlabel("SNR (dB)")
ax.set_ylabel("Position RMSE (m)")
ax.set_xlim([-10, 20])
ax.grid(True, which="major")
ax.grid(True, which="minor", linestyle=":", alpha=0.18)
ax.legend(loc="lower left", frameon=True, framealpha=0.92, edgecolor="#CCCCCC")
fig.savefig("tsp_rmse_vs_snr.pdf")  # Always export vector PDF!
```

---

## Part 4: Tables — Why Are TSP Tables Few and Surgical?

### 1. Empirical Statistics: TSP Is Quintessentially "Figure-Heavy, Table-Light"!
- Among 220 TSP papers, **68 papers (30.9%) contain 0 tables** across the entire paper (all numerical results are conveyed through information-dense plots!).
- Across the **152 papers** containing tables, the median table count is only **2.0** (mean 2.5, **golden zone 1–3 tables**, P10–P90: 1–6 tables).

### 2. The "4 High-Value Table Types" Worth Building in TSP (With Verbatim Published Captions)

In TSP, **never copy numbers already plotted in a curve into a redundant table just for filler!** Only these 4 high-density information types belong in tables:

| Table Type | Empirical Frequency (220 Papers) | Why TSP Reviewers Love This Table | Verbatim Published Caption Examples (From `verbatims.txt`) |
| :--- | :---: | :--- | :--- |
| **1. Theoretical Property / Convergence-Rate Comparison Table** (placed in Sec. I or II!) | Included in qualitative/property comparisons (extremely high impact) | **One table outperforms pages of literature prose!** Compares your method vs. 5–8 classics across "convexity/smoothness assumptions, network topology, communication cost, convergence rate, large-batch requirement" via `✓/✗` or Big-$\mathcal{O}(\cdot)$ bounds | • `TABLE I: A COMPARISON OF OUR WORK WITH THE RELEVANT DISTRIBUTED OPTIMIZATION ALGORITHMS` (`TSP_009`)<br>• `TABLE I: COMPARISON OF THE CONVERGENCE RATE OF DIFFERENT DISTRIBUTED MINIMAX ALGORITHMS` (`TSP_010`)<br>• `TABLE I: SUMMARY OF THE DIFFERENT GRAPH FILTERING FORMS AND THEIR PROPERTIES (P)` (`TSP_012`) |
| **2. Notation / Simulation Parameter Summary Table** | **42 tables** | When system parameters reach 10–15 quantities (carrier frequency, bandwidth, antennas, snapshots, noise power, step sizes), one compact table keeps the simulation section crystal clear! | • `TABLE II: INTERPRETATION OF VARIABLES (VARS) AND PARAMETERS (PARAS) IN THE...` (`TSP_011`) |
| **3. Computational Complexity & Empirical Runtime Table** | **37 tables** | Left column shows theoretical Big-$\mathcal{O}(\cdot)$ formulas; right column shows measured CPU runtime (seconds) or fronthaul bit rate across scales—**closing the theory-to-practice loop in one glance!** | • `TABLE III: COMPARISONS OF COMPUTATIONAL COMPLEXITY AND EXECUTION TIME` (`TSP_011`)<br>• `TABLE I: TOTAL FRONTHAUL DATA RATE COMPARISON UNDER DIFFERENT...` (`TSP_001`) |
| **4. Compact Core Quantitative Metrics Table** | **262 tables** (used across multiple datasets/scenarios) | Used only when evaluating multiple real datasets (e.g., image restoration PSNR/SSIM, multi-graph clustering error, multi-asset Sharpe ratios) that a single curve cannot capture | • `TABLE II: THE PSNR AND SSIM RESULTS OF THE RESTORED IMAGES` (`TSP_009`)<br>• `TABLE IV: RELATIVE ERROR OF SPECTRAL CLUSTERING ON MNIST DATASETS` (`TSP_011`) |

### 3. Strict IEEE TSP Table Formatting Details
- **Caption Above the Table**: Centered Roman numeral `TABLE I`, followed on the next line by an ALL-CAPS / small-caps table title;
- **Highlighting Best Values**: **52.3%** of table-containing TSP papers use **bold for best + underline for second-best**;
- **Multi-Seed Robustness**: **20.0%** report `mean ± std`; directional arrows `↑/↓` appear in only **5.9%** of TSP papers (since MSE/RMSE/SNR/Rate directions are universally understood, though adding `↑/↓` in ML/School C tables remains helpful);
- **Three-Line Booktabs Rule**: Retain only the top rule, header midrule, and bottom rule—**vertical lines are strictly forbidden!**

---

## Part 5: Discussion, Conclusion, and References

### 1. Discussion: Why Do Only 7.1% of TSP Papers Have a Standalone `Discussion` Section?
- Empirical statistic: Only **7.1%** of the 210 parsed papers include a standalone top-level `Discussion` section.
- **Reason & Practice**: In IEEE TSP, deep theoretical reflection is **front-loaded into `Remark 1 / Remark 2` inside methodology sections**, while physical/mathematical attribution of experiments **accompanies every simulation figure directly**!
- **The "TSP Four-Step Figure Discussion Formula"** (never merely recite coordinate points!):
  1. **Direct Trend Observation (1 sentence)**: State the macroscopic trend of curves along the x-axis and your method's leading margin.
  2. **Theoretical Alignment Check (1–2 sentences — TSP's Soul!)**: Explicitly verify whether the simulation curve aligns tightly with **Theorem X / Proposition Y** in the main text (e.g., *"At moderate-to-high SNR, the proposed estimator closely coincides with the CRB derived in Theorem 1; doubling the antenna count $N$ reduces error by roughly 9 dB, precisely corroborating the $1/N^3$ scaling law in Corollary 1!"*).
  3. **Physical / Mathematical Root-Cause Attribution (1–2 sentences)**: Explain why competing baselines suffer an error floor at high SNR or diverge with scale (e.g., *"Conventional methods ignore the fourth-moment fluctuation of random symbols / near-field amplitude variation / unbalanced topology, inevitably inducing a model-mismatch bias..."*).
  4. **Honest Boundary & Tradeoff Disclosure (1 sentence)**: Note the low-SNR threshold effect or the computation-vs-accuracy operating tradeoff.

### 2. Conclusion: Exact Statistics & 4-Step Golden Architecture (`n = 204`)
- **Word & Sentence Counts**: Median **175.5 words** (mean 217 words, **golden zone 130–245 words**), median **8.0 sentences** (golden zone **5–10 sentences**).
- **Future Work Mention Rate**: **24.0%**; **Limitations Mention Rate**: **10.8%** (far more restrained and concise than vision engineering journals, citing only genuinely meaningful theoretical extensions).
- **Golden 4-Step TSP Conclusion Blueprint (~150–210 words, 6–8 sentences; strictly do NOT copy-paste the Abstract!)**:
  1. **Problem & Model Wrap-Up (1 sentence, past tense)**: `In this paper, we investigated [Exact Problem] under [Exact Signal/System Model].`
  2. **Core Theoretical Outcomes (2 sentences)**: Summarize your theorem discoveries and performance limits at a high level (`We proved that ... / We derived closed-form expressions for ... revealing that ...`).
  3. **Core Algorithm & Complexity/Convergence Guarantees (2 sentences)**: Recap the structure-exploiting algorithm and its theoretical/computational advantages (`Leveraging this structure, we developed [Algorithm], which provably converges to ... with linear complexity ...`).
  4. **Simulation Confirmation + Restrained Outlook (1–2 sentences)**: Summarize how numerical/experimental results verified the theory, and optionally close with 1 sentence on natural theoretical extensions (e.g., wideband / asynchronous / nonlinear observations / dynamic graphs).

### 3. References — Count, Recency, and the "Classics + Frontier" Golden Ratio

| Statistic | Effective Sample `n` | Min | P10 | Q1 | **Median (Bullseye)** | Mean | Q3 | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Total References** | 215 | 17 | 33 | **40** | **49.0** | **51.9** | **59** | 68 | 341 (survey) |
| **Share From Last 3 Years** | 218 | 2.2% | 10.3% | **16.8%** | **28.0%** | 30.1% | **41.1%** | 52.6% | 81.4% |
| **Share From Last 5 Years** | 220 | 4.5% | 21.1% | **30.0%** | **44.2%** | 45.4% | **58.8%** | 70.5% | 95.1% |

- **Crucial Insight for Outsiders (Why Is TSP's 3-Year Recency Share 28%, Much Lower Than Vision Flagships' 44%?)**:
  - Signal processing is an evergreen discipline anchored on deep mathematical foundations! A top-flight IEEE TSP paper **must both track the past 3–5 years' frontier (40%–55%)** AND **accurately credit classical mathematical and algorithmic cornerstones (45%–60%)**—such as matrix analysis (Horn & Johnson), convex optimization (Boyd & Vandenberghe), statistical estimation (Kay / Van Trees), classic WMMSE (Shi et al., TSP 2011), PDD (Shi & Hong, TSP 2020), ADMM, classical spectral graph theory, and radar ambiguity theory!
- **Golden Reference Portfolio (Using 50 References as Benchmark)**:
  1. **Keep total count within 42–60 references** (fewer than 30 looks under-researched; regular research papers rarely need more than 70);
  2. **Anchor on the Host Journal**: Cite at least **12–20 directly relevant classic and recent (3–5 year) papers published in *IEEE Transactions on Signal Processing* (IEEE TSP)** itself, complemented by sister flagships (`IEEE TIT`, `IEEE TWC`, `IEEE JSAC`, `IEEE TCOM`, `IEEE SPL`, `IEEE SPM`, `SIAM J. Optim.`, `JMLR`);
  3. **Four Official IEEE Citation Red Lines**:
     - Number strictly in order of first appearance `[1], [2], ...`;
     - Format multiple simultaneous citations in official IEEE style as **`[1]–[5]`** or **`[1], [3], [5]`** (**strictly forbid `[1, 3, 5]`!**);
     - Never use `[12]` directly as a grammatical subject (wrong: `[12] proved that...` → right: `The authors in [12] proved that...` or `Shi et al. [12] proved that...`);
     - Audit every cited theorem's provenance and arXiv status: any arXiv preprint that has since been formally published **must be updated to its official volume, issue, page numbers, month, and year before submission**!

---

> **Next Step**: Condense all empirical laws from these 220 IEEE TSP papers into a practical toolkit where you can "fill in the blanks sentence by sentence and audit every corner before submission"! Open [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md) right away.
