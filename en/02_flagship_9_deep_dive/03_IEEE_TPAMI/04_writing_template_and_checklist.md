# Verbatim-Grade Writing Template and Revision Logic Self-Checklist for IEEE TPAMI

> **Usage Guide**:
> - **Drafting from Scratch as a Beginner**: Fill in your research content sentence by sentence following each `[bracketed prompt]` to immediately assemble an English manuscript skeleton fully aligned with the logic, scholarly authority, and typesetting conventions of **IEEE Transactions on Pattern Analysis and Machine Intelligence (IEEE TPAMI)**.
> - **Extending a Top Conference Paper to TPAMI (Sub-Genre B)**: Focus on **Introduction Paragraph 5 (the dedicated Conference-Extension Declaration template)** and the **V1 → V2 item-by-item upgrade breakdown in the table skeletons** to cleanly clear TPAMI's strict "30%+ substantive journal extension" bar.
> - **Targeted Revision of an Existing Draft**: Check off every item one by one against each section's word-count/structural bullseye and the **30-Item TPAMI Pre-Submission Red-Line Checklist** at the end.

---

## 1. Title Templates (Strictly 7–11 Words, Crisp and Authoritative!)

- **Template 1 (First Choice for Sub-Genres A/B, 51.1% Share)**:
  > `[BrandName / ModelV2 / Model++]: [Powerful Action/Principle] for [General CV/ML Task]`
  > *Example*: `Octree-GS: Towards Consistent Real-Time Rendering With LOD-Structured 3D Gaussians` (9 words)
  > *Example*: `UniDepthV2: Universal Monocular Metric Depth Estimation Made Simpler` (8 words)
- **Template 2 (Direct Principle Statement, 16.4% Share)**:
  > `[Core Unified Principle/Mechanism] for [Broad Task/Domain]`
  > *Example*: `Frequency-Aware Feature Fusion for Dense Image Prediction` (7 words)
- **Template 3 (Theoretical Breakthrough / Survey Two-Part Colon, 16.9% Share)**:
  > `[Bold Claim or Field Topic]: [Specific Theoretical Framework / A Survey and Outlook]`
  > *Example*: `Beyond Fixed False Discovery Rates: Post-Hoc Conformal Selection With E-Variables` (10 words)
- **Template 4 (Rethinking / Trend Manifesto, 4.6% Share)**:
  > `Towards / Rethinking [Grand Vision/ML Goal] With / via [Core Mechanism]`
  > *Example*: `Towards Universal Modal Tracking With Online Dense Temporal Token Learning` (10 words)

---

## 2. Abstract Sentence-by-Sentence Fill-in-the-Blank Template (Strictly 190–235 Words, 8–10 Sentences, Single Paragraph, No Citations, No Heavy Equations)

