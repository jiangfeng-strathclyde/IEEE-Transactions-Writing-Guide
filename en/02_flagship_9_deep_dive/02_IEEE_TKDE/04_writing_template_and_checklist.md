# Word-for-Word Writing Templates and Pre-Submission Revision Self-Check List for IEEE TKDE

> **How to Use This Manual**:
> - **Drafting from Scratch with Zero Experience**: Fill in the prompts inside `[square brackets]` sentence by sentence from start to finish to build an English paper skeleton fully aligned with the logic, formal rigor, and RQ-driven empirical paradigm of a **classic 14-page IEEE TKDE Regular Paper**.
> - **Targeted Revision of an Existing Draft**: Place your draft paragraph-by-paragraph alongside the templates, checking the "logical purpose" of each sentence and auditing every item in the **30-Item TKDE Pre-Submission Red-Line Checklist** at the end.
> - **Dual-Track Adaptation Tags**: `[Track A]` applies to Data Mining / Recommender Systems / Graph Learning / Time Series / LLM-for-Data papers; `[Track B]` applies to Database Systems / Vector Retrieval Indexing / Streaming Graph Algorithms / Trajectory Data Management papers.
> - **Related Work Placement Reminder**: Both **Pattern A (front-placed `Section 2 Related Work`)** and **Pattern B (rear-placed `Section 5 Related Work` right before Conclusion)** prevail at TKDE; the template below provides modular sections so you can swap Section 2 and Section 5 in one step!

---

## 1. Title Templates | Golden Length: 8–12 Words, 52.7% With Colon

