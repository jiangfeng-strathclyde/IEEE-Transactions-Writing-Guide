# Verbatim-Grade Manual for IEEE TPAMI Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: All quantitative metrics, structural proportions, high-frequency sentence starters, and verbatim published examples in this manual are derived strictly from automated exact parsing and benchmark reading of **219 verified IEEE TPAMI full-text articles (100% from 2024–2026)** in ``03_IEEE_TPAMI/papers/`` *(omitted in the public release)*, with zero fabrication and ready for direct benchmarking.

---

## Part 1: Title — Why Does TPAMI Favor "9-Word Surgical Titles"?

If titles in ordinary engineering journals resemble "instruction manuals" (routinely 13–16 words, terrified of omitting a single qualifying modifier), then **an IEEE TPAMI title is a "textbook cover"—ultra-concise, rhythmic, and unmistakably brandable**.

### 1. Exact Word-Count Statistics (`n = 219`)

| Metric | Min | P10 | Q1 (Lower Quartile) | **Median (Bullseye)** | Mean | Q3 (Upper Quartile) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 3 words | 6 words | **8 words** | **9.0 words** | 9.1 words | **10 words** | 12 words | 18 words |

- **TPAMI Golden Title Rule**: Strictly keep your title within **7–11 English content words** (fitting cleanly into **1–1.5 lines** in two-column layout!). Exceeding 14 words is exceedingly rare at TPAMI and looks like an over-qualified ordinary engineering submission.
- **Colon Usage Rate**: As high as **68.0% (149/219 papers)**! Over two-thirds of TPAMI papers use a colon `:` to separate the "Brand Name / Topic" from the "Core Value Proposition."

### 2. "6 Title Naming Paradigms" Distilled from 219 Papers & Real Examples

| Rank | Naming Structure Paradigm | Count & Share | Structural Formula | Real Published Examples (From Our 219-Paper Corpus) | Target Sub-Genre |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Brand Acronym + Colon + Concise Subtitle** | **112 papers (51.1%)** | `[BrandName / V2 / ++]: [Core Principle / Gerund Phrase] for [Task]` | • `Otter: A Multi-Modal Model With In-Context Instruction Tuning` (8 words)<br>• `Mini-Gemini: Mining the Potential of Multi-Modality Vision Language Models` (9 words)<br>• `YOLO-MS: Rethinking Multi-Scale Representation Learning for Real-Time Object Detection` (9 words)<br>• `Octree-GS: Towards Consistent Real-Time Rendering With LOD-Structured 3D Gaussians` (9 words)<br>• `SpectralGPT: Spectral Remote Sensing Foundation Model` (6 words)<br>• `UniDepthV2: Universal Monocular Metric Depth Estimation Made Simpler` (8 words) | **Absolute first choice for Sub-Genres A & B!** Ideal for building iconic word-of-mouth IP (conference extensions commonly carry `V2` or `++`) |
| **2** | **Two-Part Colon Structure (Non-Acronym)** | **37 papers (16.9%)** | `[Research Domain / Claim]: [A Survey / Core Challenge & Perspective]` | • `Foundation Models Defining a New Era in Vision: A Survey and Outlook` (12 words)<br>• `Diffusion Model-Based Image Editing: A Survey` (6 words)<br>• `End-to-End Autonomous Driving: Challenges and Frontiers` (6 words)<br>• `Beyond Fixed False Discovery Rates: Post-Hoc Conformal Selection With E-Variables` (10 words) | **Standard for Sub-Genre D (Authoritative Surveys)**, as well as bold-claim **Sub-Genre C (Theory)** papers |
| **3** | **Method / Mechanism + `for` + Task / Domain** | **36 papers (16.4%)** | `[Core Principle / Representation Mechanism] for [General Task or Domain]` | • `Frequency-Aware Feature Fusion for Dense Image Prediction` (7 words)<br>• `Learning Without Forgetting for Vision-Language Models` (6 words)<br>• `Pixel-Inconsistency Modeling for Image Manipulation Localization` (6 words)<br>• `Reliable Representation Learning for Incomplete Multi-View Missing Multi-Label Classification` (9 words) | Elevated writing that relies on the **strength of the principle itself** without forcing an acronym |
| **4** | **Ultra-Minimalist Compound Noun Phrase (No Colon, No Preposition)** | **15 papers (6.8%)** | `[Core Action / Modifier + Concept or Task]` | • `Demystifying Chains, Trees, and Graphs of Thoughts` (7 words)<br>• `Referring Camouflaged Object Detection` (4 words)<br>• `Instruction-Guided Scene Text Recognition` (4 words)<br>• `Compositional Physical Reasoning of Objects and Events From Videos` (9 words) | Use only when **defining a brand-new task** or **deeply deconstructing a major concept**; sleek and commanding |
| **5** | **Manifesto / Rethinking / Outlook** | **10 papers (4.6%)** | `Towards / Rethinking / Exploring [Grand Direction]...` | • `Towards Universal Modal Tracking With Online Dense Temporal Token Learning` (10 words)<br>• `Towards Accurate Post-Training Quantization of Vision Transformers via Error Reduction` (10 words)<br>• `Rethinking Efficient and Effective Point-Based Networks for Event Camera Classification and Regression` (12 words) | Suited for heavyweight works **rethinking paradigms, unifying modalities, or charting long-term trajectories** |
| **6** | **Task + `via / with` + Mechanism** | **9 papers (4.1%)** | `[Core Task] via/with [Exact Mathematical or Architectural Mechanism]` | • `Scaling Spike-Driven Transformer With Efficient Spike Firing Approximation Training` (9 words)<br>• `Distributional Soft Actor-Critic With Three Refinements` (6 words)<br>• `Continual Action Quality Assessment via Adaptive Manifold-Aligned Graph Regularization` (9 words) | Highly elegant when your mechanism is crisp and potent (1–2 clear keywords) |