```text
[S1 Anchor Fundamental Task & Core Value (~20–25 words)]
[Fundamental Vision/ML Task] ([ACRONYM]) is a cornerstone capability for [Broad Application 1], [Application 2], and [Application 3].
(Or compact background + pain point combined: Despite remarkable advances in [Mainstream Paradigm], achieving [Generalizable/Accurate/Efficient Goal] in [Task] remains a fundamental challenge.)

[S2 Set Up Mainstream Paradigm & Core Pain Point 1 (~25–30 words)]
Existing [Paradigm A] methods primarily rely on [Common Assumption/Practice], which inevitably suffer from [Structural/Theoretical Failure 1] due to [Underlying Root Cause 1].

[S3 Deepen Core Pain Point 2 (~20–25 words if dual bottlenecks exist; skip if single root cause)]
Meanwhile / Furthermore, [Paradigm B or Naive Extension] overlooks [Underlying Root Cause 2, e.g., cross-camera ambiguity / high-frequency boundary loss / memory-budget fairness], hindering scalability and zero-shot generalization across diverse domains.

[S4 Formally Introduce Proposed Solution & Unified Principle (~20–25 words; #1 corpus sentence opener)]
To address these limitations, in this paper, we propose [MethodName], a [unified / versatile / principled] framework for [Specific General Task].

[S5 Core Mechanism 1 — Directly Dismantle Root Cause 1 (~25–30 words)]
Specifically, we first introduce [Module/Principle 1] ([M1]), which [exact mathematical/structural operation] to explicitly resolve [Root Cause 1] [without incurring heavy overhead / while preserving X].

[S6 Core Mechanism 2 — Directly Dismantle Root Cause 2 (~25–30 words)]
Second / Furthermore, we design [Module/Principle 2] ([M2]) to [couple / regularize / distill / adapt] [Representation A] and [Representation B], enabling [key structural or generalization capability].

[S7 Theoretical Guarantee / Scaling Capability / Cross-Task Generality (~20–25 words)]
[Sub-Genre A/B] Equipped with these designs, [MethodName] seamlessly scales to [Scale/Modalities] and generalizes across [Multi-Tasks / Diverse Backbones].
[Sub-Genre C Theory] Theoretically, we prove that [MethodName] enjoys [exact finite-sample guarantee / optimal O(·) convergence rate] under mild assumptions.

[S8 Cross-Benchmark & Downstream Empirical Victory (~25–30 words; emphasize breadth & milestone leaps, avoid cluttering with granular decimals!)]
Extensive experiments across [N] [diverse benchmarks / zero-shot and non-zero-shot tasks] demonstrate that [MethodName] consistently outperforms state-of-the-art methods, achieving [landmark edge, e.g., >100× compression / 2× faster training / ranking 1st across 16 benchmarks] and significantly benefiting downstream [Application].

[S9 Open-Source Code & Project Page Declaration (~12–18 words; 47.7% of TPAMI abstracts end right here!)]
The source code and pretrained models are publicly available at https://github.com/[user]/[repo].
```

---

## 3. Index Terms Template (4–5 Terms, IEEE Computer Society Style)

```text
Index Terms—[Core Task, e.g., Dense image prediction], [Foundation/Paradigm, e.g., vision-language models], [Core Mechanism/Theory, e.g., frequency-aware feature fusion], [Generality/Setting, e.g., zero-shot generalization].
```
> **Verification Rules**: 4–5 terms is cleanest; capitalize the first letter of the first term and preserve proper nouns/acronyms in uppercase (e.g., `3D`, `VLM`, `GNN`), keep all else lowercase, separate with commas, and end with a period `.`; alphabetize cleanly for the camera-ready version.

---

## 4. Section 1. INTRODUCTION Paragraph-by-Paragraph Fill-in-the-Blank Template (Target: 1,300–1,700 Words, ~1.8–2.4 Pages)

### Paragraph 1: Disciplinary-Height Background + Task Definition + Broad Value (180–240 Words)
```text
[Broad AI/CV/PR Problem], which aims to [precise one-sentence definition of core problem], is fundamental to machine intelligence and visual understanding [1]–[4]. Accurate and generalizable [Task] serves as an indispensable building block for a wide spectrum of downstream applications, including [App 1], [App 2], [App 3], and [App 4] [5]–[8].
```

### Paragraph 2: Evolution of Technical Paradigms in the Domain (220–280 Words)
```text
Over the past decade, research on [Task] has progressed through several major paradigms. Early [classical / task-specific] approaches [9]–[12] primarily relied on [handcrafted priors / closed-world assumptions], which struggled to scale to complex real-world environments. More recently, driven by [deep hierarchical representations / foundation models / large-scale generative priors] [13]–[18], [Paradigm A] and [Paradigm B] have achieved impressive progress on standard benchmarks.
```

### Paragraph 3: Deep Mechanistic Diagnosis of Root Causes (Soul of the Introduction! 350–450 Words + Mandatory Fig. 1!)
```text
Despite these encouraging advances, our systematic analysis reveals that existing methods remain fundamentally constrained by [two/three] underlying bottlenecks, as illustrated in Fig. 1:
1) [Short Title of Root Cause 1, e.g., Metric Scale Ambiguity Across Cameras / Intra-Category High-Frequency Disturbance]: [First present your microscopic diagnosis, frequency/geometric analysis, or quantitative audit observation]. Existing [Paradigm A] methods [pinpoint why their underlying mathematical assumption or architecture fails at the root] [19], [20], inevitably leading to [concrete degradation consequence 1].
2) [Short Title of Root Cause 2, e.g., Weak Generalization Beyond Closed Benchmarks / Unstructured Context Waste]: Although recent efforts [21], [22] attempt to alleviate this issue via [prior patching strategy], they still [explain why this treats symptoms rather than root causes, lacks generality, or incurs prohibitive compute], which prevents [key desired property 2].
(Optional 3) [Short Title of Root Cause 3, e.g., Evaluation Protocol Inconsistency / Rigid Theoretical Assumptions]: ...)
```

