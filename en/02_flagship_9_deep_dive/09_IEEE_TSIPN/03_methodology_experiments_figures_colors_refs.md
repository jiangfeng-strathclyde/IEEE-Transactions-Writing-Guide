# IEEE TSIPN Complete Manual for Methodology, Experimental Design, Figures, Color Palettes, Discussion, Conclusion & References

> **Empirical Basis**: All methodological rigor benchmarks, experimental conventions, figure/table standards, **HEX color palettes extracted from 47 real TSIPN vector-graphic PDFs**, and conclusion/reference metrics in this manual come 100% from empirical statistics across the **80 verified full-text IEEE TSIPN papers** in this directory (`corpus_stats/corpus_summary.json`).

---

## Part I: Methodology & Theoretical Analysis — TSIPN's Hardcore Moat

If the soul of a computer vision flagship is "clever neural network diagrams + ablation tables," then **the soul of IEEE TSIPN is "airtight mathematical modeling + clean, executable distributed/spectral algorithms + bulletproof theorems and proofs."**

### 1. Empirical Profile of Methodological Rigor Across 80 TSIPN Papers

| Theory & Method Element | Empirical Statistic (n = 80) | Hard Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 41.0 eqs** (mean 47.1, **golden zone 27–69**, P10–P90: 9–91) | **Strictly avoid "diagrams without equations"!** Clear, numbered mathematical derivations—from graph models and objective functions to update rules, error recursions, and theorem statements—are TSIPN's native language. |
| **Contains Theorem / Lemma / Proposition** | **82.5% (66/80 papers)!** Median **6.0** when present (Q1–Q3: **3.0–9.5**, max 19) | **TSIPN's highest-weight gatekeeper!** Most accepted papers deploy 2–4 supporting Lemmas (error contraction, spectral bounds, consensus deviation) beneath 1–3 core Theorems (convergence rate, stability, closed-form MSE, privacy bound). |
| **Contains Formal Proofs** | **65.0% (52/80 papers)** | Core theorems must carry rigorous mathematical proofs! To avoid interrupting narrative flow in the main text, **strongly consider giving a 1–2 sentence Proof Sketch or key lemma chain in the body and placing lengthy algebraic derivations in `APPENDIX`** (keeping the double-column body crisp and readable). |
| **Contains Algorithm Pseudocode Box** | **61.2% (49/80 papers)** | Over 60% of TSIPN papers present a clean `Algorithm 1` box—especially for distributed algorithms, **explicitly specify what node $i \in \mathcal{V}$ computes locally and what messages it sends only to neighbors $j \in \mathcal{N}_i$**, proving the scheme is genuinely distributed! |
| **Contains Compute / Comm. Complexity Analysis** | **56.2% (45/80 papers)** | Report not only per-step computational complexity (e.g., avoiding $O(N^3)$ eigendecomposition down to $O(K|\mathcal{E}|)$), but for distributed/federated methods also analyze **per-round per-node neighbor communication overhead (scalars or compressed bits transmitted)**. |

### 2. The "Five-Section Industrial Skeleton" for TSIPN Methodology

TSIPN papers have a median of **7.0 top-level sections** primarily because authors do not cram modeling, algorithms, and proofs into one monolithic `Section III`, but instead separate them into a clean logical ladder:

1. **`Section II. PRELIMINARIES AND PROBLEM FORMULATION` (Graph/Network Preliminaries & Modeling)**
   - **Mathematical Definition of the Graph/Network**: Clearly define the graph $\mathcal{G}=(\mathcal{V},\mathcal{E},\mathbf{W})$ (or digraph / time-varying graph $\mathcal{G}^{(k)}$ / simplicial complex), graph shift operator $\mathbf{S}$ or Laplacian $\mathbf{L}$, Graph Fourier Transform (GFT), or mixing matrix $\mathbf{W}$.
   - **Rigorous Problem Formulation**: Write the global optimization objective or statistical observation model (e.g., distributed minimization $\min_{\mathbf{x}\in\mathbb{R}^d} F(\mathbf{x}) = \frac{1}{N}\sum_{i=1}^N f_i(\mathbf{x}) + g(\mathbf{x})$, or noisy partially observed graph signals $\mathbf{y}_t = \mathbf{M}_t(\mathbf{x}_t + \mathbf{n}_t)$).
   - **Standing Assumptions (`Assumption 1` – `Assumption 3/4`)**: **The very first module TSIPN reviewers scrutinize!** Explicitly list and number every theoretical assumption followed immediately by a sentence justifying its reasonableness (typical assumptions: strong connectivity / $B$-connectivity / two spanning trees sharing a common root, row/column/doubly stochastic mixing, $L$-smoothness & $\mu$-strong convexity of local costs, graph signal smoothness or bandlimitedness, zero-mean bounded-variance noise).
