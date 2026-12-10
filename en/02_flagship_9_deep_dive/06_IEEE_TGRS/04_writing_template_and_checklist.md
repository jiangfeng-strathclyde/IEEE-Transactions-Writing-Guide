# IEEE TGRS Verbatim Writing Template & Pre-Submission Self-Check Logic List

> **How to Use This Manual**:
> - **Drafting from Scratch**: Follow the prompts inside `[square brackets]` sentence by sentence from start to finish to build a complete English manuscript skeleton fully compliant with IEEE TGRS Regular Paper logic and formatting.
> - **Targeted Revision of an Existing Draft**: Place your draft side by side with this template and audit every paragraph against each sentence's "logical purpose" and the **30-item pre-submission red-line checklist** at the end.
> - **Dual-Track Labels**: `[Track A]` applies to modern RS vision / deep learning / multimodal / foundation model papers; `[Track B]` applies to geophysics / seismic inversion / microseismic denoising / imaging-physics monitoring papers.

---

## I. Title Templates (Strictly Control to 9–14 Words)

- **Template A1 (Track A First Choice, 49.2%)**:
  > `[ModelAcronym]: [Core Mechanism/Architecture] for [Specific Task] in [Sensor/Data Domain]`
  > *Example*: `EdgeRefNet: An Edge-Guided Refinement Network for Building Change Detection in Remote Sensing Images`
- **Template A2 (With New Dataset / Benchmark, 7.3%)**:
  > `[Specific Task in Domain]: A [New Benchmark/Dataset] and a [Core Framework]`
- **Template B1 (Track B First Choice, 32.3%)**:
  > `[Core Mathematical/Physical Method] for [Specific Geophysical/RS Task] Under [Key Physical Constraint]`
- **Template B2 (Mechanism-Driven, 9.2%)**:
  > `[Specific Task] via [Core Mechanism 1] and [Core Mechanism 2]`

---

## II. Abstract (Sentence-by-Sentence Fill-in Template | Strictly 200–240 Words, 8–10 Sentences, Single Paragraph, No Citations, No Equations)

```text
[S1 Context Anchor + Task Value (~20–25 words)]
[Specific Task] ([ACRONYM]) plays a crucial role in [Application 1], [Application 2], and [Application 3].
(Or combined context + tension: [Specific Task] ([ACRONYM]) has witnessed remarkable progress with [Mainstream Paradigm], yet [Core Challenge] remains an open problem.)

[S2 Existing Paradigm & Core Pain Point 1 (~25–30 words)]
Existing [CNN/Transformer/conventional/physics-blind] methods primarily rely on [Common Practice/Ideal Assumption], which inevitably suffer from [Failure Phenomenon 1, e.g., blurry boundaries / quadratic complexity / steep-slope collapse] due to [Domain-Specific Root Cause 1].

[S3 Deepening Pain Point 2 (~20–25 words if a second contradiction exists; skip for single pain point)]
Moreover, [Existing Methods / Direct Adaptation of X] often overlook [Domain Physical Characteristic 2, e.g., arbitrary target orientation / spatial wavelet variation / spectral-spatial coupling], leading to [Failure Phenomenon 2].

[S4 Proposed Overall Framework (~20–25 words; note IEEE journal preference for "In this article")]
To address these challenges, in this article, we propose [MethodName], a [core characterization, e.g., physics-guided / dual-path / omnidirectional state-space] framework for [Specific Task].

[S5 Core Mechanism 1 — Directly Targets Pain Point 1 (~25–30 words)]
Specifically, we first design a [Module 1 Name] ([M1]) to [exact technical operation], thereby effectively [solving Root Cause 1 / preserving fine-grained details with linear complexity].

[S6 Core Mechanism 2 — Directly Targets Pain Point 2 (~25–30 words)]
Furthermore, a [Module 2 Name] ([M2]) is introduced to explicitly [couple / align / regularize] [Feature/Physical Prior A] and [Feature B], enabling [key mechanism benefit].

[S7 Core Mechanism 3 / Loss / Physical Prior or Dataset (~20–25 words)]
Combined with [Joint Loss / Sparse Regularization / Newly Constructed Dataset], [MethodName] achieves [holistic structural or theoretical property, e.g., improved semantic consistency and computational efficiency].

[S8 Experimental Validation & Hardest Quantitative Results (~25–35 words)]
Extensive experiments on [N] [public benchmark / synthetic and field] datasets ([Dataset 1], [Dataset 2], and [Dataset 3]) demonstrate that [MethodName] consistently outperforms state-of-the-art methods, achieving [+X.XX% mIoU / +X.XX dB SNR / X× faster inference] [under challenging condition Z].

[S9 Open-Source Code or Field Impact (~12–20 words; strongly recommended for Track A!)]
The source code and pretrained models are publicly available at https://github.com/[user]/[repo].
(Track B alternative without code release: Applications on field [seismic/satellite] data further confirm the practicality and robustness of [MethodName] in real-world [operational scenarios].)
```