### 3. Verbatim Pitfall-Avoidance Rules for TPAMI Titles
1. **Gerund / Participle Elevation**: Observe the corpus's top subtitles—they strongly favor powerful, intellectually resonant gerund/preposition openers: `Rethinking ...`, `Mining ...`, `Taming ...`, `Pushing the Limit of ...`, `Towards ...`, `Demystifying ...`, `Scaling ...`, `Beyond ...`, instantly elevating scholarly tone.
2. **Never Stack Hollow Self-Praise**: Never write `A Novel, Efficient, Accurate, and Robust Deep Learning Network for...`—TPAMI reviewers actively despise cheap adjectives!
3. **Capitalization & Punctuation**: Follow IEEE Title Case strictly (capitalize all content words and prepositions ≥ 4 letters such as `With`, `From`, `Into`, `Towards`; keep articles and short prepositions/conjunctions like `in, on, of, for, to, via, and` lowercase; always capitalize the first word after a colon; no trailing period `.`).

---

## Part 2: Abstract — How to Pack "Monumental Persuasiveness" Into 208 Words?

### 1. Quantitative Profile of 218 TPAMI Abstracts

| Metric | P10 | Q1 | **Median** | Mean | Q3 | P90 | TPAMI-Specific Deep Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 165 words | **188 words** | **208.0 words** | 215.5 words | **236 words** | 271 words | **Bullseye target: 190–235 words** (strictly a single paragraph; IEEE officially recommends ~200 words; no citation brackets `[1]`) |
| **Sentence Count** | 7 sentences | **8 sentences** | **9.0 sentences** | 9.5 sentences | **11 sentences** | 12 sentences | **Bullseye target: 8–10 sentences**, ~21–25 words per sentence, extremely high logical density |
| **Granular Percentage-Point Rate** | — | — | **4.6%** | — | — | — | **★ Major Empirical Contrast!** Unlike ordinary engineering journals that routinely report `+0.83% mIoU` in the abstract, **95.4% of TPAMI abstracts omit granular percentage deltas**, emphasizing instead **cross-task breadth, optimal theoretical bounds (e.g., $O(\epsilon^{-3.5})$), or order-of-magnitude leaps (e.g., 100× compression / 16M images / #1 ranking)**! |
| **Code / Project URL in Final Sentence** | — | — | **47.7%** | — | — | — | **Nearly half (104/218 papers)** place their GitHub / project page link directly in the final sentence of the abstract (overall open-source rate reaches **68.5%**) |

### 2. Sentence-by-Sentence Dissection: The "Exact Mission of Every Sentence" S1 → S9 (Based on Functional Coding of 218 Abstracts)

| Position | Single Logical Mission of This Sentence | Empirical Share Across 218 Papers | High-Frequency Verbatim Templates (Plug & Play!) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor fundamental task background & core value** | **67.0% (146/218)** give background & value; 15.1% open directly with the pain point | • `[Fundamental Task] is crucial for / aims to [Core Goal].`<br>• `Despite recent advancements in [Paradigm], [Key Bottleneck] restricts their broader applicability.` |
| **S2** | **Pivot to current mainstream paradigm & deliver an incisive core limitation** | **46.8% (102/218)** directly state pain point/challenge; **44.0% (96/218)** introduce the mainstream paradigm | • `However, most existing works suffer from / focus on [Limitation 1], resulting in [Failure].`<br>• `While [Paradigm A] excels at [Strength], it struggles in / overlooks [Fundamental Gap].` |
| **S3** | **Deepen root cause #2 OR formally introduce the proposed solution / unified principle** | 43.6% enter mechanism/theory; **29.8% formally propose the solution**; 24.8% deepen pain point #2 | • `In this paper / work, we propose [MethodName], a [general/unified/simple] framework for [Task].` (**#1 corpus opener: `In this paper, we` 39× + `In this work, we` 16×!**)<br>• `To bridge this gap / To address these challenges / To this end, we introduce...` (48× combined!) |
| **S4** | **State the overarching unified insight / unfold core mechanism #1** | **50.5%** elaborate core technical mechanisms; 34.4% follow up the solution statement | • `Specifically, [MethodName] first [Core Mechanism 1] to explicitly address [Root Cause 1].`<br>• `Building upon these observations, we design [Component 1], which...` |
| **S5** | **Unfold core mechanism #2 (mapped to root cause #2)** | **61.5% (134/218)** concentrate on technical mechanisms or theoretical results | • `Furthermore / Additionally, we introduce [Component 2] to [exact mathematical/structural action].`<br>• `For [Sub-problem 2], we propose a [Joint/Adaptive Module] that...` |
| **S6** | **Unfold core mechanism #3 / theoretical guarantee / scaling or downstream generality** | **65.1% (142/218)** deepen technical mechanisms, theorem claims, or scaling capability | • `Besides, we prove that [MethodName] achieves [Theoretical Guarantee / Complexity Bound].`<br>• `Equipped with these modules, [MethodName] can be trained on [Scale] / applied to [Multi-Tasks].` |
| **S7** | **Distill system-level synergy OR initiate empirical verification** | 57.3% wrap up technical mechanisms; 16.5% transition to experiments | • `With [MethodName], we facilitate various downstream applications, including [App 1] and [App 2].` |
| **S8 (Penultimate)** | **Cross-task / multi-benchmark results & generalization proof** | Penultimate sentence is the peak zone for experiments (**31.2%**, or moves to final sentence if no URL) | • `Extensive experiments across [N benchmarks / diverse tasks] demonstrate that [MethodName] consistently outperforms state-of-the-art methods [with landmark edge].` (**#1 corpus experiment opener: `Extensive experiments demonstrate/show...`!**) |
| **S9 (Final)** | **Open-source code / project page URL OR field-impact elevation** | **46.8% (102/218)** end with code/resource URLs! 23.4% wrap up mechanism; 16.5% experimental conclusion | • `The code is publicly available at https://github.com/xxx/xxx.`<br>• `Our project webpage and code are available at https://xxx.github.io/xxx/.` |

### 3. Verbatim Published Dissection: `FreqFusion` (IEEE TPAMI 2024, `TPAMI_217`, 189 Words, 10 Sentences — Textbook Exemplar!)

> - **[S1 Grand Task Demand]** *Dense image prediction tasks demand features with strong category information and precise spatial boundary details at high resolution.* (Pinpoints the essential tension of dense prediction in one sentence: strong semantics + sharp boundaries!)
> - **[S2 Mainstream Practice Setup]** *To achieve this, modern hierarchical models often utilize feature fusion, directly adding upsampled coarse features from deep layers and high-resolution features from lower levels.*
> - **[S3 Microscopic Diagnosis Root Cause 1]** *In this paper, we observe rapid variations in fused feature values within objects, resulting in intra-category inconsistency due to disturbed high-frequency features.* (Frequency-domain cut #1: intra-class high-frequency interference!)
> - **[S4 Microscopic Diagnosis Root Cause 2]** *Additionally, blurred boundaries in fused features lack accurate high frequency, leading to boundary displacement.* (Frequency-domain cut #2: missing edge high frequencies!)
> - **[S5 Propose Unified Framework]** *Building upon these observations, we propose Frequency-Aware Feature Fusion (FreqFusion), integrating an Adaptive Low-Pass Filter (ALPF) generator, an offset generator, and an Adaptive High-Pass Filter (AHPF) generator.* (Seamless causal progression!)
> - **[S6 Mechanism 1 → Root Cause 1]** *The ALPF generator predicts spatially-variant low-pass filters to attenuate high-frequency components within objects, reducing intra-class inconsistency during upsampling.*
> - **[S7 Mechanisms 2+3 → Root Cause 2]** *The offset generator refines large inconsistent features and thin boundaries by replacing inconsistent features with more consistent ones through resampling, while the AHPF generator enhances high-frequency detailed boundary information lost during downsampling.*
> - **[S8 Mechanistic Visual Verification]** *Comprehensive visualization and quantitative analysis demonstrate that FreqFusion effectively improves feature consistency and sharpens object boundaries.*
> - **[S9 Cross-Task Empirical Victory]** *Extensive experiments across various dense prediction tasks confirm its effectiveness.* (Notice: omits trivial `+0.6% mIoU`, emphasizing universal authority **across various dense prediction tasks**!)
> - **[S10 Open-Source Code Closing]** *The code is made publicly available at https://github.com/ying-fu/FreqFusion.*

---

## Part 3: Index Terms — IEEE Computer Society Style & Term Selection Strategy

In the IEEE TPAMI submission portal (ScholarOne) and official `IEEEtran` Computer Society template (`compsoc` option), `Index Terms` directly drive Associate Editor (AE) and peer-reviewer matching, and are customarily separated from the main text by the diamond symbol **`✦`**.

### 1. Exact Statistics (`n = 191`)
- **Count Distribution**: Median **4.0 terms**, mean **4.5 terms**, golden zone **4–5 terms** (P10–P90 is 3–7 terms; surveys occasionally list 7–12 terms, while regular papers are cleanest at **4–5 terms**).
- **Formatting**:
  - Template: `Index Terms—Monocular metric depth estimation, surface normal estimation, 3D scene shape estimation.`
  - Only **8.8%** of preprints strictly alphabetize terms, yet at the IEEE TPAMI camera-ready stage, IEEE recommends standardized IEEE Taxonomy terms sorted alphabetically (capitalize only the first term's initial letter unless proper nouns/acronyms, comma-separated, ending with a period `.`).

### 2. "4-Layer Golden Term Selection Method" (4–5 Terms to Lock In Exact Reviewers)
1. **Core Discipline / Task Layer (1–2 terms)**: Anchors your primary CV/ML/PR arena (e.g., `semantic segmentation`, `object detection`, `novel view synthesis`, `continual learning`, `image restoration`, `autonomous driving`).
2. **Foundational Paradigm / Backbone Layer (1 term)**: Anchors your methodological lineage (e.g., `foundation model`, `diffusion models`, `vision-language model`, `3D Gaussian splatting`, `graph neural networks`, `self-supervised learning`, `representation learning`).
3. **Granular Core Mechanism / Theory Layer (1–2 terms)**: Reflects your unique technical signature (e.g., `in-context learning`, `feature fusion`, `conformal selection`, `e-variables`, `adaptive optimizer`, `catastrophic forgetting`).
4. **If Survey / Benchmark (1 term, mandatory)**: `survey` or `benchmark`.

- **High-Frequency Keyword Bellwethers Across 219 Papers (2024–2026 TPAMI)**: `diffusion model(s)` (14), `deep learning` (10), `large language models` (7), `semantic segmentation` (7), `representation learning` (7), `object detection` (6), `foundation model` (6), `continual learning` (5), `autonomous driving` (5), `novel view synthesis` (4), `3d gaussian splatting` (4), `image restoration` (4), `graph neural networks` (4), `vision-language model` (4), `few-shot learning` (4), `transfer learning` (4), `point cloud` (4), `neural rendering` (4), `unsupervised learning` (4).

---

## Part 4: Deep Architectural Guide to Introduction and Related Work

### 1. Hard Empirical Answer: Does TPAMI Separate Introduction and Related Work?

Based on 93 TPAMI full-text articles whose top-level section trees were cleanly parsed, the verdict is overwhelmingly one-sided:

| Section Architecture Pattern | Share | Typical Section Flow | TPAMI Reviewer Expectation |
| :--- | :---: | :--- | :--- |
| **Pattern A (Overwhelming Mainstream): Standalone `2 RELATED WORK`** | **78.5%** | `1 Introduction → 2 Related Work → 3 Methodology → 4 Experiments → (5 Discussion) → 6 Conclusion` | **The absolute default standard at TPAMI!** (69 papers use `RELATED WORK` / `RELATED WORKS`). TPAMI expects authors to demonstrate **encyclopedic** command of the field's evolution, which requires a standalone, multi-threaded Related Work section! |
| **Pattern B: Merged into Introduction; Section 2 Jumps Directly to Method/Theory** | **18.3%** | `1 Introduction → 2 Proposed Method / Theory → 3 Experiments → 4 Conclusion` | Appropriate only for a narrow minority of tightly focused **pure mathematical/statistical theory** papers or non-traditional survey layouts. |
| **Pattern C: Section 2 Opens With `Preliminaries / Formulation`** | **3.2%** | `1 Introduction → 2 Preliminaries → 3 Related Work / Method → 4 Experiments → 5 Conclusion` | Suited for papers requiring substantial upfront mathematical definitions (e.g., conformal prediction e-variables, group equivariance, discrete representations, meta-learning notation). |

> **Key Typesetting Note**: IEEE TPAMI belongs to the IEEE Computer Society (`\documentclass[10pt,journal,compsoc]{IEEEtran}`), where top-level headings typically use **Arabic numerals `1 INTRODUCTION`, `2 RELATED WORK`** (some submissions also use Roman numerals `I. INTRODUCTION`, `II. RELATED WORK`—both are accepted for review and standardized upon publication).

---

### 2. Paragraph-by-Paragraph Blueprint for TPAMI Introduction (Median 1,627 Words, ~1.8–2.5 Pages!)

**Crucial Finding**: The median TPAMI Introduction reaches **1,627 words** (Q1–Q3: **1,197–1,717 words**)—fully **40% longer** than typical top engineering journals (~1,100 words)! Why so substantial? Because a TPAMI Introduction must accommodate not only background and pain points, but also **Fig. 1 (concept/radar/comparison figure)**, **deep mechanistic diagnosis**, and (for extensions) a **detailed conference-delta declaration paragraph**!

We recommend the **6-Paragraph Golden Skeleton**:

- **Paragraph 1: Disciplinary-Height Background + Task Definition + Practical / General Significance (180–240 words)**
  - Aim high! Open from a foundational scientific challenge in CV / ML / PR (e.g., visual understanding, metric 3D reconstruction, universal representation, non-convex optimization), define the task concisely, and cite 4–8 foundational papers `[1]–[8]`.
- **Paragraph 2: Evolution of Mainstream Paradigms (220–280 words)**
  - From a bird's-eye view, group prior methods into 2–3 generations of paradigms (e.g., classical regression → affine-invariant depth → foundation models; or fixed FDR → online conformal selection), objectively crediting each milestone before pivoting naturally into the unresolved deep waters.
- **Paragraph 3: "Deep Mechanistic Diagnosis" of Core Pain Points + Fig. 1 Showstopper Entry (350–450 words — The Soul of the Introduction!)**
  - Anchor tightly to your **Fig. 1** (e.g., `Metric3D v2`'s 16-benchmark radar chart, `Hyper-YOLO`'s COCO parameter–accuracy frontier, `FreqFusion`'s frequency-domain inconsistency and boundary displacement diagnostics, or `Mini-Gemini`'s multi-task capability panorama), thoroughly dissecting the **2–3 underlying root causes** behind why existing paradigms fail.
  - **Strong Recommendation**: When there are two or more core bottlenecks, explicitly structure or number them (`First, ... Second, ...` or `(1) ... (2) ...`) so reviewers grasp them instantly.
- **Paragraph 4: Unified Principle and Core Mechanisms Proposed Here (280–350 words)**
  - Present the core insight (`Our key insight is...` / `To overcome these limitations, we propose [MethodName]...`), explaining with crystal-clear intuition (without dumping heavy equation blocks) how 2–3 core modules interlock cleanly to dismantle Paragraph 3's root causes, while highlighting cross-task/cross-domain generality.
- **Paragraph 5 (★ Mandatory for Sub-Genre B Conference Extensions! 200–300 words): Conference Recap & Substantive Journal Extension Declaration**
  - **This is the lifeline for passing initial screening on a TPAMI extension!** Candidly, confidently, and systematically state two things: ① in one sentence, identify the prior conference venue (e.g., CVPR'23 / ECCV'24) and its core contribution; ② **enumerate item-by-item the substantive new contributions of this TPAMI journal version over the conference paper** (architectural simplification/upgrade, new theoretical proofs, new task dimensions, deep cross-backbone/large-benchmark analyses).
  - **3 Real Full-Score TPAMI Exemplars From Our Corpus (Emulate Directly!)**:
    - `TPAMI_013 (UniDepthV2, 2025)`: *"A preliminary version of this work has appeared in CVPR ... Compared to the aforementioned conference version, this article makes the following additional contributions: 1) A revisited architectural design ... which makes UniDepthV2 simpler, substantially more efficient in computation time and parameters, and at the same time more accurate than UniDepth..."*
    - `TPAMI_034 (HAC++, 2025)`: *"This paper is an extension of our ECCV'2024 work, HAC [21]. By revisiting the original design and incorporating more advanced techniques, we have significantly enhanced its performance. Moreover, this paper offers a comprehensive analysis of the proposed approach."*
    - `TPAMI_019 (UniMatch V2, 2025)`: *"This work greatly updates our CVPR'23 work UniMatch V1 [1], with multiple new contributions: (1) We re-evaluate UniMatch V1 ... with DINOv2. (2) We simplify V1 by fusing its feature-level and input-level augmentations into a single learnable stream... (3) We conduct extensive experiments, including..."*
- **Paragraph 6: Explicit Contribution List (220–320 words)**
  - **Roadmap Paragraph Alert**: Our corpus data reveals that only **8.3%** of recent TPAMI papers close the Introduction with `The remainder of this paper is organized as follows...`! Unless your manuscript structure is unusually intricate (e.g., multi-section theoretical derivations or a long survey), **modern TPAMI regular papers should omit this boilerplate and save precious space for substantive content!**

---

### 3. How to Write Contributions That Match TPAMI Taste (Empirical Patterns Across 218 Papers)

- **Adoption Rate & Item-Count Distribution**:
  - **41.7% (91/218 papers)** summarize contributions via an explicit bulleted (`•`) or numbered (`1) 2) 3)`) list; the remainder weave contributions naturally into the final Introduction paragraph or conference-extension declaration.
  - Among the 91 papers with explicit lists, item counts are remarkably balanced across 3–6 items: **3 items (21 papers, 23.1%), 4 items (24 papers, 26.4%), 5 items (22 papers, 24.2%), 6 items (24 papers, 26.4%)**!
  - **Golden Practical Rule**: For regular research papers, **3–4 items** are ideal (sharp and focused—corpus exemplars `TPAMI_022 PROOF`, `TPAMI_034 HAC++`, `TPAMI_057 PointGST`, and `TPAMI_062 UM-ODTrack` all use crisp **3-item** lists); large foundation models, joint benchmark+method papers, or conference extensions can use **4–5 items** (highlighting the new dataset/open-source ecosystem or extension deltas separately).
- **Top TPAMI Contribution Phrasings (Verbatim From Our Corpus `verbatims.txt`)**:
  1. **Overarching Framework / Paradigm Positioning (Item 1)**: *"To the best of our knowledge, we offer the first universal ... model (`UM-ODTrack`)."* / *"We propose a general framework that enables ... without catastrophic forgetting (`PROOF`)."*
  2. **Core Mechanism / Theoretical Principle (Items 2–3)**: *"We design a novel [Module 1] to ... and a [Module 2] to ... (`PROOF`)."* / *"We divide the update gradient of value distribution into two parts: (a) ... and (b) ... (`DSAC-T`, `TPAMI_030`)."* / *"We introduce a birth-death process ... and determine the steady state through both theoretical and experimental analyses (`TPAMI_056`)."*
  3. **Multi-Benchmark Dominance & Generality Proof (Final Item)**: *"PROOF achieves state-of-the-art performance on nine benchmark datasets and a non-overlapping dataset. Benefiting from its universality, PROOF also shows strong performance on continual cross-modal retrieval tasks (`TPAMI_022`)."*

---

### 4. `2 RELATED WORK`: How to Write an "Encyclopedic Literature View" That Impresses TPAMI Reviewers

TPAMI's median reference count reaches **88** (**81** for regular papers), and the lion's share resides in a standalone **`2 RELATED WORK` (typically 1,000–1,600 words, organized into 2–4 subsections `2.1 / 2.2 / 2.3 / 2.4`)**!

**Fatal Taboo**: Writing a chronological laundry list ("A did X. B did Y. C did Z."), or citing only pre-2021 classics while omitting direct competitors from the past two years of CVPR/ICCV/ECCV/NeurIPS/TPAMI (**odds are high that your reviewer IS an author of the recent competitor you omitted!**).

**Four-Step Construction Method for Top-Tier TPAMI Related Work**:
1. **Build an Orthogonal Taxonomy Tree**:
   - `2.1 [Core Task Evolution]`: Partition methods in your domain into 2–3 camps by underlying paradigm (e.g., classical non-learning → single-task deep learning → foundation-model / zero-shot paradigms);
   - `2.2 [Key Foundational Techniques Leveraged]`: e.g., `Vision-Language Model Tuning`, `3D Gaussian Splatting Compression`, `Conformal Prediction & E-Variables`;
   - `2.3 [Closest Direct Competitors or Cross-Cutting Mechanisms]`: Dedicate a subsection directly confronting the works closest to yours (e.g., `Frequency-Domain Learning in Vision` or `In-Context Learning in MLLMs`)—**contrast proactively rather than pretending they do not exist!**
2. **Strictly Follow "Taxonomy → Lineage Exemplars → Shared Bottleneck → Fundamental Difference From Ours" in Every Subsection**:
   - Open with a macro classification sentence: `Existing research on [Topic] can be broadly categorized into [Group A], [Group B], and [Group C].`
   - Review representative works along logical threads rather than raw timestamps, **densely covering the past 3 years (~45% of all references) from CVPR / ICCV / ECCV / NeurIPS / ICML / ICLR / TPAMI**;
   - **Must close with 1–2 sharp sentences pivoting back to your paper**: `Unlike these methods that rely on [Limitation], our [MethodName] ...`, ensuring reviewers remember after every subsection why none of those dozens of prior papers can replace yours.
3. **Advanced Bonus (Ideal for Complex Paradigm Comparisons)**: Embed a **Conceptual Attribute Comparison Table (Taxonomy Comparison Table)** inside `2 Related Work`, contrasting 6–10 classic paradigms against your work across axes like `Zero-Shot / Metric Scale / Linear Complexity / Multi-Task / Theory Guarantee` with `✓ / ✗`—making superiority unmistakable in 5 seconds!

---

> **Transition to Next Manual**: Once your front matter and literature command are firmly established, what truly determines whether your manuscript survives three rounds of TPAMI scrutiny is the mathematical/theoretical depth of your methodology, the rigor of cross-task experiments, the 10-figure/8-table construction rules, and vector-extracted color schemes from 53 real TPAMI articles. Continue to [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md).
