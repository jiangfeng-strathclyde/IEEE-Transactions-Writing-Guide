# IEEE TNNLS Complete Manual: Methodology Distillation, Experimental Design, Figure Construction, Color Palettes, Discussion, Conclusion, and References

> **Empirical Basis**: All quantitative benchmarks, experimental conventions, and vector-figure HEX palettes in this manual are strictly extracted from **220 verified IEEE TNNLS full-text statistics** in this directory (``corpus_summary.json``) and **color parsing of 54 PDFs containing native vector graphics**, ensuring that even a beginner can achieve the academic rigor and visual polish of an IEEE CIS flagship journal.

---

## Part I: Rigor and Dual-Track Distillation Standards for Methodology

Unlike pure applied vision venues, **IEEE TNNLS reviewers demand that Section III (Methodology) be "simultaneously intuitive in architecture/algorithm and defensible under mathematical and theoretical scrutiny."** Writing like a "PyTorch code walkthrough" draws criticism for lacking depth, while dumping opaque notation without learning intuition alienates readers.

### 1. Empirical Profile of Core Methodological Elements Across 220 TNNLS Papers

| Methodological Element | Empirical Statistics (n = 220) | Direct Actionable Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 15.0** (mean 19.3; **golden zone 10–24**; P10–P90: 5–36) | Provide **clean, self-consistent, notationally unified** mathematical formulations for input spaces, mapping operators, core module transforms, and objective losses; summarize routine operations (e.g., standard MLP/BN/ReLU) via compact operators—never waste a numbered equation on `y = ReLU(x)`. |
| **Formal Theorem / Lemma / Proposition** | **27.3% (60/220) contain theorems**; median **3.0** among them (mean 4.5; Q1–Q3: **2–5**) | **The most distinctive TNNLS hallmark!** Whenever your paper introduces a new optimizer, loss regularizer, graph filter, skip connection, federated aggregator, or privacy/robustness claim, **strongly consider adding 1–3 substantive Theorems/Propositions** (convergence, gradient norm equality, permutation equivariance, error/MI bounds, or certified unlearning bounds)! |
| **Rigorous Mathematical Proofs** | **21.8% (48/220)** | Short proofs (10–20 lines) can follow the Theorem directly in the main text; lengthy lemmas and tedious inequality bounds should be **moved to an `Appendix` or Supplementary Material**, keeping a 2–3 sentence *Proof Sketch / Remark (physical and learning intuition)* in the body for flow and rigor! |
| **Algorithm Pseudocode Blocks** | **46.4% (102/220)** | **Nearly half of TNNLS papers include pseudocode boxes!** Whenever your method involves multi-stage training, alternating iterative optimization, client–server FL rounds, RL policy updates, or graph construction/sampling, **include a clean `Algorithm 1` via `algorithm2e / algorithmic`** specifying `Input`, `Output`, and exact equation references `(Eq. X)` on each step! |
| **Complexity Analysis** | **66.8% (147/220)** | **Over 2/3 of papers write this!** Derive asymptotic big-$O(\cdot)$ time and space complexity (plus communication complexity for FL/split learning) and compare directly against major baselines (e.g., reducing $O(N^2 d)$ to $O(N d + |\mathcal{E}| d)$). |

### 2. The "Golden Six-Subsection Architecture" for TNNLS Methodology (Bridging Sub-Schools A and B)

1. **`A. Notations, Preliminaries, and Problem Formulation`**
   - Enforce strict notational discipline: bold uppercase for matrices/tensors ($\mathbf{X}, \mathbf{A}$), bold lowercase for vectors ($\mathbf{x}, \mathbf{h}$), italic for scalars ($d, K, \lambda$), and calligraphic letters for sets/spaces ($\mathcal{G} = (\mathcal{V}, \mathcal{E}), \mathcal{D}, \mathcal{L}$).
   - **Bonus Notation Table**: When symbols exceed ~15 (common in federated GNNs, RL, or multiview optimization), include a compact **Table I: Summary of Notations** (e.g., `TNNLS_003`)—reviewers appreciate this immensely!
   - Write out the exact optimization objective and constraints explicitly (e.g., Non-IID federated global risk, unsupervised heterophilous graph objective, or certified unlearning constraints).
