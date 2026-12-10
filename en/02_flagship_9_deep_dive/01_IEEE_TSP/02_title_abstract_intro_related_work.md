# Verbatim-Level Manual for IEEE TSP Titles, Abstracts, Index Terms, Introductions, and Related Work

> **Data Basis**: All quantitative metrics in this manual are derived from per-paper parsing statistics of **220 verified *IEEE Transactions on Signal Processing* (IEEE TSP) full-text papers (96.8% published in 2024–2026)** in `01_IEEE_TSP/papers/` *(omitted in the public release)*, combined with verbatim close reading of 19 official published PDFs and 18 cross-domain benchmark exemplars.

---

## Part 1: Title — A Restrained, Minimalist "Mathematical Calling Card"

In stark contrast to computer vision or remote-sensing AI journals that favor "flashy model acronyms + colons," IEEE TSP titles prioritize **precision, restraint, and academic gravitas**—at a single glance, a reviewer should immediately recognize your **core theoretical tool / algorithmic paradigm** and **exact signal processing problem**.

### 1. Exact Word-Count Statistics (`n = 220`)

| Statistic | Min | P10 | Q1 | **Median (Bullseye)** | Mean | Q3 | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 3 words | 6 words | **8 words** | **10.0 words** | 9.8 words | **12 words** | 14 words | 17 words |

- **Golden Iron Law**: Keep your title strictly within **8–12 English words** (80% of papers fall between 6 and 14 words, with a maximum of only 17—**never write a verbose sentence-like title exceeding 15 words!**).
- **Colon Usage Rate**: Only **27.3% (60/220 papers)** of TSP papers include a colon `:` (far lower than the 55%+ in vision/remote-sensing flagships). In TSP, **do not force an awkward invented acronym just to attach a colon**—stating the problem and theoretical tool directly projects far greater top-tier confidence!

### 2. "6 Major Naming Paradigms" Distilled from 220 Papers (With Published Examples)