### Paragraph 4: Proposed Unified Principle and Core Design Mapping (280–350 Words)
```text
To overcome these fundamental barriers, in this paper, we propose [MethodName], a [simple / unified / theoretically grounded] paradigm for [Task]. Our key insight is that [distill the unified principle in one sentence under 35 words!]. Guided by this insight, [MethodName] is structured around [two/three] orthogonal and tightly synergetic components. First, to eliminate [Root Cause 1], we formulate [Module/Principle 1], which [explain in equation-free intuition how it strikes the root cause]. Second, to resolve [Root Cause 2], we introduce [Module/Principle 2] that [intuitive mechanism summary]. [For Sub-Genre C add one sentence of theoretical guarantee: Furthermore, we establish rigorous theoretical guarantees showing that ...] Benefiting from its generality, [MethodName] can be seamlessly integrated into diverse [backbones / tasks / downstream pipelines].
```

### Paragraph 5 (★ Dedicated Declaration for Sub-Genre B Conference Extensions! Skip If Not an Extension; ~200–300 Words)
```text
A preliminary version of this work appeared in [Conference Name, e.g., CVPR 2024 / ECCV 2024] as [OldName] [xx]. Compared to the conference version, this journal article substantially extends our prior work in the following major aspects:
(1) [Substantive Architectural Simplification/Upgrade] We revisit and simplify the [original module/coupling] by introducing [New Mechanism 1], making [MethodName] simultaneously simpler, more computationally efficient, and significantly more accurate than [OldName].
(2) [New Problem Dimension / Theoretical Depth] We extend the framework from [original narrow scope] to [new task / unified multimodal setting / rigorous theoretical convergence proof (Theorems 1–3)].
(3) [Large-Scale Cross-Backbone & Deep Diagnostic Validation] We conduct substantially expanded evaluations across [N new benchmarks], [M diverse foundation backbones], zero-shot in-the-wild stress tests, downstream applications, and exhaustive ablation studies to thoroughly dissect why and when each component works.
```

### Paragraph 6: Explicit Contribution List (Recommended: 3–4 Items; 4–5 for Extensions / Foundation Models; ~220–300 Words)
```text
In summary, the main contributions of this paper are as follows:
• [Unified Framework / New Paradigm Positioning]: We propose [MethodName], a general [and theoretically grounded] framework for [Task] that fundamentally resolves [Core Dilemma] via [Unified Principle].
• [Core Mechanism 1]: We design [Module 1 Name] ([M1]) to [exact technical/mathematical mechanism], directly addressing [Root Cause 1] while maintaining [efficiency/simplicity advantage].
• [Core Mechanism 2 or Theory / Benchmark]: We introduce [Module 2 / Theoretical Guarantee / Large-Scale Dataset], which [exact contribution solving Root Cause 2].
• [Cross-Task / Cross-Benchmark / Downstream Empirical Insight]: Extensive experiments across [N] benchmarks, [M] diverse tasks/backbones, and real-world downstream applications verify that [MethodName] establishes new state-of-the-art performance and reveals [key reusable scientific takeaway].
```
*(Note: Only 8.3% of recent TPAMI papers include a roadmap paragraph; regular papers can omit it and proceed directly to Section 2!)*

---

## 5. Section 2. RELATED WORK (Encyclopedic Literature Template | Used Standalone by 78.5% of TPAMI Papers, 1,000–1,600 Words)

