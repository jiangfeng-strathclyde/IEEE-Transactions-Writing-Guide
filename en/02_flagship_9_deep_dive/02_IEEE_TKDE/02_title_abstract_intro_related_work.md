# Word-for-Word Manual for IEEE TKDE Titles, Abstracts, Index Terms, Introductions, and Related Work

> **Empirical Basis**: All quantitative metrics in this manual are derived from automated per-paper parsing statistics of **220 verified IEEE TKDE full-text papers (98.6% published in 2024–2026)** in ``02_IEEE_TKDE/papers/`` *(omitted in the public release)*, distilled alongside line-by-line close reading of multiple highly cited and officially typeset benchmark papers.

---

## Part 1: Title — Exact Word Count, 6 Naming Paradigms, and Pitfall Rules

The Title is the gateway through which the Associate Editor (AE) assigns reviewers and reviewers form their first impression. An outstanding IEEE TKDE title must communicate two things within **2 seconds**: **what data/knowledge/system task you are tackling** + **what your core model/mechanism or theoretical entry point is**.

### 1. Exact Word-Count Statistics (n = 220)

| Metric | Min | P10 | Q1 (Lower Quartile) | **Median (Optimal Bullseye)** | Mean | Q3 (Upper Quartile) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 3 words | 6 words | **8 words** | **10.0 words** | 9.6 words | **11 words** | 13 words | 17 words |

