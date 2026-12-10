# IEEE TSP Journal Panorama & Empirical Overview of 220 Full-Text Papers

> **Corpus Source & Transparency Statement**: All conclusions in this folder are based on **220 full-text PDFs from *IEEE Transactions on Signal Processing* (IEEE TSP)** actually ingested and verified in `papers/` *(omitted in the public release)* (comprising **19 officially typeset IEEE Xplore regular-issue PDFs** verified by sampling + **201 published TSP full-text PDFs** retrieved and verified via OpenAlex/arXiv and open repositories). Of these, **recent papers from 2024–2026 account for 96.8% (213/220 papers)** (82 from 2026, 103 from 2025, 28 from 2024, plus 5 from 2023 and 2 highly cited milestone classics from 2011/2020 such as WMMSE and PDD). All raw per-paper data and statistical JSON/CSV files are stored in `corpus_stats/` (in the mirrored directory `docs/zh/venues/ieee_transactions/flagship_9_deep_dive/01_IEEE_TSP/corpus_stats/`) for verification at any time.

---

## 1. First Impression for Outsiders: What Kind of Top Journal Is IEEE TSP?

*IEEE Transactions on Signal Processing* (**IEEE TSP**, the flagship journal of the IEEE Signal Processing Society, widely recognized as the "crown of mathematics and theory" in signal processing) is dedicated to publishing foundational theory and core algorithmic research in **signal modeling, statistical estimation and detection, array and radar/ISAC sensing, convex/nonconvex and distributed optimization, graph signal processing, tensor decomposition, and theoretically interpretable machine learning**.

To summarize the core taste of IEEE TSP reviewers in a single sentence for a complete outsider:

> **IEEE TSP never buys into engineering papers that "slap together a black-box neural network on a whim, run it on a few datasets for a 1-point gain, and call it a day"; what TSP reviewers value is a "clear mathematical observation/signal model + rigorous fundamental performance limits or identifiability analysis (CRB / closed-form solutions / identifiability) + efficient algorithms with provable convergence and complexity (Theorem + Proof + Algorithm) + tight Monte Carlo simulations approaching theoretical lower bounds and real-world validation."**

Three numbers intuitively illustrate the **fundamental stylistic difference** between IEEE TSP and vision/AI engineering flagship venues (such as TGRS or CVPR):
1. **Extremely high equation density**: Across the 220 TSP papers, the median number of numbered equations reaches **55.0** (mean 55.4)—nearly 3–4× that of engineering vision journals.
2. **Theorems/lemmas are virtually an entry ticket**: As many as **85.9% (189/220 papers)** of TSP papers contain formal `Theorem / Lemma / Proposition / Corollary` environments, with a median of **6.0** statements, and **73.2%** include complete mathematical proofs (in the main text or appendix) alongside `Algorithm` pseudocode.
3. **Curve- and bound-heavy, light on large stacked tables**: TSP papers feature a median of **8.0 figures** (predominantly log-scale MSE/NMSE/CRB vs. SNR curves, convergence curves, and phase-transition/tradeoff plots), whereas the median number of tables is only **2.0** (indeed, **30.9%** of TSP papers have **0 tables** across the entire manuscript!). Conventional neural-network ablation studies appear in only **5.0%**, whereas Monte Carlo / CRB numerical simulations reach **65.5%**!

---

## 2. Deep Reading Findings: Three Core Academic Subcultures Within IEEE TSP

The most common mistake beginners make when writing for TSP is forcing a distributed optimization template onto a radar sensing paper, or submitting a black-box deep learning paper straight to TSP. After close reading of 220 recent full texts, we find **three distinct yet interconnected sub-schools** inside IEEE TSP. Before drafting, be sure to anchor which one you belong to:

| Comparison Dimension | School A: Statistical Estimation / Array Radar / ISAC / MIMO / Physical-Layer Sensing (Largest Share, ~45%–50%) | School B: Convex & Nonconvex Optimization / Distributed & Federated / Graph Signal Processing (GSP) / Tensors (~35%–40%) | School C: Deep Unrolling / Physics-Guided / Interpretable Learning Signal Processing (Rapidly Growing, ~10%–15%) |
| :--- | :--- | :--- | :--- |
| **Typical Topics** | MIMO radar & near-field localization, integrated sensing and communication (ISAC), DOA estimation, reconfigurable intelligent surfaces (RIS/BD-RIS), movable antennas (MA), beamforming/precoding, multi-target tracking (RFS/SLAM) | Graph signal processing (GSP) & graph learning, nonconvex nonsmooth optimization (PDD/ADMM/MM), decentralized/federated optimization, differentially private optimization, tensor decomposition, sparse compressed sensing, stochastic gradient & min-max optimization | Algorithm unrolling, model-driven Bayesian/Kalman neural networks (DANSE / Bayesian KalmanNet), distributionally robust graph learning unrolling, variance-bounded reinforcement learning (QuantFactor REINFORCE) |
| **Core Hard Currency** | **Exact physical observation models** (spherical wavefronts, ambiguity functions, array manifolds) + **closed-form/asymptotic scaling laws of the Cramér–Rao bound (CRB/CRLB)** + low-complexity high-efficiency estimators/beamforming algorithms | **Mathematical structural insights** (low-dimensional subspaces, smoothness, uniqueness/identifiability) + **global/stationary-point convergence rate proofs** (e.g., $O(1/\sqrt{T})$, linear convergence) + communication/computational complexity bounds | **Never pure black-box!** Neural networks must be **embedded into a mathematical inference framework** (e.g., unrolling ADMM iterations, learning priors via RNNs while deriving **closed-form posteriors**, proving generalization bounds / variance bounds / OOS risk bounds) |
| **Typical Section II Title** | `II. SYSTEM MODEL` / `II. SIGNAL MODEL AND PROBLEM FORMULATION` | `II. PRELIMINARIES` / `II. PROBLEM FORMULATION` / `II. GSP BACKGROUND` | `II. SYSTEM MODEL AND PRELIMINARIES` / `II. PROBLEM FORMULATION` (a minority use `II. RELATED WORK`) |
| **Standard Experimental Validation** | **Monte Carlo simulations + tight alignment curves against theoretical CRB lower bounds** + sweeps over SNR / number of antennas / snapshots / range + partial hardware radar/array testbed experiments | **Convergence curves** on synthetic graphs / standard optimization problems (iteration count vs. gradient norm / objective value) + complexity & communication overhead comparisons + real-world datasets (MNIST/CIFAR-10/social or sensor graphs/real financial or image data) | Comparisons against classical model-driven baselines (KF/EKF/UKF/ADMM/WMMSE) + mismatch / model-free / distribution-shift robustness tests + runtime comparisons + real or benchmark datasets |
| **Representative Published Examples** | `TSP_027` (MA-ISAC 4.77 dB CRB upper bound), `TSP_207` (near-field 3D spherical-wave CRB), `TSP_198` (random ISAC signal ELMMSE), `TSP_001` (universal low-dimensional subspace in beamforming) | `TSP_006` (PDD nonconvex nonsmooth optimization), `TSP_007` (smooth graph signal separation uniqueness & closed-form error), `TSP_010` (distributed min-max diffusion optimization), `TSP_203` (quantized decentralized federated learning) | `TSP_019` (Wasserstein distributionally robust graph learning + algorithm unrolling), `TSP_201` (DANSE unsupervised closed-form posterior state estimation), `TSP_026` (variance-bounded REINFORCE) |

---

## 3. Master Quantitative Benchmark Table Across 220 IEEE TSP Full Texts (For Direct Calibration)

All numbers below come from automated precision parsing of the **220 real full-text papers** in this directory (`P10–P90` denotes the typical range covering 80% of papers; `Q1–Q3` denotes the core "golden comfort zone"):