```text
2 RELATED WORK

2.1 [Thread 1: Core Task Evolution Panorama, e.g., Monocular Depth & Surface Normal Estimation]
[Macro Classification Opener] Existing methods for [Task] can be broadly grouped into three paradigms: [Group A], [Group B], and [Group C].
[Lineage Walkthrough + Past 3 Years Coverage] Early [Group A] works [23]–[27] ... Subsequently, [Group B] approaches [28]–[34] advanced the field by ... Most recently, [Group C] methods [35]–[42] (e.g., [Recent CVPR/ICCV/TPAMI Works]) explored ...
[Shared Bottleneck Critique] Nevertheless, these approaches still suffer from [common structural/theoretical limitation].
[Mandatory Pivot Back to Ours!] Distinct from these works, our [MethodName] explicitly [draw a crisp one-sentence innovation boundary].

2.2 [Thread 2: Core Foundational Paradigm / Backbone, e.g., Vision Foundation Models / 3D Gaussian Splatting / Conformal Selection]
[Strictly follow the 4-step pattern: Macro Classification → Lineage Exemplars → Bottleneck Diagnosis → Contrast With Ours.]

2.3 [Thread 3: Closest Direct Competitors or Cross-Cutting Mechanisms, e.g., Frequency-Domain Learning / Parameter-Efficient Tuning]
[Confront closest competitors directly! Explicitly contrast design philosophies, explaining why prior works cannot be directly transplanted and highlighting our generational edge in generality, theory, or efficiency.]
(Strong Bonus: Include a lightweight Taxonomy Comparison Table using ✓/✗ to contrast capability coverage against classic paradigms at a glance!)
```

---

## 6. Section 3. METHODOLOGY (Distilled Template | Median 13 Equations, 34.7% With Algorithm, 19.6% With Theorem)

```text
3 METHODOLOGY

3.1 Problem Formulation and Preliminaries
Let $\mathcal{D} = \{(\mathbf{X}_i, \mathbf{Y}_i)\}_{i=1}^{N}$ denote [data distribution / task setup], where $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ represents [input] and $\mathbf{Y}$ denotes [target]. Formally, our objective is to learn a generalizable mapping $f_\theta: \mathbf{X} \mapsto \hat{\mathbf{Y}}$ by optimizing:
    [Eq. (1): Core mathematical objective or generative/geometric constraint]
where [rigorously define every newly introduced mathematical symbol one by one].
[If preliminaries are needed] Briefly, conventional [Paradigm] computes [Eq. (2)], which exposes [exact mathematical bottleneck motivating Section 3.3].

3.2 Overview of [MethodName]
As illustrated in Fig. 2, [MethodName] establishes a unified pipeline comprising [Module 1] and [Module 2]. Given an input $\mathbf{X}$, [walk through the tensor flow and inter-module collaboration from left to right alongside Fig. 2 in 150–220 words].

3.3 [Module/Principle 1 Name] (Mapped to Intro Root Cause 1)
[Motivation Callback] To directly eliminate [Root Cause 1], we design [M1] (Fig. 2(b)).
[Core Mathematical Formulation] Given feature representation $\mathbf{F} \in \mathbb{R}^{N \times D}$, [M1] computes:
    [Eq. (3) – Eq. (6): Core equations; express routine layers via compact operators]
[Mechanistic Intuition Wrap-Up] Unlike [naive operation], Eq. (6) explicitly guarantees [key geometric/frequency/statistical property].

3.4 [Module/Principle 2 Name] (Mapped to Intro Root Cause 2)
[Same structure as 3.3: Motivation Callback → Core Mathematical Formulation → Intuition Wrap-Up]
[Insert Proposition/Theorem here for Sub-Genre C or theory-backed work]
Theorem 1 ([Core Property / Convergence Rate / Coverage Guarantee]): Under Assumptions 1–2, for any ..., the proposed [MethodName] satisfies:
    [Eq. (K): Rigorous mathematical inequality or asymptotic complexity bound]
Proof Sketch: [Provide 4–6 lines of core proof intuition in the main text; move full rigorous proof to Appendix A.]

3.5 Training Objective, Algorithm, and Complexity Analysis
We jointly optimize [MethodName] with the composite loss:
    $\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{task}} + \lambda_1 \mathcal{L}_{\text{reg1}} + \lambda_2 \mathcal{L}_{\text{reg2}}$   (Eq. M)
[If involving iterative/inference/optimization loops, insert Algorithm 1 pseudocode block]
Complexity Analysis: Compared with [Baseline]'s $\mathcal{O}(N^2 D)$ time and memory complexity, [MethodName] reduces the overhead to $\mathcal{O}(N D)$ (verified empirically in Table V).
```