- **Golden Iron Rule**: Keep your title strictly within **8–12 English words** (even crisper and punchier than TGRS's median of 11 words! Fits neatly on 1.5–2 double-column lines; >15 words reads like a dragging sentence, while <5 words often sounds like a survey or slogan).
- **Colon Usage Rate**: **52.7% (116/220 papers)** of TKDE titles contain a colon `:` (slightly over half, especially dominant in named models and roadmap surveys).

### 2. "6 Naming Structure Paradigms" & Real Published Examples Across 220 Papers

| Rank | Naming Structure Paradigm | Count & Share | Structural Formula | Real Published Examples (From Our 220-Paper Corpus) | Best-Fit Scenarios |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Model/System Acronym + Colon + Functional Subtitle** | **73 papers (33.2%)** | `[Acronym]: [Core Mechanism] for [Specific Task]` | • `CoLLM: Integrating Collaborative Embeddings Into Large Language Models for Recommendation` (10 words)<br>• `TokenRec: Learning to Tokenize ID for LLM-Based Generative Recommendations` (9 words)<br>• `XiYan-SQL: A Novel Multi-Generator Framework for Text-to-SQL` (7 words)<br>• `STABLE: Efficient Hybrid Nearest Neighbor Search via Magnitude-Uniformity and Cardinality-Robustness` (10 words) | **Universal first choice for both Track A & Track B!** Whenever your model or indexing system has a memorable acronym, it makes it far easier for peers to cite in subsequent comparison tables |
| **2** | **Method/Algorithm + `for` + Task/Scenario** | **65 papers (29.5%)** | `[Core Method/Algorithm Mechanism] for [Specific Task/Data Structure]` | • `Multi-Scale Adaptive Graph Neural Network for Multivariate Time Series Forecasting` (10 words)<br>• `Spatio-Temporal Meta Learning for Urban Traffic Prediction` (7 words)<br>• `Dual Test-Time Training for Out-of-Distribution Recommender System` (7 words)<br>• `Learning Dynamics and Heterogeneity of Spatial-Temporal Graph Data for Traffic Forecasting` (11 words) | Solid academic style when emphasizing algorithmic generality or avoiding contrived acronyms |
| **3** | **Two-Part Colon Structure (Non-Acronym)** | **43 papers (19.5%)** | `[Core Concept/Trade-Off/Problem]: [Perspective/Survey/Solution]` | • `The Capacity and Robustness Trade-Off: Revisiting the Channel Independent Strategy for Multivariate Time Series Forecasting` (15 words)<br>• `One Fits All: General Mobility Trajectory Modeling via Masked Conditional Diffusion` (11 words)<br>• `Deep Graph Anomaly Detection: A Survey and New Perspectives` (9 words)<br>• `Unifying Large Language Models and Knowledge Graphs: A Roadmap` (9 words) | Shines brightest for **reflective trade-off studies, unified frameworks, and flagship surveys/roadmaps**! |
| **4** | **Task + `via / with` + Core Mechanism** | **20 papers (9.1%)** | `[Improved/Solved Task] via/with [Core Mechanism]` | • `Improving Sequential Recommendations via Bidirectional Temporal Data Augmentation With Pre-Training` (10 words)<br>• `Enhancing Hyperedge Prediction With Context-Aware Self-Supervised Learning` (7 words)<br>• `Generalizing Graph Transformers Across Diverse Graphs and Tasks via Pre-Training` (10 words) | Works wonderfully when **the problem/task itself is the strongest hook** and the mechanism is crisp |
| **5** | **Direct Compound Noun Phrase (No Preposition/Colon)** | **11 papers (5.0%)** | `[Modifier + Mechanism + Task Noun Phrase]` | • `Intent Propagation Contrastive Collaborative Filtering` (5 words)<br>• `Ensemble-based Deep Multilayer Community Search` (5 words)<br>• `Atomic Fact Decomposition Helps Attributed Question Answering` (7 words) | Ultra-minimalist and authoritative—classic veteran KDD/SIGIR/TKDE crispness |
| **6** | **Conceptual / Reflective / Question / Manifesto Style** | **8 papers (3.6%)** | `Are X Really Y? / Revisiting X / Exploring X / Towards X` | • `Are Large Language Models Really Good Logical Reasoners? A Comprehensive Evaluation and Beyond` (13 words)<br>• `Revisiting Edge Perturbation for Graph Neural Network in Graph Data Augmentation and Attack` (13 words)<br>• `Exploring Backdoor Attack and Defense for LLM-Empowered Recommendations` (8 words) | High-impact attention-grabber for **empirical benchmarks/evaluations, critical reflections, and attack/defense studies** |

### 3. IEEE TKDE Title Formatting & Pitfall Rules
1. **IEEE Title Case Capitalization Standard**: Capitalize content words and prepositions/conjunctions of ≥4 letters (`With`, `From`, `Over`, `Into`, `Across`); keep articles (`a, an, the`) and short prepositions/conjunctions (`in, on, of, for, to, via, and`) lowercase; **always capitalize the first word after a colon!**
2. **Restraint With Acronyms**: Universally recognized AI/data-mining acronyms such as `LLM`, `GNN`, `SQL`, and `OOD` may be used directly, whereas niche self-coined acronyms should not appear unexplained in the title (spell out full terms in the subtitle for search discoverability).
3. **Strict Taboos**: Never begin with `A Study on...` / `Research on...` / `An Analysis of...` (a classic non-native translation giveaway); do not string together empty boasts like `Novel, Effective, and Efficient` (if you write `Efficient`, the body text must provide rock-solid runtime/throughput/memory speedup evidence!); **never place a period `.` at the end of a title**.

---

## Part 2: Abstract — 200-Word Precision Architecture & Sentence-by-Sentence Anatomy

In the IEEE TKDE submission system, the Abstract is **a self-contained, tightly condensed 200-word mini-argument** (a single paragraph, no equations, no citation numbers `[1]`, and every domain abbreviation must be spelled out in full on first occurrence).

### 1. Exact Quantitative Profile of 218 TKDE Abstracts

| Metric | P10 | Q1 | **Median (Optimal Bullseye)** | Mean | Q3 | P90 | Empirical Interpretation & TKDE's Distinct Character |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 152 words | **178 words** | **200.0 words** | 206.0 words | **229 words** | 256 words | **Lands squarely on 200 words!** IEEE CS official guideline is 150–250 words; golden bullseye is **180–230 words** |
| **Total Sentences** | 7 sentences | **8 sentences** | **9.0 sentences** | 9.2 sentences | **10 sentences** | 11.3 sentences | **8–10 sentences** is the smoothest cadence, averaging **21–24 words** per sentence |
| **Share With Dense Decimal Metrics** | — | — | **1.8%** | — | — | — | **A distinctive TKDE finding!** Unlike certain vision/remote-sensing journals that pack decimals into abstracts, **98.2% of TKDE papers avoid listing granular decimal metrics in the abstract**, summarizing multi-dataset dominance qualitatively instead (citing numbers briefly only for explosive system-level speedups like `32× faster` or large cross-task gains like `+12%/+33%`!) |
| **Share With Code URL in Final Sentence** | — | — | **24.8%** | — | — | — | Roughly **1/4** of papers put their GitHub URL right in the final sentence of the abstract (while **62.3%** of all papers include a code repository overall—the remaining ~37.5% place the link in an Introduction footnote or the start of Experiments) |

### 2. Sentence-by-Sentence Purpose Map: "What Exact Job Does Each Sentence in the Abstract Perform?"

Based on sentence-position functional parsing across **218 TKDE abstracts (`S1` to `S_last`)**, we reconstructed the highest-hit **"9-Sentence Golden Cadence"**:

| Sentence Slot | Core Functional Purpose | Empirical Distribution Across 218 Papers | Highest-Frequency Tested TKDE Sentence Starters (Plug and Play!) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor domain context and task importance** (1 sentence situating what data/knowledge-engineering problem you solve) | **74.3% (162/218)** background & importance; 13.3% current paradigm; 11.0% direct pain point | • `[Task] plays a crucial/important role in [Applications].`<br>• `Large Language Models (LLMs) / Graph Neural Networks (GNNs) have witnessed rapid advancements in [Field]...` |
| **S2** | **Introduce dominant existing paradigm → pivot cleanly into core pain point** | **58.3% (127/218)** state existing paradigm; **33.0% (72/218)** immediately expose core pain point | • `Existing [Paradigm] methods primarily focus on [X] / assume [Ideal Assumption]...`<br>• `However, due to [Data/Structural Property], existing approaches often suffer from [Limitation].` |
| **S3** | **Nail down root causes of the pain point (if S2 already pivoted, S3 deepens Root Cause 2 or transitions to the proposal)** | **37.6% (82/218)** deepen pain point; 43.1% enter mechanisms/framework; 17.9% propose method | • `However, these methods overlook [Root Cause 1], leading to [Failure Phenomenon].`<br>• `Despite years of studies, [Task] still faces two major challenges: (1) ... and (2) ...` |
| **S4** | **Formally introduce your method/framework positioning** (the pivot sentence bridging problem to solution!) | **32.6% (71/218)** propose method (S3–S5 together form the proposal peak!); 45.0% unpack mechanisms | • **`In this paper, we propose [MethodName], a ...` (37 papers, #1 highest frequency in the corpus!)**<br>• **`To address these challenges/issues/limitations, we introduce [MethodName], ...` (47 papers combined!)**<br>• *Note: Officially typeset IEEE journals often convert or prefer `In this article` over `In this paper`.* |
| **S5** | **Unpack Core Mechanism 1 (striking directly at Root Cause 1)** | **58.3% (127/218)** unpack core technical mechanisms | • `Specifically, we first design a [Module 1] to [exact technical operation solving Root Cause 1].`<br>• `[MethodName] exploits/treats [X] as [Key Insight] to [Function 1].` |
| **S6** | **Unpack Core Mechanism 2 (striking directly at Root Cause 2)** | **61.9% (135/218)** unpack core technical mechanisms (peak mechanism density!) | • `Furthermore / Meanwhile, a [Module 2] is developed to [Function 2] without [Undesirable Cost/Prior].`<br>• `Then / After that, we introduce [Mechanism 2] to jointly model [A] and [B].` |
| **S7** | **Unpack Core Mechanism 3 / fusion strategy / theoretical & complexity guarantees** | **52.8% (115/218)** add mechanism or theoretical guarantee; 16.1% begin experiments | • `Moreover, we provide rigorous theoretical analysis proving [unbiasedness / variance bounds / fairness-informativeness guarantee].` (If you have a theoretical proof, **flash your sword right here in S7!**)<br>• `By doing so, [MethodName] significantly reduces [time/memory complexity] while preserving [key property].` |
| **S8 (Penultimate)** | **Scope of experimental validation and core winning conclusion** (or wrap mechanisms here and put experiments in the final sentence) | **24.8%** of penultimate sentences state experimental conclusions (when the final sentence holds code URL or broader impact) | • **`Extensive experiments on [N] real-world datasets demonstrate that [MethodName] consistently outperforms state-of-the-art methods [in terms of both effectiveness and efficiency].`** |
| **S9 (Final)** | **Experimental wrap-up / open-source code statement / broader significance** | **34.9% (76/218)** close with experimental validation; **22.9% (50/218)** give code/data URL; 8.3% broader significance | • `Our source code and datasets are publicly available at https://github.com/xxx/xxx.`<br>• (If you do not put the URL in the abstract, end strongly in S9 with experimental validation!) |

### 3. Sentence-by-Sentence Dissection of Two Real Published TKDE Abstracts (Official Issue + Highly Cited Recent Paper)

#### Benchmark A: `MAGNN` (IEEE TKDE 2023 Official Final Issue, `TKDE_001`, exactly 200 words, 11 sentences — Classic Data Mining / Spatio-Temporal Graph Template)
> - **[S1 Context & Importance]** *Multivariate time series (MTS) forecasting plays an important role in the automation and optimization of intelligent applications.*
> - **[S2 Intrinsic Task Difficulty]** *It is a challenging task, as we need to consider both complex intra-variable dependencies and inter-variable dependencies.*
> - **[S3 Limitation of Existing Paradigm]** *Existing works only learn temporal patterns with the help of single inter-variable dependencies.*
> - **[S4–S5 Real-Data Root Cause Dissection]** *However, there are multi-scale temporal patterns in many real-world MTS. Single inter-variable dependencies make the model prefer to learn one type of prominent and shared temporal patterns.* (Razor-sharp: pinpoints how a single dependency graph drowns out multi-scale patterns!)
> - **[S6 Formal Proposal]** *In this article, we propose a multi-scale adaptive graph neural network (MAGNN) to address the above issue.* (Note official journal phrasing: `In this article`!)
> - **[S7 Core Module 1]** *MAGNN exploits a multi-scale pyramid network to preserve the underlying temporal dependencies at different time scales.*
> - **[S8 Core Module 2]** *Since the inter-variable dependencies may be different under distinct time scales, an adaptive graph learning module is designed to infer the scale-specific inter-variable dependencies without pre-defined priors.*
> - **[S9 Core Module 3]** *Given the multi-scale feature representations and scale-specific inter-variable dependencies, a multi-scale temporal graph neural network is introduced to jointly model intra-variable dependencies and inter-variable dependencies.*
> - **[S10 Core Module 4]** *After that, we develop a scale-wise fusion module to effectively promote the collaboration across different time scales, and automatically capture the importance of contributed temporal patterns.*
> - **[S11 Clean, Punchy Experimental Close]** *Experiments on six real-world datasets demonstrate that MAGNN outperforms the state-of-the-art methods across various settings.* (Six real-world datasets, clean and decisive, no cluttered decimals!)

#### Benchmark B: `CoLLM` (IEEE TKDE 2025, `TKDE_004`, 384 citations, 163 words, 7 sentences — Compact + Code-Link Template)
> - **[S1 Context + Advantage Setup]** *Leveraging Large Language Models as recommenders, referred to as LLMRec, is gaining traction and brings novel dynamics for modeling user preferences, particularly for cold-start users.*
> - **[S2 Sharp Pain-Point Pivot]** *However, existing LLMRec approaches primarily focus on text semantics and overlook the crucial aspect of incorporating collaborative information from user-item interactions, leading to potentially sub-optimal performance in warm-start scenarios.*
> - **[S3 Overall Proposal]** *To ensure superior recommendations across both warm and cold scenarios, we introduce CoLLM, an innovative LLMRec approach that explicitly integrates collaborative information for recommendations.*
> - **[S4 Core Mechanism Nailed in One Sentence]** *CoLLM treats collaborative information as a distinct modality, directly encoding it from well-established traditional collaborative models, and then tunes a mapping module to align this collaborative information with the LLM’s input text token space for recommendations.*
> - **[S5 Architectural Engineering Advantage]** *By externally integrating traditional models, CoLLM ensures effective collaborative information modeling without modifying the LLM itself, providing the flexibility to adopt diverse collaborative information modeling mechanisms.*
> - **[S6 Experimental Validation]** *Extensive experimentation validates that CoLLM adeptly integrates collaborative information into LLMs, resulting in enhanced recommendation performance.*
> - **[S7 Open-Source Code Link]** *Our implementations are available in Github: https://github.com/zyang1580/CoLLM.*

---

## Part 3: Index Terms — IEEE CS Conventions and the 4-Layer Selection Formula

In the IEEE TKDE submission system (under IEEE Computer Society), `Index Terms` bind directly to the **IEEE Computer Society reviewer taxonomy**; picking poorly matched terms can route your manuscript to reviewers unfamiliar with your specific subfield.

### 1. Exact Statistics (n = 183)
- **Count Distribution**: Median **4.0 terms**, Mean **4.2 terms**, Golden Zone **3–5 terms** (P10–P90 also converges tightly to **3–5 terms**! Stick strictly to **4 or 5 terms**, never exceeding 6).
- **Formatting Convention**: IEEE Computer Society journals begin with `Index Terms—` (em-dash), separate terms with commas, and end with a period `.`. While only `7.5%` of arXiv preprints sort them alphabetically (and the 3 local final-issue PDFs tend to order from broadest topic to specific), **official IEEE author guidelines recommend ordering alphabetically (or cleanly by thematic priority)**, capitalizing only the first letter of the very first term and keeping the rest lowercase except proper nouns and all-caps acronyms (e.g., `Index Terms—Graph neural networks, heterophily, graph representation learning, message passing.`).

### 2. The "4-Layer Golden Term-Selection Method" for Outsiders (Hitting 4–5 Terms Precisely)
1. **Layer 1 · Broad Domain Term (1 term)** — anchors the AE and macro-discipline (e.g., `Recommender systems`, `Graph neural networks`, `Data mining`, `Time series forecasting`, `Knowledge graphs`, `Database interface`).
2. **Layer 2 · Specific Task / Data Form Term (1 term)** — anchors your concrete object (e.g., `Sequential recommendation`, `Graph anomaly detection`, `Trajectory data mining`, `Text-to-SQL`, `Spatio-temporal data`, `Streaming bipartite graphs`).
3. **Layer 3 · Core Technical Paradigm Terms (1–2 terms)** — matches methodology-savvy reviewers (e.g., `Large language models`, `Self-supervised learning`, `Contrastive learning`, `Federated learning`, `Diffusion model`, `Meta learning`).
4. **Layer 4 · Signature Mechanism / Problem-Property Term (1 term)** — highlights the paper's distinctive identity (e.g., `Out-of-distribution`, `Multi-scale modeling`, `Machine unlearning`, `Fairness`, `Hybrid nearest neighbor search`).

- **Top High-Frequency Keywords Weathervane Across 220 TKDE Papers (2024–2026)**:
  `large language models / large language model` (30), `graph neural networks / network` (17), `recommender systems / system` (16), `knowledge graph / graphs` (11), `graph learning` (9), `graph representation learning` (9), `self-supervised learning` (8), `contrastive learning` (7), `anomaly detection` (6), `federated learning` (6), `data mining` (6), `data augmentation` (6), `time series / forecasting` (8), `deep learning` (5), `sequential recommendation` (4), `knowledge distillation` (4), `graph anomaly detection` (3), `graph condensation` (3), `collaborative filtering` (3), `diffusion model` (3).

---

## Part 4: Full Guide to Introduction and Related Work Dual-Pattern Architectures

### 1. Major Empirical Discovery: IEEE TKDE's Unique "Front-Placed vs. Rear-Placed" Related Work Dual Pattern!

Based on **149 TKDE papers** whose top-level section trees parsed cleanly, **fully 80.5% include a standalone `RELATED WORK` section** (only 16.8% fold it into the Introduction and jump straight into methodology).

Unlike IEEE TGRS, which overwhelmingly places `Related Work` in Section II, **IEEE TKDE inherits deep DNA from top data-mining and database conferences (KDD / SIGMOD / VLDB / WWW / ICDE) and exhibits two high-frequency mainstream placements** (measured in `top_12_section_flows`):

| Structural School | Typical Section Flow (From `top_12_section_flows`) | Representative Published Cases | When Should You Choose This Layout? |
| :--- | :--- | :--- | :--- |
| **Pattern A: Front-Placed `Section 2 Related Work`** (Most classic & safest, highest share!) | `1. Introduction` → **`2. Related Work`** → `3. Preliminaries / Problem Formulation` → `4. Methodology` → `5. Experiments` → `6. Conclusion` (37+ papers in high-frequency skeletons) | `TKDE_001` (MAGNN), `TKDE_004` (CoLLM), `TKDE_043` (STABLE) | **Default Pattern A** whenever readers need to **understand 2–3 prior technical lineages and their shared shortcomings first** in order to appreciate your new problem formulation and method! |
| **Pattern B: Rear-Placed `Section 5/6 Related Work` (Right Before Conclusion!)** (Signature KDD / VLDB / TKDE style!) | `1. Introduction` → **`2. Problem Definition / Preliminaries`** → `3. Methodology (+ Theory)` → `4. Experiments` → **`5. Related Work`** → `6. Conclusion` (This exact skeleton alone ranks in the corpus Top 3!) | `TKDE_014` (TokenRec), `TKDE_019` (DT3OR), `TKDE_114` (DEABC) | Choose Pattern B when your **problem formalization is super hardcore and your method itself is immediately gripping**, letting reviewers transition from the Introduction with **zero delay directly into mathematical problem definitions and core algorithms in Section 2**, then systematically contrasting related work after Experiments to sharpen technical differences—smooth and authoritative! |
| **Pattern C: Merged (No Standalone Related Work, 16.8%)** | `1. Introduction (with literature review)` → `2. Preliminaries / Methodology` → `3. Experiments` → `4. Conclusion` | `TKDE_120` (merged into `Preliminaries and Related Work`) | When the 14-page budget is extremely tight and prior directly related literature is tightly focused, merge it into the Introduction or Section 2 `Preliminaries and Related Work`. |

> **Iron Rule for Writing Related Work**: Whether front-placed or rear-placed, `Related Work` **must never read like a laundry list of "Alice did A [1], Bob did B [2]"!** Organize it into **2–3 clear subtopics** (e.g., `A. LLM-Based Recommender Systems`, `B. Multimodal Alignment for LLMs`), and **force the final 1–2 sentences of every subtopic to pivot explicitly back to your paper** (*"Different from these studies, our method explicitly ... "*), drawing an unmistakable innovation boundary for reviewers!

---

### 2. Exact Volume and Paragraph-by-Paragraph Blueprint for Introduction

- **Word Count (n = 219)**: Median **1,429.0 words** (Mean 1,460.2 words, **Golden Zone 1,061–1,708 words**, Normal P10–P90: 900–1,827 words).
  - *Comparative Insight*: TKDE's Introduction is noticeably meatier than TGRS's (median 1,172 words)! That is because TKDE reviewers expect **deeply reasoned motivation—often including preliminary empirical findings (such as `CoLLM`'s Fig. 1 warm-vs-cold comparison chart)—and crystal-clear intuition of the core method**, typically spanning Page 1 through 2.5 (**~1.5–2 double-column pages**).
- **Paper Organization Paragraph**: Only **11.9%** of papers in our corpus write *"The remainder of this paper is organized as follows..."*! Within TKDE's tight 14-page budget, **feel completely free to omit this boilerplate paragraph** and reserve precious space for ablations or complexity proofs!

#### The "Golden 5-Paragraph Blueprint" for a TKDE Introduction (Target: 1,200–1,600 Words)

1. **Paragraph 1 · Scenario Importance & Task Definition (150–220 words)**: Introduce the real-world data/system application scenario (e-commerce recommendation, traffic road networks, financial fraud detection, database querying), and clearly define the target task and practical value in one sentence.
2. **Paragraph 2 · Evolution of Existing Technical Paradigms (220–300 words)**: Summarize at a paradigm level the progression from classical approaches (e.g., Matrix Factorization / VAR / handcrafted rules / exact indexes) to modern deep/LLM-based methods; highlight why they succeeded to build momentum for the pivot in the next paragraph.
3. **Paragraph 3 · Deep Root-Cause Dissection of Pain Points + Fig. 1 Empirical Hook (350–500 words — Centerpiece of the Introduction!)**:
   - Pivot forcefully with `However, despite these promising advances, existing methods still face two/three critical challenges...`;
   - **Strongly recommended: use bold numbered/labeled points (`1) ...`, `2) ...`, or `Challenge 1:`) to dissect 2–3 underlying data-structure/system root causes**, tightly paired with **Fig. 1** (e.g., `CoLLM` showing a warm-vs-cold AUC inversion bar chart, `ST-MetaNet+` showing a spatio-temporal propagation schematic, `Heterophilic GNN` contrasting homophilic vs. heterophilic graphs).
4. **Paragraph 4 · Overall Proposed Solution & Core Intuition Mapping (250–350 words)**:
   - Reveal your method's full name and acronym, and explain in equation-free high-level intuition: **"To tackle Pain Point 1, we design Module A...; to address Pain Point 2, we develop Module B...; moreover, we theoretically analyze its complexity/unbiasedness/fairness guarantees..."**
5. **Paragraph 5 · Explicit Contributions Summary (200–280 words)**: Hand reviewers a crisp "one-page scoring checklist"!

---

### 3. Contribution Statistics and Dissection of 4 Real Published Verbatim Examples

- **Usage Rate (n = 219)**: **53.0% (116/219 papers)** use explicit bulleted/numbered lists (`•` / `1)`) to state contributions (approaching 75%+ among regular research papers; the remainder are mostly surveys or narrative paragraphs).
- **Golden Bullet Count (n = 116)**:
  - **3 bullets**: 43 papers (**37.1%**, #1 mainstream!)
  - **4 bullets**: 37 papers (**31.9%**, #2 mainstream!)
  - 5 bullets: 21 papers (18.1%); 6 bullets: 14 papers (12.1%); 2 bullets: only 1 paper (0.9%).
  - **Conclusion**: **Strictly distill into 3 or 4 bullets (together 69.0%)**—never pad to 5–6 bullets with minor details!

#### Golden Division of Labor for the Classic 3–4 Contribution Bullets (Matched to Real `verbatims.txt` Excerpts!)
- **Bullet 1: Problem insight / new perspective / overarching paradigm positioning**
- **Bullet 2: Core model / algorithmic mechanism innovation (striking root causes directly)**
- **Bullet 3 (Killer bonus bullet if writing 4 bullets!): Theoretical analysis / complexity or unbiasedness guarantee**
- **Final Bullet: Hardcore multi-dataset + multi-dimensional empirical results (with optional open-source commitment)**

Examine the **verbatim Contribution sections** from 4 real 2025–2026 TKDE papers in our corpus:

1. **`CoLLM` (IEEE TKDE 2025, `TKDE_004` — Classic 3 bullets: Problem insight + Core framework + Empirical proof)**:
   > *The main contributions are summarized as follows:*
   > - *We highlight the significance of incorporating collaborative information modeling into LLMs for recommendation, so as to make LLMRec perform well in both warm and cold users/items.*
   > - *We introduce CoLLM, a novel method that effectively integrates collaborative information into LLMs by harnessing the capability of external traditional models to capture the information.*
   > - *We conduct extensive experiments on two real-world datasets. Extensive results demonstrate the effectiveness of our proposal.*

2. **`DT3OR` (IEEE TKDE 2025, `TKDE_019` — Textbook 4 bullets: Mechanism + First-to-explore paradigm + Theoretical analysis + 5-dataset validation)**:
   > *The main contributions of this work are summarized as follows:*
   > - *In this work, we design test-time training strategies that enable the model to adapt to shifts in feature distributions, addressing the out-of-distribution (OOD) recommendation challenge.*
   > - *In our paper, two self-supervised strategies are introduced to capture users’ invariant preferences, i.e., self-distillation task and contrastive task. To the best of our knowledge, this is the first study to leverage test-time training for addressing the OOD recommendation problem.*
   > - *We provide a theoretical analysis of the effectiveness of the proposed test-time training strategy design.*
   > - *A comprehensive set of comparative experiments on five datasets confirms the effectiveness of our proposed approach relative to existing state-of-the-art methods.*

3. **`FairDgcl` (IEEE TKDE 2025, `TKDE_038` — Hardcore 3 bullets: Pain-point diagnosis + Novel framework with theoretical proof + Fairness-accuracy win-win validation)**:
   > *The main contributions of this paper are outlined as follows:*
   > - *We investigate the drawbacks of existing data augmented approaches for improving recommendation fairness. To our knowledge, this is the first attempt to employ adversarial contrastive learning to address the fairness issue in recommender systems.*
   > - *We present FairDgcl, a novel data-augmented framework that develops a view generator and a view discriminator to generate fair node representation via a minimax adversarial game. We theoretically prove that FairDgcl can generate improved representations with fairness and informativeness.*
   > - *Our experimental results demonstrate that our FairDgcl outperforms most baseline models on four datasets in terms of both fairness and accuracy, highlighting its effectiveness.*

4. **`CommFormer` (IEEE TKDE 2026, `TKDE_035` — Track B / Theory-oriented 3 bullets: Graph bi-level optimization + Monotonic improvement guarantee + Multi-task empirical proof)**:
   > *The contributions can be summarized as follows:*
   > - *We conceptualize the communication structure as a graph and introduce an innovative algorithm for learning it through bi-level optimization, which efficiently enables the simultaneous optimization of the communication graph and architectural parameters.*
   > - *We propose the adoption of the attention unit within the framework of graph modeling to dynamically allocate credit to received messages, thereby enjoying a monotonic performance improvement guarantee while also improving communication efficiency.*
   > - *Through extensive experiments on a variety of cooperative tasks, CommFormer consistently outperforms robust baseline methods...*