2. **`B. Overview / Overall Architecture`** (See the forest before the trees)
   - Pair with a full-width two-column **overall architecture diagram (Fig. 2)**; walk smoothly through the end-to-end data flow and learning loop in 150–250 words, clarifying how modules cooperate.
3. **`C. [Core Learning Mechanism 1]` & `D. [Core Learning Mechanism 2]`** (1-to-1 match with Intro Pain Points 1–2)
   - Organize every subsection strictly as **"Motivation bridge (2 sentences) → Core mathematical derivation (3–6 numbered equations) → Intuitive takeaway (why it works, 1–2 sentences)."**
4. **`E. Overall Objective and Optimization Algorithm`** (Composite objective + `Algorithm 1`)
   - Present the unified composite loss $\mathcal{L} = \mathcal{L}_{\text{task}} + \alpha \mathcal{L}_{\text{reg1}} + \beta \mathcal{L}_{\text{reg2}}$ (or closed-form alternating updates), followed immediately by **Algorithm 1**.
5. **`F. Theoretical and Complexity Analysis`** (★ TNNLS Score-Boosting Trump Card!)
   - **Do not bury this in a footnote!** Dedicate a clear subsection to:
     - **Theoretical Guarantees (Theorem / Proposition + Remark)**: e.g., $O(1/\sqrt{T})$ convergence rate, gradient norm equality (`MS-ResNet`), permutation equivariance (`PEGFAN`), monotonic descent (`OMVCDR`), or generalization/certified-unlearning bounds (`TNNLS_051`); even pure Sub-School A papers benefit greatly from 1 paragraph of **mechanistic analysis (information-theoretic, gradient-flow, or spectral-response perspective)** here;
     - **Complexity Analysis (Time / Space / Communication Complexity)**: Break down $O(\cdot)$ module by module to prove large-scale scalability.

---

## Part II: Experimental Design System — How to Pass Strict TNNLS Peer Review

With a median length of **15.0 pages**, Experiments typically occupy **~40%** of a TNNLS paper. Reviewers scrutinize experimental credibility along five axes: **cross-benchmark breadth, baseline recency, statistical rigor, causal ablation closure, and mechanistic self-verification visuals**.

### 1. Standard Experimental Matrix Across Both Sub-Schools

| Experimental Component | Sub-School A Standard (Deep Arch / GNN / FL / Anomaly Detection / SNN / Multimodal) | Sub-School B Standard (ML Theory / Optimization / Certified Unlearning / Robust Control & RL) |
| :--- | :--- | :--- |
| **1. Benchmark Datasets / Environments** | **3–10 recognized public benchmarks across domains/scales** (Vision: ImageNet-1K / CIFAR-10/100 / COCO / ADE20K / MVTec AD; Graphs: Cora / Citeseer / Pubmed + heterophilous Texas / Cornell / Squirrel / Chameleon / ogbn; FL: Non-IID Dirichlet $\text{Dir}(\alpha)$ splits; SNN: static + neuromorphic DVS128 / CIFAR10-DVS / N-Caltech101) | **Dual-track "Controlled Synthetic + Real Benchmarks"**: first verify **exact agreement with theoretical predictions** on synthetic/toy systems (e.g., degradation vs. heterophily curves, gradient norm held at 1.0 across depth, tightness of certified unlearning bounds, Lyapunov state trajectories), then validate practicality on 2–5 real benchmarks (MuJoCo / SMAC / UCI / standard graph or vision sets) |
| **2. Comparison Baselines** | **8–15 strong baselines**, grouped cleanly by learning paradigm, **must include top SOTA from NeurIPS / ICML / ICLR / CVPR / TPAMI / TNNLS over the past 1–2 years** | Classical theoretical/algorithmic baselines + top theoretical and heuristic SOTA from the past 2–3 years (5–10 methods) |
| **3. Statistical Rigor (Highly Valued by TNNLS!)** | **31.4%** report multi-seed **`mean ± std`** (recommend at least **3–5 random seeds**, or **5–10 seeds** for graph learning/clustering/RL!); **9.5%** include statistical significance tests (paired $t$-test / Wilcoxon / Friedman–Nemenyi); **36.8%** evaluate on real hardware/edge testbeds | **14.5%** run multi-trial Monte Carlo simulations or compare empirical curves against theoretical upper/lower bounds; clearly specify convergence tolerance $\epsilon$, LR decay schedules, and random seeds |
| **4. Ablation Study (60.0% overall*)** | **Virtually 100% mandatory in Sub-School A!** Go beyond simple "w/o Module A / w/o Module B" tables—run **internal design-alternative ablations** (e.g., `TransXNet` comparing token mixers and depthwise conv variants; `MS-ResNet` scaling SR-A/B/C shortcut placements across depths) | Verify simultaneous degradation of both theoretical properties and empirical metrics when key regularizers, priors, or compression thresholds are removed |
| **5. Hyperparameter Sensitivity, Efficiency & Diagnostic Visuals** | Hyperparameter grid/line sensitivity plots (proving stability across $\lambda_1, \lambda_2$) + **complexity/latency/communication comparison table** + **mechanistic visualizations** (t-SNE cluster separation, ERF maps, attention heatmaps, decision boundaries, or loss landscapes) | Convergence trajectories (Objective Value vs. Iteration / Communication Round), theoretical-bound vs. empirical-error plots, stability/perturbation phase portraits |