---

## III. Index Terms Template (4–5 Terms, Strictly Alphabetical A–Z!)

```text
Index Terms—[Alphabetically 1st: e.g., Change detection], [2nd: e.g., cross-attention], [3rd: e.g., deep learning], [4th: e.g., remote sensing images], [5th: e.g., state space model].
```
> **Verification Rule**: Capitalize only the first word of the list (plus proper nouns/all-caps acronyms like `SAR`, `Mamba`, `Sentinel-2`); lowercase all others; separate with commas, end with a period `.`; order strictly alphabetically by leading letter.

---

## IV. Section I. INTRODUCTION (Paragraph-by-Paragraph Fill-in Template | Target 1,000–1,350 Words)

### Paragraph 1: Macro Context + Task Definition + Application Scenarios (150–200 words)
```text
[Earth observation / Subsurface geophysical exploration] powered by [sensor/modality, e.g., high-resolution optical satellites / hyperspectral sensors / microseismic arrays] has become indispensable for [broad mission] [1]–[3]. As a fundamental task in this domain, [Specific Task] ([ACRONYM]) aims to [clear one-sentence definition of input-to-output mapping] [4], [5]. Accurate and reliable [ACRONYM] underpins a wide spectrum of practical applications, including [App 1], [App 2], [App 3], and [App 4] [6]–[8].
```

### Paragraph 2: Technical Evolution of the Field (Traditional → Modern Paradigms, 200–250 words)
```text
Over the past decades, [ACRONYM] methods have evolved from [traditional paradigm, e.g., handcrafted descriptors / classical digital filtering / sparse transform-based inversion] [9]–[12] to [modern deep learning / foundation model paradigm] [13]–[17]. Early [traditional] approaches rely heavily on [prior assumptions / manual feature engineering], which exhibit limited adaptability under complex [real-world geophysical/imaging conditions] [11], [12]. Benefiting from strong hierarchical representation learning, [CNN-based / Transformer-based] frameworks have significantly advanced [ACRONYM] performance [13]–[17].
```
> *[Track B Tip]*: If you omit a standalone `II. Related Work` (18.7% of TGRS papers), expand this paragraph into **2 body paragraphs (~450–600 words)** reviewing prior methods across 2–3 clear schools before transitioning to the Paragraph 3 pain points.

### Paragraph 3: Deep Pain-Point Dissection (Most Crucial Paragraph in the Intro! 250–350 words + Strongly Pair With Fig. 1)
```text
Despite these encouraging advances, [ACRONYM] in real-world [remote sensing / geophysical] scenarios still confronts [two/three] fundamental bottlenecks, as illustrated in Fig. 1.
1) [Pain Point 1 Short Title, e.g., Local-Global Context Dilemma / Idealized Assumption Breakdown]: [First state the real RS/geoscience physical property or your quantitative audit finding, e.g., "Unlike natural images, RS scenes exhibit..."]. Existing [Paradigm A] methods [explain why their underlying architecture or math assumption hits a wall], inevitably causing [Concrete Failure Consequence 1] [18], [19].
2) [Pain Point 2 Short Title, e.g., Weak Physical Coupling / Spectral-Spatial Distortion]: Although recent efforts [20], [21] attempt to mitigate this by [prior patch-up workaround], they still [pinpoint the deeper root cause why that workaround treats only the symptom], resulting in [Concrete Failure Consequence 2].
(Optional 3) [Pain Point 3 Short Title, e.g., Computational Bottleneck / Cross-Region Drift]: ...)
```