| Rank | Naming Structure Paradigm | Count & Share | Structural Formula | Verbatim Published Examples (From Our 220-Paper Corpus) | Best-Fit School |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Method / Framework + `for` + Task / System** | **89 papers (40.5%)** | `[Core Algorithm / Theoretical Framework] for [Specific Signal Processing Task / System]` | • `Flexible WMMSE Beamforming for MU-MIMO Movable Antenna Communications` (8 words)<br>• `Communication-Efficient Decentralized Linear Precoding for Massive MU-MIMO Systems` (8 words)<br>• `A New Approach for Graph Signal Separation Based on Smoothness` (10 words)<br>• `Diffusion Stochastic Optimization for Min-Max Problems` (6 words) | **Absolute #1 choice across all schools!** Steady, classic, zero risk |
| **2** | **Two-Part Colon Structure (Topic + Theory/Method Dimension)** | **38 papers (17.3%)** | `[Physical Phenomenon / Theoretical Structure / Task]: [Theoretical Analysis, Framework, or Dual Core]` | • `A Universal Low-Dimensional Subspace Structure in Beamforming Design: Theory and Applications` (11 words)<br>• `Near-Field 3D Localization via MIMO Radar: Cramér–Rao Bound Analysis and Estimator Design` (13 words)<br>• `Distributed Graph Learning From Smooth Data: A Bayesian Framework` (9 words)<br>• `Combating Interference for Over-the-Air Federated Learning: A Statistical Approach via RIS` (11 words) | **Superb for Theory + Algorithm dual-core papers!** Especially "CRB Analysis + Estimator Design" or "Theory + Applications" |
| **3** | **Task + `via / with / using` + Core Mechanism** | **33 papers (15.0%)** | `[Target Signal Processing Task] via/with/using [Mathematical Mechanism / Theoretical Guarantee]` | • `Wasserstein Distributionally Robust Graph Learning via Algorithm Unrolling` (8 words)<br>• `Differentially Private Distributed Optimization Over Time-Varying Unbalanced Networks With Linear Convergence Rates` (12 words)<br>• `Manifold Graph Signal Restoration Using Gradient Graph Laplacian Regularizer` (9 words)<br>• `Batch SLAM With PMBM Data Association Sampling and Graph-Based Optimization` (10 words) | Strongly recommended when your **mathematical mechanism or convergence rate result (e.g., Linear Convergence Rates) is the brightest highlight** |
| **4** | **Ultra-Concise Direct Compound Noun Phrase** | **32 papers (14.5%)** | `[Qualifying Modifiers + Core Concept / Task Noun]` | • `Massive Synchrony in Distributed Antenna Systems` (6 words)<br>• `Learning Graph ARMA Processes From Time-Vertex Spectra` (7 words)<br>• `Distributionally Robust Receive Combining` (4 words)<br>• `Direct Multipath-Based SLAM` (3 words) | Favored by senior theorists or highly distilled original concepts; sparing of words, commanding presence |
| **5** | **Acronym / Dedicated Method Name + Colon + Subtitle** | **22 papers (10.0%)** | `[MethodName]: [Core Function or Theoretical Guarantee]` | • `DANSE: Data-Driven Non-Linear State Estimation of Model-Free Process in Unsupervised Learning Setup` (12 words)<br>• `Bayesian KalmanNet: Quantifying Uncertainty in Deep Learning Augmented Kalman Filter` (10 words)<br>• `QuantFactor REINFORCE: Mining Steady Formulaic Alpha Factors With Variance-Bounded REINFORCE` (10 words)<br>• `Polynomial Graphical Lasso: Learning Edges From Gaussian Graph-Stationary Signals` (9 words) | Common in **School C (model-driven deep learning / unrolling / statistical learning)**; convenient for peer citation |
| **6** | **Thesis / Question / Forward-Looking Title** | **6 papers (2.7%)** | `[Crisp Scientific Claim]` or `[Sharp Theoretical Question?]` | • `Random ISAC Signals Deserve Dedicated Precoding` (6 words)<br>• `Rethinking WMMSE: Can Its Complexity Scale Linearly With the Number of BS Antennas?` (13 words)<br>• `How Does CP Length Affect the Sensing Range for OFDM-ISAC?` (10 words) | Extraordinarily eye-catching when you have a **counter-intuitive theorem or a hardcore breakthrough rethinking a classic algorithm**! |

### 3. IEEE TSP Title Formatting & Pitfall Rules
1. **Title Case Rules**: Capitalize all content words and prepositions/conjunctions of $\ge 4$ letters (`With`, `From`, `Over`, `Using`, `Based`); lowercase articles and short prepositions (`a, an, the, of, in, on, for, to, via, and`); **always capitalize the first word after a colon**.
2. **Avoid Cheap Adjectives**: Avoid hollow phrases like `Novel and Effective`, `Improved`, or `High-Performance`. If you write `Optimal`, `Low-Complexity`, `Linear Convergence`, or `Variance-Bounded`, **the main text MUST contain a corresponding rigorous theorem proof!** (TSP reviewers are ruthlessly literal: if the title claims `Optimal` while the main text only finds a local stationary point, you will be hammered!)
3. **Avoid Obscure Abbreviations**: Only universally recognized community acronyms (`MIMO`, `OFDM`, `ISAC`, `RIS`, `WMMSE`, `SLAM`, `DOA`, `CRB`) may appear directly in the title; spell everything else out in full, and omit any trailing period `.`.

---

## Part 2: Abstract — Sentence-by-Sentence Functional Map & Full-Text Published Dissection

In IEEE TSP, the Abstract is a **rigorous ~195-word mathematical and algorithmic briefing**. Official IEEE policy mandates: a single paragraph, no reference citations `[1]`, avoid complex standalone displayed equations, and define every acronym on first occurrence (even if it appeared in the title!).

### 1. Exact Quantitative Profile of 219 TSP Abstracts