> *Note: Including 25 surveys (which require no ablations) and pure approximation-theorem studies pulls the corpus-wide ablation rate down to 60.0%; in empirical methodology papers, omitting ablations almost guarantees Major Revision or Reject.*

---

## Part III: Figure Construction & Vector-Extracted Color Standards From 54 Real TNNLS PDFs

### 1. Empirical Figure Volume & Layout Statistics Across 218 TNNLS Papers
- **Total Figures**: Median **7.0 figures** (mean 8.0; **golden zone 5–10**; P10–P90: 3–13).
- **Multi-Panel Layouts**: **56.0%** use `(a), (b), (c), (d)...` composite subfigures to maximize information density and side-by-side clarity.
- **Caption Length**: Median **34.5 words** (mean 34.3; Q1–Q3: **31–38 words**)—designed to be self-contained so axes, colormaps, arrows, and key takeaways are clear without scanning the body text.

### 2. The "6 Core Figure Types" in TNNLS and Recommended Ordering

| Recommended Slot | Figure Type | Corpus Frequency (220 Papers) | Core Construction Principles |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Core Motivation / Principle Contrast / Teaser Figure** | Most common Fig. 1 types: Architecture/Workflow (89), Diagnostic/Domain (60), Visual Contrast (23) | **Hook reviewers in 3 seconds!** Three top patterns: ① Empirical pain-point diagnosis (`MSFlow` showing extreme defect-area variation across MVTec AD; `DER-GCN` showing emotion clustering with/without event edges; `TFDet` showing FPs from noisy fusion); ② Old paradigm vs. ours side-by-side contrast; ③ Accuracy–efficiency Pareto frontier scatter plot (`TransXNet` Fig. 1 spotlighting the top-left corner on ImageNet!). |
| **Fig. 2** | **Overall Network Architecture / System Workflow** | 407 figures | Full-width two-column (`figure*`); left-to-right flow with explicit tensor dimensions, train/inference or client/server boundaries, soft-pastel highlight boxes on novel modules, and **equation tags `(Eq. X)`**! |
| **Fig. 3–4** | **Convergence Curves / Training Dynamics / Pareto Trade-Off Plots** | Performance/Convergence (89) + Efficiency/Scalability (60) | Plot Loss/Acc across epochs or FL communication rounds with translucent **`± std` error bands**! For efficiency plots, put Params/FLOPs/Comm. Cost on the x-axis and Accuracy/mIoU on the y-axis, placing Ours with a red star in the top-left corner. |
| **Fig. 5** | **Hyperparameter Sensitivity & Ablation Trend Plots** | 162 figures | Demonstrate robustness across regularization weights $\lambda_1, \lambda_2$, hops $K$, Non-IID level $\alpha$, depth $L$, or client participation rates (dual-axis curves or 3D/heatmap grids proving a broad stable plateau). |
| **Fig. 6** | **Representation / Mechanistic Diagnostic Visuals (t-SNE / ERF / Attention / Distributions)** | 125 figures | **TNNLS's weapon to prove "not blind black-box guessing"!** e.g., t-SNE embeddings (tighter intra-class compactness, wider inter-class margin), ERF comparisons (`TransXNet` Fig. 2), gradient-norm histograms, anomaly heatmaps, or decision boundaries. |
| **Fig. 7** | **Qualitative Visual Comparisons** | 281 figures | Essential for vision, anomaly localization, segmentation, trajectory prediction, and control: side-by-side Input, GT, top baselines, and Ours, with high-contrast red zoom-in boxes or colorbars highlighting decisive differences. |