### Paragraph 4: Proposed Method & Core Intuition Mapping (200–250 words)
```text
To overcome the aforementioned limitations, in this article, we propose [MethodName], a [core positioning] framework tailored for [Specific Task]. Our key insight is that [crystallize your core physical/mathematical insight in one sentence!]. Driven by this insight, [MethodName] integrates [two/three] tightly coupled designs: First, to resolve [Pain Point 1], we construct a [Module 1], which [formula-free intuition of core working mechanism]. Second, to tackle [Pain Point 2], we introduce a [Module 2] that [intuition of core working mechanism]. Finally, [Joint Optimization / Physical Regularization / Benchmark Strategy] is incorporated to ensure [desired holistic property].
```

### Paragraph 5: Explicit Contributions List (Strictly 3 or 4 Items, 180–250 words)
```text
The main contributions of this article are summarized as follows:
1) [Problem/Overall Framework Short Title]: We formulate/propose [MethodName], a [core architecture/paradigm] for [Task] that fundamentally resolves [Core Dilemma] by [Key Principle].
2) [Core Mechanism 1 Short Title]: We design a [Module 1 Name] ([M1]) to [exact technical mechanism], effectively mitigating [Root Cause 1] while maintaining [secondary benefit, e.g., linear complexity / physical interpretability].
3) [Core Mechanism 2 or Prior/Dataset Short Title]: We introduce [Module 2 / Physical Prior / Dataset Name], which [exact mechanism or data-scaling innovation] to address [Root Cause 2].
4) [Hardcore Empirical Validation & Mechanistic Insight (Optional 4th Item)]: Extensive experiments across [N] [public benchmarks / synthetic and field datasets] demonstrate that [MethodName] surpasses state-of-the-art competitors [with concrete edge in accuracy/efficiency/generalization], and comprehensive ablations reveal [key scientific takeaway].
```

### Paragraph 6 (Optional, Used by 23.7%): Article Organization Roadmap (50–70 words)
```text
The remainder of this article is organized as follows. Section II reviews related work. Section III elaborates on the proposed [MethodName]. Section IV presents the experimental setup, quantitative comparisons, visualizations, and ablation studies. Section V discusses [key analyses and limitations], and Section VI concludes this article.
```

---

## V. Section II. RELATED WORK Template (Adopted by 75.6% of TGRS Papers | 700–1,000 Words)

```text
II. RELATED WORK

A. [Thread 1: Mainstream Evolution of Target Task, e.g., Remote Sensing Building Change Detection]
[1-sentence taxonomy opener] Existing [Task] approaches can be broadly categorized into [Category 1], [Category 2], and [Category 3].
[2–3 sentences reviewing Category 1 + citations] Early [Category 1] methods [22]–[25] ... However, they [Limitation 1].
[3–4 sentences reviewing Categories 2 & 3, spotlighting recent 2–3 year IEEE TGRS papers] Recently, [Category 2/3] works such as [Method A] [26], [Method B] [27], and [Method C] [28] have explored ... Nevertheless, these methods still struggle with [specific bottleneck].
[Final sentence MUST pivot back to Ours!] Different from the above methods, our [MethodName] explicitly [state essential distinction].

B. [Thread 2: Core Technical Paradigm Relied Upon, e.g., Visual State Space Models / Physics-Guided Inversion]
[Follow the exact same 4-step arc: Taxonomy opener → representative lineage → shared limitation → final sentence explaining why direct adoption fails and what domain-native adaptation you introduce!]

C. [Thread 3 (Optional): Specialized Key Mechanism, e.g., Edge-Aware Feature Refinement / Multi-Sensor Fusion]
[Same 4-step arc, closing tightly aligned with your corresponding module.]
```

---

## VI. Section III. METHODOLOGY Condensed Template (Target: 10–20 Core Numbered Equations)

