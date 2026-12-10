# IEEE TSIPN Verbatim Manual for Title, Abstract, Keywords, Introduction & Related Work

> **Empirical Basis**: All quantitative distributions, sentence-position functions, high-frequency openers, and verbatim published examples in this manual are extracted directly from **80 verified full-text IEEE TSIPN papers** in `09_IEEE_TSIPN/papers/` *(omitted in the public release)* (`corpus_stats/corpus_summary.json` and `corpus_stats/verbatims.txt`), enabling even complete beginners to write the "front matter and logical skeleton" of a TSIPN manuscript with the polish of a seasoned signal processing and network science scholar.

---

## Part I: Title — The Minimalist 9-Word Aesthetic

Unlike computer vision or remote sensing flagships that frequently run 11–14 words and love coining flashy English model acronyms, **IEEE TSIPN prizes classical mathematics and signal-processing restraint, precision, and brevity**: at a single glance, a reviewer should immediately read two things—the **network/graph structural setting** + the **core mathematical method or inference task**.

### 1. Exact Word-Count Statistics (n = 80)

| Metric | Min | P10 | Q1 (25th) | **Median (Target)** | Mean | Q3 (75th) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Word Count** | 4 words | 5 words | **7.8 words (~8)** | **9.0 words** | 9.2 words | **11.0 words** | 12.0 words | 16 words |

