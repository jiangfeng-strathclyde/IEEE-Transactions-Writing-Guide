# IEEE TNNLS Word-by-Word Manual: Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: All quantitative metrics in this manual come from per-paper parsing statistics in ``07_IEEE_TNNLS/corpus_stats/corpus_summary.json`` across **220 verified 2024–2026 IEEE TNNLS full-text papers**, distilled verbatim from benchmark exemplars in ``exemplars_digest.txt`` *(omitted in public release)* and ``verbatims.txt`` *(omitted in public release)*.

---

## Part I: Title — The 9.5-Word Conciseness Formula and 6 Naming Paradigms

An effective TNNLS title must communicate two core signals to reviewers within **2 seconds**: **what learning-system challenge/task you tackle** + **what core learning mechanism or theoretical handle you introduce**. Compared with applied engineering journals, **TNNLS titles are noticeably shorter, tighter, and more theoretically grounded!**

### 1. Exact Word-Count Statistics (`n = 220`)

| Metric | Min | P10 | Q1 (Lower Quartile) | **Median (Sweet Spot)** | Mean | Q3 (Upper Quartile) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 4 words | 6.9 words | **8 words** | **9.5 words** | 9.8 words | **11 words** | 14 words | 19 words |

- **Golden Rule**: Keep your title strictly within **8–13 content words** (target **9–11 words**, spanning roughly **1.5–2 lines** in two-column layout—clean and crisp; >15 words feels bloated, while <5 words is largely reserved for pure theoretical theorems or broad surveys).
- **Colon Usage Rate**: **51.4% (113/220 papers)** include a colon `:` (just over half, reflecting TNNLS's dual culture of modern AI `"Acronym: Description"` alongside classical colon-free theoretical/methodological phrasing).

### 2. The "6 TNNLS Title Paradigms" Distilled From 220 Papers

| Rank | Title Structure Paradigm | Count & Share | Structural Formula | Real Published Exemplars (All From This 220-Paper Corpus) | Best-Fit Sub-School & Scenario |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Acronym + Colon + Full Description** | **79 (35.9%)** | `[Acronym]: [Core Learning Mechanism] for [Task/Problem]` | • `TransXNet: Learning Both Global and Local Dynamics With a Dual Dynamic Token Mixer for Visual Recognition` (16 words)<br>• `EmT: A Novel Transformer for Generalized Cross-Subject EEG Emotion Recognition` (10 words)<br>• `MSFlow: Multiscale Flow-Based Framework for Unsupervised Anomaly Detection` (8 words)<br>• `TCJA-SNN: Temporal-Channel Joint Attention for Spiking Neural Networks` (8 words) | **First choice for Sub-School A** (deep architectures, GNNs, FL/anomaly detection/SNN frameworks; memorable and easy to cite) |
| **2** | **Method/Mechanism + `for` + Task/Domain** | **66 (30.0%)** | `[Core Learning Method/Operator/Theory] for [Specific Learning Task]` | • `Learning Self-Growth Maps for Fast and Accurate Imbalanced Streaming Data Clustering` (11 words)<br>• `Variational Graph Generator for Multiview Graph Clustering` (7 words)<br>• `Permutation Equivariant Graph Framelets for Heterophilous Graph Learning` (8 words)<br>• `Exploiting Scale-Variant Attention for Segmenting Small Medical Objects` (8 words) | **Universal for Sub-Schools A & B**! Ideal when avoiding forced acronyms and spotlighting a **mathematical principle or core operator** |
| **3** | **Two-Part Colon Structure (Non-Acronym)** | **34 (15.5%)** | `[Core Theme/Rethinking]: [Subtitle/Scope/Core Solution]` | • `Partial Differential Equations Meet Deep Neural Networks: A Survey` (9 words)<br>• `A Survey of Attacks on Large Vision–Language Models: Resources, Advances, and Future Trends` (14 words)<br>• `When Heterophily Meets Heterogeneous Graphs: Latent Graphs Guided Unsupervised Representation Learning` (11 words) | **Flagship surveys**, or **cross-domain collision / rethinking** studies (e.g., *"When X Meets Y"*) |
| **4** | **Task + `via / with` + Core Mechanism** | **22 (10.0%)** | `[Core Learning Objective] via/with [Principled Mechanism/Theoretical Guarantee]` | • `Communication-Efficient Split Learning via Adaptive Feature-Wise Compression` (7 words)<br>• `Forgettable Federated Linear Learning With Certified Data Unlearning` (8 words)<br>• `Distilling Reasoning Ability From Large Language Models With Adaptive Thinking` (10 words)<br>• `Retrieval-Augmented Few-Shot Medical Image Segmentation With Foundation Models` (8 words) | Best when the **learning task or constraint** is compelling and the core mechanism hits the mark in one phrase |
| **5** | **Preposition-Free Compound Noun Phrase** | **10 (4.5%)** | `[Precise Qualifier + Core Theoretical/Task Noun]` | • `Copula Density Neural Estimation` (4 words)<br>• `Reservoir Kernels and Volterra Series` (5 words)<br>• `Power Characterization of Noisy Quantum Kernels` (6 words)<br>• `Robust Multivariate Time Series Forecasting Against Intraseries and Interseries Transitional Shift` (11 words) | **Sub-School B (theory / mathematical analysis / statistical estimation)**—minimalist and authoritative |
| **6** | **Conceptual / Exploratory / Rethinking Manifesto** | **9 (4.1%)** | `Toward / Rethinking / Exploring [Core Learning Proposition]` | • `Rethinking Spectral Graph Neural Networks With Spatially Adaptive Filtering` (9 words)<br>• `Toward Quantum Federated Learning` (4 words)<br>• `Exploring Dynamic Transformer for Efficient Object Tracking` (7 words) | High-distinctiveness papers **rethinking legacy paradigms (`Rethinking`)** or **charting new frontiers (`Toward`)** |

### 3. Title Formatting Rules & Pitfalls to Avoid (IEEE CIS Official Standards)
1. **Strict Title Case Rule**: Capitalize all content words as well as prepositions/conjunctions with **≥4 letters** (e.g., `With`, `From`, `Against`, `Through`, `Toward`); lowercase articles (`a, an, the`) and short prepositions/conjunctions (`in, on, of, for, to, via, and`); **however, always capitalize the first word immediately after a colon `:` regardless of length!**
2. **Never Overuse Empty Self-Praise**: Avoid `A Novel and Effective Method for...`, `Improved`, or `High-Performance`; replace them with concrete mechanism terms (e.g., replace `Improved GNN` with `Spatially Adaptive Filtering` or `Permutation Equivariant Graph Framelets`). If your title claims `Efficient` / `Fast` / `Certified` / `Robust`, the body must deliver complexity proofs, speedups, certification bounds, or perturbation experiments!
3. **No Literal Translations or Trailing Periods**: Never write `Study on...` or `Research on...`, and never end a title with a period `.`.

---

## Part II: Abstract — The 198-Word Golden Volume and Sentence-by-Sentence Purpose Map

In IEEE TNNLS, the Abstract must be a **self-contained single paragraph with no citations `[1]`, no complex multi-line equations, and full expansions at first mention of every acronym**.

### 1. Exact Quantitative Profile Across 217 TNNLS Abstracts

| Metric | P10 | Q1 | **Median (Golden Target)** | Mean | Q3 | P90 | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 148 words | **172 words** | **198.0 words** | 200.9 words | **227 words** | 256 words | **Optimal target: 180–230 words** (IEEE TNNLS reviewers and editors strongly prefer concise ~200-word abstracts; avoid exceeding 250–260 words!) |
| **Sentence Count** | 6 sentences | **7 sentences** | **9.0 sentences** | 8.9 sentences | **10 sentences** | 12 sentences | **Optimal target: 8–10 sentences**, averaging ~21–24 words per sentence |
| **Code URL in Final Sentence** | — | — | **24.9%** | — | — | — | Roughly **1/4** put a GitHub link at the very end of the Abstract (overall open-source rate across Abstract+body is **52.3%**); strongly recommended for Sub-School A! |
| **Special Pattern on Numeric Gains** | — | — | **Only 1.8% use heavy numeric-gain claims*** | — | — | — | *Empirical finding*: Unlike CV conferences packed with percentage deltas, many TNNLS abstracts use their 200-word budget to articulate **the core learning pain point + theoretical properties (convergence/equivariance/gradient identity) + consistent superiority across benchmarks**; of course, if you have headline wins on canonical benchmarks like ImageNet or MVTec AD (e.g., `MS-ResNet` 76.02% / 482 layers, `MSFlow` 99.7% AUROC, `TransXNet` 84.6%), stating them in one crisp sentence is highly persuasive! |

### 2. Sentence-by-Sentence Dissection: What Job Does Each Sentence Perform Across 217 TNNLS Abstracts?

Based on sentence-role statistics from `S1` to `S_last` across **217 TNNLS Abstracts** in `corpus_summary.json`, here is the highest-hit-rate **"9-Sentence Golden Architecture"** (compressible to 7–8 sentences when concise):

| Position | Core Purpose of This Sentence | Dominant Empirical Share (n = 217) | Idiomatic High-Frequency TNNLS Sentence Openers (Ready to Adapt!) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor the learning domain context and core value** | **66.8% (145/217)** establish domain context & importance; 18.9% enter existing paradigms | • `Graph neural networks (GNNs) / Federated learning (FL) / Spiking neural networks (SNNs) have attracted significant attention in...`<br>• `Despite the rapid progress of [Paradigm], [Core Limitation] severely restricts...` (combines context + pain point) |
| **S2** | **Introduce dominant paradigms & surface real-world pain point/challenge** | **52.1% (113/217)** introduce existing paradigms; **36.4% (79/217)** pivot directly to the pain point | • `However, most existing methods [rely on ideal assumption X / ignore Y], which inevitably leads to [Failure].`<br>• `While numerous techniques emphasize [A], they still struggle with [B] due to [Root Cause].` |
| **S3** | **Deepen Root Cause 2 OR formally propose your framework** | **43.3%** move into mechanism/theory; **30.9%** deepen pain point; **24.4%** introduce the proposed solution | • `To address this issue / these challenges / these limitations, in this paper/article, we propose [MethodName], a [core characterization] framework for [Task].` (**`In this paper, we`** appears 42 times and `To address this issue/challenges/issues` 26 times—the #1 openers in the corpus!) |
| **S4** | **Detail Core Mechanism 1 (targeting Pain Point 1) or framework overview** | **58.1% (126/217)** technical mechanism/theory; 28.6% framework overview | • `Specifically, we first [design / formulate / construct] a [Module/Mechanism 1] to [exact mathematical or structural operation], thereby [solving Root Cause 1].` |
| **S5** | **Detail Core Mechanism 2 (targeting Pain Point 2)** | **59.4% (129/217)** technical mechanism/theory | • `Furthermore, we design a [Module/Mechanism 2] to [couple / regularize / adaptively fuse] ...`<br>• `Additionally, we introduce a [Loss / Strategy] that [key function].` |
| **S6** | **Present theoretical backing (theorem/convergence/equivariance/complexity) or Mechanism 3** | **61.8% (134/217)** technical mechanism/theory (**S4–S6 form the technical and theoretical heartland of the Abstract!**) | • `Theoretically, we prove that [MethodName] achieves [gradient norm equality / certified unlearning / convergence guarantee / permutation equivariance] with [O(·) complexity].`<br>• `Furthermore, we develop an efficient [alternating optimization] algorithm with proven convergence...` |
| **S7** | **Consolidate holistic benefit OR initiate experimental validation** | **55.8%** wrap up mechanism/theory; **15.7%** launch experimental validation | • `Consequently / Thus, [MethodName] enables [holistic capability, e.g., training up to 482 layers without degradation].` |
| **S8 (Penultimate)** | **Multi-benchmark experimental validation & headline results** | Experimental validation surges to **32.3% (70/217)** in the penultimate slot | • `Extensive experiments on [N] benchmark datasets demonstrate that [MethodName] consistently outperforms state-of-the-art methods [in accuracy, robustness, and efficiency].`<br>• `Experimental results show that [MethodName] achieves [key metric/gain]...` |
| **S9 (Final)** | **Open-source code URL OR broader field significance / extra validation** | **28.6%** experimental outcomes, **24.9% (54/217)** code/resource links, **12.0%** broader impact | • `The source code is publicly available at https://github.com/xxx/xxx.`<br>• `We believe our [framework/findings] will provide strong support for further exploration of [Field].` |

### 3. Sentence-by-Sentence Dissection of a Real TNNLS Exemplar: `MS-ResNet` (`TNNLS_205`, 2024, 238 words, 9 sentences — Sub-School A + B Ceiling!)

> - **[S1 Context + Macro Pain Point]** *Despite the rapid progress of neuromorphic computing, inadequate capacity and insufficient representation power of spiking neural networks (SNNs) severely restrict their application scope in practice.* (Nails the entire field's biggest bottleneck in one sentence!)
> - **[S2 Existing Paradigm & Overlooked Blind Spot]** *Residual learning and shortcuts have been evidenced as an important approach for training deep neural networks, but rarely did previous work assess their applicability to the characteristics of spike-based communication and spatiotemporal dynamics.* (Pinpoints the blind spot of mechanically copying ANN residuals!)
> - **[S3 Root-Cause Diagnosis]** *In this paper, we first identify that this negligence leads to impeded information flow and the accompanying degradation problem in previous residual SNNs.* (Locks in failure phenomenon + root cause!)
> - **[S4 Proposed Architecture + Theoretical Theorem Backing (Knockout Sentence!)]** *To address this issue, we propose a novel SNN-oriented residual architecture termed MS-ResNet, which establishes membrane-based shortcut pathways, and further prove that the gradient norm equality can be achieved in MS-ResNet by introducing block dynamical isometry theory, which ensures the network can be well-behaved in a depth-insensitive way.* (**Architectural innovation + mathematical theorem proof seamlessly fused into one sentence—this alone makes TNNLS reviewers lean toward Accept!**)
> - **[S5 Breakthrough Enabled by Theory]** *Thus we are able to significantly extend the depth of directly trained SNNs, e.g., up to 482 layers on CIFAR-10 and 104 layers on ImageNet, without observing any slight degradation problem.*
> - **[S6 Experimental Breadth]** *To validate the effectiveness of MS-ResNet, experiments on both frame-based and neuromorphic datasets are conducted.*
> - **[S7 Hard Benchmark Headline]** *MS-ResNet104 achieves a superior result of 76.02% accuracy on ImageNet, which is the highest to our best knowledge in the domain of directly trained SNNs.*
> - **[S8 Echoing Core Domain Advantage (Energy)]** *Great energy efficiency is also observed, with an average of only one spike per neuron needed to classify an input sample.*
> - **[S9 Academic Significance]** *We believe our powerful and scalable models will provide a strong support for further exploration of SNNs.*

*(Additional pure Sub-School A reference: `TNNLS_211 MSFlow`, 214 words, 10 sentences—S1–S4 motivate unsupervised anomaly detection and normalizing flows → S5 poses the "unpredictable anomaly scale variation" pain point → S6–S7 present asymmetrical parallel multiscale flows + differentiated aggregation → S8–S9 headline 3 benchmarks and MVTec AD 99.7% / 98.8% / 97.1% → S10 provides the GitHub link; equally textbook!)*

---

## Part III: Index Terms — IEEE CIS Standards, Alphabetical Sorting, and the 4-Layer Selection Method

In IEEE TNNLS's ScholarOne submission portal, `Index Terms` directly govern which Associate Editor (AE) and sub-domain reviewers are matched to your manuscript.

### 1. Exact Statistics and the "Hidden Production Alphabetization Rule"
- **Quantity Distribution (`n = 177`)**: Median **4.0 terms**, mean **4.4 terms**, golden zone **4–5 terms** (typical 3–6; min 2, max 9).
- **Critical Preprint vs. Camera-Ready Discrepancy**:
  - Among the 220 arXiv preprints, only **6.2%** were alphabetized by the authors;
  - **However, IEEE CIS / IEEE TNNLS official copyediting rules strictly mandate that `Index Terms` be sorted alphabetically A→Z**, with only the first term capitalized (plus proper nouns/acronyms like `GNNs`, `Bayesian`, `Markov`, `Lyapunov`), separated by commas, and ending with a period `.`! Alphabetizing them from your very first submission immediately signals editorial polish.
  - **Correct Format Example**: `Index Terms—Federated learning, graph neural networks, heterophily, permutation equivariance, representation learning.`

### 2. The "4-Layer Golden Term-Selection Formula" for Beginners (Hitting 4–5 Terms Cleanly)
1. **Layer 1: Primary Learning Paradigm (1 term)** — anchors the AE and reviewer pool (e.g., `federated learning`, `graph neural networks`, `reinforcement learning`, `spiking neural networks`, `self-supervised learning`, `contrastive learning`, `machine unlearning`).
2. **Layer 2: Core Task or Problem Property (1 term)** — locks in the sub-track (e.g., `anomaly detection`, `node classification`, `multiview clustering`, `uncertainty quantification`, `adversarial robustness`, `out-of-distribution detection`).
3. **Layer 3: Core Mathematical Tool or Backbone Architecture (1–2 terms)** — attracts method- and theory-savvy reviewers (e.g., `normalizing flows`, `variational inference`, `optimal transport`, `graph framelets`, `state space model`, `vision transformer`, `granular-ball computing`).
4. **Layer 4: Signature Mechanism or Theoretical Property (1 term)** — sharpens search uniqueness (e.g., `certified unlearning`, `dynamical isometry`, `heterophily`, `mutual information regularization`, `adaptive compression`).

- **Top-Frequency Index Terms Across 220 TNNLS Papers**: `deep learning` (15), `federated learning` (12+5), `graph neural networks` (12), `reinforcement learning` (7), `spiking neural networks` (8), `neuromorphic computing` (6), `contrastive learning` (6), `self-supervised learning` (7), `machine learning` (5), `transformer` (4), `anomaly detection` (4), `privacy` (4), `knowledge distillation` (4), `autonomous driving` (4), `representation learning` (3), `personalized federated learning` (3), `variational inference` (3), `optimal transport` (3), `machine unlearning` (3), `diffusion model` (3), `foundation models` (3).

---

## Part IV: Complete Guide to Introduction and Related Work

### 1. Hard Empirical Answer: Should Introduction and Related Work Be Separate or Merged?

Based on 182 TNNLS full-text papers with cleanly parsed top-level sections:

| Structural Pattern | Count & Share | Typical Section Flow | When to Choose This Structure |
| :--- | :---: | :--- | :--- |
| **Mode A (Clear Majority): Standalone `II. RELATED WORK`** | **123 (67.6%)** | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → (V. Discussion) → V/VI. Conclusion` (this single 5-section flow alone accounts for 27 papers!) | **Default choice for Sub-School A (modern DL, GNNs, FL, multimodal, anomaly detection, vision backbones)!** (82 use singular `RELATED WORK` vs. 26 plural `RELATED WORKS`; singular `RELATED WORK` is cleaner and more standard.) |
| **Mode B: Merged Into `I. INTRODUCTION`, Section II Enters Method/Theory Directly** | **41 (22.5%)** | `I. Introduction → II. Methodology / Theory → III. Experiments → IV. Conclusion` | **Frequently used in Sub-School B (theoretical analysis, gradient/optimization theory, certified unlearning, neurodynamic control—e.g., `TNNLS_032`, `TNNLS_046`, `TNNLS_051`, `TNNLS_074`)!** Ideal when the literature thread is tight and you need Section II immediately for notation and theorems. |
| **Mode C: Section II Opens With `PRELIMINARIES / BACKGROUND`** | **18 (9.9%)** | `I. Introduction → II. Preliminaries / Background → III. Proposed Method → IV. Experiments → V. Conclusion` | Use when your method relies heavily on mathematical foundations that must be laid first (e.g., `TNNLS_205 MS-ResNet`'s `II. PRELIMINARIES AND MOTIVATION`, or spectral graph theory, MDPs, or variational inference); occasionally titled `II. PRELIMINARIES AND RELATED WORK`. |

> **One-Sentence Decision Rule**:
> - **Sub-School A (deep architectures/GNN/FL/RL/multimodal systems)** → Prefer **Mode A (standalone `II. RELATED WORK`)**, and open Section III with `III-A. Preliminaries and Problem Formulation` for notation;
> - **Sub-School B (heavy theory/optimization convergence/dynamical control)** → Use **Mode B or Mode C**, deliver a crisp two-paragraph literature critique in the Introduction, and enter problem formulation and preliminary lemmas immediately in Section II!
> - **Zero Redundancy**: If you have a standalone `II. Related Work`, summarize prior work at the **paradigm level** in the Introduction to motivate the pain point, then present fine-grained comparisons across 2–3 threads in `II. Related Work`—and **end every subsection with 1 sentence explicitly stating how your work differs fundamentally from those methods**!

---

### 2. Paragraph-by-Paragraph Blueprint for Introduction (Median 1,144 Words; Golden Zone 891–1,555 Words)

Across 214 TNNLS papers, the median Introduction length is **1,144 words** (~**1.2–1.6 two-column pages**; P10–P90: 759–1,765 words). Follow this **5-paragraph** structure (plus an optional 6th organization paragraph):

1. **Paragraph 1: Macro Learning Context + Problem Definition + Real-World Value (150–200 words)**
   - Anchor your core learning paradigm (GNN / FL / SNN / UAD / MARL / UDA, etc.), give a crisp one-sentence problem definition and representative applications, and cite `[1]–[6]` foundational references.
2. **Paragraph 2: Evolution of Dominant Technical Threads & Shared Bottlenecks (200–280 words)**
   - Organize prior art into 2–3 clear schools (e.g., `TNNLS_214` partitions multiview clustering into neural-network NNMVC and four branches of heuristic HMVC; `TNNLS_205` divides SNN training into ANN-to-SNN conversion and surrogate-gradient direct training) and concisely note each school's ceiling.
   - *(If using Mode B without a standalone Related Work, expand this into two paragraphs totaling ~450–600 words for a thorough literature review.)*
3. **Paragraph 3: Deep Diagnosis of Core Pain Points (Most Valuable Paragraph in the Intro! 250–380 words + Strongly Recommend Fig. 1 Diagnostic/Motivation Plot!)**
   - Drill down into why prior work fails at the **mathematical assumption or learning-mechanism level** (e.g., `TNNLS_004 TransXNet` exposes the representation discrepancy between static conv and dynamic self-attention with Fig. 2 ERF maps; `TNNLS_209 PEGFAN` diagnoses both spatial multi-hop failure and Laplacian high-frequency spectral oscillation in heterophilous graphs; `TNNLS_215 TFDet` shows noisy fusion driving False Positives in Fig. 1).
   - Strongly recommend separating 2–3 root causes explicitly with `1) ... 2) ...` or `First, ... Second, ...`.
4. **Paragraph 4: Proposed Framework + Core Mechanistic Insight Mapped to Pain Points (200–280 words)**
   - Open with `To address these challenges, in this article, we propose [MethodName]...`, state your **Key Insight** in one crisp sentence, and explain how your 2–3 mechanisms (plus theoretical properties) directly cure each pain point from Paragraph 3.
5. **Paragraph 5: Explicit Contributions List (180–260 words)** — see Subsection 3 below!
6. **Paragraph 6 (Optional; used by only 15.0% of the corpus): Paper Organization Roadmap (50–70 words)**
   - `The remainder of this article is organized as follows. Section II reviews...`
   - *Empirical Advice*: Since only **15.0%** of recent TNNLS papers retain this paragraph, modern Sub-School A papers can **safely omit it** when space is tight; however, if your section flow is non-standard (e.g., Sub-School B with multiple theory, stability, and simulation/hardware sections), a 50-word roadmap helps reviewers navigate smoothly.

---

### 3. How to Write Contributions That TNNLS Reviewers Love (`n = 214` Empirical Data + Verbatim Excerpts)

#### (1) Exact Statistical Patterns
- **Presentation Format (`n = 214`)**:
  - **Explicit bulleted/numbered list (`•` or `1) 2) 3)`)**: **111 papers (51.9%)** — clear mainstream preference allowing reviewers to grasp your selling points in seconds!
  - **Implicitly woven into the final Intro paragraph (None/Implicit)**: **100 papers (46.7%)** — also common in classical or pure-theory papers;
  - **Pure prose summary paragraph**: only **3 papers (1.4%)**.
- **Number of Contribution Items (`n = 111`)**:
  - **3 contributions: 55 papers (49.5%)** — #1 golden choice!
  - **4 contributions: 35 papers (31.5%)** — #2 mainstream choice (ideal when covering "new problem definition + core algorithm/architecture + theoretical proof/scalability + comprehensive experiments");
  - **3 or 4 items combined reach 81.1%!** (Only 1 paper used 2 items; 10 each used 5 or 6 items, mostly surveys.) **Golden rule: write strictly 3 or 4 items for research articles!**

#### (2) Dissection of Real High-Scoring TNNLS Contributions From `verbatims.txt`

- **Exemplar 1 (New Problem Discovery + Principled Architecture + Scalability & Empirics, `TNNLS_024 LatGRL`, 2025)**:
  > *Our contributions can be summarized as follows.*
  > - *To our knowledge, this is the first work considering semantic heterophily in unsupervised heterogeneous graph learning. We define semantic heterophily and explore complex node neighborhood patterns through in-depth empirical study.* (**Item 1: New problem definition + empirical insight**)
  > - *We propose a novel framework to address the challenges of semantic heterophily. LatGRL employs a similarity mining approach that couples global structures and features and constructs homophilic and heterophilic latent graphs to guide representation learning. An adaptive dual-frequency semantic fusion mechanism with dual-pass graph filtering is proposed to handle the various patterns of the node neighborhoods.* (**Item 2: Core framework and key mechanisms**)
  > - *A scalable method is further developed for large-scale data. Extensive experiments in classification...* (**Item 3: Scalability + comprehensive empirics**)

- **Exemplar 2 (Framework + First Assumption Breakthrough + Compute & Theoretical Advantage, `TNNLS_016 FedSI`, 2025)**:
  > *Main Contributions. Our main contributions are summarized as follows:*
  > - *We propose a novel Bayesian PFL framework called FedSI, which can achieve scalable inference and preserve network uncertainty at the same time. This introduced client-specific subnetwork inference method may help mitigate distribution drift resulting from data heterogeneity during training, thereby enhancing the convergence speed of modeling.*
  > - *To the best of our knowledge, FedSI is the first work to investigate efficient uncertainty quantification in the context of FL. Thanks to the low-dimensional subnetworks within the representation layer, our model is able to significantly reduce computational consumption while achieving efficient inference. More importantly, we overcome the independence assumption over model...*

- **Exemplar 3 (Dual-Mechanism Deep Dive + Clever Chain-Rule Design, `TNNLS_029`, 2025)**:
  > *The major contributions of this paper can be summarized as follows:*
  > - *We propose the adaptive feature-wise dropout strategy, which probabilistically drops intermediate feature vectors with adaptive dropout probabilities. Moreover, our strategy also allows the PS to reduce the communication overhead for transmitting the intermediate gradient vectors: by the chain rule, the PS only needs to transmit the intermediate gradient vectors associated with the non-dropped intermediate feature vectors.*
  > - *We introduce an adaptive feature-wise quantization strategy for non-dropped intermediate feature and gradient vectors. Each vector is quantized using either a two-stage quantizer or a mean-value quantizer, depending on its range...*

#### (3) "3 Red-Line Pitfalls" in TNNLS Contribution Writing
1. **Never pad a hollow contribution with "we ran routine experiments"**: If experiments appear in your final bullet, pair them with **theoretical insights, scalability extensions, or multi-task/open-benchmark impact** (as `TNNLS_024` pairs large-scale scalability with validation, or highlights counter-intuitive empirical discoveries).
2. **Never claim standard layers or standard losses as contributions**: Claims like *"we use residual connections and cross-entropy loss"* invite instant ridicule; every bullet must directly address **one concrete learning bottleneck** diagnosed in Paragraph 3 of the Introduction.
3. **Use `first` only with surgical precision**: If you write `To the best of our knowledge, this is the first work to...`, tighten the qualifier scope ruthlessly (just as `TNNLS_024` narrows it to *"considering semantic heterophily in unsupervised heterogeneous graph learning"*) so a reviewer cannot trivially cite a counterexample!