```text
III. METHODOLOGY

A. Problem Formulation (and Preliminaries)
Let $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ denote the input [remote sensing image / seismic record / multi-sensor time series], and let $\mathbf{Y} \in \{0,1\}^{H \times W}$ represent the corresponding [ground-truth label / target quantity]. Formally, [ACRONYM] seeks to learn a mapping $f_\theta: \mathbf{X} \mapsto \hat{\mathbf{Y}}$ subject to [physical/causal/complexity constraint]:
    [Eq. (1): Core objective optimization or physical forward observation model]
where [define EVERY newly introduced symbol one by one, leaving none undefined!].

B. Overall Architecture
As illustrated in Fig. 2, the proposed [MethodName] follows a [encoder-decoder / dual-path / iterative alternating] pipeline comprising three core stages: (1) [Stage 1], (2) [Module 1], and (3) [Module 2]. Given an input $\mathbf{X}$, [trace data flow and tensor dimensions smoothly left-to-right following Fig. 2 in 150–200 words].

C. [Module 1 Name] (Maps to Intro Pain Point 1!)
[Motivational sentence] To address [Pain Point 1] caused by [old mechanism flaw], we design [M1], whose detailed structure is depicted in Fig. 2(b) (or Fig. 3).
[Condensed math] Given the intermediate feature $\mathbf{F}_l \in \mathbb{R}^{H_l \times W_l \times C_l}$, [M1] first computes ...:
    [Eq. (2) – Eq. (5): Core transformation equations; condense standard layers into compact operators]
[Intuition & complexity wrap-up] By doing so, [M1] reduces computational complexity from $\mathcal{O}(N^2 C)$ to $\mathcal{O}(N C)$ while explicitly preserving [physical/geometric property].

D. [Module 2 Name] (Maps to Intro Pain Point 2!)
[Same structure as Section C: Motivational sentence → 3–5 clean core equations → physical/structural intuition wrap-up]

E. Loss Function and Training/Optimization Strategy
To jointly enforce [semantic accuracy] and [structural/physical fidelity], we optimize [MethodName] using a composite objective:
    $\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{main}}(\hat{\mathbf{Y}}, \mathbf{Y}) + \lambda_1 \mathcal{L}_{\text{aux1}} + \lambda_2 \mathcal{L}_{\text{aux2}}$   (Eq. K)
where $\lambda_1$ and $\lambda_2$ are balancing hyperparameters (analyzed in Section IV-E).
(For Track B iterative optimization algorithms, insert Algorithm 1 pseudocode here along with convergence criteria and complexity analysis.)
```

---

## VII. Section IV. EXPERIMENTS (Subsections, Table Skeletons, Captions, and Discussion Templates)

### 1. Standard Subsection Layout
- `A. Datasets and Evaluation Metrics` (paired with **Table I: Dataset Statistics & Splits**; Track B uses `A. Synthetic Data Model Testing` and `B. Field Data Application`)
- `B. Implementation Details and Baselines` (hardware, framework, optimizer, LR, batch size, epochs, random seeds, baseline list & citations)
- `C. Quantitative and Qualitative Comparisons With State-of-the-Art Methods` (paired with **Tables II–III main comparison tables** + **Figs. 5–7 visual comparisons with red zoom-in boxes**)
- `D. Ablation Studies` (paired with **Table IV ablation matrix** + key internal variant ablations)
- `E. Hyperparameter Sensitivity, Efficiency, and Feature Visualization` (paired with **Table V complexity/FPS table** + **Figs. 8–9 sensitivity curves / attention heatmaps / residual profiles**)

### 2. Three Core Standard TGRS Table Skeletons (Plug-and-Play!)

#### (1) Main SOTA Comparison Table Skeleton (Table II)
> **TABLE II**  
> QUANTITATIVE COMPARISON WITH STATE-OF-THE-ART METHODS ON [DATASET 1] AND [DATASET 2]. THE BEST RESULTS ARE IN **BOLD**, AND THE SECOND-BEST ARE <u>UNDERLINED</u>.