| Statistic | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation (Stark Contrast to Vision/AI Flagships!) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 145 words | **169 words** | **197.0 words** | 198.8 words | **228 words** | 256 words | **Bullseye: 180–225 words** (compact and potent; every sentence is packed with information density) |
| **Total Sentences** | 6 sent. | **7 sent.** | **8.0 sent.** | 8.1 sent. | **9 sent.** | 11 sent. | **Bullseye: 7–9 sentences**, roughly 22–26 words per sentence |
| **Share Containing Engineering Percentages** | — | — | **Only 1.8%** | — | — | — | **Signature trait!** TSP abstracts rarely boast "accuracy improves by 1.23%"; instead they foreground **theoretical results** (e.g., "prove a low-dimensional subspace structure," "derive a closed-form CRB and 4.77 dB theoretical upper bound," "achieve $O(1/\sqrt{T})$ convergence rate")! |
| **Share With Code URL in Abstract** | — | — | **Only 2.7%** | — | — | — | TSP places open-source links in an Introduction footnote or the opening of the simulation section, reserving the final abstract sentence for numerical validation and core conclusions |

### 2. Sentence-by-Sentence Anatomy: The "8-Sentence Golden Architecture" of TSP Abstracts (From 219 Positional Annotations)

Analyzing the sentence-by-sentence role distribution from `S1` to `S_last` across 219 TSP abstracts reveals that TSP abstracts **pivot into hardcore technical and theoretical results remarkably fast** (from S3 to the penultimate sentence, **59%–69% of sentences focus entirely on mathematical models, theorem conclusions, and algorithmic mechanisms**!):

| Position | Sole Purpose of This Sentence | Empirical Share Across 219 Papers | High-Frequency Standard Sentence Openers (Extracted Directly From 220 Papers) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor the signal processing task / system background and core goal** | **67.1% (147/219)** state domain background & task importance; 15.5% state paradigm; 11.0% jump straight into the problem | • `[Task/System] plays a crucial role in [Domain], where ...`<br>• `This paper addresses/investigates/considers the problem of [Exact Problem] in [System].` (TSP loves opening straight to the point!) |
| **S2** | **State existing paradigm and rapidly expose the mathematical/physical pain point** | **53.0% (116/219)** establish existing context/setting; **21.9% (48/219)** pivot sharply to the core pain point (S2–S3 is the gap-explosion zone) | • `However, existing methods often face/suffer from [High Complexity / Unbounded Error / Idealized Assumption].`<br>• `However, [Physical Reality, e.g., random signaling / spherical wavefront] introduces [Mathematical Difficulty], which impairs ...` |
| **S3** | **Formally introduce this paper's theoretical framework / mathematical formulation** | **25.6%** state core objective (S3–S4 total **52%+** formally setting the target); **58.9%** already enter mechanism derivation | • `In this paper, we ...` (#1 most frequent opener across the entire corpus, 45 times!) / `In this work, we ...` (17 times)<br>• `To address these challenges/issues, we formulate/analyze [General Optimization / Estimation Problem] ...` |
| **S4** | **Showcase the crown-jewel "theoretical breakthrough / fundamental limit / structural theorem"** | **62.6% (137/219)** present theoretical results or mathematical mechanisms | • `We prove that [any stationary point / the optimal estimator] exhibits [Exact Structural Property / Closed-Form Expression].`<br>• `First, we derive the [FIM / CRB / analytical MSE / convergence rate] and analyze its asymptotic scaling with respect to [Parameters].` |
| **S5** | **Present Core Algorithm 1 built upon that theoretical structure** | **68.5% (150/219)** form the backbone of technical mechanisms / algorithmic derivations | • `Building upon / Leveraging this [structure/property], we propose a [low-complexity / provably convergent] algorithm based on [MM / ADMM / PDD / AO] ...`<br>• `Specifically, we reformulate the subproblems into [Tractable Form] and develop [Algorithm 1] ...` |
| **S6** | **Present Algorithm 2 / distributed or low-complexity extension / convergence & complexity guarantees** | **60.7% (133/219)** deepen algorithmic extensions and theoretical guarantees | • `Furthermore, we extend/decentralize the algorithm to [General / Distributed / NLoS Scenario], guaranteeing [convergence to stationary points / O(·) complexity / low interaction cost].`<br>• `Theoretically, we show that the proposed algorithm achieves [convergence rate / unbiasedness / bounded variance] without requiring [restrictive old assumption].` |
| **S7 (Penultimate)** | **Reveal broader universality / core theoretical tradeoff insights** | **64.4% (141/219)** consolidate core theoretical mechanisms or general applicability in the penultimate sentence | • `Notably, the proposed [structure/framework] is broadly applicable to [ISAC / IRS / general settings].`<br>• `Our analytical findings reveal fundamental tradeoffs between [Metric A] and [Metric B].` |
| **S8 (Final)** | **Dual confirmation of theory and algorithm via numerical simulations / real experiments** | **44.3% (97/219)** report simulation/experimental validation; **40.6% (89/219)** close directly on core theoretical/methodological conclusions | • `Extensive numerical/simulation results demonstrate that [the proposed algorithm] approaches the [CRB / theoretical bound] and significantly outperforms [existing benchmarks].`<br>• `Numerical experiments validate our theoretical analyses and confirm the efficacy/versatility of the proposed approach.` |

