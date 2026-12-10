# Complete Manual for IEEE TKDE Methodology Formulation, Experimental Design, Figure Construction, Color Palettes, Discussion, Conclusion, and References

> **Empirical Basis**: Every quantitative standard, table template, and color HEX code in this manual is drawn from **empirical statistics across 220 full-text IEEE TKDE papers** in this directory and **direct color parsing of 57 published IEEE TKDE PDFs containing native vector graphics**, designed to help beginners write the hardcore middle and back halves of a paper to CCF-A top-tier journal standards.

---

## Part 1: Rigor of Methodology and TKDE's Four Signature Weapons

Compared with purely application-oriented or vision-centric journals, IEEE TKDE imposes extraordinarily high demands on **formal mathematical rigor and algorithmic computability** in Methodology (Preliminaries + Methodology). Empirical statistics across our 220-paper corpus clearly reveal the "four hard metrics" of TKDE methodology:

### 1. Empirical Profile of Methodology Across 220 TKDE Papers

| Core Methodology Element | Empirical Statistics (n = 206–220) | Essential Gap vs. Ordinary Application Papers & Writing Directives |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 15.0** (Mean 17.0, **Golden Zone 9–21**, P10–P90: 5–29) | Strictly avoid "3 equations + walls of prose across the whole paper"! Every core objective function, message-passing/attention transformation, sampling probability, and optimization update must be expressed rigorously in math; at the same time, do not assign equation numbers to trivial activations like `ReLU`. |
| **Complexity Analysis (Big-O) Coverage** | **70.0% (154/220 papers)** | **TKDE's unmistakable hard threshold!** Fully 70% of papers dedicate a **`Complexity Analysis`** subsection at the end of Methodology (or include a complexity comparison table), rigorously deriving **time complexity and space complexity** $O(\cdot)$ and comparing item-by-item against strong baselines! |
| **Algorithm Pseudocode Coverage** | **58.2% (128/220 papers)** | **Nearly 60% of TKDE papers include structured `Algorithm 1` pseudocode blocks** (far exceeding TGRS's 25.4%!). Distill the full training / inference / index-construction / streaming-sampling workflow into 15–25 numbered lines with explicit inputs and outputs so reviewers immediately see reproducibility! |
| **Theorem / Lemma & Proof Coverage** | **23.2% (51/220 papers) include theorems / 22.7% include full proofs**; when present, **median 2.0** (Q1–Q3: 1–5) | **A potent bonus weapon!** Nearly 1/4 of TKDE papers include formal theorems and proofs (standard in Track B algorithm papers, e.g., `DEABC` proving unbiasedness and variance upper bounds; also a huge plus in Track A, e.g., `DT3OR`, `FairDgcl`, and `CommFormer` proving generalization/fairness/monotonic improvement). |

### 2. TKDE Methodology's "Golden Five-Piece Suite" (Copy Directly Without Pitfalls)

1. **Formal Problem Definition + Notation Summary Table (`Table I: Notations`)**:
   - Our corpus contains **90 dedicated Notation / Parameters summary tables**! Whenever your paper involves a graph $\mathcal{G}=(\mathcal{V}, \mathcal{E})$, multi-view/multi-scale tensors, time windows, user-item interaction matrices, and multiple hyperparameters, **we strongly recommend placing a crisp `TABLE I: SUMMARY OF MAIN NOTATIONS` inside `Preliminaries / Problem Formulation`**—reviewers love this!
   - Immediately follow with formal **`Definition 1 (Core Data Object)`** and **`Problem 1 (Formal Problem Statement)`** environments: `Given ..., our goal is to learn / find ... such that ...`.
2. **Global Framework Overview (`Overview` + Double-Column Architecture Fig. 2)**:
   - Show the forest before the trees: use 150–200 words to walk left-to-right through the data flow of Fig. 2, explicitly labeling which pain point from the Introduction each innovative component solves.
3. **Core Modules / Algorithms Broken Down by Subsection (1-to-1 Mapped to Intro Pain Points)**:
   - Follow a three-part cadence for each module: **"Motivation bridge (1–2 sentences) → Rigorous mathematical formulation (3–5 core equations) → Design intuition takeaway (1–2 sentences)"**; avoid turning standard MLPs or LayerNorm into bloated code-commentary prose.
4. **Complete Algorithm Pseudocode Box (`Algorithm 1`) and Theoretical Guarantees (`Theoretical Analysis`, if applicable)**:
   - Place `Algorithm 1` in the penultimate subsection of Methodology, clearly marking `Input`, `Output`, iteration loops, and key equation references (e.g., `Update via Eq. (12)`).
   - If you can derive **unbiasedness, error/variance upper bounds, information-theoretic mutual information bounds, convergence, or approximation ratios**, dedicate a subsection to 1–2 `Theorem / Proposition` statements and concise, rigorous `Proof` blocks (long proofs can keep key steps in the main text and place full derivations in the Appendix).
5. **Time and Space Complexity Analysis (`Complexity Analysis`, Mandatory!)**:
   - Break down computation module by module, state the final total time complexity (e.g., $O(L |\mathcal{E}| d + L |\mathcal{V}| d^2)$) and space complexity, explicitly state **whether it scales linearly (Linear Scalability) with node count $|\mathcal{V}|$, edge count $|\mathcal{E}|$, or sequence length $T$**, and summarize against representative strong baselines in a compact 3–4 row comparison table.

---

## Part 2: Experimental Design System — TKDE's Signature `RQ1–RQ4` Research-Question-Driven Paradigm

If TGRS's experimental soul is "multi-benchmark + zoomed-in visual crops," then **the soul of IEEE TKDE's Experiments section is "hypothesis-testing empirical validation governed by explicit Research Questions (RQ1, RQ2, RQ3, RQ4)."**

### 1. TKDE's Standard `RQ1–RQ4` Opening and Question-by-Question Closed Loop
At the opening of the `Experiments` section, the vast majority of high-scoring TKDE papers list **3–5 crisp research questions** first, and then each subsection answers exactly one RQ—making the narrative flow flawlessly for reviewers:

| RQ ID | Typical English Phrasing (Plug and Play!) | Mandatory Core Experimental Content & Hard Evidence |
| :---: | :--- | :--- |
| **RQ1: Overall Superiority** (Effectiveness) | *How does [MethodName] perform compared with state-of-the-art baselines across diverse real-world datasets?* | **Master SOTA Comparison Table (Table II / III)**: spans **3–6 recognized real-world datasets** (Track B algorithms often test **5–11**), covers **8–14 representative baselines** (spanning classical methods + strongest SOTA from the last 2 years of KDD/VLDB/WWW/SIGIR/TKDE), reports multiple metrics + **`% Improv.` relative gain row** + **statistical significance asterisks `*`**! |
| **RQ2: Ablation & Core Mechanism Attribution** (Ablation & Mechanism) | *How do the key components (e.g., [M1], [M2], [Loss]) contribute to the overall performance, and does [MethodName] really resolve [Specific Bottleneck]?* | **Ablation Table (62.3% across the full corpus; 80%+ required in regular ML/DM papers)** + **targeted diagnostic slice experiments** (e.g., `CoLLM` must show a warm-start vs. cold-start subgroup table; graph learning must show degradation curves across varying heterophily/sparsity/noise levels; time series must break down short/long forecasting horizons). |
| **RQ3: Scalability & Runtime Efficiency** (Efficiency & Scalability) | *How efficient and scalable is [MethodName] compared to baselines in terms of training/inference time, throughput, and memory footprint?* | **Top priority at TKDE!** Plot **runtime and VRAM curves as data scale / edge count / node count / sequence length grows (often on a logarithmic Y-axis)** + comparison table of end-to-end training time, online query latency (ms), or throughput (QPS / Edges per second). |
| **RQ4: Hyperparameter Sensitivity & Case / Interpretability Study** (Sensitivity & Case Study) | *How sensitive is [MethodName] to key hyperparameters, and what intuitive insights can be observed from qualitative case studies?* | **Hyperparameter sensitivity curves / heatmaps** (checking stability across wide ranges of balance coefficient $\lambda$, embedding dimension $d$, graph depth $L$, bucket count / sampling rate, etc.) + **visual case studies** (learned adaptive adjacency heatmaps, t-SNE node clustering, concrete recommendation / SQL / community-search cases). |

### 2. Four Iron Rules of TKDE Experimental Rigor (From 220-Paper Statistics)
1. **Statistical Significance Testing (`17.7%` usage — strong bonus in RecSys / Graph / Data Mining!)**: On the main comparison table, run your method and the strongest runner-up baseline over multiple independent random seeds (e.g., 5 seeds), perform a **paired $t$-test or Wilcoxon signed-rank test**, and mark statistically significant gains with `*` ($p < 0.05$) or `**` ($p < 0.01$) directly in the table!
2. **Report Variance Across Multiple Runs (`25.5%` usage)**: For stochastic training experiments, strongly prefer reporting `mean ± std` (e.g., `0.8421 ± 0.0018`) to eliminate any suspicion of cherry-picking a single lucky seed.
3. **Zero Data Leakage & Fair Hyperparameter Tuning**: Explicitly specify the train/validation/test split protocol (for time series and recommendation, **never randomly shuffle future data—always split strictly chronologically!**), and state that all baselines use official open-source implementations tuned on the identical hardware and unified validation set.
4. **Code Reproducibility Statement (`62.3%` open-source across the corpus!)**: Provide an anonymous/public GitHub repository URL in an Introduction footnote, abstract closing sentence, or the start of Experimental Setup, and document GPU/CPU specs, RAM, PyTorch/C++ versions, and hyperparameter search ranges.

---

## Part 3: Experimental Figures & Vector Color Standards Extracted from 57 Published PDFs

### 1. Figure Count and Composition Statistics Across 219 TKDE Papers
- **Figure Count**: Median **7.0 figures** (Mean 8.5, **Golden Zone 6–10 figures**, P10–P90: 4–14 figures).
- **Multi-Panel Usage**: **43.4%** of papers arrange compact multi-panel figures `(a), (b), (c)...` to maximize the 14-page double-column budget.
- **Caption Length**: Median **32.0 words** (Mean 31.6 words, Q1–Q3: **28.2–35.3 words**); captions should be highly self-contained (readers should understand axes, curves, and key takeaways without flipping back into the body text).

### 2. The "6 High-Frequency Figure Types" at IEEE TKDE and Empirical Counts (From `all_fig_types`)

| Recommended Slot | Figure Type | Observed Count in 220 Papers | Core Construction Guidelines (TKDE Reviewer Perspective) |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Motivating Pain-Point Empirical Plot / Core Idea Contrast** | 86 architecture/concept + 104 empirical/comparison | **Page-1 killer hook!** Either follow `CoLLM` with a clean bar chart exposing the counter-intuitive "warm-start drop vs. cold-start gain" of old methods, or follow `Heterophilic GNN` / `ST-MetaNet+` with a crystal-clear schematic contrasting the old vs. new paradigm. |
| **Fig. 2** | **Overall Framework / System Architecture Diagram** | **408 figures** | Centered across two columns (`figure*`), flowing left-to-right from input data → core modules (dashed grouping boxes clearly labeled with module names and equation numbers) → output prediction/loss; **strictly use low-saturation pastel box fills!** |
| **Fig. 3–4** | **Hyperparameter Sensitivity & Trade-Off Curves** | **267 figures** | Show how key hyperparameters ($\lambda, d, K, L$) affect dual metrics (e.g., `Recall@20` & `NDCG@20`, or `MAE` & `RMSE`); commonly plotted as **dual-Y-axis line charts** or **2D grid heatmaps**, marking the chosen default with a star! |
| **Fig. 5** | **Scalability & Runtime Efficiency Plots** | **123 figures** | **TKDE signature trump card!** X-axis shows data scale (e.g., 20%→100% edges, 10K→10M nodes, or horizon length), Y-axis shows runtime (seconds, often **Log scale**), memory footprint (GB), or throughput (QPS), visually proving your method has the flattest slope and zero OOM! |
| **Fig. 6** | **Distribution / Convergence / Error & Variance Analysis** | **191 figures** | Includes training convergence curves, grouped bar charts across sparsity/node-degree/attribute-cardinality buckets, boxplots of approximate counting variance, and t-SNE node/user representation clusters. |
| **Fig. 7** | **Qualitative Case Study & Interpretability Visualization** | **197 figures** | Heatmaps of learned adaptive multi-scale adjacency matrices, attention-weight visualizations, knowledge-graph reasoning path cases, and real community-search subgraph comparisons. |

---

### 3. "Top-Tier Journal Color Standards" Extracted from Vector Graphics in 57 Published TKDE PDFs (With Measured HEX & Code)

We parsed object-level Fill and Stroke color frequencies across **57 IEEE TKDE PDFs containing native vector graphics**, distilling the two most classic, visually refined **empirically measured native palettes** used in TKDE:

#### Palette 1: Overall Framework / Flowchart Box Fill Colors (Measured Low-Saturation Academic Pastels — Refined, Readable, Never Harsh!)
> **Empirical Pattern**: Across the 57 TKDE vector architecture diagrams, high-frequency box fills are uniformly high-brightness, low-saturation soft tints paired with dark thin strokes (`0.75–1.0 pt`) and pure black or deep navy text—remaining crisp even in grayscale printouts!

| Visual Role | High-Frequency Fill HEX in 57 TKDE Papers (Paper Count) | Recommended Paired Measured Stroke HEX | Typical Architecture Diagram Usage |
| :--- | :---: | :---: | :--- |
| **Warm Cream / Soft Gold** | `#FCE49C` (15) / `#FCF4CC` (14) | `#D49C04` (9) / `#EC7C34` (9) | Attention layers, gating / adaptive graph learning modules, key hyperparameter weights |
| **Soft Academic Blue** | `#DCECF4` (14) / `#BCD4EC` (11) / `#DCE4F4` (7) | `#1C74B4` (15) / `#4474C4` (10) | Encoder backbone, graph convolution / Transformer main modules, input data representations |
| **Soft Sage / Mint Green** | `#C4E4B4` (11) / `#ACD48C` (10) / `#E4F4DC` (8) | `#2CA42C` (11) / `#048404` (8) | Fusion modules, retriever / index structures, self-supervised alignment branches |
| **Soft Coral Pink / Light Peach** | `#FCCCCC` (10) / `#FCE4D4` (9) / `#FCCCAC` (7) | `#D4242C` (10) / `#BC5454` (8) | **Highlight boxes for your core innovative modules**, loss functions / adversarial discriminators |
| **Neutral Gray Dashed Container** | `#F6F7F9` (neutral light gray) | `#6C8CBC` (9) or `#8C96A5` (dashed) | Large stage-level dashed containers (e.g., `Stage 1: Tokenization`) |

#### Palette 2: High-Contrast Palette for Experimental Line Charts / Scalability Curves / Grouped Bars (Measured High-Frequency Stroke & Bar Fill HEX)
> **Iron Rule**: In line and bar charts, **reserve deep blue `#1C74B4` (#1 in both stroke and fill across the corpus!) or high-contrast crimson `#D4242C` / `#C40404` exclusively for "Ours"**, thickened to **`2.0–2.2 pt`** with solid star/circle markers; assign orange, green, steel blue, amber gold, purple, and gray to baselines paired with distinct linestyles (`--`, `-.`, `:`) and distinct markers (`^`, `s`, `D`, `v`) so everything stays 100% distinguishable even in black-and-white print!

| Order | High-Frequency HEX in 57 TKDE Papers (Paper Count) | Color Family Name | Recommended Visual Role in Plots |
| :---: | :---: | :--- | :--- |
| **1 (Primary Highlight)** | **`#D4242C`** (Stroke 10) / **`#C40404`** (Stroke 8) | **TKDE Alert Crimson** | **Ours (proposed method curve / highlighted bar — maximum visual pop!)** |
| **2 (Classic Primary)** | **`#1C74B4`** (Fill 17 / Stroke 15, #1 in corpus!) | **Classic Academic Blue (Tableau/IEEE Blue)** | Strongest SOTA Baseline 1 (or primary color for Ours in single/two-color bar charts) |
| **3** | **`#FC7C0C`** (Stroke 14 / Fill 13) / **`#EC7C34`** (Fill 15) | **Vibrant Warm Orange** | Strong Baseline 2 / secondary axis metric curve |
| **4** | **`#2CA42C`** (Stroke 11 / Fill 10) / **`#74AC44`** (Fill 11) | **Academic Green** | Baseline 3 |
| **5** | **`#4474C4`** (Fill 14 / Stroke 10) | **IEEE Steel Blue** | Baseline 4 / auxiliary bar color |
| **6** | **`#FCC404`** (Fill 15) / **`#D49C04`** (Stroke 9) | **Amber Gold** | Baseline 5 (use darker `#D49C04` for lines so it stays sharp on white; `#FCC404` works great for bars) |
| **7** | **`#9464BC`** (Stroke 5) / **`#9474A4`** (Stroke 5) | **Muted Violet** | Baseline 6 |
| **8** | **`#142C54`** (Stroke 9) / **`#6C8CBC`** (Stroke 9) | **Deep Navy / Slate Blue** | Axis spines, theoretical reference lines, weak classical baselines |

#### Plug-and-Play IEEE TKDE Matplotlib Plotting Config (Supports Log-Scale Scalability & Sensitivity Curves)
```python
import matplotlib.pyplot as plt
import numpy as np

# Measured vector palette from 57 published IEEE TKDE papers (Ours in high-contrast crimson; baselines sorted by frequency)
TKDE_COLORS = {
    "ours":   "#D4242C",  # High-contrast crimson (Proposed method)
    "base1":  "#1C74B4",  # Classic academic blue (#1 frequency in corpus)
    "base2":  "#FC7C0C",  # Vibrant warm orange (#2 frequency in corpus)
    "base3":  "#2CA42C",  # Academic green (#3 frequency in corpus)
    "base4":  "#9464BC",  # Muted violet
    "base5":  "#D49C04",  # Deep amber gold
    "navy":   "#142C54",  # Deep navy reference line
}

plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman", "DejaVu Serif"],
    "mathtext.fontset": "stix",
    "font.size": 9,
    "axes.titlesize": 9.5,
    "axes.labelsize": 9,
    "xtick.labelsize": 8,
    "ytick.labelsize": 8,
    "legend.fontsize": 7.8,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.3,
    "savefig.bbox": "tight",
    "pdf.fonttype": 42,   # Embeds TrueType vector fonts to pass IEEE Xplore PDF checks!
})

# Example: Classic TKDE two-panel figure (Left: RQ3 log-scale scalability runtime; Right: RQ4 hyperparameter sensitivity)
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(7.16, 2.55))  # IEEE standard double-column width: 7.16 in

# (a) Scalability Plot (Log-scale Y axis)
scales = np.array([20, 40, 60, 80, 100])
ax1.plot(scales, [1.2, 2.3, 3.5, 4.6, 5.8], color=TKDE_COLORS["ours"], marker="*", ms=7, lw=2.2, label="Ours")
ax1.plot(scales, [3.1, 9.8, 22.4, 41.0, 68.5], color=TKDE_COLORS["base1"], marker="o", ms=4.5, lw=1.4, ls="--", label="SOTA-A")
ax1.plot(scales, [2.0, 5.4, 11.2, 19.5, 31.0], color=TKDE_COLORS["base2"], marker="s", ms=4.2, lw=1.4, ls="-.", label="SOTA-B")
ax1.set_yscale("log")
ax1.set_xlabel("Data Scale (%)")
ax1.set_ylabel("Runtime (s, log scale)")
ax1.set_title("(a) Scalability wrt. Data Size")
ax1.grid(True)
ax1.legend(frameon=True, facecolor="white", framealpha=0.9)

# (b) Hyperparameter Sensitivity Plot
lambdas = [0.01, 0.05, 0.1, 0.5, 1.0]
ax2.plot(range(len(lambdas)), [0.812, 0.829, 0.842, 0.838, 0.821], color=TKDE_COLORS["ours"], marker="o", ms=5, lw=2.0, label="NDCG@20")
ax2.set_xticks(range(len(lambdas)))
ax2.set_xticklabels([str(x) for x in lambdas])
ax2.set_xlabel(r"Regularization Weight $\lambda$")
ax2.set_ylabel("NDCG@20")
ax2.set_title(r"(b) Sensitivity to $\lambda$")
ax2.grid(True)
ax2.legend(frameon=True, facecolor="white", framealpha=0.9)

plt.tight_layout()
# plt.savefig("fig_tkde_scalability_sensitivity.pdf")  # Always export vector PDF!
```

---

## Part 4: 6 Classic Roles of Experimental Tables & Top-Journal Formatting Rules

### 1. Table Statistics Across 217 TKDE Papers and Distribution of 6 Golden Table Types
- **Table Count**: Median **6.0 tables** (Mean 6.5, **Golden Zone 4–8 tables**, P10–P90: 2–11 tables).
- **6 High-Frequency Table Types Measured Across the Corpus**:
  1. **Main Quantitative Comparison Table (432 tables)** — the centerpiece, commonly spanning both columns;
  2. **Sub-Dimension / Scenario Breakdown Table (348 tables)** — e.g., warm-vs-cold tables, varying prediction-horizon tables, varying attribute-cardinality tables;
  3. **Dataset Statistics Table (308 tables)** — **virtually mandatory in every regular TKDE paper!** (node count, edge count, user/item count, interaction count, density/sparsity, feature dimensionality, classes/time span);
  4. **Ablation Study Table (140 tables)** — component-removal (`w/o M1`, `w/o M2`) or progressive-addition matrix;
  5. **Complexity & Runtime Efficiency Comparison Table (97 tables)** — theoretical Big-O complexity + empirical training time / inference latency / VRAM usage;
  6. **Notation Summary & Experimental Hyperparameter Table (90 tables)** — `Table I` notation table, dramatically elevating mathematical readability!

### 2. Five Formatting Iron Rules for TKDE Tables (Calibrated Directly to Corpus Rates)
1. **Bold Best + Underline Runner-Up (`52.7%` usage)**: The most universal and reviewer-friendly visual convention in data mining, recommendation, and graph learning; add at the end of the caption: `Best results are in bold and second-best are underlined.`
2. **Explicitly Mark Metric Direction `↑` / `↓` (`20.5%` usage)**: Such as `Recall@20 ↑`, `NDCG@20 ↑`, `MAE ↓`, `RMSE ↓`, `Latency (ms) ↓`.
3. **Strongly Recommend Adding a `% Improv.` (Relative Gain Over Runner-Up) Bottom Row + Significance Asterisk `*` (`17.7%` usage)**: In recommendation/time-series/graph tasks, dedicating a bottom row to relative gain over the strongest baseline (e.g., `+4.82%`) plus `*` (footnote: `* indicates statistically significant improvement over the best baseline at p < 0.05 via paired t-test`) makes your argument immediately persuasive!
4. **Strict Three-Line Tables (Booktabs)**: Keep only `\toprule`, `\midrule` under headers (plus thin group dividers), and `\bottomrule`—**never use vertical rules!** Place captions **above** the table, numbered with Roman numerals (`TABLE I`, `TABLE II`) in small caps (handled automatically by the IEEE template).
5. **Never "Read Numbers Aloud" in Results Discussion**: Immediately after each table or figure, analyze it using the four-step structure: **"Core finding claim → Exact gain numbers anchored → Data/structural mechanism attribution (why it wins) → Cross-reference to baseline failure or ablation."**

---

## Part 5: Empirical Standards for Discussion, Conclusion, and References

### 1. Discussion (and Limitations)
- **Standalone Section Rate**: **18.8%** (28/149 papers) include a standalone `Discussion` section; the remaining ~80% weave deep mechanistic insights and limitations into the end of `Experiments` or `Conclusion`.
- **What Makes Reviewers Sense Master-Level Maturity?**
  1. **Boundary Conditions of Your Method (Limitations)**: Never whitewash! Candidly note boundaries under extreme conditions (e.g., ultra-sparse cold start, memory overhead for real-time updates on massive dynamic graphs, LLM API latency, directions for relaxing specific assumptions);
  2. **Cross-Domain Generalizability / Industrial Deployment Implications**: Explain how the method plugs into industrial pipelines or transfers to related data structures.

### 2. Conclusion
- **Exact Volume (n = 144)**: Median **163.5 words** (Mean 210.9 words, **Golden Zone 128–218 words**, P10–P90: 107–308 words); Median **7.0 sentences** (Q1–Q3: **6–10 sentences**).
- **Key Content Composition**: **42.4%** propose concrete, actionable `Future Work`, and **20.8%** candidly mention `Limitations`.
- **Strict Red Line**: **Never copy-paste a lightly reworded Abstract as your Conclusion!** The Abstract uses present tense to "pitch your work," whereas the Conclusion uses past tense to concisely recap "what scientific problem we solved and what core mechanistic insights were validated," followed by 2 sentences outlining **technically substantive future extensions** (just as `MAGNN` precisely lists dynamic adjacency regularization, NAS architecture search, and graph-matching AGL as three concrete extensions in its Conclusion).

### 3. References (Volume, Recency, and Golden Venue Ratio Across Top Conferences & Journals)

| Reference Empirical Metric | Valid Sample `n` | Median | Mean | Golden Zone (Q1–Q3) | Normal Range (P10–P90) | Calibration Advice |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total References** | 210 | **59.5** | 81.4 | **48.2–75.0** | 41.9–168.7 | Regular 14-page papers target **50–75 references** (mean is pulled up by surveys with 150–268 references!) |
| **Share From Last 3 Years** | 217 | **39.7%** | 39.4% | **25.5%–52.1%** | 12.7%–65.6% | **Iron Rule: keep references from the last 3 years at ≥38%–45%** to prove frontier awareness! |
| **Share From Last 5 Years** | 220 | **61.8%** | 59.2% | **45.9%–73.3%** | 29.6%–84.2% | **Iron Rule: keep references from the last 5 years at ≥60%**, while preserving 15%–20% foundational classics |

#### Golden "Top-Conference + Host-Journal" Reference Mix Valued by TKDE Reviewers
- **CCF-A Data Mining / Database / IR Core Venues (45%–55%)**: **KDD, VLDB (PVLDB), SIGMOD, WWW (TheWebConf), ICDE, SIGIR, WSDM, CIKM**;
- **Top General AI / Machine Learning Venues (20%–30%)**: **NeurIPS, ICML, ICLR, AAAI, IJCAI, ACL/EMNLP** (especially in GNN, time series, and LLM-for-Data tracks);
- **Directly Relevant IEEE TKDE Papers (Strongly Recommend 12%–20%, i.e., 8–15 papers!)**: Not only demonstrates deep engagement with the TKDE community and recent journal threads, but also helps the AE quickly match expert reviewers from among the TKDE authors you cite!
- **Zero-Defect IEEE Reference Formatting Check**: Number strictly in order of first citation `[1]`, `[2]`; format multi-citations as `[1], [2], [3]` or `[1]–[5]` (IEEE standard); **never use `[12]` directly as the grammatical subject of an English sentence** (write `Zhang et al. [12] proposed...`, not `[12] proposed...`); verify every paper that was once an arXiv preprint and replace it with its official KDD/VLDB/NeurIPS/TKDE volume, issue, and page numbers!