| Paradigm | Method | Venue | Dataset 1: Pre (%) ↑ | Rec (%) ↑ | F1 (%) ↑ | IoU (%) ↑ | Dataset 2: F1 (%) ↑ | IoU (%) ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| CNN | Baseline-A [xx] | TGRS'22 | 88.12 | 86.45 | 87.28 | 77.43 | 85.10 | 74.06 |
| Transformer | Baseline-B [xx] | TGRS'24 | 90.41 | 89.20 | 89.80 | 81.49 | 88.74 | 79.76 |
| Mamba / FM | Baseline-C [xx] | TGRS'25 | <u>91.50</u> | <u>90.12</u> | <u>90.80</u> | <u>83.15</u> | <u>90.12</u> | <u>82.02</u> |
| **Ours** | **[MethodName]** | **Ours** | **92.84** | **91.65** | **92.24** | **85.60** | **91.85** | **84.93** |
| — | *Gain vs. 2nd Best* | — | *+1.34* | *+1.53* | *+1.44* | *+2.45* | *+1.73* | *+2.91* |

#### (2) Ablation Study Matrix Skeleton (Table IV)
> **TABLE IV**  
> ABLATION STUDY OF EACH PROPOSED COMPONENT ON [DATASET 1] (MEAN ± STD OVER 3 RANDOM SEEDS).

| Variant | Module 1 | Module 2 | Aux Loss | Params (M) ↓ | FLOPs (G) ↓ | F1 (%) ↑ | mIoU (%) ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline | — | — | — | 12.40 | 24.1 | 88.42 ± 0.25 | 79.24 ± 0.31 |
| + M1 | ✓ | — | — | 13.15 | 25.3 | 90.35 ± 0.18 | 82.40 ± 0.22 |
| + M2 | — | ✓ | — | 12.92 | 24.9 | 89.88 ± 0.21 | 81.62 ± 0.27 |
| + M1 + M2 | ✓ | ✓ | — | 13.67 | 26.1 | <u>91.60 ± 0.15</u> | <u>84.50 ± 0.19</u> |
| **Full (Ours)** | **✓** | **✓** | **✓** | **13.67** | **26.1** | **92.24 ± 0.12** | **85.60 ± 0.15** |

#### (3) Computational Efficiency Comparison Skeleton (Table V)
> **TABLE V**  
> COMPARISON OF MODEL COMPLEXITY AND INFERENCE EFFICIENCY ON 512 × 512 INPUTS (NVIDIA RTX 4090).

| Method | Params (M) ↓ | FLOPs (G) ↓ | Peak GPU Mem (GB) ↓ | Latency (ms) ↓ | FPS ↑ | mIoU (%) ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Strong-SOTA-1 | 48.2 | 112.6 | 6.8 | 42.5 | 23.5 | <u>83.15</u> |
| **[MethodName] (Ours)** | **13.7** | **26.1** | **2.1** | **10.8** | **92.6** | **85.60** |

### 3. Self-Contained Figure Caption Templates (Target: 30–40 Words)
- **Architecture Diagram Fig. 2**:
  > `Fig. 2. Overall architecture of the proposed [MethodName]. (a) Main dual-path pipeline from input [X] to output [Y]. (b) Detailed structure of [Module 1], implementing Eqs. (2)–(5). (c) Internal workflow of [Module 2] for [key function].`
- **Visual Comparison Map Fig. 6**:
  > `Fig. 6. Qualitative visual comparisons on representative scenes from [Dataset]. (a) Input image, (b) Ground truth, (c)–(f) results of [Method A–D], and (g) ours. Red boxes highlight challenging regions with zoom-in views; white, black, red, and blue denote TP, TN, FP, and FN, respectively.`