---

## 7. Section 4. EXPERIMENTS (Cross-Benchmark Layout, 3 Standard Table Skeletons, Captions, and Discussion Templates)

### 1. Standard Experimental Subsection Layout
- `4.1 Experimental Setup` (Multi-benchmark dataset inventory & split table `TABLE I`, evaluation metric definitions, implementation details, random seeds, fair-protocol statement)
- `4.2 Comparisons With State-of-the-Art Methods` (Multi-benchmark/multi-task main comparison tables `TABLE II–III` + qualitative zoom-in visual comparison figures)
- `4.3 Zero-Shot Generalization, Cross-Backbone & Downstream Applications` (Showcasing TPAMI-grade breadth and generality!)
- `4.4 Ablation Studies and Diagnostic Analysis` (Component-wise ablation matrix `TABLE IV` + internal design alternatives + hyperparameter sensitivity curves + feature/spectral visualizations)
- `4.5 Computational Complexity and Efficiency Analysis` (Efficiency trade-off table `TABLE V` + Pareto scatter plot)

### 2. Three Core TPAMI Standard Table Skeletons (Ready to Plug In!)

#### (1) Multi-Benchmark Grouped SOTA Main Comparison Skeleton (`TABLE II`)
> **TABLE II**  
> QUANTITATIVE COMPARISON WITH STATE-OF-THE-ART METHODS ACROSS [BENCHMARK 1], [BENCHMARK 2], AND ZERO-SHOT [BENCHMARK 3]. METHODS ARE GROUPED BY BACKBONE/PARADIGM. **BOLD** AND <u>UNDERLINE</u> DENOTE THE BEST AND SECOND-BEST RESULTS, RESPECTIVELY.

| Paradigm / Backbone | Method | Venue | Bench 1: Metric A ↑ | Metric B ↓ | Bench 2: Metric A ↑ | Zero-Shot Bench 3 ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *Specialist / CNN* | Baseline-A [xx] | CVPR'23 | 78.4 | 0.142 | 74.1 | 61.5 |
| *Specialist / ViT* | Baseline-B [xx] | ICCV'23 | 81.2 | 0.121 | 77.8 | 66.2 |
| *Foundation / Generalist* | Baseline-C [xx] | CVPR'24 | 83.6 | 0.105 | 80.4 | 73.8 |
| *Conference Version* | OldName V1 [xx] | ECCV'24 | <u>84.5</u> | <u>0.098</u> | <u>81.6</u> | <u>75.4</u> |
| **Unified (Ours)** | **[MethodName]** | **Ours** | **87.2** | **0.081** | **84.9** | **80.6** |

#### (2) Component Ablation & V1 → V2 Evolution Breakdown Skeleton (`TABLE IV`)
> **TABLE IV**  
> ABLATION STUDY OF EACH PROPOSED COMPONENT ON [BENCHMARK 1] AND ZERO-SHOT [BENCHMARK 3] (MEAN ± STD OVER 3 RUNS).

| Variant | Module 1 | Module 2 | Loss / Strategy | Params (M) ↓ | Latency (ms) ↓ | Bench 1 ↑ | Zero-Shot ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (or V1) | — | — | — | 45.2 | 31.4 | 84.5 ± 0.18 | 75.4 ± 0.24 |
| + Module 1 | ✓ | — | — | 38.6 | 24.1 | 85.8 ± 0.15 | 77.9 ± 0.20 |
| + Module 2 | — | ✓ | — | 46.1 | 32.0 | 85.4 ± 0.16 | 77.2 ± 0.21 |
| + M1 + M2 | ✓ | ✓ | — | 39.4 | 24.8 | <u>86.6 ± 0.12</u> | <u>79.5 ± 0.17</u> |
| **Full (Ours)** | **✓** | **✓** | **✓** | **39.4** | **24.8** | **87.2 ± 0.11** | **80.6 ± 0.15** |