- **Template 1 (Acronym + Colon — #1 in the corpus, 33.2%)**:
  > `[Model/SystemAcronym]: [Core Mechanism] for [Specific Data/Knowledge Task]`
  > *Published example*: `CoLLM: Integrating Collaborative Embeddings Into Large Language Models for Recommendation`
- **Template 2 (Method + `for` + Task/Data Structure — 29.5%)**:
  > `[Core Algorithm/Framework] for [Specific Task] in/over [Data Structure/Setting]`
  > *Published example*: `Dual Test-Time Training for Out-of-Distribution Recommender System`
- **Template 3 (Two-Part Colon — Trade-Off Reflection / Unified Paradigm, 19.5%)**:
  > `[Core Trade-Off / Unified Paradigm]: [Specific Mechanism or Revisiting Perspective] for [Task]`
  > *Published example*: `One Fits All: General Mobility Trajectory Modeling via Masked Conditional Diffusion`
- **Template 4 (Task + `via/with` + Mechanism — 9.1%)**:
  > `[Improving/Enhancing Task] via/with [Core Mechanism 1] and [Core Mechanism 2]`
  > *Published example*: `Enhancing Hyperedge Prediction With Context-Aware Self-Supervised Learning`

---

## 2. Abstract Sentence-by-Sentence Fill-in-the-Blank Template | Strictly 180–230 Words, 8–10 Sentences, Single Paragraph, No Citations, No Equations

```text
[S1 Context Anchor + Task Value (~18–24 words)]
[Specific Task] ([ACRONYM]) plays a crucial role in [Real-World Application 1], [Application 2], and [Application 3].

[S2 Existing Mainstream Paradigm + Hidden Assumption or Limitation Pivot (~22–28 words)]
Existing [paradigm, e.g., GNN-based / LLMRec / streaming counting / hybrid indexing] methods primarily [rely on X / assume ideal condition Y], which [achieves progress in Z] yet overlooks [critical data/structural characteristic].

[S3 Deepening Core Pain-Point Root Causes (~22–28 words; can merge with S2 if pain points are concise)]
However, in real-world [large-scale / dynamic / heterogeneous / streaming] scenarios, [Root Cause 1, e.g., distribution shift / duplicate edges / missing collaborative signals] and [Root Cause 2, e.g., high inference latency / magnitude heterogeneity] inevitably lead to [concrete degradation or inefficiency].

[S4 Overall Proposed Solution (~20–25 words; IEEE official issues recommend "In this article")]
To address these challenges, in this article, we propose [MethodName], a [core positioning, e.g., heterogeneity-aware / self-supervised / duplicate-edge-aware] framework for [Specific Task].

[S5 Core Mechanism 1 — Striking Root Cause 1 (~24–30 words)]
Specifically, we first design a [Module/Component 1] to [exact technical operation], effectively capturing [Key Structural Property 1] while mitigating [Root Cause 1].

[S6 Core Mechanism 2 — Striking Root Cause 2 (~24–30 words)]
Furthermore, we introduce a [Module/Component 2] that [exact mechanism, e.g., aligns collaborative embeddings / dynamically routes queries / performs bucket-based priority sampling], thereby addressing [Root Cause 2] without [heavy overhead or unrealistic prior].

[S7 Theoretical Guarantee or Complexity/System Advantage (~18–24 words; flash your sword here if you have theory or speedup!)]
Moreover, we provide rigorous theoretical analysis proving [unbiasedness / variance bounds / fairness-informativeness / linear scalability] of [MethodName] (or: By doing so, [MethodName] significantly reduces [time/memory complexity] while maintaining high accuracy).

[S8 Multi-Dataset Experimental Validation & Core Conclusion (~20–26 words; TKDE rarely packs decimals here, focusing instead on sweeping multi-dataset superiority)]
Extensive experiments on [N] real-world datasets demonstrate that [MethodName] consistently outperforms state-of-the-art baselines in terms of both effectiveness and efficiency (optional: achieving up to [X× speedup] on large-scale benchmarks).

[S9 Open-Source Code & Dataset Statement (~12–16 words; 24.8% place this in the abstract's final sentence; omit and close with S8 if placed in an Intro footnote)]
Our source code and datasets are publicly available at https://github.com/[user]/[repo].
```

---

## 3. Index Terms Template | 4–5 Terms, IEEE CS Standard

```text
Index Terms—[Domain Broad Category, e.g., Recommender systems], [Specific Task/Data Type, e.g., out-of-distribution recommendation], [Core Paradigm, e.g., large language models], [Key Mechanism, e.g., test-time training], [Optional 5th Term, e.g., contrastive learning].
```
> **Verification Rules**: 4–5 terms is optimal; capitalize only the first word's initial letter and keep the rest lowercase except proper nouns and standard all-caps acronyms (`LLMs`, `GNNs`, `SQL`, `OOD`); separate with commas and end with a period `.`; for final submission, sort alphabetically (A–Z) per official IEEE preference or order clearly by thematic importance.

---

## 4. Section 1. INTRODUCTION — Paragraph-by-Paragraph Fill-in-the-Blank Template | Target: 1,200–1,600 Words

### Paragraph 1: Macro Scenario + Task Definition + Practical Data Value (160–220 Words)
```text
With the rapid proliferation of [e-commerce platforms / IoT sensor networks / large-scale knowledge bases / urban mobility systems], [Specific Task] ([ACRONYM]) has become a cornerstone of modern data mining and knowledge engineering [1]–[3]. Formally, [ACRONYM] aims to [clear one-sentence definition of the task and its data object] [4], [5]. Accurate and scalable [ACRONYM] directly powers high-impact applications such as [App 1], [App 2], and [App 3] [6]–[8].
```

### Paragraph 2: Evolution of Existing Paradigms and Shared Progress (220–300 Words)
```text
Over the past decade, substantial research efforts have been devoted to [ACRONYM], evolving from [traditional paradigm, e.g., matrix factorization / rule-based graph mining / linear statistical models] [9]–[12] to [modern deep learning / GNN / foundation model paradigm] [13]–[17]. Traditional approaches typically rely on [handcrafted heuristics / strict linear or static assumptions], which struggle to model complex nonlinear interactions in large-scale data [11], [12]. More recently, [deep neural / LLM-empowered / learned index] methods [13]–[17] have achieved remarkable accuracy gains by [core strength of recent SOTA].
```

### Paragraph 3: Deep Dissection of Core Data-Structure Pain Points + Fig. 1 Empirical Hook (350–500 Words — Soul of the Introduction!)
```text
Despite these encouraging advances, deploying existing [ACRONYM] methods in real-world data engineering scenarios still confronts [two/three] fundamental bottlenecks, as empirically illustrated in Fig. 1.

1) [Crisp Short Title for Pain Point 1, e.g., Missing Collaborative Signals in Warm Scenarios / Breakdown of IID Assumption / Duplicate-Edge Bias]: Most existing studies [18]–[20] implicitly assume [Ideal Assumption 1] or focus exclusively on [Partial Signal A]. However, real-world data exhibit [Concrete Data Property 1]. As shown in Fig. 1, when evaluated under [challenging slice, e.g., warm-start users / distribution shift / duplicate edge streams], representative SOTA [Baseline X] suffers a sharp performance drop of [concrete observation], exposing [Root Cause 1].

2) [Crisp Short Title for Pain Point 2, e.g., Scalability and Inference Bottleneck / Heterogeneity and Cardinality Sensitivity]: Although recent works [21], [22] attempt to alleviate this issue via [Prior Patch], they still incur [quadratic complexity / expensive autoregressive decoding / high estimation variance / sensitivity to attribute cardinality], rendering them impractical for [million-scale graphs / real-time online serving].
```

### Paragraph 4: Proposed Solution and 1-to-1 Core Intuition Mapping (250–350 Words)
```text
To simultaneously overcome the above challenges, in this article, we propose [MethodName], a [core characterization] framework for [Specific Task]. Our key insight is that [one sentence nailing your core data-structure or algorithmic insight!]. Driven by this insight, [MethodName] consists of [two/three] tightly coupled components: First, to tackle [Pain Point 1], we design [Component 1], which [equation-free core working intuition]. Second, to resolve [Pain Point 2], we develop [Component 2] that [core working intuition], achieving [efficiency / robustness / theoretical property]. Furthermore, we establish [theoretical guarantee / complexity bound] demonstrating that [MethodName] guarantees [key property] with [linear / sub-linear] overhead.
```

### Paragraph 5: Explicit Contributions List (Strictly 3 or 4 Bullets, 200–280 Words)
```text
In summary, the main contributions of this work are highlighted as follows:
• [Problem Insight & New Paradigm Positioning]: We identify and empirically verify the fundamental bottleneck of [Root Cause 1 & 2] in [Task], and formulate [Formalized New Problem Setting] to bridge this gap.
• [Core Model / Algorithmic Architecture Innovation]: We propose [MethodName], featuring [Module 1] to [resolve Root Cause 1] and [Module 2] to [resolve Root Cause 2] with low computational overhead.
• [Theoretical / Complexity Guarantee (Strongly recommended as standalone Bullet 3 if applicable!)]: We provide rigorous theoretical analysis proving [unbiasedness / variance bound / convergence / fairness-informativeness] and derive an explicit [Big-O time/space complexity] demonstrating linear scalability.
• [Multi-Dataset RQ-Driven Empirical Proof]: Extensive experiments across [N] real-world benchmarks demonstrate that [MethodName] consistently outperforms state-of-the-art methods in both accuracy and efficiency. Our implementation is publicly released at https://github.com/[user]/[repo].
```
> *Note: Only 11.9% of TKDE papers include "The remainder of this paper is organized as follows..."—under the 14-page budget, you can omit this boilerplate paragraph directly!*

---

## 5. Section 2 (or Section 3). PRELIMINARIES AND PROBLEM DEFINITION

```text
2 PRELIMINARIES AND PROBLEM DEFINITION

In this section, we first summarize the key notations used throughout this article in Table I, and then formally define our research problem.
```

#### Standard Notation Summary Table Skeleton (`TABLE I` — Appears 90 Times in the Corpus; Huge Favorite of TKDE Reviewers!)
> **TABLE I**  
> SUMMARY OF MAIN NOTATIONS USED IN THIS ARTICLE.

| Notation | Description |
| :---: | :--- |
| $\mathcal{G} = (\mathcal{V}, \mathcal{E})$ | Input graph / interaction network with node set $\mathcal{V}$ and edge set $\mathcal{E}$ |
| $\mathbf{X} \in \mathbb{R}^{N \times d}$ | Node / item feature matrix of dimension $d$ |
| $\mathcal{U}, \mathcal{I}, \mathbf{R}$ | User set, item set, and observed interaction matrix |
| $\mathbf{h}_v^{(l)}$ | Hidden representation of node $v$ at the $l$-th layer |
| $\lambda_1, \lambda_2$ | Trade-off hyperparameters balancing auxiliary losses |

```text
Definition 1 ([Core Data Structure Definition, e.g., Streaming Bipartite Graph / Multi-Scale Time Series]). Let [rigorous symbolic definition of the data object and its attributes]...

Problem 1 ([Formal Problem Definition, e.g., OOD Sequential Recommendation / Hybrid ANNS]). Given [input sets and constraints], our objective is to learn a mapping $f_\Theta(\cdot)$ (or design an algorithm $\mathcal{A}$) that outputs [target prediction / retrieved set / count estimate], so as to optimize [formal objective Eq. (1)] subject to [system / privacy / complexity constraints].
```

---

## 6. Section 3 (or Section 4). METHODOLOGY (10–21 Equations + Pseudocode + Complexity!)

```text
3 METHODOLOGY

3.1 Overview
As illustrated in Fig. 2, [MethodName] operates in [three] cohesive stages: (1) [Stage 1], (2) [Module 1 tackling Root Cause 1], and (3) [Module 2 tackling Root Cause 2]. [Walk through the full left-to-right data flow of Fig. 2 in 150–200 words.]

3.2 [Core Module 1 Name] (Mapped strictly 1-to-1 to Intro Pain Point 1!)
[Motivation sentence] To overcome [Pain Point 1] caused by [limitation of prior methods], we introduce [Module 1].
[Dense equations] Given [input tensor / graph structure], we compute ...:
    [Eq. (2) – Eq. (6): Core equations; summarize standard MLP/LayerNorm with compact notation, and define every newly introduced symbol immediately with "where ..."]
[Design intuition] By doing so, [Module 1] explicitly decouples/aligns [key structural information] without [old drawback].

3.3 [Core Module 2 Name] (Mapped strictly 1-to-1 to Intro Pain Point 2!)
[Same cadence: motivation sentence → 3–5 core equations Eq. (7)–(11) → intuition takeaway]

3.4 Optimization Objective and Algorithm Pipeline
Combining [primary task loss] and [auxiliary/regularization losses], the overall objective is formulated as:
    $\mathcal{L} = \mathcal{L}_{\text{task}} + \lambda_1 \mathcal{L}_{\text{reg1}} + \lambda_2 \mathcal{L}_{\text{reg2}}$   (Eq. 12)
The complete training / inference / indexing procedure is summarized in Algorithm 1.
```

#### Standard Pseudocode Box Skeleton (`Algorithm 1` — Present in 58.2% of Corpus!)
```text
Algorithm 1: The Overall Procedure of [MethodName]
Input:  Data/Graph G = (V, E), features X, hyperparameters (λ1, λ2, L, d).
Output: Trained model parameters Θ* (or Estimated count / Retrieved Top-K set).
1:  Initialize parameters Θ (or index / priority buckets B);
2:  for epoch t = 1 to T (or for each incoming edge e_t in stream S) do
3:      Compute [Module 1 intermediate representation] via Eqs. (2)–(5);
4:      Compute [Module 2 interaction / routing / sampling] via Eqs. (7)–(10);
5:      Evaluate composite loss L via Eq. (12) and update Θ via AdamW (or update estimate);
6:  end for
7:  return Θ* (or final output).
```

```text
3.5 Theoretical Analysis (Optional, strong bonus in 23.2% of corpus! Strongly recommended for Track B & theory-oriented Track A)
Theorem 1 ([Unbiasedness / Variance Bound / Fairness-Informativeness / Monotonic Improvement]). Under Assumption 1, [formal mathematical statement].
Proof Sketch. [Provide clear, rigorous core derivation steps; if exceeding half a page, keep the main proof skeleton here and move detailed lemmas to the Appendix.] □

3.6 Complexity Analysis (TKDE's signature mandatory subsection! 70.0% coverage across the corpus!)
Time Complexity. The time cost of [MethodName] consists of three parts: (1) [Module 1] takes $\mathcal{O}(|\mathcal{E}| d)$; (2) [Module 2] requires $\mathcal{O}(|\mathcal{V}| d^2)$ (or $\mathcal{O}(k \log N)$ per query); and (3) [Loss/Update] takes $\mathcal{O}(B d)$. Thus, the overall time complexity is $\mathcal{O}(L|\mathcal{E}|d + L|\mathcal{V}|d^2)$, which scales linearly with the number of edges $|\mathcal{E}|$ and is strictly superior to the $\mathcal{O}(|\mathcal{V}|^2 d)$ complexity of [Baseline X].
Space Complexity. Storing [embeddings / sampled buckets / lightweight adapters] requires $\mathcal{O}(|\mathcal{V}|d + |\mathcal{E}|)$ memory, remaining highly memory-efficient for large-scale datasets.
```

---

## 7. Section 4 (or Section 5). EXPERIMENTS (`RQ1–RQ4`-Driven Template & Three Core Table Skeletons)

### 1. TKDE's Signature RQ-Driven Opening
```text
4 EXPERIMENTS

In this section, we conduct extensive experiments on [N] real-world benchmarks to evaluate [MethodName]. Specifically, we aim to answer the following four research questions:
• RQ1 (Effectiveness): How does [MethodName] perform compared to state-of-the-art baselines across diverse real-world datasets?
• RQ2 (Ablation & Mechanism): How do individual components contribute to performance, and does [MethodName] truly resolve [Specific Pain Point, e.g., warm/cold gap or OOD shift]?
• RQ3 (Efficiency & Scalability): How does [MethodName] compare with baselines in runtime, inference latency, memory footprint, and scalability on large-scale data?
• RQ4 (Sensitivity & Interpretability): How sensitive is [MethodName] to key hyperparameters, and what qualitative insights can be observed from case studies?
```

### 2. Standard Subsection Organization
- `4.1 Experimental Setup` (Datasets with **Table II**, Baselines grouped by paradigm, Evaluation Metrics, Implementation Details with hardware/software specs and open-source URL)
- `4.2 Overall Performance Comparison (RQ1)` (with **Table III Master Comparison Table**)
- `4.3 Ablation Study and In-Depth Mechanism Analysis (RQ2)` (with **Table IV Ablation Table** + diagnostic slice table/figure)
- `4.4 Efficiency and Scalability Evaluation (RQ3)` (with **Table V Complexity/Runtime Table** + **Fig. 5 Log-Scale Scalability Curves**)
- `4.5 Hyperparameter Sensitivity and Case Study (RQ4)` (with **Fig. 6 Sensitivity Curves** + **Fig. 7 Case Study / Heatmap Visualization**)

### 3. Three Core Standard TKDE Table Skeletons (Plug and Play!)

#### (1) Dataset Statistics Table Skeleton (`TABLE II`)
> **TABLE II**  
> STATISTICS OF THE REAL-WORLD BENCHMARK DATASETS.

| Dataset | #Nodes / #Users | #Edges / #Items | #Interactions / Length | Density / Avg. Deg. | Feature Dim | Split Protocol |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Dataset-1 | 18,420 | 12,150 | 312,480 | 0.14% | 128 | 80/10/10 (Chrono.) |
| Dataset-2 | 54,890 | 36,710 | 1,245,900 | 0.06% | 256 | 80/10/10 (Chrono.) |
| Dataset-3 | 215,600 | 98,340 | 5,840,120 | 0.03% | 256 | 80/10/10 (Chrono.) |

#### (2) Master SOTA Comparison Table Skeleton (`TABLE III` — Includes `↑/↓`, Bold/Underline, `% Improv.`, and Significance `*`!)
> **TABLE III**  
> OVERALL PERFORMANCE COMPARISON ON THREE REAL-WORLD DATASETS (MEAN ± STD OVER 5 RUNS). THE BEST RESULTS ARE IN **BOLD**, AND THE SECOND-BEST ARE <u>UNDERLINED</u>. `*` DENOTES STATISTICALLY SIGNIFICANT IMPROVEMENT OVER THE STRONGEST BASELINE ($p < 0.05$, PAIRED $t$-TEST).

| Category | Method | Venue | Dataset 1: Metric-1 ↑ | Metric-2 ↑ | Dataset 2: Metric-1 ↑ | Metric-2 ↑ | Dataset 3: Metric-1 ↑ | Metric-2 ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Classical | Baseline-A [xx] | KDD'21 | 0.7124 ± 0.0021 | 0.6410 ± 0.0019 | 0.6845 ± 0.0024 | 0.6012 ± 0.0020 | 0.6520 ± 0.0018 | 0.4125 |
| Deep / GNN | Baseline-B [xx] | WWW'24 | 0.7580 ± 0.0016 | 0.6922 ± 0.0015 | 0.7318 ± 0.0019 | 0.6590 ± 0.0017 | 0.7014 ± 0.0020 | 0.3680 |
| Recent SOTA | Baseline-C [xx] | TKDE'25 | <u>0.7795 ± 0.0014</u> | <u>0.7185 ± 0.0013</u> | <u>0.7540 ± 0.0015</u> | <u>0.6815 ± 0.0014</u> | <u>0.7288 ± 0.0016</u> | <u>0.3412</u> |
| **Ours** | **[MethodName]** | **Ours** | **0.8162 ± 0.0011*** | **0.7548 ± 0.0010*** | **0.7894 ± 0.0012*** | **0.7180 ± 0.0011*** | **0.7655 ± 0.0013*** | **0.3085*** |
| — | *% Improv.* | — | *+4.71%* | *+5.05%* | *+4.70%* | *+5.36%* | *+5.04%* | *+9.58%* |

#### (3) Ablation Study Table Skeleton (`TABLE IV`)
> **TABLE IV**  
> ABLATION STUDY OF KEY COMPONENTS IN [METHODNAME] ON DATASET 1 AND DATASET 2.

| Variant | Dataset 1: Metric-1 ↑ | Metric-2 ↑ | Dataset 2: Metric-1 ↑ | Metric-2 ↑ | Inference Time (ms) ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **w/o Module 1** | 0.7840 (-3.95%) | 0.7210 (-4.48%) | 0.7582 (-3.95%) | 0.6850 (-4.60%) | 11.4 |
| **w/o Module 2** | 0.7935 (-2.78%) | 0.7325 (-2.95%) | 0.7690 (-2.58%) | 0.6968 (-2.95%) | 10.9 |
| **w/o Aux Loss $\mathcal{L}_{\text{reg}}$** | <u>0.8048 (-1.40%)</u> | <u>0.7436 (-1.48%)</u> | <u>0.7785 (-1.38%)</u> | <u>0.7072 (-1.50%)</u> | 12.1 |
| **[MethodName] (Full)** | **0.8162** | **0.7548** | **0.7894** | **0.7180** | **12.1** |

### 4. Self-Contained Figure Captions & "Four-Step Attribution Discussion Paragraph" Templates
- **Architecture Caption (Target: 28–36 words)**:
  > `Fig. 2. Overall framework of [MethodName]. (a) [Module 1] encodes [X] via Eqs. (2)–(5) to mitigate [Root Cause 1]. (b) [Module 2] performs [key operation] via Eqs. (7)–(10) to resolve [Root Cause 2] with linear complexity.`
- **Scalability Figure Caption**:
  > `Fig. 5. Scalability and efficiency comparison across varying data scales (20%–100% of edges) on Dataset 3. (a) Training/query runtime (log scale); (b) Peak memory footprint (GB). [MethodName] exhibits near-linear growth.`
- **Universal "Four-Step Results Attribution Discussion Paragraph" for Every Table/Figure**:
  ```text
  [Step 1 Core Finding] Table III summarizes the overall comparison across all benchmarks, showing that [MethodName] consistently achieves the best performance on every metric (p < 0.05).
  [Step 2 Exact Numeric Anchor] Specifically, [MethodName] outperforms the strongest baseline [Baseline-C] by +4.71%–5.04% on Metric-1 and reduces error by 9.58% on the largest Dataset 3.
  [Step 3 Data-Structure & Mechanism Attribution] We attribute this consistent margin to two factors: (i) unlike [Baseline-B] which overlooks [Root Cause 1], [Module 1] explicitly models [Structural Property], yielding larger gains on sparser/larger datasets; and (ii) [Module 2] prevents [Failure Mode 2], as further corroborated by the 3.95% drop when removing Module 1 in Table IV.
  [Step 4 Trade-Off / Boundary Insight] Notably, while [Baseline-C] runs slightly faster on small datasets, Fig. 5 confirms that [MethodName] scales near-linearly and achieves 3.4× lower latency once the scale exceeds 1M edges.
  ```

---

## 8. Section 5 (or Section 2). RELATED WORK (Standalone in 80.5% of Papers!)

> **Placement Choice**: Place at either **`Section 2`** (classic front-placed pattern) or **`Section 5` (immediately before Conclusion — popular KDD/VLDB/TKDE rear-placed pattern)**!

```text
5 RELATED WORK

5.1 [Lineage 1: Mainstream Paradigms of Target Task, e.g., LLM-Empowered Recommender Systems / Streaming Graph Counting]
Existing studies on [Task] can be broadly categorized into [two/three] lines of research: [Line 1] [23]–[26] and [Line 2] [27]–[31]. Early [Line 1] works ... However, they suffer from [limitation 1]. Recently, [Line 2] methods such as [Method A] [28] and [Method B] [30] have explored ... Nevertheless, they still [concrete shared bottleneck]. Different from these works, our [MethodName] explicitly [clear differentiation sentence!].

5.2 [Lineage 2: Core Enabling Techniques, e.g., Test-Time Adaptation / Contrastive Graph Learning / Hybrid Vector Indexing]
[Strictly follow the four-step cadence: overarching taxonomy → representative lineage (including recent KDD/VLDB/TKDE works) → shared bottleneck → closing sentence drawing a crisp boundary against our paper.]
```

---

## 9. Section 6. CONCLUSION (Target: 130–215 Words, 6–8 Sentences, Never Copy-Paste the Abstract!)

```text
6 CONCLUSION

In this article, we investigated the critical challenge of [Core Scientific Problem] in [Task/Domain] and proposed [MethodName], a [core positioning] framework. By integrating [Module 1] to address [Root Cause 1] and [Module 2] to resolve [Root Cause 2], [MethodName] effectively achieves [key trade-off breakthrough] while maintaining [linear complexity / theoretical guarantee]. Both theoretical analysis and extensive RQ-driven experiments across [N] real-world datasets verified that [MethodName] consistently surpasses state-of-the-art baselines in effectiveness, efficiency, and scalability. Furthermore, our ablation and sensitivity analyses revealed that [1 sentence distilling the core scientific insight]. Despite these promising results, [MethodName] currently [1 sentence candidly noting a known boundary or limitation, e.g., assumes static schema / incurs extra pre-processing for cold-start side features]. In future work, we plan to extend this framework toward [concrete technical extension 1, e.g., continual streaming adaptation under non-stationary drift] and explore [concrete direction 2, e.g., hardware-aware distributed deployment on billion-scale graphs].
```

---

## 10. IEEE TKDE Pre-Submission "30-Item Logic and Writing Red-Line Self-Check List" (Must-Run Before Submission!)

Before finalizing or submitting a major revision to IEEE TKDE, check off every single item below:

### A. Scientific Problem and Logical Closed Loop (1–8)
- [ ] **1. Strikes a Real Data/System Bottleneck**: Is the core pain point rooted in a genuine data/knowledge-structure problem (sparsity, heterogeneity, cold start, OOD drift, duplicate streaming edges, fairness, scalability), rather than vague "accuracy is not high enough"?
- [ ] **2. Strict 1-to-1 Alignment Between Pain Points and Modules**: Do the 2–3 root causes dissected in the Introduction map **strictly one-to-one** to core methodology modules and ablation variants, with zero tacked-on modules?
- [ ] **3. Strong Empirical/Conceptual Hook in Fig. 1**: Does Fig. 1 let reviewers grasp within 5 seconds on Page 1 why old methods fail or what your core insight is?
- [ ] **4. Unambiguous Formal Definitions**: Are formal `Definition 1` and `Problem 1` included, clearly specifying inputs, outputs, objective functions, and system constraints?
- [ ] **5. Zero Overclaiming**: Have unsupported absolutes such as `first ever`, `completely solves`, and `always optimal` been removed?
- [ ] **6. Clear Sub-Track Positioning**: Have you clearly aligned with Track A (Data Mining / RecSys / Graph / Time Series / LLM-for-Data) or Track B (Databases / Indexing / Streaming Graph Algorithms) and met its standard theoretical and empirical expectations?
- [ ] **7. 100% Consistency Across Five Checkpoints**: Are the claimed scope and core conclusions completely aligned across Abstract, Intro Contributions, Method Modules, RQ Experiments, and Conclusion?
- [ ] **8. Honest Boundaries and Limitations**: Have 1–2 genuine limitations and technically substantive Future Work directions been candidly stated in Discussion or Conclusion?

### B. Front Matter, Length, and Section Skeleton (9–16)
- [ ] **9. Strict Adherence to the 14-Page Golden Budget**: Is a regular research paper formatted cleanly in double-column **12–14 pages (~9,800–13,000 words)**—dense, compact, and free of fluff?
- [ ] **10. Concise, Compliant Title**: **8–12 English words**, IEEE Title Case, free of `Study on / Research on`, and no trailing period?
- [ ] **11. Precision 200-Word Abstract**: Single paragraph of **180–230 words (8–10 sentences)**, zero citations `[1]`, zero complex equations, no cluttered decimal strings, and every acronym spelled out in full on first occurrence?
- [ ] **12. Precision 4–5 Index Terms**: Covers broad domain + specific task + core technology + signature mechanism, comma-separated, ending with a period?
- [ ] **13. Substantive, Deep Introduction**: **1,100–1,700 words**, covering paradigm evolution, numbered pain-point dissection, and clear method intuition (with the space-wasting "paper organization boilerplate" removed)?
- [ ] **14. Sharp, Punchy Contribution List**: Explicitly lists **3 or 4** core contributions (problem insight + core mechanism + theory/complexity + multi-dataset empirical proof)?
- [ ] **15. Clean Related Work Structure**: Explicitly structured as a standalone front-placed (Section 2) or rear-placed (before Conclusion) section, with every subsection ending in a clear pivot contrasting against your paper?
- [ ] **16. Conclusion Does Not Parrot the Abstract**: **130–215 words (6–8 sentences)**, recapping mechanistic insights and future directions in past tense without copy-pasting abstract phrasing?

### C. Methodology, Complexity, RQ Experiments, Visuals, and References (17–30)
- [ ] **17. Notation Table & Zero Undefined Symbols**: Complex notation systems paired with `TABLE I: SUMMARY OF MAIN NOTATIONS`; ~**10–21 numbered equations**, with every newly introduced symbol defined immediately?
- [ ] **18. Reproducible Pseudocode Box**: Complex training / inference / indexing / sampling workflows summarized in a structured **`Algorithm 1` pseudocode block** (present in 58.2% of TKDE)?
- [ ] **19. Mandatory Big-O Complexity Analysis**: Dedicated **`Complexity Analysis`** subsection inside Methodology (TKDE's 70.0% hard threshold!), deriving explicit time/space complexity and comparing against baselines?
- [ ] **20. Theoretical Guarantees Where Applicable**: For Track B algorithms or work involving unbiasedness / variance bounds / convergence / fairness, are rigorous `Theorem / Proposition` statements and `Proof` blocks provided?
- [ ] **21. Experiments Clearly Governed by RQ1–RQ4**: Are RQ1 (effectiveness), RQ2 (ablation/mechanism), RQ3 (efficiency/scalability), and RQ4 (sensitivity/case study) explicitly posed and answered subsection by subsection?
- [ ] **22. Dataset Breadth & Leak-Free Splitting**: At least **3–6** (5–11 for algorithm papers) real public benchmarks with a `Dataset Statistics` table; time-series and recommendation data split strictly chronologically with zero future leakage?
- [ ] **23. Strong, Up-to-Date Baselines**: Includes latest strong SOTA from recent **KDD / VLDB / SIGMOD / WWW / SIGIR / NeurIPS / TKDE** (past 1–2 years), tuned fairly in the same environment?
- [ ] **24. Statistical Significance & Variance Standards**: Main comparison table reports `mean ± std` (across multiple random seeds), bold best + underlined runner-up, `↑/↓` arrows, `% Improv.` row, and **`*` significance testing ($p<0.05$)**?
- [ ] **25. Hard Empirical Proof of Scalability**: Runtime (log-scale) / VRAM / throughput curves plotted across increasing data scale, corroborating theoretical Big-O complexity?
- [ ] **26. Zero "Number-Reading" in Results Discussion**: Every table/figure followed strictly by "core claim → exact gain numbers → data-structure mechanism attribution → cross-reference to ablation/visualization"?
- [ ] **27. Architecture Diagrams Follow TKDE's Soft Pastel Palette**: Uses empirically measured low-saturation pastel fills (e.g., `#FCE49C`, `#DCECF4`, `#C4E4B4`, `#FCCCCC`) with crisp thin borders—zero harsh neon colors?
- [ ] **28. High-Contrast Vector Plots**: Ours rendered with thickened line + prominent markers in alert crimson (`#D4242C`) or classic academic blue (`#1C74B4`), all exported as font-embedded vector `.pdf`, with self-contained ~**30–35 word** captions?
- [ ] **29. Code & Reproducibility Statements Complete**: Hardware/software environment and hyperparameter search spaces documented, with open-source GitHub link included (62.3% corpus standard)?
- [ ] **30. Reference Volume, Recency, and Community Balance Met**: Total **50–75 references**, **≥38% from the last 3 years and ≥60% from the last 5 years**, balanced across KDD/VLDB/SIGMOD/WWW/ICDE/NeurIPS plus **8–15 recent *IEEE TKDE* papers**, zero bare `[12]` as grammatical subjects, and all published arXiv preprints updated to formal venue records!