---

### 3. Top-Journal Scientific Color Specifications Extracted From 54 Native-Vector TNNLS PDFs (With Exact HEX & Matplotlib Code)

Using PyMuPDF, we parsed **54 IEEE TNNLS PDFs containing native vector graphics** (`top_fill_by_paper_freq` and `top_stroke_by_paper_freq`) to distill the authentic **TNNLS dual color palette**:

#### Palette 1: Architecture / Flowchart / Block-Diagram Fills (Top High-Frequency Low-Saturation Pastels Across 54 Papers)
> **Empirical Law**: Across all 54 vector TNNLS papers, the highest-ranked box fills are uniformly **high-value, low-saturation pastels** (`#FCE4D4` in 15 papers, `#FCF4CC` in 13, `#DCECF4` in 12, `#E4F4DC` in 11, `#C4E4B4` in 11, `#DCE4F4` in 9, `#E4D4E4` in 5), paired with crisp dark strokes (`0.8–1.0 pt`) so black labels stay razor-sharp even in grayscale print!

| Visual Role in Architecture | Measured Fill HEX (Paper Count / 54) | Measured Paired Border HEX | Typical Usage |
| :--- | :---: | :---: | :--- |
| **Soft Peach** | **`#FCE4D4`** (15) / `#F4B484` (11) | `#EC7C34` / `#C45C14` | **Highlight box for proposed core modules**, core loss / optimization objective |
| **Soft Cream** | **`#FCF4CC`** (13) / `#FCE49C` (7) | `#FCC404` / `#C45C14` | Attention mechanisms, gating / adaptive weighting, prior regularizers |
| **Soft Sky Blue** | **`#DCECF4`** (12) / **`#DCE4F4`** (9) / `#B4C4E4` (9) | **`#4474C4`** / **`#2C548C`** / `#142C54` | Backbone encoders, client/local networks, standard graph conv layers |
| **Soft Mint** | **`#E4F4DC`** (11) / **`#C4E4B4`** (11) / `#ACD48C` (8) | **`#548434`** / **`#74AC44`** / `#04B454` | Decoders, aggregation/fusion modules, feature refinement / output heads |
| **Soft Lilac** | **`#E4D4E4`** (5) | `#6A51A3` | Auxiliary branches, latent/variational sampling, language/prompt input modules |
| **Light Gray Group Box** | `#F5F6F8` | `#8C96A5` (dashed) | Stage containers (e.g., Server vs. Client / Encoder vs. Decoder) |

#### Palette 2: Learning Curves / Convergence Plots / Ablation Bars / t-SNE High-Contrast Strokes (Top Strokes Across 54 Papers)
> **Golden Hierarchy Rule**: In every performance, convergence, or sensitivity curve, reserve the **boldest crimson (`#D4242C` / `#C40404`)** or **deep IEEE blue (`#4474C4`)** exclusively for **Ours**, using `2.0–2.4 pt` linewidth + filled markers (circle/star) pinned on top (`zorder=10`). Differentiate baselines using blue, orange, green, amber gold, and deep navy combined with distinct linestyles (`--`, `-.`, `:`) and hollow markers for **colorblind safety and grayscale legibility**!