#### (3) Computational Efficiency & Scalability Comparison Skeleton (`TABLE V`)
> **TABLE V**  
> COMPARISON OF MODEL SIZE, COMPUTATIONAL COST, STORAGE, AND INFERENCE SPEED ON A SINGLE NVIDIA A100 GPU.

| Method | Params (M) ↓ | FLOPs (G) ↓ | Peak Mem (GB) ↓ | Throughput (FPS) ↑ | Primary Metric ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Strong-SOTA-1 [xx] | 124.5 | 286.4 | 11.2 | 18.4 | <u>83.6</u> |
| **[MethodName] (Ours)** | **39.4** | **82.7** | **3.6** | **64.2** | **87.2** |

### 3. Self-Contained Figure Caption Templates (Median Target: 30–38 Words)
- **Fig. 1 Page-1 Teaser**:
  > `Fig. 1. Overview of [MethodName] compared against state-of-the-art methods across [N] benchmarks. Left: Radar/Pareto comparison highlighting consistent gains in both zero-shot accuracy and efficiency. Right: Representative qualitative improvements in [challenging scenario].`
- **Fig. 2 Overall Architecture**:
  > `Fig. 2. Overall framework of [MethodName]. (a) Unified pipeline mapping input X to output Y. (b) Detailed structure of [Module 1], implementing Eqs. (3)–(6). (c) Mechanism of [Module 2] for [key function].`
- **Qualitative Visual Comparison**:
  > `Fig. 6. Qualitative comparisons on challenging scenes from [Dataset]. Red/amber zoom-in boxes highlight fine-grained details where existing SOTA methods suffer from [artifact/blur/drift], whereas [MethodName] produces noticeably sharper and more consistent predictions.`

### 4. "Four-Step Attribution Paragraph" Fill-in-the-Blank Template for Result Discussion
```text
[Step 1 Core Takeaway] Table II demonstrates that [MethodName] establishes consistent state-of-the-art performance across both in-domain and zero-shot benchmarks.
[Step 2 Anchor Key Gain Numbers] Specifically, compared to the strongest foundation baseline [Baseline-C] and our conference predecessor [OldName V1], [MethodName] improves [Metric A] by [+3.6] and [+2.7] on [Bench 1], while widening the zero-shot margin to [+5.2] on [Bench 3] with [21% fewer parameters] (Table V).
[Step 3 Mechanistic & Visual Attribution] This substantial gain stems directly from [Module 1]'s ability to [mathematical/geometric/frequency root-cause explanation]. As corroborated in the zoom-in views of Fig. 6 and the ablation rows of Table IV, removing [Module 1] causes [specific degradation behavior], confirming that [core insight].
[Step 4 Boundary & Deeper Reflection] Notably, we observe in [extreme condition] that [specific minor limitation], which we further analyze in Section 5.
```

---

## 8. Section 5. DISCUSSION & LIMITATIONS (Optional Standalone Section, 24.7% Adoption) & Section 6. CONCLUSION (Median 182 Words, 6–9 Sentences)

### Core Discussion & Limitations Template
```text
5 DISCUSSION AND LIMITATIONS
Despite its strong performance across diverse benchmarks, [MethodName] exhibits two primary limitations that merit further investigation. First, under extreme [boundary condition, e.g., severe motion blur / ultra-sparse observations / adversarial distribution shifts], [honest failure analysis with reference to Fig. X failure cases]. Second, [computational/data/theoretical assumption boundary, e.g., reliance on large-scale pretraining or specific calibration assumptions]. Addressing these bottlenecks via [concrete technical direction] represents a promising avenue for future research.
```