### 4. Results Discussion "4-Step Attribution Paragraph" Template (Universal for Every Table/Figure!)
```text
[Step 1 Core Claim] Table II demonstrates that [MethodName] achieves consistent superiority across all evaluated metrics on both datasets.
[Step 2 Key Number Anchoring] Specifically, on [Dataset 1], [MethodName] attains [92.24%] F1 and [85.60%] IoU, surpassing the strongest recent competitor [Baseline-C] by [+1.44%] and [+2.45%], respectively, while requiring [76% fewer FLOPs] (Table V).
[Step 3 Mechanistic & Visual Attribution] This margin primarily stems from [Module 1]'s ability to [physical/structural root-cause explanation]. As visually corroborated in the red zoom-in boxes of Fig. 6, [Baseline-B] suffers from [building adhesion / false alarms in clutter], whereas [MethodName] produces noticeably sharper contours and fewer FPs.
[Step 4 Boundary & Deeper Reflection (Expanded in Discussion)] Nevertheless, we observe that in extreme cases where [extreme condition, e.g., severe shadow occlusion / SNR < -10 dB], [specific mild degradation] occurs, which stems from [candid root cause] and points toward [viable physics-constrained improvement].
```

---

## VIII. Section V/VI. CONCLUSION Template (Target: 160–220 Words, 6–8 Sentences — Strictly Never Copy the Abstract!)

```text
In this article, we proposed [MethodName], a [core positioning] framework to tackle [Core Scientific Problem] in [Remote Sensing / Geophysical Task]. By integrating [Core Mechanism 1] and [Core Mechanism 2], our approach effectively bridges the gap between [old trade-off A] and [old trade-off B] without relying on [undesirable heuristic or heavy cost]. Specifically, [summarize the synergistic logic of core designs in 1–2 sentences without repeating equations]. Extensive evaluations across [N] [benchmark / synthetic and field] datasets confirmed that [MethodName] achieves state-of-the-art accuracy alongside favorable computational efficiency. Moreover, controlled ablation and visualization analyses verified that [key scientific insight, e.g., injecting physical priors at temporal fusion rather than hard input masking is decisive]. Despite these encouraging results, [MethodName] currently [1 sentence candidly stating a known limitation]. In future work, we plan to extend this framework toward [concrete actionable direction 1, e.g., onboard lightweight deployment / cross-sensor zero-shot transfer] and incorporate [concrete direction 2, e.g., explicit geometric/physical constraints].
```

---

## IX. Pre-Submission "30-Item Logic & Writing Red-Line Self-Checklist" for IEEE TGRS (Mandatory Pre-Flight Audit!)

Before finalizing or revising any manuscript targeting IEEE TGRS, check off every single item below:

### A. Scientific Problem & Logical Closed Loop (1–8)
- [ ] **1. Authentic Pain Point Grounded in Geoscience/RS Physics**: Does the core pain point lock onto domain-specific imaging or physical mechanisms (rather than generic "local + global" clichés)?
- [ ] **2. Zero "Pseudo-Problem / Frankenstein" Suspicion**: Do the 2–3 pain-point root causes in the Intro map **strictly 1-to-1** to the 2–3 core modules in Methodology?
- [ ] **3. Fig. 1 Hook Effect**: Can a reviewer grasp the pain point, core idea, or intuitive advantage from Fig. 1 within 5 seconds?
- [ ] **4. Zero Logical Gaps**: Are the core claims 100% consistent across Abstract, Intro Contributions, Methodology modules, Ablation Studies, and Conclusion?
- [ ] **5. Zero Overclaiming**: Have unsubstantiated claims like "first ever," "completely solves," and "universal" been removed so every claim strictly matches experimental evidence?
- [ ] **6. Correct Track Alignment**: Is it clear whether the paper follows Track A (RS vision/AI) or Track B (geophysics/physics-guided monitoring), with matching section structure and validation paradigm?
- [ ] **7. Empirically Backed Pain Points**: Are the pain points proven via literature citations, quantitative statistical audits, or baseline failure-case visualizations?
- [ ] **8. Candid Limitations**: Are 1–2 genuine boundary conditions objectively and precisely acknowledged in Discussion or Conclusion?