| Paper Element | Effective Sample `n` | Median | Mean | Golden Zone (Q1–Q3) | Typical Range (P10–P90) | Key Empirical Law (Unique TSP DNA) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Full-Text Page Count** (two-column / preprint) | 220 | **15.0 pages** | 17.1 pages | **13–17 pages** | 13–26 pages | TSP grants ample space for complete mathematical derivations, theorem proofs (including Appendices), and multidimensional simulations |
| **Full-Text Word Count** | 220 | **10,929 words** | 11,439 words | **9,692–12,555 words** | 8,556–14,264 words | ~10,000–12,500 words is the standard TSP regular-paper volume (substantially more mathematical derivation and proof text than typical vision flagships) |
| **Title Word Count** | 220 | **10.0 words** | 9.8 words | **8–12 words** | 6–14 words | Highly restrained and concise! Only **27.3%** use a colon; **40.5%** use a straightforward `Method for Task/Domain` phrasing |
| **Abstract Word Count** | 219 | **197.0 words** | 198.8 words | **169–228 words** | 145–256 words | Bullseye **180–225 words**; only **1.8%** pack in engineering percentage gains, and only **2.7%** place code links in the abstract |
| **Abstract Sentence Count** | 219 | **8.0 sentences** | 8.1 sentences | **7–9 sentences** | 6–11 sentences | Tightly distilled **7–9 sentences**, with S3–S7 almost entirely devoted to mathematical mechanisms, theoretical bounds, and algorithm design |
| **Keywords Count (Index Terms)** | 180 | **5.0 terms** | 4.7 terms | **4–5 terms** | 3–6 terms | Anchors signal processing theoretical tools and scenarios; recommended to follow official IEEE guidelines with A–Z alphabetical ordering |
| **Top-Level Sections** | 210 | **7.0 sections** | 6.8 sections | **6–8 sections** | 5–8 sections | **Core finding: only 9.0% have a standalone Related Work! 91.0% merge literature review into the Introduction**, with Section II going straight into `System Model / Preliminaries / Problem Formulation` (51.0%) or core methods (40.0%) |
| **Introduction Word Count** | 220 | **1,499 words** | 1,519 words | **1,233–1,774 words** | 978–1,968 words | Because it integrates literature review and a notation paragraph, TSP Introductions typically span **1,250–1,800 words**; **47.7%** use explicit bullet/numbered contributions (**3–4 items account for 71.4%**), and **26.8%** include an organization roadmap |
| **Numbered Equations** | 220 | **55.0 equations** | 55.4 equations | **39–70 equations** | 26–95 equations | **TSP's #1 signature trait**: every derivation step is justified, forming an airtight logical chain of equations |
| **Theorem / Lemma / Prop.** | 220 | **85.9% contain theorems** | Median **6.0** when present | **3–9 items** (`n=189`) | 2–11 items | **Nearly 90% of TSP papers contain formal mathematical theorems/lemmas/propositions**, the hardest theoretical anchor for passing review |
| **Proof Coverage** | 220 | — | **73.2%** | — | — | Short proofs appear in the main text; long proofs are gracefully moved to `Appendix A / B` at the end so main-text flow is never disrupted |
| **Algorithm Pseudocode Coverage** | 220 | — | **73.2%** | — | — | Whenever an iterative/optimization/estimation algorithm is proposed, 1–3 formal `Algorithm` pseudocode blocks are almost mandatory |
| **Complexity Analysis Coverage** | 220 | — | **72.7%** | — | — | Standard inclusion of exact Big-$O(\cdot)$ per-step floating-point operations (Flops) or communication overhead derivations |
| **Figure Count** | 218 | **8.0 figures** | 8.1 figures | **6–10 figures** | 4–13 figures | **45.9%** contain multi-panel subfigures; median caption length **34.5 words**; dominated by system model diagrams + performance/CRB/convergence/parameter-tradeoff curves |
| **Table Count** | 152 (68 have 0) | **2.0 tables** (when present) | 2.5 tables | **1–3 tables** | 1–6 tables | **Figure-heavy, table-light**: tables are primarily used for **method-property/convergence-rate comparisons, notation/simulation parameter summaries, complexity comparisons**, and compact numerical tables |
| **Monte Carlo / CRB Simulation Rate** | 220 | — | **65.5%** | — | — | Real-world measurements / hardware testbeds account for **33.2%**; multi-seed `mean ± std` accounts for **20.0%**; conventional DL ablations account for only **5.0%** |
| **Open-Source Code Rate (Full Text)** | 220 | — | **29.5%** | — | — | Rising sharply in recent years (especially in School C and graph learning / optimization), mostly placed in an Introduction footnote or the first paragraph of the simulation section |
| **Standalone Discussion Section Rate** | 220 | — | **7.1%** | — | — | TSP prefers placing deep physical interpretations inside **`Remark 1 / Remark 2`** in methodology sections and mechanism analyses in the simulation section |
| **Conclusion Word Count** | 204 | **175.5 words** | 217.0 words | **130–245 words** | 93–355 words | Median **8.0 sentences**; **24.0%** mention Future Work and **10.8%** mention Limitations |
| **Total References** | 215 | **49.0 refs** | 51.9 refs | **40–59 refs** | 33–68 refs | **Last-3-year refs median 28.0%, last-5-year refs 44.2%**—emphasizing a golden balance between "classical mathematical cornerstones + TSP frontiers from the past 3–5 years" |