### Conclusion Template (Strictly Never Copy-Paraphrase the Abstract! Close in Past Tense + Elevate Scientific Insight)
```text
6 CONCLUSION
In this paper, we presented [MethodName], a unified and principled framework addressing [Core Fundamental Problem] in [Domain]. By diagnosing [Root Cause 1] and [Root Cause 2], we demonstrated that [core unified principle] provides an elegant alternative to complex ad-hoc designs. Specifically, integrating [Module 1] and [Module 2] enabled [key theoretical/structural synergy] while improving computational efficiency. Extensive evaluations across [N] benchmarks, [M] diverse tasks/backbones, and real-world downstream applications confirmed that [MethodName] not only achieves state-of-the-art performance, but also validates [reusable scientific insight for the community]. Looking forward, we plan to extend this paradigm toward [concrete future direction 1] and explore [concrete future direction 2, e.g., tighter theoretical bounds / broader multimodal generalization].
```

---

## 9. "30-Item Logic & Writing Red-Line Self-Checklist" Before Submitting to IEEE TPAMI (Essential for Every Revision!)

Before finalizing or submitting a major revision of any **IEEE TPAMI** manuscript, verify and check off every single item below:

### A. Scientific Vision, Innovation Depth & Extension Threshold (1–8)
- [ ] **1. Archival TPAMI-Grade Scope**: Does the core problem target a **fundamental, general bottleneck** in CV/PR/ML rather than a narrow patch valid only on one niche dataset?
- [ ] **2. Conference Extension Clears the "30%+ Substantive Leap" Bar** (if applicable): Are the prior conference paper and citation explicitly disclosed in the Introduction, and do the new contributions include **substantive architectural simplification/upgrade, new theory, or new task dimensions** rather than padding extra tables?
- [ ] **3. Root-Cause Diagnosis Is Evidenced**: Are the 2–3 root causes diagnosed in the Introduction backed by frequency/geometric/theoretical/data-audit evidence or Fig. 1 diagnostics?
- [ ] **4. Unified Principle Prevents Frankenstein Stitching**: Can the core unified idea be stated in one sentence, and do Intro pain points, Method modules, Ablation rows, and Conclusion claims align 100%?
- [ ] **5. Zero Overclaiming**: Is every strong claim (e.g., universal / zero-shot / optimal / real-time) backed by corresponding multi-benchmark, cross-backbone, complexity, or theorem proof?
- [ ] **6. Clear Sub-Genre Positioning**: Have you anchored the paper cleanly to one archetype (A: Generalist Paradigm/Foundation Model / B: Conference Magnum Opus Extension / C: Theoretical ML / D: Authoritative Survey/Benchmark) with matching structure and volume?
- [ ] **7. Honest Disclosure of Boundaries & Failure Cases**: Are at least 1–2 genuine limitations or failure scenarios objectively analyzed in Discussion or Conclusion?
- [ ] **8. Code / Ecosystem Reproducibility Commitment**: **68.5%** of the corpus open-sources code (**47.7%** directly in the final sentence of the Abstract)—is a clean reproducible repo and checkpoint link ready?

### B. Front Matter, Structural Skeleton & Academic Prose (9–16)
- [ ] **9. 9-Word Surgical Title**: Within **7–11 words** (median 9 words), strict Title Case, zero empty self-praise adjectives, and no trailing period?
- [ ] **10. Abstract Bullseye**: Single paragraph of **190–235 words (8–10 sentences)**, zero citations `[1]`, zero heavy equations, and every acronym spelled out on first use?
- [ ] **11. Elevated Abstract Perspective**: Avoids cluttering with granular percentage points (only 4.6% of TPAMI abstracts list tiny decimals), foregrounding unified principles, theoretical bounds, cross-task breadth, or order-of-magnitude leaps?
- [ ] **12. Precision Index Terms**: 4–5 core terms spanning task + paradigm + mechanism, IEEE CS capitalization, ending with a period `.`?
- [ ] **13. Standalone Encyclopedic Related Work**: Is `2 RELATED WORK` standalone (78.5% TPAMI standard), organized via an orthogonal taxonomy tree, with every subsection ending in a clear 1-sentence contrast pivoting back to ours?
- [ ] **14. Substantial Introduction & Crisp Contributions**: Introduction around **1,200–1,750 words**, Fig. 1 delivers immediate first-glance impact, and any explicit Contribution list stays within **3–5** substantive items?
- [ ] **15. Cut Redundant Roadmap Boilerplate**: Only 8.3% of recent TPAMI papers write `The remainder of this paper is organized as follows...`—omitted unless the section layout is unusually intricate?
- [ ] **16. Conclusion Never Paraphrases the Abstract**: Uses past tense to synthesize contributions and distills enduring scientific insights plus concrete future directions?