- **Golden Rule**: Keep the English title strictly within **7–12 words** (fitting crisply on 1–2 double-column lines); avoid exceeding 14 words whenever possible.
- **Colon Usage Rate**: Only **22.5% (18/80 papers)** contain a colon `:` (far lower than TGRS's 56.5%!), and those truly using `Acronym: Subtitle` account for a mere **5.0% (4/80 papers)**. **Never force-invent an awkward acronym for your distributed iterative algorithm or graph filter just to look sophisticated!**

### 2. Five Empirical Titling Patterns Across 80 TSIPN Papers

| Rank | Titling Pattern | Count & Share | Structural Formula | Verbatim Published Examples (from 80-paper `verbatims.txt`) | Best Used When |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Method/Operator + `for` + Network/Graph Task** | **27 papers (33.8%)** | `[Core Method/Operator/Analysis] for [Specific Network/Graph Task or Topology]` | • `Haar-Laplacian for directed graphs` (2025, 4 words)<br>• `Distributed Adaptive Signal Fusion for Fractional Programs` (2025, 7 words)<br>• `Privacy-Preserving Push-Pull Method for Decentralized Optimization via State Decomposition` (2024, 9 words)<br>• `Analysis of Distributed Average Consensus Algorithms for Robust IoT networks` (2026, 10 words) | **The #1 workhorse of TSIPN!** Ideal when proposing a new graph operator, distributed algorithm, or theoretical analysis framework |
| **2** | **Task + `via / with / using` + Key Mechanism/Constraint** | **21 papers (26.3%)** | `[Graph/Network Task] via/with/using [Mathematical Mechanism or Practical Constraint]` | • `Personalized Graph Federated Learning with Differential Privacy` (2023, 7 words)<br>• `Large Graph Signal Denoising with Application to Differential Privacy` (2022, 9 words)<br>• `Distributed Optimisation with Linear Equality and Inequality Constraints using PDMM` (2024, 10 words)<br>• `Online Joint Topology Identification and Signal Estimation from Streams with Missing Data` (2023, 12 words) | Ideal for "breaking practical constraints (missing data, privacy, inequality constraints)" or solving a problem with an elegant mathematical tool |
| **3** | **Colon-Free Direct Compound Noun Phrase** | **14 papers (17.5%)** | `[Modifiers + Network Signal/Optimization/Topology Core Noun Phrase]` | • `Compressed Regression over Adaptive Networks` (2024, 5 words)<br>• `Algorithm Unrolling-based Denoising of Multimodal Graph Signals` (2026, 7 words)<br>• `Scalable Distributed Optimization of Multi-Dimensional Functions Despite Byzantine Adversaries` (2024, 9 words)<br>• `Subset Random Sampling and Reconstruction of Finite Time-Vertex Graph Signals` (2025, 10 words) | Matches the classical Signal Processing Society ethos—terse, forceful, and straight to the mathematical core |
| **4** | **Two-Part Colon Structure (Non-Acronym)** | **14 papers (17.5%)** | `[Macro Problem/Claim]: [Theoretical Perspective or Specific Core Solution]` | • `Higher-Order GNNs Meet Efficiency: Sparse Sobolev Graph Neural Networks` (2024, 9 words)<br>• `On Large-Scale Multiple Testing Over Networks: An Asymptotic Approach` (2024, 9 words)<br>• `Decentralized and Model-Free Federated Learning: Consensus-Based Distillation in Function Space` (2022, 10 words)<br>• `Resilience in Online Federated Learning: Mitigating Model-Poisoning Attacks via Partial Sharing` (2025, 11 words) | Ideal for perspective-shifting work (e.g., function space, asymptotic viewpoint) or "breaking a fundamental trade-off" |
| **5** | **Algorithm Acronym + Colon + Full Description** | **4 papers (5.0%)** | `[Acronym]: [Core Mechanism and Network Task]` | • `NEXT: In-Network Nonconvex Optimization` (2016, 4 words)<br>• `OrthoNet: Multilayer Network Data Clustering` (2020, 5 words)<br>• `ByRDiE: Byzantine-resilient distributed coordinate descent for decentralized learning` (2019, 8 words)<br>• `DeepTrace: Learning to Optimize Contact Tracing in Epidemic Networks with Graph Neural Networks` (2025, 13 words) | Use ONLY when introducing a **landmark general-purpose framework or deep graph learning architecture** |

### 3. Verbatim Pitfalls to Avoid in TSIPN Titles
1. **Must carry "network/graph DNA words"**: Almost every title must include at least one anchor matching TSIPN's scope—such as `Graph(s)`, `Network(s)`, `Distributed`, `Decentralized`, `Federated`, `Consensus`, `Topology`, `Simplicial`, `Over Adaptive Networks`, `In-Network`, or `Multi-Agent`. If a title shows no trace of "networks or graphs," the Editor-in-Chief may desk-recommend transferring to TSP or another venue!
2. **Beware cheap promotional adjectives**: Avoid stacking `Novel`, `Efficient`, `Effective`, `Improved`. Note that `Analysis of...` is **NOT taboo** in TSIPN (when your core contribution is genuinely a rigorous closed-form eigenvalue/convergence analysis, e.g., `TSIPN_001`, `TSIPN_050`), though never write Chinglish phrases like `Research on...` or `Study on...`.
3. **Title Case rules**: Capitalize all content words and prepositions of ≥4 letters (e.g., `Over`, `With`, `From`, `Despite`, `Using`), lowercase short prepositions/articles, always capitalize the first word after a colon, and place no trailing period `.`.

---

## Part II: Abstract — Precision Architecture of a 185-Word "Theory-First" Abstract

There is a **striking empirical contrast** between IEEE TSIPN abstracts and engineering-oriented AI/vision conferences—copying CV abstract habits will immediately signal "wrong venue vibe" to a TSIPN reviewer!

### 1. Exact Quantitative Profile of 80 TSIPN Abstracts

| Metric | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation & Pitfall Guide |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Word Count** | 135 words | **158 words** | **185.0 words** | 187.2 words | **215 words** | 244 words | **Golden sweet spot: 160–215 words** (IEEE's official hard cap is typically 250 words; single paragraph, no citations `[1]`, no standalone numbered equations) |
| **Sentence Count** | 5 sents | **6 sents** | **7.0 sents** | 7.7 sents | **9 sents** | 11 sents | **Golden sweet spot: 6–9 sentences**, ~22–28 words each, high logical density |
| **Contains `% / dB` Leaderboard Gains** | — | — | **0.0%** | — | — | — | **Stunning finding!** TSIPN abstracts virtually **never** write "+1.8% accuracy / +0.9 dB PSNR" leaderboard boasts—instead, they **speak through rigorous mathematical properties and theoretical rates** (e.g., `R-linear convergence rate`, `dynamic regret bound`, `permutation equivariance`, `closed-form MSE`, `up to F Byzantine agents`)! |
| **Includes Code URL at End of Abstract** | — | — | **1.2%** | — | — | — | Unlike TGRS (53.2% put GitHub in the abstract), TSIPN rarely places URLs in the abstract (open-source links usually appear at the end of the Introduction or in an Experiments footnote; overall open-source rate is 20.0%) |

### 2. Sentence-by-Sentence Functional Anatomy: The Golden `S1 → S_last` Map of 80 Abstracts

Based on sentence-role statistics in `corpus_summary.json`, a TSIPN abstract follows the cadence: **"1–2 sentences rapidly establish background & bottleneck → 3–5 sentences deploy mathematical mechanisms & theoretical guarantees → 1 sentence concisely closes with numerical & real-world validation"**:

| Sentence Slot | Unique Logical Purpose of This Sentence | Empirical Distribution Across 80 Papers | Idiomatic High-Frequency TSIPN Sentence Openers (from `top_openers_by_role`) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor network/graph problem context or state the research object directly** | **67.5% (54/80)** state background & task importance; 17.5% frame existing paradigms; 12.5% jump straight to the problem | • `[Graph/Network Task] aims to / provides an efficient representation for ...`<br>• `Distributed optimization / Graph signal processing (GSP) has attracted significant attention in ...`<br>• `In this paper, we consider/study the problem of ...` (minimalist theory-first opening!) |
| **S2** | **Introduce dominant paradigm and immediately expose its mathematical/network bottleneck** | **56.3% (45/80)** state existing paradigm/context; **13.8%** directly expose the gap; **21.3%** already enter mechanisms | • `Existing decentralized optimization / graph learning algorithms typically rely on [Ideal Assumption], which ...`<br>• `However, [FL / graphs / these local problems] are vulnerable to / unable to / suffer from [Root Cause].`<br>• `Although [Static/Known-Support Case] has been extensively studied, [Relaxed Realistic Case] remains challenging.` |
| **S3** | **Formally introduce the proposed algorithm/operator or first layer of mathematical mechanism** | **75.0% (60/80)** are already into technical mechanisms/theoretical results; **18.8% (15/80)** state the overall proposal here | • **`In this paper, we`** (the #1 most frequent opener in the corpus, **18 times**!) `propose / develop / introduce [Algorithm/Operator], which ...`<br>• `To overcome these shortcomings / To address this requirement, we propose ...` |
| **S4–S5** | **Specify core mathematical construction / local update rule / operator properties** | S4–S5 combined spend **~73%** on technical mechanisms and mathematical principles | • `Specifically, each agent / the proposed scheme ...`<br>• `To this end, we ...` / `By exploiting the structure of ...` / `Relying on spectral graph theory, we ...` |
| **S6 (or S_penultimate)** | **Declare hardcore theoretical guarantees (convergence rate / stability bound / closed-form error / privacy or identifiability)! ★ The Soul Sentence of a TSIPN Abstract!** | **Up to 83.8% (67/80) of penultimate sentences** present technical mechanisms or **proven theoretical results**! | • `In particular, we show / prove that [Algo] converges to [optimum/stationary point] at an R-linear / geometric / sublinear rate under [mild network conditions].`<br>• `Furthermore, we derive a closed-form / dynamic regret bound / stability bound / sufficient condition for ...` |
| **S_last (Final Sentence)** | **Close with numerical simulations & real-network verification (often mentioning both synthetic + real data)** | **32.5% (26/80)** pure experimental validation; **56.3% (45/80)** blend theoretical findings and experimental verification; 8.8% summarize impact | • `Numerical results / Extensive experiments on both synthetic and real-world [networks/data] demonstrate that [Algo] outperforms state-of-the-art methods [under Condition X].`<br>• `Simulations further confirm our theoretical findings.` |

### 3. Sentence-by-Sentence Dissection of Real Published Abstracts from Both Sub-Schools

#### Exemplar A (School A · GSP / Graph Sampling Theory): `TSIPN_006` (IEEE TSIPN 2025, 153 words, 7 sentences—surgical precision!)
> - **[S1 Context Anchor]** *Finite time-vertex graph signals (FTVGS) provide an efficient representation for capturing spatio-temporal correlations across multiple data sources on irregular structures.*
> - **[S2 Ideal-Assumption Gap 1]** *Although sampling and reconstruction of FTVGS with known spectral support have been extensively studied, the case of unknown spectral support requires further investigation.* (Pinpoints the old premise: known spectral support!)
> - **[S3 Practical Constraint Gap 2]** *Existing random sampling methods may extract samples from any vertex at any time, but such strategies are not friendly in practice, where sampling is typically limited to a subset of vertices and moments.* (Highlights real physical sensor constraints!)
> - **[S4 Proposal]** *To address this requirement, we propose a subset random sampling scheme for FTVGS.*
> - **[S5 Core Mechanism]** *Specifically, we first randomly select a subset of rows and columns to form a submatrix, followed by random sampling within that submatrix.*
> - **[S6 Theoretical Guarantee ★]** *In theory, we provide sufficient conditions for reconstructing the original FTVGS with high probability.* (The TSIPN soul sentence: sufficient conditions for high-probability recovery!)
> - **[S7 Reconstruction Algorithm + Experimental Closure]** *Additionally, we introduce a reconstruction framework incorporating low-rank, sparsity, and smoothness priors (LSSP), and verify the feasibility of the reconstruction and the effectiveness of the framework through experiments.*

#### Exemplar B (School B · Distributed Private Optimization): `TSIPN_009` (IEEE TSIPN 2024, 173 words, 10 sentences—a textbook closed loop!)
> - **[S1 Macro Context]** *Distributed optimization is manifesting great potential in multiple fields, e.g., machine learning, control, and resource allocation.*
> - **[S2 Security Pain Point]** *Existing decentralized optimization algorithms require sharing explicit state information among the agents, which raises the risk of private information leakage.*
> - **[S3–S4 Trade-off of Existing Patches]** *To ensure privacy security, combining information security mechanisms, such as differential privacy and homomorphic encryption, with traditional decentralized optimization algorithms is a commonly used means. However, this would either sacrifice optimization accuracy or incur heavy computational burden.* (Cuts straight through the old "accuracy vs. compute" deadlock!)
> - **[S5 Proposed Algorithm]** *To overcome these shortcomings, we develop a novel privacy-preserving decentralized optimization algorithm, called PPSD, that combines gradient tracking with a state decomposition mechanism.*
> - **[S6–S7 Core Mathematical Mechanism]** *Specifically, each agent decomposes its state associated with the gradient into two substates. One substate is used for interaction with neighboring agents, and the other substate containing private information acts only on the first substate and thus is entirely agnostic to other agents.* (Without a single formula, explains the mechanism with crystal clarity in two sentences!)
> - **[S8 Theoretical Guarantee 1: Convergence Rate ★]** *For the strongly convex and smooth objective functions, PPSD attains a R-linear convergence rate.*
> - **[S9 Theoretical Guarantee 2: Privacy ★]** *Moreover, the algorithm can preserve the agents’ private information from being leaked to honest-but-curious neighbors.*
> - **[S10 Experimental Validation Closure]** *Simulations further confirm the results.* (Supreme restraint—zero hollow percentage boasts!)

---

## Part III: Index Terms — Locking Into the Right TSIPN Reviewer Pool with 5 Terms

In the IEEE TSIPN submission portal, `Index Terms` directly guides the Associate Editor on whether to assign your paper to **GSP spectral-theory reviewers**, **distributed optimization reviewers**, or **graph learning / network inference reviewers**.

### 1. Exact Statistics & Formatting Rules (n = 64)
- **Count Distribution**: Median **5.0 terms**, mean **5.0 terms**, golden zone **4–5 terms** (P10–P90: 4–7 terms).
- **Alphabetical Ordering Rule**: arXiv preprint authors can be casual (only **12.9%** alphabetized), but **formal IEEE TSIPN publication guidelines require `Index Terms` to be sorted strictly A–Z**, with only the first term capitalized (aside from proper nouns/all-caps acronyms such as `ADMM`, `GNN`, `IoT`, `PDMM`), separated by commas, ending with a period `.`.
  - *Compliant Example*: `Index Terms—Consensus, decentralized optimization, directed graphs, gradient tracking, privacy preservation.`
- **Top 18 High-Frequency Corpus Keywords (from `corpus_summary.json`)**:
  - School A frequent terms: `graph signal processing` (13), `graph learning` (5), `graph neural networks` (3), `community detection` (2), `spectral clustering` (2), `graph Laplacian`, `directed graphs`, `simplicial complexes`, `time-varying graph signals`, `Sobolev smoothness`;
  - School B frequent terms: `distributed optimization` (5), `consensus` (4), `social networks` (4), `internet of things` (3), `wireless sensor networks` (3), `sensor networks` (3), `machine learning` (3), `federated learning` (2), `differential privacy` (2), `diffusion strategy` (2), `social learning` (2), `distributed learning` (2), `non-convex optimization` (2), `successive convex approximation` (2).

### 2. Beginner's "Four-Tier TSIPN Keyword Selection Method" (Assembling the Ideal 5 Terms)
1. **Tier 1: Parent Journal Domain (1 term)** — anchors TSIPN's broad track, e.g., `graph signal processing`, `distributed optimization`, `network topology inference`, `topological signal processing`, `federated learning`.
2. **Tier 2: Network/Graph Topological Trait (1 term)** — highlights the "over Networks" soul, e.g., `directed graphs`, `time-varying graphs`, `simplicial complexes`, `multi-agent networks`, `wireless sensor networks`.
3. **Tier 3: Core Mathematical Tool / Algorithm (1–2 terms)** — attracts theory-savvy reviewers, e.g., `gradient tracking`, `primal-dual splitting`, `ADMM`, `Sobolev norm`, `Chebyshev polynomial approximation`, `successive convex approximation`.
4. **Tier 4: Specific Task or Practical Constraint (1 term)** — demarcates contribution boundaries, e.g., `Byzantine resilience`, `differential privacy`, `missing data`, `signal denoising`, `asynchronous algorithms`.

---

## Part IV: Introduction & Related Work — Why Do 74.3% of TSIPN Papers Omit a Standalone Related Work?

This is where crossover authors **most often get TSIPN's document structure wrong**! Look at the empirical structural breakdown across the corpus (`parsed_n = 74`):

### 1. Striking Empirical Section-Structure Statistics

| Structural Decision Metric | Empirical Share / Value | Deep Interpretation & Actionable Guidance |
| :--- | :---: | :--- |
| **Standalone `II. Related Work`** | **Only 25.7%** (~1/4) | Exact opposite of TGRS (75.6% standalone RW)! Only create a standalone `II. Related Work` if your topic sits in a densely populated, multi-branch subarea (such as GNNs / federated learning / epidemic tracing, e.g., `TSIPN_008`, `TSIPN_017`, `TSIPN_034`). |
| **Section II Jumps Straight to `System Model / Preliminaries / Problem Formulation`** | **37.8%** | Top Section II headings: `PROBLEM FORMULATION`, `PRELIMINARIES`, `BACKGROUND`, `SYSTEM MODEL`, `SYSTEM MODEL AND PROBLEM FORMULATION`! |
| **Folds Review Into Intro, Then Enters Core Domain Model/Method** | **36.5%** | Combined, **74.3%** of TSIPN papers **condense and integrate the literature review into `I. Introduction`** (often organized via subsections `A. Related Work` / `B. Main Contributions` / `C. Notation` or crisp paragraphs), launching straight into rigorous mathematical modeling in Section II! |
| **Top-Level Body Sections** | **Median 7.0 sections** (mean 6.9, Q1–Q3: 6–7) | TSIPN routinely splits "Preliminaries/Modeling," "Proposed Algorithm," "Convergence/Stability/Privacy Theory," and "Numerical Simulations" into distinct top-level sections (rather than stuffing theory and algorithms into one bloated Methodology section)! |
| **Introduction Word Count** | **Median 1,276.5 words** (Q1–Q3: **1,035–1,656**, P10–P90: 803–1,890) | Because ~3/4 of papers fold Related Work into the Introduction, TSIPN Introductions are relatively substantial (~12%–16% of body length) with high logical density! |

### 2. The "Golden Six-Paragraph Blueprint" for a TSIPN Introduction (~1,100–1,600 words)

If you follow TSIPN's mainstream **"integrated review + direct entry into mathematical modeling"** route (74.3%), advance cleanly through these 6 paragraphs (each with an unmistakable function):

1. **Paragraph 1 (Macro Network Setting + Mathematical Intuition of Core Task, 150–200 words)**
   - Anchor a real physical networked system (e.g., WSNs, IoT, brain functional networks, multi-agent coordination, social/epidemic networks), clearly explaining why the task must be solved on a graph/network (e.g., centralized aggregation is infeasible due to bandwidth/privacy, or data naturally resides on irregular graph topologies).
2. **Paragraphs 2–3 (Tightly Condensed Literature Lineage & "Categorical Critique," 450–650 words)**
   - **Never write a laundry list `[1] did A, [2] did B`!** Group prior work into 2–3 camps by **mathematical mechanism or assumption boundary** (e.g., synchronous vs. asynchronous algorithms; undirected Laplacians vs. directed Hermitian operators; DP noise vs. encryption), and **make the final sentence of each camp strike its "mathematical assumption Achilles' heel"** (e.g., requiring doubly stochastic matrices fails on digraphs, noise injection ruins exact convergence, higher-order matrix powers destroy sparsity).
   - *High-score bonus technique*: When prior algorithmic lineages are numerous (e.g., distributed optimization), include a compact **"Comparison of Assumptions and Convergence Rates Across Existing Algorithms"** table in the Introduction or Section II (see Manual `03`), letting reviewers spot your unfilled niche instantly!
3. **Paragraph 4 (Proposed Framework & Core Mathematical Insight, 180–250 words)**
   - Introduce your framework with `To bridge this gap / To overcome these limitations, in this paper/article, we propose ...`; articulate the **core mathematical insight** at a high level without cluttering equations (e.g., "Our key observation is that Hadamard powers of the Laplacian behave spectrally similar to regular matrix powers while strictly preserving sparsity").
4. **Paragraph 5 (Explicit Contributions List, 180–260 words)**
   - **Empirical stats**: 33.8% (27/80) use an explicit numbered/bulleted list, of which **3 items account for 40.7% (11 papers) and 4 items for 29.6% (8 papers)**—**3–4 items is the safest golden count**! The remaining 58.8% weave contributions implicitly into prose and 7.5% use a narrative paragraph. **Beginners are strongly advised to use an explicit 3–4 item numbered list** so reviewers can grasp the highlights effortlessly!
   - **Dissecting Published Benchmarks (from `verbatims.txt`)**:
     - `TSIPN_009` (2024) style — **"Mechanism innovation → Fundamental distinction from existing theoretical paradigms → Rigorous convergence/privacy theorems"**:
       > `1) We develop a state decomposition based privacy-preserving decentralized optimization algorithm, termed as PPSD, for unbalanced digraphs. Specifically, ...`
       > `2) In contrast to the privacy notions in unobservability [42], [43] and opacity [44]–[46] based methods, which only consider protecting the exact value, our privacy ...`
     - `TSIPN_017` (2024) style — **"Bold short header + one sentence sharpening contrast with old methods"**:
       > `1) New robust fully asynchronous algorithms over general topology. Different from the existing works, the proposed R-FAST method allows each node to ...`
     - `TSIPN_020` (2023) & `TSIPN_025` (2022) style — **"Framework proposal + key technical/theoretical variants + rigorous mathematical proofs (convergence rate / variance bound) + synthetic and real validation."**
   - **Iron Rule for TSIPN Contributions**: At least **one item** must spotlight your **mathematical theoretical guarantees** (what rate / stability / identifiability / variance bound you proved, and which classical assumption you relaxed!). Never pad a hollow bullet saying only "We ran experiments on 3 datasets."
5. **Paragraph 6 (`Organization` Roadmap + Graph & Matrix `Notation` Paragraph, 120–180 words) ★ Signature TSIPN Feature!**
   - **17.5%** of the corpus closes the Introduction with a paper roadmap (`The remainder of this paper is organized as follows...`);
   - **Even more characteristic of TSIPN — `Notation`**: Nearly every high-scoring TSIPN paper uses 80–120 words at the end of the Introduction (or start of Section II) to unify **linear algebra + graph theory notation** across the paper, eliminating ambiguity across dozens of equations:
     - Scalars in lowercase italic $x$, vectors in lowercase boldface $\mathbf{x}$, matrices in uppercase boldface $\mathbf{X}$, sets/graphs in calligraphic letters $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$;
     - Node neighbor sets $\mathcal{N}_i$ (distinguishing in-neighbors $\mathcal{N}_i^{\text{in}}$ and out-neighbors $\mathcal{N}_i^{\text{out}}$ for digraphs);
     - Graph shift operator (GSO) $\mathbf{S}$, adjacency matrix $\mathbf{A}$, degree matrix $\mathbf{D}$, graph Laplacian $\mathbf{L} = \mathbf{D} - \mathbf{A}$;
     - Transpose $(\cdot)^\top$, Hermitian transpose $(\cdot)^{\mathsf{H}}$, Hadamard elementwise product $\odot$, Kronecker product $\otimes$, Euclidean/Frobenius norms $\|\cdot\|_2, \|\cdot\|_F$, expectation $\mathbb{E}[\cdot]$, identity matrix $\mathbf{I}_N$, and all-ones vector $\mathbf{1}_N$.

### 3. How to Write a Standalone `II. Related Work` (The 25.7% Case)
If your paper involves GNNs, topological deep learning, or federated learning (where literature branches are too broad and would bloat the Introduction past 2,000 words), set up a standalone `II. RELATED WORK` (~600–900 words) following a strict **three-step rule**:
1. **Split into 2–3 crisp technical threads** (e.g., `A. Spectral Graph Neural Networks`, `B. Higher-Order Graph Convolutions`);
2. **Critique, never catalog**: group citations by "shared underlying mathematical mechanism + shared limitation";
3. **Always tie back to your paper in the last sentence of each subsection** (`Different from the aforementioned approaches, our method avoids [explicit eigendecomposition / dense matrix powers / synchronous barriers] by ...`).