### B. Front Matter & Prose Standards (9–16)
- [ ] **9. Golden Title Length**: 9–14 English words, proper Title Case, no `Study on / Research on`, no stacked hollow modifiers, no trailing period?
- [ ] **10. Golden Abstract Volume**: Single paragraph of **190–250 words (8–10 sentences)**, zero citations `[1]`, zero complex equations, all acronyms expanded at first use?
- [ ] **11. Complete Sentence-by-Sentence Abstract**: Does it walk sequentially through "Context → Pain Point → Proposal (`In this article`) → Core Mechanisms → Experimental Results (+ recommended code link)"?
- [ ] **12. Compliant Index Terms**: 4–5 terms covering task + modality + method + mechanism, ordered **strictly alphabetically A–Z**, ending with a period?
- [ ] **13. Clear Intro & Related Work Structure**: For Track A, is `II. Related Work` standalone? Does every Related Work subsection close with a clear pivot sentence contrasting against your method?
- [ ] **14. Contribution Count & Quality**: Are **3 or 4** contributions explicitly listed (strongly recommending "numbered + bold short title"), without padding routine experiments or standard layers?
- [ ] **15. Consistent Self-Reference**: Does the entire manuscript consistently use `this article` (avoiding mixing `this paper`, `this study`, `this letter`)?
- [ ] **16. Non-Repetitive Conclusion**: Does the Conclusion use past tense to summarize work, elevate mechanistic insights and future directions, rather than paraphrasing the Abstract?

### C. Methodology, Experiments, Figures, Colors & References (17–30)
- [ ] **17. Airtight Notation**: Uniform bold/italic typography for matrices/vectors/scalars, ~10–21 numbered equations, every symbol defined upon first appearance?
- [ ] **18. No Code-Log Prose**: Does Methodology open with an architecture figure and data-flow overview before equations, condensing standard Conv/activation layers?
- [ ] **19. Fresh & Strong Baselines**: Includes at least 3–5 recent strong SOTAs published in TGRS / CVPR / TPAMI within the past 1–2 years?
- [ ] **20. Dual Security on Datasets / Field Data**: Track A covers at least 2–4 recognized benchmarks; Track B strictly covers both "synthetic numerical simulation + field/spaceborne data"?
- [ ] **21. Closed-Loop Ablations**: Includes a component-wise add/remove ablation table proving every core module contributes measurable gains (ideally alongside Params/FLOPs deltas)?
- [ ] **22. Complexity & Efficiency Reported**: Reports `Params (M)`, `FLOPs (G)`, `Inference Time (ms)`, or `FPS` in a comparison table or trade-off plot?
- [ ] **23. Table Standards Met**: Caption above table (Roman numeral `TABLE I`), rows grouped by paradigm/year, **`↑/↓` arrows** labeled, **best bolded + second-best underlined**, and random runs reporting `mean ± std`?
- [ ] **24. No Number-Parroting in Discussion**: Is every table/figure discussed using the 4-step arc: "core claim → key margin numbers → physical/structural attribution → visual zoom-in cross-reference"?
- [ ] **25. Refined Low-Saturation Architecture Palette**: Box fills use low-saturation soft tones (e.g., `#DCE4F4`, `#FCF4CC`, `#E4F4DC`, `#FCE4D4`) with crisp thin borders—zero harsh neon colors?
- [ ] **26. Clear Visual Hierarchy in Curves**: Ours highlighted in high-contrast crimson (`#C40404`) with thicker line + solid markers, clearly separated from baselines in blue/orange/green/purple/gray with varied line styles?
- [ ] **27. Zoom-Ins & Color Legends on Visuals**: Qualitative maps include red/yellow zoom-in insets, and binary error maps or heatmaps carry explicit legends/colorbars?
- [ ] **28. Print-Ready Resolution & Font Size**: Vector graphics (PDF/EPS) + rasters ≥300–600 DPI, in-figure text ≥7–8 pt at final double/single-column print size, self-contained captions averaging 30–40 words?
- [ ] **29. Reference Volume & Recency Met**: **50–70 total references**, **≥40% from the past 3 years and ≥60% from the past 5 years**, including **10–20 directly relevant recent *IEEE TGRS* papers**?
- [ ] **30. Flawless IEEE Citation Formatting**: Numbered in order of appearance, multi-citations formatted as `[1], [2], [3]` or `[1]–[5]` (never `[1, 2, 3]`), no `[12]` used directly as a grammatical subject, and all published arXiv preprints updated to formal venue records?