| Priority Order | Measured Stroke HEX (Paper Count / 54) | Color Family | Typical Chart Role |
| :---: | :---: | :--- | :--- |
| **1 (Primary Ours)** | **`#D4242C`** (8) / **`#C40404`** (7) | **TNNLS Crimson** | **Ours (main line / best highlighted bar / theoretical bound red line)** |
| **2** | **`#4474C4`** (12, #1 most frequent stroke!) / **`#1C74B4`** (10) | **Classic IEEE Academic Blue** | Strongest SOTA baseline 1 / default single-series bar color |
| **3** | **`#EC7C34`** (6) / **`#FC7C0C`** (6) | **Vibrant Warm Orange** | Strong baseline 2 |
| **4** | **`#2CA42C`** (7) / **`#548434`** (7) / **`#74AC44`** (8) | **Forest Academic Green** | Baseline 3 |
| **5** | **`#2C548C`** (9) / **`#142C54`** (6) | **Deep Navy** | Baseline 4 / theoretical upper reference / axes & dark annotations |
| **6** | **`#FCC404`** (10) / `#FCA404` (5) | **Amber Gold** | Baseline 5 / shaded highlight regions (pair with dark border or slightly darken for lines) |
| **7** | **`#5C9CD4`** (8) / **`#04B454`** (8) | **Sky Cyan / Emerald** | Multi-class t-SNE scatters or supplemental colors for 6–8 curves |
| **8** | **`#8C544C`** (4) / `#7F8C8D` | **Muted Brown / Slate Gray** | Legacy weak baseline / subtle background grid (`alpha=0.25`) |

#### Ready-to-Use IEEE TNNLS Publication Matplotlib Configuration (Supporting Error Bands & t-SNE)

```python
import matplotlib.pyplot as plt

# IEEE TNNLS publication-grade global typography (single-col 3.5 in, double-col 7.16 in)
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 8.5,
    "axes.labelsize": 9.0,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.6,
    "xtick.labelsize": 8.0,
    "ytick.labelsize": 8.0,
    "axes.linewidth": 0.8,
    "lines.linewidth": 1.6,
    "lines.markersize": 4.5,
    "grid.linestyle": "--",
    "grid.alpha": 0.28,
    "savefig.dpi": 600,
    "savefig.bbox": "tight",
})

# High-contrast line palette empirically extracted from 54 vector TNNLS PDFs
TNNLS_LINE_COLORS = [
    "#D4242C",  # 0: Ours (Crimson Red, lw=2.2, marker='o'/'*', zorder=10)
    "#4474C4",  # 1: Strongest Baseline 1 (IEEE Blue)
    "#EC7C34",  # 2: Baseline 2 (Warm Orange)
    "#548434",  # 3: Baseline 3 (Forest Green)
    "#2C548C",  # 4: Baseline 4 (Deep Navy)
    "#FCA404",  # 5: Baseline 5 (Amber Gold)
    "#5C9CD4",  # 6: Baseline 6 (Sky Blue)
    "#8C544C",  # 7: Legacy Baseline (Muted Brown)
]

# Soft pastel fills + paired strokes for architecture diagrams and bar charts
TNNLS_BOX_FILLS = {
    "ours":   ("#FCE4D4", "#EC7C34"),
    "main":   ("#DCECF4", "#4474C4"),
    "attn":   ("#FCF4CC", "#C45C14"),
    "fusion": ("#E4F4DC", "#548434"),
    "aux":    ("#E4D4E4", "#6A51A3"),
}
```
> **Critical Plotting Details**: ① Export all line plots, convergence plots, bar charts, and architecture diagrams as vector `.pdf` or `.eps`; ② After scaling to IEEE column width (`3.5 in` single-column / `7.16 in` double-column), no in-figure text may be smaller than **7–8 pt**; ③ Use perceptually uniform colorblind-safe colormaps (`viridis`, `plasma`, `RdBu_r`) for heatmaps and loss landscapes—never outdated rainbow `jet`; ④ Always render shaded multi-seed error bands via `plt.fill_between(x, mean-std, mean+std, alpha=0.18)`!

---

## Part IV: Table Construction Standards (Median 6.0 Tables)

### 1. Empirical Table Profile Across 213 TNNLS Papers
- **Total Tables**: Median **6.0 tables** (mean 6.2; **golden zone 4–8**; P10–P90: 2–11).
- **6 Core Table Types (Ranked by Total Count Across 220 Papers)**:
  1. **Main Quantitative SOTA Comparison Tables** (415 tables) — core scorecard of the paper;
  2. **Dataset / Benchmark Statistics Tables** (291 tables) — nodes, edges, feature dimensions, homophily ratios, sample counts, classes, and splits;
  3. **Targeted Quantitative Evaluation Tables** (281 tables, e.g., cross-task transfer, noise/perturbation robustness, Non-IID $\alpha$ breakdowns);
  4. **Ablation Study Tables** (170 tables);
  5. **Computational Complexity & Efficiency Tables** (91 tables — Complexity / Runtime / Comm. Cost);
  6. **Notation Summaries / Hyperparameter Settings / Model Variant Configs** (82 tables).

### 2. Six Top-Tier IEEE TNNLS Table Formatting Rules
1. **Caption Above the Table, ALL CAPS, Roman Numerals**: e.g., `TABLE II` followed by `PERFORMANCE COMPARISON (MEAN ± STD OVER 5 SEEDS) ON BENCHMARK DATASETS.` (Contrast with figure captions `Fig. 1.`, which go *below* the figure!)
2. **Three-Line `booktabs` Style**: Never draw dense vertical gridlines! Use only `\toprule`, `\midrule`, `\cmidrule` for grouped headers, and `\bottomrule`.
3. **Group Baselines Logically by Paradigm/Year**: Never sort baselines alphabetically! Group rows using horizontal rules or a `Paradigm` column (`Classical / GNN / Spectral / Transformer / Ours`) and include venue/year tags (`ICLR'24`, `NeurIPS'24`, `TNNLS'25`) so reviewers immediately see fresh, credible comparisons.
4. **Bold Best + Underline Second-Best (42.3% adoption)**: Nearly half of the corpus marks best with **`\textbf{...}`** and second-best with `<u>\underline{...}</u>`, stating explicitly in the caption: *"The best results are in bold, and the second-best are underlined."*
5. **Directional Arrows `↑/↓` (28.2% adoption) + Multi-Seed `mean ± std` (31.4% adoption)**: e.g., `Acc (%) ↑`, `NMI (%) ↑`, `MAE ↓`, `Comm. Cost (MB) ↓`; report randomized runs as `84.62 ± 0.31` with uniform decimal precision across the table.
6. **Put Efficiency and Accuracy Side by Side**: In complexity tables (Table V), display `Params (M) ↓`, `FLOPs (G) ↓` (or `Train/Infer Time (s) ↓`, `Comm. Overhead ↓`) right next to `Acc (%) ↑` to prove **Pareto superiority** rather than brute-force parameter inflation.

---

## Part V: Results Discussion, Limitations, Conclusion, and References

### 1. The "Four-Step Causal Attribution Method" for Analyzing Results (Stop Being a "Number-Reading Machine"!)
Beginners routinely transcribe table numbers verbatim: *"Our method gets 85.2% on A, B gets 83.1%, which is 2.1% higher..."* Reviewers despise this filler! Structure your commentary on every major table or figure in 4 crisp steps:
1. **Step 1 — Core Claim**: Summarize in 1 sentence what high-level conclusion the entire table establishes (e.g., *"gains are especially pronounced on strongly heterophilous and large-scale graphs"*);
2. **Step 2 — Anchor Key Numbers**: Cite only the 2–3 hardest numbers (absolute gain over the newest strongest SOTA, error reduction percentage, or compute/communication speedup at matched accuracy);
3. **Step 3 — Mechanistic Attribution**: **The most crucial step!** Explain *why* it wins—tie back directly to your equations, theorems, or module designs (e.g., *"attributable to dual-pass filtering preserving high-frequency heterophilous cues while avoiding 1-hop over-smoothing"*), cross-referencing your ablation table and t-SNE/ERF/convergence plots;
4. **Step 4 — Boundary Reflection & Anomalies**: If you rank second or gain marginally on one dataset, **never sweep it under the rug!** Explain why candidly (e.g., *"on highly homophilous small graphs all methods saturate near ceiling, yet ours achieves substantially tighter variance"*), boosting scientific credibility!

### 2. How to Write Discussion and Limitations
- **Empirical Statistics**: **24.2% (44/182 papers)** include a standalone `Discussion` (or `Limitations`) section (e.g., `TNNLS_004 TransXNet` has `V. LIMITATIONS`, `TNNLS_205 MS-ResNet` has `V. DISCUSSION`), while **20.0%** discuss limitations inside the Conclusion.
- **High-Scoring Framing (Honest Yet Controlled)**: Never write self-sabotaging statements like *"our accuracy is still insufficient and needs tuning."* State **scientifically insightful boundary conditions**—for example, `TNNLS_219 TCJA-SNN` candidly notes in its final Conclusion sentence: *"However, the insertion of TCJA still resulted in a relatively sizable boost in the number of parameters."* Similarly, `TNNLS_213 CATNet` notes: *"Each proposed module aggregates global context in one domain only; cross-domain correlations warrant unified modeling in future work."* Such limitations signal rigor while motivating concrete Future Work!

### 3. Conclusion Standards (`n = 175`)
- **Empirical Profile**: Median **169.0 words** (mean 213.0; **golden zone 125–227 words**; P10–P90: 103–349 words); median **8.0 sentences** (Q1–Q3: **6–10 sentences**); **38.3%** propose concrete Future Work; **20.0%** mention Limitations.
- **Two Iron Rules**:
  1. **Never copy-paste the Abstract!** The Abstract uses present tense to preview *"what we propose"*; the Conclusion uses **past / present-perfect tense** to synthesize *"what problem we solved and what theoretical and empirical insights emerged."*
  2. **Three-Part Tight Arc**: Recap of core problem and method (2–3 sentences) → Key scientific insights distilled from theory and multi-benchmark validation (2–3 sentences) → Honest boundary limitations + 1–2 concrete, actionable future directions (2 sentences).

### 4. References: Volume, Recency, and Conference/Journal Balance

| Metric | Valid `n` | P10 | Q1 | **Median (Target)** | Mean | Q3 | P90 | Operational Guidance |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total References** | 198 | 41 | **47** | **59.0** | 72.8 | **76** | 142* | **Research paper golden zone: 50–75 references** (*Note: P90 reaches 142 due to 25 surveys citing 140–260 papers*) |
| **Share From Last 3 Years** | 213 | 14.1% | **21.4%** | **35.3%** | 36.2% | **48.3%** | 59.6% | **Target ≥35%–45%** to demonstrate full command of cutting-edge conference/journal progress |
| **Share From Last 5 Years** | 218 | 33.9% | **45.0%** | **61.4%** | 58.4% | **71.9%** | 81.4% | **Target ≥60%–70%**, reserving 30%–40% for foundational theory and canonical benchmark papers |

- **TNNLS's Signature "Top-Conference + Top-Journal Balance Rule"**:
  1. **Flagship AI/ML Conferences (~40%–50%)**: `NeurIPS`, `ICML`, `ICLR`, `CVPR`, `ICCV`, `AAAI`, `KDD`, `ACL` — proves mastery of fast-moving methods and SOTA baselines;
  2. **IEEE & Flagship Journal Cornerstones (~35%–45%)**: **Always cite 8–15 directly relevant papers published in *IEEE TNNLS* over the past 3–5 years**, alongside *IEEE TPAMI*, *JMLR*, *IEEE TIP*, *IEEE TKDE*, *IEEE TCYB*, and *IEEE TIFS* — proving deep alignment with the IEEE TNNLS community!
  3. **Formatting Red Lines**: Strictly follow `IEEEtran` sequential numbering—use an en-dash **`[1]–[5]`** for 3+ consecutive citations and **`[1], [2]`** for two (never `[1, 2, 3]`); never use `[12]` as a grammatical subject (write `Zhang et al. [12] showed...`); and **verify and update every published arXiv preprint citation to its official journal/conference volume, issue, and pages before submission!**