---

## 4. High-Frequency Research Hotspots in 220 TSP Papers (2024–2026 Bellwether)

Topic classification across the corpus (Top 14 topics) reveals the most active publishing tracks in IEEE TSP in recent years:
1. **Radar Systems, Integrated Sensing and Communication (ISAC) & Array Signal Processing** (Radar Systems & SP: 29 papers + DOA Estimation: 9 + MIMO-OFDM: 9 + mmWave: 3)
2. **Multi-Target Tracking, Sensor Networks & Data Fusion** (Target Tracking & Data Fusion: 18 papers + Distributed Sensor Networks: 5)
3. **Distributed/Federated Learning, Privacy Preservation & Stochastic Optimization** (Privacy-Preserving: 15 papers + Stochastic Gradient: 5 + Multi-Agent Distributed Control: 5 + Bandit: 5)
4. **Sparse Recovery, Compressed Sensing & Tensor Decomposition** (Sparse & CS: 13 papers + Tensor Decomposition: 7)
5. **Massive MIMO / Cell-Free / RIS / BD-RIS / Movable Antenna Optimization** (Advanced MIMO: 12 papers + RIS & NOMA: 8)
6. **Graph Signal Processing (GSP), Graph Learning, Graph Neural Networks & Topological Data Analysis** (Graph Neural Networks: 9 papers + Topological/Geometric Data Analysis: 4 + Mathematical Transforms: 4)

---

## 5. Complete Learning & Revision Roadmap for This Folder

Please read and use the materials in this folder in the following order (if you are completely new to academic paper writing, we recommend reading the zero-basis primer in the parent directory first):

1. **Start with Problem Formulation & Modeling (the centerpiece of the entire manual, longest chapter)**: [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
   - Thoroughly dismantles 4 "pseudo-TSP problem" traps, details TSP's signature five-step chain ("observation model → theoretical limit → core gap → exact formulation → provable guarantees"), dissects 7 high-hit entry paradigms using 10+ real 2024–2026 flagship papers, and provides a 5-step beginner workshop plus a 4D "Problem–Theorem–Algorithm–Simulation" locking table.
2. **Next, Craft the Front Matter, Skeleton & Long Introduction**: [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
   - Concise title naming rules, sentence-by-sentence S1→S8 abstract breakdown with full-text published dissection, 4-layer keyword selection, focusing on **the 91% merged-Related-Work long Introduction**, the **`Notation` paragraph**, and high-scoring `Contributions` templates.
3. **Then, Execute Hardcore Derivations, Simulation Figures & Published Vector Color Palettes**: [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
   - Teaches how to orchestrate 55 equations and 6 theorems without drowning the reader (`Assumptions → Formulation → Algorithm → Theorem/Remark → Appendix`), Monte Carlo and CRB experiment design, **exact HEX color palettes extracted from 62 published vector PDFs (curve strokes vs. diagram fills) with a ready-to-run Matplotlib script**, TSP's compact table standards, conclusions, and classic-vs-frontier citation ratios.
4. **Finally, Fill-in-the-Blank Drafting & Pre-Submission Red-Line Self-Audit**: [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
   - A complete verbatim fill-in-the-blank English template from Title to Appendix (with full role annotations, Assumption/Theorem/Proof/Algorithm skeletons, parameter/complexity table skeletons, figure captions, and 4-step discussion templates) + **a 30-item reviewer-perspective pre-submission checklist for TSP**.
5. **Verify Underlying Raw Data & Full-Text Corpus Anytime**:
   - `papers/` *(omitted in the public release)*: 220 verified IEEE TSP full-text PDFs;
   - `corpus_stats/corpus_manifest.csv` *(in `docs/zh/venues/ieee_transactions/flagship_9_deep_dive/01_IEEE_TSP/corpus_stats/`)*: complete bibliographic metadata manifest of all 220 papers;
   - `corpus_stats/per_paper_metrics.csv`: per-paper breakdown of structure, equations, theorems, figures, tables, and citation metrics;
   - `corpus_stats/corpus_summary.json`: all aggregated statistical indicators and raw vector HEX palette JSON.