2. **`Section III. PROPOSED ALGORITHM / OPERATOR` (Proposed Operator or Distributed Algorithm Design)**
   - Open with 1 paragraph explaining the **core design intuition** (why does this construction break Section I's bottleneck?);
   - Unfold the core mathematical construction (e.g., state-decomposition equations, Chebyshev polynomial filtering, primal-dual splitting updates, Hadamard-power sparse Sobolev convolution, Dirac attention weights);
   - Provide an **`Algorithm 1`** pseudocode box (clearly specifying inputs, initialization, iteration loop, **local computation vs. neighbor communication**, and outputs);
   - Follow immediately with a **Complexity and Communication Analysis** subsection (quantifying per-round compute and communication complexity, and comparing orders against centralized/prior baselines).
3. **`Section IV. THEORETICAL ANALYSIS` (Rigorous Theoretical Guarantees — The Highest-Value Body Section!)**
   - Follow the **"Lemmas pave the road → Core Theorems seal the claim → `Remark`s extract physical insight"** structure:
     - `Lemma 1 / Lemma 2`: establish one-step contraction inequalities for key intermediate quantities (consensus error $\|\mathbf{X}^k - \mathbf{1}\bar{\mathbf{x}}^{k\top}\|_F$, gradient-tracking error, compression error, or spectral perturbation upper bounds);
     - `Theorem 1 / Theorem 2`: state the headline theoretical guarantees (R-linear/geometric rate $O(\rho^k)$, nonconvex stationarity $O(1/T)$, dynamic regret bound, graph perturbation stability bound, closed-form steady-state MSE, or quantitative privacy bound);
     - **`Remark 1 / Remark 2` (Massive Reviewer-Goodwill Booster!)**: **Never dump a theorem packed with Greek symbols and walk away!** Always write a `Remark` translating the theorem into **physical network intuition**—for example: *"From Theorem 1, the contraction factor $\rho$ is jointly governed by the network's algebraic connectivity (or the second-largest singular value $\sigma_2$ of the mixing matrix) and the objective condition number; as the graph becomes denser, $\sigma_2$ decreases and convergence accelerates..."* Reviewers love `Remark`s that show deep theoretical mastery!
4. **`APPENDIX` (Complete Proof Appendix)**
   - Organize detailed matrix-inequality chains, Cauchy–Schwarz/Young bounds, and spectral-norm derivations cleanly as `Appendix A: Proof of Lemma 1`, `Appendix B: Proof of Theorem 1` at the end of the manuscript so every algebraic step can be line-checked by referees.

---

## Part II: Experimental Design System — Turning "Theory & Utility" Into Ironclad Evidence

Unlike computer vision venues that pile on 8 leaderboard tables, TSIPN experiments serve two focused missions: **① using controlled synthetic graphs to prove your theorems are tight and real; ② using recognized real-world network datasets to prove your algorithm works on practical systems!**

### 1. Empirical Experimental Conventions Across 80 TSIPN Papers
- **Monte Carlo Simulation / Theoretical-Bound Comparison**: **50.0% (40/80 papers)!** Half of all TSIPN papers average over dozens to hundreds of independent Monte Carlo trials and plot **theoretical analytical curves (Theoretical bound/MSE) alongside empirical simulation markers on the very same figure**—tight alignment is the cleanest "zero-loophole verification" possible!
- **CV-Style Ablation Studies**: Only **5.0% (4/80 papers)!** Unless your paper proposes a GNN / deep learning architecture (e.g., `TSIPN_005 DeepTrace`, `TSIPN_008 S2-GNN`, `TSIPN_019 GSAN`), **you do NOT need a forced "remove module A/B/C" CV ablation table**; what TSIPN truly values is **parameter & topological sensitivity sweeps** (stepsize $\alpha$, network size $N$, edge density/connectivity $p$, packet-loss rate, fraction of Byzantine nodes $F$, noise variance/SNR, sampling/missing ratio).
- **Open-Source Code & Testbeds**: 20.0% provide open-source repositories, 13.8% include real hardware/testbed validation, 21.2% report `mean ± std` in tables, and 38.8% bold best / underline second-best values.

### 2. Dual-Track Experimental Gold Standard (Synthetic Networks + Real Networks)

| Experimental Track | Sub-School A (GSP / Graph Learning / GNN / Topology Inference) Typical Setup | Sub-School B (Distributed Optimization / Consensus / FL / Multi-Agent) Typical Setup |
| :--- | :--- | :--- |
| **Track 1: Controlled Synthetic Networks (Synthetic Graphs)** | • **Canonical Random Graph Models**: **Erdős–Rényi (ER)** random graphs, **Stochastic Block Model (SBM)** (community/clustering), **Barabási–Albert (BA)** scale-free networks, **Random Geometric Graph (RGG)** sensor networks, **Watts–Strogatz** small-world graphs, **directed weighted random graphs**.<br>• **Must-Report Metrics**: reconstruction NRMSE / SNR / MSE, topology-identification F1-score / Edge Precision-Recall / matrix relative error $\|\hat{\mathbf{L}}-\mathbf{L}\|_F/\|\mathbf{L}\|_F$, spectral response fidelity, perturbation robustness curves. | • **Network Topology Matrices**: connected undirected graphs, **unbalanced directed graphs (unbalanced digraphs)**, time-varying switching graphs, dual spanning trees, $q$-triangular ring networks, resilient topologies with $F$ Byzantine adversaries.<br>• **Canonical Tasks**: distributed least squares / ridge regression, regularized logistic regression (nonconvex / strongly convex), fractional spatial filtering, consensus estimation.<br>• **Must-Report Metrics**: **log-scale optimality gap** $\log_{10}(\|\mathbf{x}^k-\mathbf{x}^*\|^2)$ or gradient norm $\|\nabla F(\bar{\mathbf{x}}^k)\|^2$ vs. **iterations / communication rounds / cumulative bits transmitted / wall-clock time**! |
| **Track 2: Real-World Networks & Public Benchmarks (Real-World Networks)** | • **Classic GSP Real Datasets**: **Molène French weather station temperature network**, **Minnesota road network**, **NOAA / PM2.5 / Sea Surface Temperature (SST) environmental sensor networks**, **EEG / fMRI brain functional connectivity networks**, **COVID-19 regional spatio-temporal spread networks** (`TSIPN_005`, `TSIPN_029`, `TSIPN_030`), **Cora / CiteSeer / Telegram directed citation & social networks** (`TSIPN_002`, `TSIPN_008`), **multimodal sensor networks** (`TSIPN_012`), **traffic flow / trajectory simplicial complexes** (`TSIPN_019`). | • **Distributed / Federated ML Real Benchmarks**: **MNIST / Fashion-MNIST / CIFAR-10 / Covertype / a9a / w8a** partitioned in Non-IID fashion (e.g., Dirichlet allocation or label-skewed splits) across $N$ nodes.<br>• **Physical Network Scenarios**: Wireless Sensor Network (WSN) acoustic/spatial filtering (`TSIPN_003`), Ad-hoc mobile robot formation networks (`TSIPN_021`), multi-hop IoT networks (`TSIPN_034`). |

---

## Part III: Figure Design & Flagship Color Specifications Extracted From 47 Real TSIPN Vector PDFs

### 1. Statistics on Figure Counts, Layout & Captions Across 80 TSIPN Papers
- **Total Figure Count**: Median **8.0 figures** (mean 7.7, **golden zone 5–10 figures**, P10–P90: 3–12 figures).
- **Subfigure Usage**: **38.8%** use `(a)(b)(c)` multi-panel layouts (1–2 core convergence plots in single column; 3–4 comparative topology/heatmap panels across double columns).
- **Caption Length**: Median **35.8 words** (mean 35.0 words, Q1–Q3: **28.2–40.4 words**). TSIPN captions strongly emphasize **parameter self-containment**—state key network parameters directly in the caption (e.g., `Graph parameters: N = 500, p = 0.1, SNR = 10 dB, averaged over 100 Monte Carlo trials.`, as empirically seen in `TSIPN_002` Fig. 7!).

### 2. Golden Layout of TSIPN's "6 Signature Figure Types"

| Recommended Slot | Figure Type | Corpus Distribution Across 80 Papers | High-Scoring TSIPN Plotting Essentials |
| :---: | :--- | :--- | :--- |
| **Fig. 1** | **Network Topology Diagram / System Comm. Architecture / Motivating Schematic** | Top #1 opening figure: `Architecture/SystemModel` (31 papers) + `Domain-Specific Network Plot` (27 papers), totaling **72.5%**! | Visually clarify your physical network setting: e.g., state-decomposition interactions on an unbalanced digraph, upper/lower adjacencies across nodes/edges/triangles in a simplicial complex, bandwidth-limited WSN topology, or synchronous vs. fully asynchronous timelines. |
| **Fig. 2–3** | **Spectral Response / Eigenvalue Distribution / Synthetic Graph Topology Visualization** | Frequent in School A (GSP / graph learning / topology inference) | Plot filter spectral response $h(\lambda)$, heatmaps comparing recovered vs. ground-truth adjacency matrices, or 2D spatial graph layouts coloring nodes by signal magnitude (e.g., Minnesota road / weather-station denoising before & after). |
| **Fig. 4–5** | **Log-Scale Convergence Curves / Theoretical-Bound vs. Monte Carlo Overlay** | Core curve figures (51 Convergence/SNR + 94 Trade-off panels) | **Signature TSIPN Trump Card!** Use a **logarithmic y-axis (`semilogy`)** so linear convergence slopes (R-linear / geometric rates) read effortlessly; **plot closed-form theoretical bounds as solid lines and Monte Carlo simulation points as discrete hollow/filled markers**—instant proof of theoretical rigor! |
| **Fig. 6** | **Communication Overhead / Bit-Budget / Wall-Clock Time Trade-Off Curves** | Efficiency/Scalability (30 panels) | Put **cumulative transmitted bits**, **communication rounds**, or **wall-clock time (s)** on the x-axis to prove that under bandwidth bottlenecks or stragglers your method truly saves bits and wall-clock time! |
| **Fig. 7** | **Robustness & Network Parameter Sensitivity Sweeps** | Parameter/Sensitivity (94 panels, #2 most frequent figure type!) | Sweep performance across network size $N$, perturbation magnitude $\epsilon$, packet-loss rate, missingness ratio, Byzantine count $F$, or stepsize $\alpha$ (light `±std` shaded bands make them even sharper). |
| **Fig. 8** | **Real-World Network Dataset Comparisons / Boxplots / Bar Charts** | Qualitative/Visual (70 panels) | Comprehensive error/accuracy comparison on real brain, sensor, epidemic, or Non-IID MNIST federated benchmarks. |

### 3. Complete Flagship Color Specification Extracted From 47 Real TSIPN Vector PDFs (With Verified HEX Codes & Matplotlib Script)

Using PyMuPDF, we directly parsed **47 IEEE TSIPN PDFs containing native vector graphics** (`vector_figure_colors`) to extract the authentic color fingerprint of the TSIPN community—**the classic IEEE SPS / MATLAB modern scientific color cycle × Python Matplotlib high-contrast palette × low-saturation topological box fills**!

#### Palette 1: Top 12 Measured Stroke Colors for Curve / Convergence / Error Plots (`top_stroke_by_paper_freq`)
> **Striking Empirical Proof**: The top 5 extracted HEX codes (`#0474BC`, `#DC541C`, `#ECB424`, `#7C2C8C`, `#74AC34`) reproduce the IEEE Signal Processing Society's canonical MATLAB modern scientific color cycle verbatim, while #9–11 (`#1C74B4`, `#D4242C`, `#2CA42C`) correspond directly to Matplotlib's classic academic palette!

| Rank | Measured True HEX | Paper Frequency (out of 47) | Visual Color Name | Recommended Role in TSIPN Plots |
| :---: | :---: | :---: | :--- | :--- |
| **1** | **`#0474BC`** | **15 papers (#1 most frequent!)** | **IEEE / MATLAB Classic Ocean Blue** | **Primary color for Proposed Method (Ours)** or theoretical closed-form curve (`linewidth 2.0–2.2 pt`) |
| **2** | **`#DC541C`** | **14 papers (#2 most frequent!)** | **Vermilion Terracotta** | **High-contrast highlight for Ours** or strongest SOTA Baseline 1 |
| **3** | **`#ECB424`** | **12 papers (#3 most frequent!)** | **Ochre Amber Gold** | Baseline 2 (pair with `^` or `s` markers and dashed/dash-dot styles for B&W print clarity) |
| **4** | **`#7C2C8C`** | **10 papers (#4 most frequent!)** | **Royal Plum Purple** | Baseline 3 (crisp separation from blue/red/green; colorblind-friendly) |
| **5** | **`#74AC34`** | **10 papers (#4 most frequent!)** | **Academic Olive Leaf Green** | Baseline 4 |
| **6** | **`#FC7C0C`** | **7 papers** | **Vibrant Bright Orange** | Baseline 5 / zoomed-inset callout box |
| **7** | **`#4CBCEC`** | **7 papers** | **Sky Cyan** | Auxiliary Baseline 6 / theoretical asymptotic reference |
| **8** | **`#9464BC`** | **6 papers** | **Lavender Violet** | Auxiliary Baseline 7 |
| **9** | **`#D4242C`** / **`#C40404`** | **6 / 3 papers** | **Deep Crimson Red** | **Dedicated red line for Ours when maximum visual pop is desired!** |
| **10** | **`#1C74B4`** / **`#4474C4`** | **6 / 3 papers** | **Matplotlib Steel Blue** | Classic comparison baseline (native Python ecosystem match) |
| **11** | **`#2CA42C`** / **`#048404`** | **6 / 6 papers** | **Forest Pure Green** | Classical baseline / attack-free Oracle upper bound |
| **12** | **`#A4142C`** | **3 papers** | **Burgundy** | Extreme regime / degraded baseline under Byzantine attack |

#### Palette 2: Measured Fill Colors for Network Nodes, Graph Heatmaps & System Block Diagrams (`top_fill_by_paper_freq`)

| Visual Role | Measured High-Frequency Fill HEX (47-Paper Corpus) | Recommended Usage (Tailored for Graphs & Networks!) |
| :--- | :---: | :--- |
| **Anomalous / Malicious / Byzantine / Source Nodes** | **`#C40404`** (7 papers, #1 fill!) | Epidemic patient-zero nodes, Byzantine adversaries, highlighted innovation nodes |
| **Normal / Honest / Regular Agent Nodes** | **`#4474C4`** (4 papers) / **`#0474BC`** (3 papers) / **`#048404`** (5 papers) | Normal sensor/worker nodes, central coordinator nodes, connected-component differentiation |
| **Active / Relay / Boundary Nodes** | **`#FC8C04`** (4 papers) / **`#FCC404`** (3 papers) | Sampled subset vertices, cluster heads, high-centrality hub nodes |
| **Low-Saturation Pastel Box Fills for Architectures** | **`#FCE4D4`** (soft peach, 3 papers) / **`#E4E4FC`** (soft periwinkle, 3 papers) | Subtle low-saturation fills for system architecture / state-decomposition blocks (paired with `#4474C4` or `#DC541C` thin borders so black text & equations stay razor-sharp!) |

#### Ready-to-Reuse IEEE TSIPN Matplotlib Plotting Configuration (Built for Convergence Curves & Network Plots!)
```python
import matplotlib.pyplot as plt

# Strictly aligned with measured high-frequency vector colors across 47 IEEE TSIPN PDFs (MATLAB/IEEE SPS classic cycle)
TSIPN_COLORS = [
    "#D4242C",  # 1. Ours (Deep Crimson highlight, or swap with #DC541C / #0474BC)
    "#0474BC",  # 2. Strongest Baseline 1 (IEEE Classic Ocean Blue)
    "#ECB424",  # 3. Baseline 2 (Ochre Amber Gold)
    "#7C2C8C",  # 4. Baseline 3 (Royal Plum Purple)
    "#74AC34",  # 5. Baseline 4 (Academic Olive Leaf Green)
    "#4CBCEC",  # 6. Baseline 5 (Sky Cyan)
    "#FC7C0C",  # 7. Baseline 6 (Vibrant Bright Orange)
]
TSIPN_LINESTYLES = ["-", "--", "-.", ":", "--", "-.", ":"]
TSIPN_MARKERS = ["o", "s", "^", "D", "v", "p", "x"]

plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",       # Matches math typography cleanly with IEEE LaTeX Computer Modern / Times!
    "font.size": 9,
    "axes.labelsize": 9.5,
    "axes.titlesize": 9.5,
    "xtick.labelsize": 8.5,
    "ytick.labelsize": 8.5,
    "legend.fontsize": 8.0,
    "lines.linewidth": 1.8,
    "lines.markersize": 5.0,
    "axes.grid": True,
    "grid.linestyle": "--",
    "grid.alpha": 0.30,
    "axes.spines.top": True,          # Classic IEEE SPS plots keep full four-sided boxed axes for crispness
    "axes.spines.right": True,
    "savefig.bbox": "tight",
    "pdf.fonttype": 42,               # Prevents IEEE Xplore PDF font-embedding errors (Type 3 font warning)!
})
# Single-column width: 3.5 in (recommended height 2.4-2.7 in); double-column width: 7.16 in
# Always export vector .pdf / .eps—never screenshot low-resolution .png!
```

---

## Part IV: Experimental Tables — Concise, "Theory-Grade Information Density"

### 1. Surprising Table Statistics Across 80 TSIPN Papers
- **Share of Papers With Tables**: **62.5% (50/80 papers)** contain tables; **37.5% (30/80 papers) have zero tables** (winning purely via theorems + log-scale convergence curves!).
- **Table Count Among Papers With Tables**: Median only **2.0 tables** (mean 3.0, **golden zone 1–4 tables**; only GNN deep-learning papers reach 5–8 tables, e.g., 8 in `TSIPN_008`, 7 in `TSIPN_019`).
- **Four High-Value Table Archetypes Favored by TSIPN Reviewers (from `all_tab_types` & `verbatims.txt`)**:
  1. **Type A: Comparison of Theoretical Assumptions, Topology Conditions, Convergence Rates & Complexity (★ Top Bonus Table—often placed in Intro or end of Section II/III!)**
     - Compares 5–8 classic and recent distributed/GSP methods side-by-side across `Graph Topology (Undirected/Directed/Time-Varying)`, `Sync/Async`, `Data Heterogeneity`, `Packet Loss / Privacy`, `Step-size`, `Convergence Rate`, and `Comm. Cost / Iter`, with **Ours** sweeping the bottom row!
  2. **Type B: Summary of Notations & Simulation Parameters (`Notation/Parameters/Settings`, 17 tables)**
     - Whenever notation is dense (e.g., `TSIPN_001` `TABLE I: LIST OF NOTATIONS`) or physical simulation parameters are numerous (e.g., `TSIPN_003` `TABLE II: SUMMARY OF PARAMETERS USED IN THE SIMULATIONS`), one clean table dramatically lowers reviewer cognitive load!
  3. **Type C: Network Dataset Statistics (`Dataset/Testbed Statistics`, 12 tables)**
     - Reports node count $|\mathcal{V}|$, edge count $|\mathcal{E}|$, directed/weighted status, time horizon $T$, feature dimension, and task type for each real graph (e.g., `TSIPN_005`, `TSIPN_008`).
  4. **Type D: Compact Quantitative Performance Comparison (`Quantitative Comparison`, 47 tables)**
     - Follows strict IEEE styling: caption centered above the table, uppercase Roman numerals (`TABLE I`), three-line booktabs structure; **38.8%** bold best / underline second-best, and **21.2%** report **`mean ± std`** for stochastic runs.

---

## Part V: Discussion, Conclusion & The 48-Reference Balance Rule

### 1. Result Analysis & Standalone Discussion Sections
- Only **12.2%** of the corpus includes a standalone `Discussion` section (e.g., `TSIPN_007`); the vast majority embed deep mechanistic interpretation directly inside each figure/table subsection of `Numerical Results` and inside `Remark` blocks in the theory section.
- **Reject "play-by-play curve reading"**: Every prose analysis of a convergence plot or empirical table must adhere strictly to four steps: **① Macro takeaway → ② Key numerical / convergence-order comparison → ③ Mathematical attribution back to prior Theorems/spectral properties** (*"This directly confirms Theorem 2: as $\sigma_2(\mathbf{W})$ decreases with higher graph connectivity, the log-scale slope steepens linearly..."*) **→ ④ Candid explanation of boundary or counterintuitive regimes** (e.g., `TSIPN_007` explaining why a non-trivial optimal stepsize emerges).

### 2. Empirical Norms for Conclusion (n = 73)
- **Word & Sentence Counts**: Median **196.0 words / 8.0 sentences** (mean 233.4 words / 9.3 sentences; **golden zone 150–300 words, 6–12 sentences**).
- **Signature Elements**: **32.9%** state concrete `Future Work` (e.g., extensions to time-varying digraphs, nonconvex objectives, asynchronous packet loss, energy-coupled scheduling, or higher-order hypergraphs), and **13.7%** candidly acknowledge `Limitations` (e.g., reliance on strong convexity or known Lipschitz bounds).
- **Golden Writing Rule**: Write in **past / present-perfect tense** (`In this paper, we proposed / have studied...`), and **never copy-paste-paraphrase your Abstract**! Highlight "the essential mathematical principle explaining why your mechanism works" and "what broader research avenue this theory unlocks" (see `TSIPN_003`'s conclusion: pointing out that "solving only a partial inner step per outer round preserves DASF convergence" opens a compute-saving path for an entire class of nested optimization problems!).

### 3. Reference Volume, Recency & the "3:4:3 Classic + Frontier" Balance (n = 78 / 76)

| Reference Metric | Min | P10 | Q1 | **Median (Target)** | Mean | Q3 | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Total References** | 23 refs | 32 refs | **42 refs** | **48.0 refs** | 47.8 refs | **53 refs** | 61 refs | 74 refs |
| **Last-3-Year Share** | 3.3% | 16.0% | **23.3%** | **30.7%** | 31.8% | **39.6%** | 47.2% | 73.2% |
| **Last-5-Year Share** | 20.0% | 31.8% | **39.3%** | **48.2%** | 48.7% | **58.9%** | 67.6% | 83.9% |

- **TSIPN's Signature "3:4:3 Golden Citation Ratio" (Target: 42–55 References)**:
  - Unlike AI conferences where >70% of citations are from the past 3 years, TSIPN is a theoretical flagship that respects deep mathematical and signal-processing lineage (last-3-year median **30.7%**, last-5-year median **48.2%**)!. The healthiest, most reviewer-approved portfolio is:
    1. **~30% (14–16 refs) Recent 3-Year Frontier**: prioritize recent **IEEE TSIPN (cite at least 6–12 directly relevant TSIPN articles!)**, **IEEE TSP**, **IEEE TAC**, and top **NeurIPS / ICML / ICLR** papers;
    2. **~40% (18–22 refs) Core 3–8 Year Pillars**: cover key competing baselines in your niche, theoretical precursors, and graph dataset sources;
    3. **~30% (12–16 refs) Foundational Classics & Mathematical Monographs**: e.g., seminal GSP surveys (Shuman et al. 2013, Sandryhaila & Moura 2013/2014, Ortega et al. 2018), distributed optimization classics (Nedić & Ozdaglar, Boyd ADMM, Sayed diffusion adaptation, Di Lorenzo & Scutari `NEXT`), and convex/matrix analysis textbooks (Boyd & Vandenberghe, Horn & Johnson, Bauschke & Combettes).
- **IEEE Citation Formatting Iron Rules**: Number strictly in order of first appearance; format multiple citations as `[1], [2], [3]` or compressed ranges **`[1]–[5]`** (**never `[1, 2, 3]`**); avoid using `[12]` as a grammatical subject (write `In [12], the authors proposed...` or `The method in [12] achieves...`); verify and update every published arXiv preprint to its official journal/conference volume, issue, and page numbers before submission!