### C. Methodology, Experiments, Figures, Color Palettes & References (17–30)
- [ ] **17. Concise Math & Zero Notation Ambiguity**: Core numbered equations around **8–21** (more as needed for theory papers), consistent matrix/vector/scalar formatting throughout, and every symbol defined on first use?
- [ ] **18. Clear Theory & Algorithm Presentation**: Non-trivial iterative or training/inference pipelines include an **Algorithm pseudocode block** (34.7% adoption); theorems are stated cleanly in the main text with long proofs moved to Appendix (19.6% include theorems)?
- [ ] **19. Both Asymptotic & Measured Complexity**: Includes $O(\cdot)$ complexity analysis or `Params / FLOPs / Latency / FPS / Peak Mem` comparisons (63.5% coverage)?
- [ ] **20. TPAMI-Grade Experimental Breadth**: Covers multiple benchmarks (recommended 4+ benchmarks or cross-task/cross-backbone evaluations), zero-shot/OOD stress tests, and downstream application utility?
- [ ] **21. Strong, Recent, Fair Baselines**: Includes strongest recent SOTA from the past 1–2 years of CVPR / ICCV / ECCV / NeurIPS / ICML / ICLR / TPAMI, grouped fairly by backbone/protocol?
- [ ] **22. Ablations Close the Causal Loop**: Includes component-wise ablation matrix + internal alternative comparisons + hyperparameter sensitivity curves (Sub-Genre B includes V1 → V2 incremental breakdown)?
- [ ] **23. Publication-Grade Tables (Median 8 Tables)**: Captions above tables, headers marked with **`↑/↓` arrows** (54.3%), **Bold best + <u>Underline</u> second-best** (47.5%), and `mean ± std` reported for stochastic settings (21.5%)?
- [ ] **24. Result Discussion Refuses Parrot Mode**: Every table/figure walkthrough executes the four steps: "Core Takeaway → Key Gain Numbers → Root-Cause Mechanism → Visual/Ablation Corroboration"?
- [ ] **25. Soft Pastel Architecture Palette**: Diagram boxes use TPAMI's measured pastel fills (`#E4F4DC`, `#FCF4CC`, `#DCECF4`, `#FCE4D4`, `#DCE4F4`) with crisp thin borders (`#142C54` / `#4474C4` / `#548434`), zero garish neon fills?
- [ ] **26. Clear Visual Hierarchy in Line/Radar Plots**: Proposed method (Ours) stands out in high-contrast Deep Crimson Red **`#C40404`** bold solid line + solid markers, clearly separated from blue/purple/green/orange baselines via distinct linestyles?
- [ ] **27. Zoom-Ins & Self-Contained Captions**: Qualitative visuals include red/amber zoom-in insets; all figure captions are ~**30–38 words** and self-contained; in-figure labels remain ≥ 7.5–8 pt after scaling to single-column (3.5 in) / double-column (7.16 in)?
- [ ] **28. Crisp Vector Export Zero Blur**: All architecture diagrams, line plots, and bar charts exported as vector `.pdf`/`.eps`, and raster visual figures at ≥ 300–600 DPI?
- [ ] **29. Reference Volume & Recency Meet Standard**: Regular papers **70–110 refs** (corpus median **88**, surveys 170–350+), **~45% from the last 3 years and ~65%–75% from the last 5 years**, adequately citing *IEEE TPAMI* papers and recent top-conference competitors?
- [ ] **30. Flawless IEEE Citation Style & Preprint Cleanup**: Numbered sequentially by appearance; consecutive ranges formatted `[1]–[5]` and non-consecutive as `[1], [3]` (never `[1, 3]`); never use `[12]` as a sentence subject; all published arXiv preprints updated to official venues?