### 3. Verbatim Sentence-by-Sentence Dissection of a Published Paper: `TSP_001` (Official IEEE TSP 2025 Regular Paper, 189 Words, 8 Sentences, Textbook Benchmark!)

> **Title**: *A Universal Low-Dimensional Subspace Structure in Beamforming Design: Theory and Applications*
>
> - **[S1 Domain Background & Core Task]** *Beamforming design plays a crucial role in multiantenna systems, with numerous methods proposed to optimize key performance metrics such as spectral efficiency and power consumption.* (1 sentence pinning down the domain with zero fluff.)
> - **[S2 Sharp Exposure of Two Hard Pain Points]** *However, these methods often face two major challenges: high computational complexity and excessive communication overhead in distributed implementations.* (Two clear parallel pain points; the entire rest of the paper revolves strictly around these two!)
> - **[S3 Unified Mathematical Problem Framework]** *This paper addresses these challenges by analyzing a general beamforming optimization framework—referred to as the standard-form beamforming problem—which encompasses various beamforming design tasks.* (Not solving a narrow special case, but abstracting a "standard-form general framework"—instantly elevating the paper's stature!)
> - **[S4 Crown-Jewel Core Theorem]** *We prove that any positive stationary point of this problem exhibits a low-dimensional subspace (LDS) structure, enabling the development of low-complexity and communication-efficient beamforming algorithms.* (The strong verb **`We prove that`** immediately unveils TSP's highest-value theoretical core!)
> - **[S5 Concrete Algorithm + Convergence Guarantee]** *As an illustrative example, we leverage the LDS structure to propose a computationally efficient beamforming algorithm for weighted sum rate maximization in coordinated multi-cell systems, with provable convergence to stationary points.* (Answers Pain Point 1: low complexity + provable convergence!)
> - **[S6 Distributed Extension + Antenna-Independent Interaction Cost]** *Furthermore, we decentralize the algorithm for distributed coordinated beamforming, ensuring low interaction costs independent of the number of base station antennas.* (Answers Pain Point 2: distributed low interaction!)
> - **[S7 Elevating Universal Scope]** *Notably, the proposed LDS structure is broadly applicable to a wide range of beamforming problems, including integrated sensing and communication (ISAC), intelligent reflecting surfaces (IRS), and beyond.* (Highlights theoretical universality, dramatically boosting academic value!)
> - **[S8 Clean Dual-Validation Closing]** *Extensive numerical simulations validate the effectiveness and versatility of our approach, particularly the general applicability of the LDS structure.* (Crisp closing echoing S4 and S7, zero wasted words!)

---

## Part 3: Index Terms — 4-Layer Selection Method & Ordering Rules

### 1. Exact Statistics (`n = 180`)
- **Count Distribution**: Median **5.0 terms**, mean **4.7 terms**, golden zone **4–5 terms** (P10–P90: 3–6 terms).
- **Empirical Reality on Alphabetical Ordering**: Empirical checks show alphabetical ordering in **19.1%** of arXiv preprints in our corpus and **5.9%** of published regular-issue samples (indicating some TSP authors and copyeditors do not strictly enforce re-sorting the way TGRS does); **however, official IEEE Author Guidelines still explicitly recommend A–Z alphabetical ordering** (capitalize only the first letter of the first term, lowercase the rest except proper nouns and acronyms, comma-separated, ending with a period `.`). Thus **the cleanest, zero-flaw practice remains strict A–Z ordering**!
  - Example: `Index Terms—Beamforming design, Cramér–Rao bound (CRB), integrated sensing and communication (ISAC), movable antenna (MA), nonconvex optimization.`

### 2. The "4-Layer Golden Selection Method" for Outsiders (Choosing 4–5 Terms That Match Exact Reviewers)
1. **Layer 1: Broad Discipline / System Domain (1 term)** — anchors the TSP Associate Editor (AE) assignment track (e.g., `graph signal processing`, `integrated sensing and communication (ISAC)`, `massive MIMO`, `federated learning`, `MIMO radar`).
2. **Layer 2: Core Signal Processing Task (1 term)** — pinpoints the exact problem class (e.g., `channel estimation`, `beamforming design`, `direction-of-arrival estimation`, `near-field localization`, `graph learning`, `multi-object tracking`).
3. **Layer 3: Core Mathematical Tool / Theoretical Benchmark (1–2 terms)** — matches hardcore reviewers who understand your derivations (e.g., `Cramér–Rao bound`, `nonconvex optimization`, `decentralized optimization`, `tensor decomposition`, `variational Bayesian inference`, `algorithm unrolling`, `random finite sets`).
4. **Layer 4: Unique Physical Constraint or Theoretical Property of This Paper (1 term)** — highlights the novel entry point (e.g., `movable antenna`, `beyond diagonal RIS`, `smooth graph signal`, `quantization`, `differential privacy`, `ambiguity function`).

- **Top High-Frequency Keywords Across 220 TSP Papers (2024–2026 Hotspots)**: `graph signal processing` (12), `channel estimation` (10), `federated learning` (7), `integrated sensing and communication (ISAC)` (8), `massive MIMO` (5), `graph learning` (5), `graph neural networks` (4), `OFDM` (4), `decentralized optimization` (4), `quantization` (4), `weighted MMSE` (3), `distributed optimization` (3), `tensor decomposition` (3), `beamforming design` (3), `ambiguity function` (3), `Bayesian optimization` (3), `multiobject tracking` (3), `Gaussian process` (3), `unsupervised learning` (3), `differential privacy` (2), `matrix completion` (2).

---

## Part 4: Introduction & Related Work — The Most Shocking Structural Truth About IEEE TSP!

> **The "Cross-Journal Copy-Paste Trap" Outsiders Fall Into Most Easily**:
> If you copy a CVPR / IEEE TGRS template—writing a brief 900-word `I. Introduction` in TSP followed by a grand standalone `II. Related Work` section of 1,000 words—**you will immediately look like an outsider!**

### 1. Hardcore Empirical Truth: 91.0% of IEEE TSP Papers **Do NOT Have a Standalone Related Work Section!**

Structural parsing of 210 IEEE TSP papers with cleanly extracted top-level section trees reveals a golden pattern **diametrically opposite** to vision/remote-sensing journals:

| Top-Level Section Pattern | Count & Share (`n=210`) | Typical Section Flow | When to Adopt? |
| :--- | :---: | :--- | :--- |
| **Pattern A (Absolute Mainstream): Literature review merged into `I. INTRODUCTION`; Section II enters `System Model / Preliminaries / Problem Formulation` directly** | **107 papers (51.0%)** | `I. Introduction → II. System Model / Preliminaries / Problem Formulation → III. Theoretical Analysis (CRB/Properties) → IV. Algorithm Design → V. Numerical/Simulation Results → VI. Conclusion` | **IEEE TSP default #1 choice!** Especially for School A (radar/ISAC/MIMO/estimation) and School B (optimization/distributed/GSP)—finish reviewing the literature quickly in the Introduction, then unveil the rigorous mathematical model immediately in Section II! |
| **Pattern B (Second Mainstream): Literature review merged into `I. INTRODUCTION`; Section II directly launches core method or problem analysis** | **84 papers (40.0%)** | `I. Introduction → II. [Domain-Specific Problem/Analysis] → III. [Proposed Algorithm/Theory] → IV. Simulation Results → V. Conclusion` | Ideal when the model is ultra-concise (e.g., single-equation blind source separation or distributed phase synchronization), so Section II dives straight into core derivations and theory. |
| **Pattern C (Minority Exception): Standalone `II. RELATED WORK(S)`** | **Only 19 papers (9.0%)** | `I. Introduction → II. Related Work → III. Problem Formulation → IV. Method → V. Experiments → VI. Conclusion` | **Recommended ONLY for School C (ML / RL / deep graph networks, e.g., `TSP_026`)**, or papers bridging two completely separate communities (e.g., quantitative finance + RL) that require deep comparative synthesis. |

- **Empirical Top Section II Titles Across 210 Papers**:
  - `II. SYSTEM MODEL` (42 papers)
  - `II. PRELIMINARIES` (25 papers)
  - `II. PROBLEM FORMULATION` (11 papers)
  - `II. SYSTEM MODEL AND PROBLEM FORMULATION` (10 papers)
  - `II. SYSTEM MODEL AND PRELIMINARIES` (6 papers)
  - `II. SIGNAL MODEL AND PROBLEM FORMULATION` (4 papers)
  - `II. PROBLEM DEFINITION` (4 papers) / `II. BACKGROUND` (4 papers)
  - Only 9 papers are titled `II. RELATED WORK(S)`!

**Why does IEEE TSP merge Related Work almost entirely into `I. INTRODUCTION`?**
Because the "main course" of a signal processing paper is **mathematical modeling, performance-limit derivations, and algorithmic theorems**, with regular manuscripts spanning 6–8 sections and 55 equations. Integrating prior work cleanly inside the Introduction (even using subsections inside `I. Introduction` such as `A. Literature Review / Related Works` and `B. Contributions and Organization`, as in `TSP_001` and `TSP_023`!) lets reviewers reach the hardcore `System Model` in Section II right on page 2, with zero wasted momentum!

---

### 2. Paragraph-by-Paragraph Blueprint for the IEEE TSP "Long Introduction" (Median 1,499 Words, ~1.8–2.5 Two-Column Pages)

Precisely because it incorporates literature review and notation conventions, the Introduction in 220 TSP papers is substantially longer than in most engineering journals:
- **Median**: **1,499 words** (mean 1,519 words), **Golden Zone: 1,233–1,774 words** (P10–P90: 978–1,968 words).

For beginners, divide `I. INTRODUCTION` strictly into **6 functional blocks** (if exceeding 1,500 words, we strongly recommend subheadings `A. Related Works / Motivation`, `B. Main Contributions`, and `C. Organization and Notation` as in `TSP_001` for crystal-clear readability!):

1. **Block 1: Application Context & Core Signal Processing Problem Anchoring (150–220 words, 1 paragraph)**
   - Quickly anchor the technological backdrop (e.g., 6G ISAC, Massive MU-MIMO, distributed sensor networks, large-scale graph data) and the exact mathematical/estimation/optimization problem to solve, citing 3–6 authoritative surveys or seminal works `[1]–[6]`.
2. **Block 2: Systematic Literature Synthesis & "Taxonomy-Based Critique" (500–750 words, 2–3 paragraphs or Subsection `A. Literature Review`)**
   - **Never write a chronological laundry list!** Group prior work into **2–3 crisp methodological schools** based on mathematical paradigms or physical assumptions (e.g., `TSP_001` divides beamforming into `1) Spectral Efficiency Maximization` and `2) Power Minimization`, or classify by "centralized vs. distributed," "classical model-driven vs. deep learning," "far-field planar wave vs. near-field spherical wave");
   - For each school, identify the core mathematical tool of representative papers, then immediately pivot with `However` to expose that school's fatal flaw in **complexity scaling, idealized assumptions, convergence conditions, or physical modeling**;
   - **High-Scoring Bonus**: For distributed optimization, convergence rates, or graph filtering, place a **Table I summary comparing theoretical properties / convergence rates** right in the Introduction or Section II (as in `TSP_009`, `TSP_010`, `TSP_011`, `TSP_012`), contrasting your work against 5–8 representative baselines on "convexity assumptions / topology requirements / complexity / convergence rate" at a glance!
3. **Block 3: Research Motivation & Core Mathematical Intuition (180–250 words, 1 paragraph)**
   - Bridge the critique to your contribution by stating the fresh perspective or mathematical insight that cracks the gap (e.g., "Rather than inverting high-dimensional matrices directly, we take a fundamentally different route by proving that any positive stationary point necessarily resides in a low-dimensional subspace...").
4. **Block 4: Explicit Contributions List (220–350 words, detailed in Section 3 below)**
   - Anchor your chain of "theoretical modeling → core theorems/limits → efficient algorithm & convergence/complexity proofs → simulation/experimental validation" item by item!
5. **Block 5: Paper Organization Roadmap (60–90 words, used by 26.8% of papers)**
   - Because TSP papers have many sections (median **7.0 sections**, often with multiple theory/algorithm subsections plus appendices), adding a concise `The remainder of this paper is organized as follows...` greatly helps reviewers navigate the mathematical map.
6. **Block 6: `Notation` Paragraph (80–130 words, an unmistakable IEEE TSP signature!)**
   - **Virtually all top-tier TSP papers close Section I with a dedicated `Notation:` paragraph** unifying mathematical symbols across the paper so that the next 55 equations never have to re-explain transpose, Hermitian transpose, Frobenius norm, or complex Gaussian distributions!
   - **Ready-to-Use Standard TSP `Notation` Paragraph**:
     > *Notation:* Boldface lowercase and uppercase letters denote vectors and matrices, respectively (e.g., $\mathbf{x}$ and $\mathbf{X}$), while calligraphic letters denote sets (e.g., $\mathcal{S}$). The operators $(\cdot)^{\mathsf{T}}$, $(\cdot)^{*}$, $(\cdot)^{\mathsf{H}}$, $(\cdot)^{-1}$, and $(\cdot)^{\dagger}$ represent the transpose, conjugate, Hermitian transpose, inverse, and Moore–Penrose pseudoinverse, respectively. $\mathbb{R}^{M \times N}$ and $\mathbb{C}^{M \times N}$ denote the spaces of $M \times N$ real and complex matrices. $\|\cdot\|_2$, $\|\cdot\|_F$, $\mathrm{Tr}(\cdot)$, $\mathrm{rank}(\cdot)$, and $\mathrm{diag}(\cdot)$ denote the Euclidean norm, Frobenius norm, trace, rank, and diagonalization operator, respectively. $\mathbf{I}_N$ is the $N \times N$ identity matrix, $\mathbb{E}[\cdot]$ denotes statistical expectation, $\Re\{\cdot\}$ and $\Im\{\cdot\}$ extract the real and imaginary parts, and $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ represents the circularly symmetric complex Gaussian distribution with mean $\boldsymbol{\mu}$ and covariance $\boldsymbol{\Sigma}$.

---

### 3. How to Write "TSP-Flavored" Contributions (Empirical Patterns Across 220 Papers + Verbatim Exemplars)

#### (1) Exact Statistical Patterns (`n = 220`)
- **Formatting Style Distribution**:
  - **Explicit bulleted / numbered list (`•` / `1)`)**: **105 papers (47.7%)** — most recommended! Crisp and direct, allowing reviewers to grasp every theoretical and algorithmic selling point in 10 seconds;
  - **Woven into narrative prose (None/Implicit)**: **101 papers (45.9%)** — commonly used by veteran senior theorists;
  - **Dedicated summary paragraph (Narrative Prose)**: **14 papers (6.4%)**.
- **Item Count Distribution (Among the 105 Explicit-List Papers)**:
  - **4 contributions**: **42 papers (40.0%)** — #1 highest frequency in TSP!
  - **3 contributions**: **33 papers (31.4%)** — #2 highest frequency in TSP!
  - **3–4 items combined account for 71.4%!** (2 items: 7.6%, 5 items: 13.3%, 6 items: 7.6%).
  - **Golden Recommendation**: **Write strictly 3 or 4 bullets**, mapping cleanly to "① Problem formulation & theoretical insight / CRB → ② Key structural theorem / uniqueness / error bound → ③ Low-complexity algorithm & convergence proof → ④ Extensions & numerical/experimental validation."

#### (2) Verbatim Published Contribution Exemplars (Extracted Directly From `verbatims.txt`)

- **Exemplar A (Optimization Theory + Convergence Rate Style, `TSP_010`, 2024)**:
  > *Our main contributions in this work are as follows:*
  > - *We introduce and analyze a new variant of stochastic optimistic gradient that achieves a convergence rate of $\mathcal{O}(1/T^{1/2})$ in finding the primal solution under the nonconvex-PL setting. Our analysis improves the existing performance bound by addressing the issue of large batch size [8]. We also provide insights into theoretical limitations that prevent the conventional stochastic optimistic gradient from achieving better results.*
  > - *We extend the applicability of stochastic optimistic gradient to a fully distributed setting. We consider left-stochastic combination matrices, which are more general than the doubly-stochastic setting considered in [15], [21], [35], [36], [37], [39]. We also carry out convergence analysis...*
  - **Why It Shines**: Every single bullet simultaneously delivers **an exact mathematical result ($\mathcal{O}(1/T^{1/2})$) + the exact prior assumption relaxed (eliminating large batch sizes, generalizing doubly-stochastic to left-stochastic) + explicit citations to the superseded works `[8], [15]...`!**

- **Exemplar B (Theoretical Modeling + Uniqueness + Closed-Form Error Style, `TSP_007`, 2024)**:
  > *The main contributions of this article are as follows:*
  > - *Based on additional consideration of the smoothness criteria of graph signals on the graph of other signals alongside their corresponding graphs, new methods are proposed for both noiseless and noisy data, which outperform previous methods.*
  > - *In case of $K = 2$, the uniqueness of our separation method with noiseless data is shown up to the indeterminacy of the average values of the signals. Additionally, a fixed point algorithm is proposed in this case.*
  > - *In case of complement graphs, closed-form formulas are derived for the estimation error of both our method and the method of [14].*
  - **Why It Shines**: Zero empty slogans! Explicitly specifies **validity conditions ($K=2$, noiseless, complement graphs) and exact boundaries (up to the indeterminacy of the average values)**—this extreme mathematical honesty is exactly what TSP reviewers trust most!

- **Exemplar C (Distributionally Robust + Algorithm Unrolling Hybrid Style, `TSP_019`, 2025)**:
  > *The contributions of this study are as follows:*
  > - *We propose a smoothness-based graph learning model from a distributionally robust perspective. Leveraging modern reformulation techniques, we reformulate the problem into a tractable form, where robustness is achieved via a regularizer whose weight is equivalent to the uncertainty set size. Our framework builds an interpretable bridge between robustness and graph regularizers. Furthermore, we theoretically analyze the OOS performance of the proposed graph estimator...*
  > - *We propose an ADMM algorithm to solve the induced problem and [unroll it into an interpretable neural architecture]...*
  - **Why It Shines**: Establishes the **theoretical equivalence bridge** and **out-of-sample (OOS) risk analysis** first, then delivers the **optimization solver and unrolled implementation**—a 10/10 opening for School C papers!

---

> **Next Step**: With the front matter and long Introduction anchored, how do you orchestrate **55 numbered equations, 6 theorems and proofs, Algorithm pseudocode, Monte Carlo/CRB simulation plots, vector-extracted HEX color palettes from 62 published PDFs, compact tables, and balanced references**? Continue to [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md).
