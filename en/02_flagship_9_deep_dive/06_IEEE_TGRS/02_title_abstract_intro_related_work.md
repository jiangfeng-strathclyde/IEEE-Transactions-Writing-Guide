# IEEE TGRS Verbatim Manual for Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: All quantitative metrics in this manual come from per-paper parsing of **260 verified IEEE TGRS full-text papers (98.1% published in 2024–2026)** under ``06_IEEE_TGRS/papers/`` *(omitted in the public release)*, distilled alongside verbatim close readings of 20 cross-subfield benchmark papers.

---

## Part I: Title — Word Count, Naming Patterns, and Pitfalls to Avoid

The title is the very first line reviewers and editors read. A TGRS title must convey two things within **2 seconds**: **what remote sensing / geoscience task you tackle** + **what your core method or entry mechanism is**.

### 1. Exact Word-Count Statistics (n = 260)

| Metric | Min | P10 | Q1 (Lower Quartile) | **Median (Sweet Spot)** | Mean | Q3 (Upper Quartile) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 4 words | 8 words | **10 words** | **11 words** | 11.5 words | **13 words** | 15 words | 23 words |

- **Golden Rule**: Strictly constrain your title to **9–14 content-bearing English words** (fills **1.5–2 lines** cleanly in IEEE double-column layout; beyond 16 words reads like a clunky sentence, while fewer than 6 words often feels too broad like a book title or survey).
- **Colon Usage**: **56.5% (147/260 papers)** of recent TGRS titles contain a colon `:`.

### 2. "5 Major Naming Patterns" Extracted from 260 Papers and Their Best-Fit Scenarios

| Rank | Title Structure Pattern | Count & Share | Structural Formula | Published Examples (from This 260-Paper Corpus) | Best-Fit Track |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Model Acronym + Colon + Full Description** | **128 papers (49.2%)** | `[Acronym]: [Core Mechanism] for [Specific Task] in [Data/Scene]` | • `MambaHSI: Spatial–Spectral Mamba for Hyperspectral Image Classification` (8 words)<br>• `EdgeRefNet: An Edge-Guided Refinement Network for Building Change Detection in Remote Sensing Images` (13 words)<br>• `RemoteCLIP: A Vision Language Foundation Model for Remote Sensing` (9 words)<br>• `MiM-ISTD: Mamba-in-Mamba for Efficient Infrared Small-Target Detection` (7 words) | **Track A first choice** (DL/vision/foundation models; highly memorable and citable) |
| **2** | **Method/Framework + `for` + Task/Domain** | **84 papers (32.3%)** | `[Modifiers + Core Method/Framework] for [Specific Task/Target]` | • `An Attention-Based Framework With Multistation Information for Earthquake Early Warnings` (10 words)<br>• `Unsupervised Deep Learning for Single-Channel Earthquake Data Denoising...` (18 words)<br>• `Alternate Iterative Inversion of Acoustic Impedance and Wavelet Based on Sparse Constraints` (12 words) | **Track B first choice** (geophysics/inversion/classic signal processing), also suits theory-leaning methods |
| **3** | **Task + `via / with / using` + Core Mechanism** | **24 papers (9.2%)** | `[Task Objective] via/with/using [Core Mechanism/Physical Constraint]` | • `Seismic Data Reconstruction via Least-Squares Generative Adversarial Networks With Inverse Interpolation` (11 words)<br>• `Boost UAV-Based Object Detection via Scale-Invariant Feature Disentanglement and Adversarial Learning` (11 words)<br>• `Infrared Small Target Detection via Nonconvex Weighted Tensor Rank Minimization and Adaptive Spatial–Temporal Modeling` (16 words) | Ideal when your **task is the main hook** and your method combines 2 tightly coupled mechanisms |
| **4** | **Two-Part Colon Structure (Non-Acronym)** | **19 papers (7.3%)** | `[Task or Core Claim]: [Dataset/Benchmark/Core Scheme]` | • `Infrared Small Target Detection in Satellite Videos: A New Dataset and a Novel Recurrent Feature Refinement Framework` (17 words)<br>• `Real-World Remote Sensing Image Dehazing: Benchmark and Baseline` (8 words)<br>• `Be the Change You Want to See: Revisiting Remote Sensing Change Detection Practices` (13 words) | Papers with a **new dataset + benchmark**, or **revisiting/reflection** studies |
| **5** | **Direct Preposition-Free Noun Phrase** | **4 papers (1.5%)** | `[Qualifier + Task Noun Phrase]` | • `Self-Supervised Seismic Resolution Enhancement` (4 words)<br>• `Open-Vocabulary High-Resolution Remote Sensing Image Semantic Segmentation` (7 words) | Ultra-minimalist and authoritative; only suitable when defining an entirely new task |

### 3. Title Formatting & Verbatim Pitfall Rules (IEEE Official Standards)
1. **Title Case Rules**: Capitalize all content words and prepositions/conjunctions with ≥4 letters (e.g., `With`, `From`, `Over`, `Through`); lowercase articles (`a, an, the`) and short prepositions/conjunctions (`in, on, of, for, to, via, and`), **except the first word after a colon is ALWAYS capitalized**!
2. **Abbreviation Rules**: Except for universally recognized abbreviations (`SAR`, `UAV`, `3D`, `GPR`), spell out full terms in the subtitle (e.g., write `Hyperspectral Image Classification` instead of `HSI Classification`) to aid indexing and search.
3. **Strictly Avoid**:
   - Do not stack hollow self-praise adjectives: `Novel`, `Effective`, `Efficient`, `Accurate`, `Improved`, `Robust` (especially `A Novel and Effective Method for...`, which looks cheap; if you use `Efficient`, the body text must provide hard FLOPs/memory/FPS speedup proof!);
   - Never use `Study on...`, `Research on...`, or `Analysis of...` (literal translations of Chinese-style phrasing, virtually extinct in top journals!);
   - Never end with a period `.`.

---

## Part II: Abstract — Word Count, Sentence Count, and Sentence-by-Sentence Purpose Dissection

The Abstract is not a "shrunken copy" of the body text; it is a **standalone, complete 200-word miniature persuasive paper**. IEEE TGRS officially recommends **150–250 words** (a single paragraph, no equations, no citation brackets `[1]`, and every abbreviation spelled out at first mention).

### 1. Quantitative Profile of 252 TGRS Abstracts

| Metric | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 172 words | **188 words** | **214.5 words** | 222.7 words | **243 words** | 268 words | **Sweet spot: 200–240 words** (never drop below 150 or exceed 280 words) |
| **Total Sentences** | 7 sentences | **8 sentences** | **9.0 sentences** | 9.6 sentences | **11 sentences** | 12 sentences | **Sweet spot: 8–10 sentences**, ~22–26 words per sentence |
| **Share With Concrete Quantitative Gains** | — | — | **26.2%** | — | — | — | Highly cited and empirical papers increasingly highlight 1–2 headline numbers (e.g., `8× faster`, `+9.14% mRecall`, `+1.95 dB SNR`) |
| **Share With Open-Source Code/Data URL at End** | — | — | **53.2%** | — | — | — | **More than half of recent TGRS papers put a GitHub link directly in the final sentence of the Abstract!** |

### 2. Sentence-by-Sentence Dissection: What Is the Exact Purpose of Every Sentence?

Based on functional annotation of **252 TGRS abstracts sentence by sentence** (`S1` to `S_last`), we reconstructed IEEE TGRS's most classic, highest-acceptance **"9-Sentence Golden Architecture"** (compressible to 7–8 sentences or expandable to 10–11 sentences):

| Position | Sole Purpose of This Sentence | Empirical Share in 252 Papers | High-Frequency Standard Sentence Openers (Ready to Use) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor task context and importance** (tell the reader in 1 second what you study and why it matters) | **72.6% (183/252)** state background/importance; 16.7% open directly with a pain point | • `[Task] plays a crucial/vital role in [Applications].`<br>• `[Task] has achieved remarkable progress with deep learning, yet [Challenge].` (two birds with one stone: context + tension) |
| **S2** | **Identify mainstream paradigms & expose core pain points/limitations** (create logical tension!) | **52.4%** introduce existing paradigms; **41.3%** immediately pivot to core pain points (S2–S3 is the pain-point concentration zone!) | • `However, existing [CNN/Transformer/conventional] methods suffer from [Root Cause 1] and [Root Cause 2].`<br>• `Despite these advances, [Phenomenon] remains challenging due to [Physical/Structural Reason].` |
| **S3** | **Deepen root cause OR introduce the overall proposed framework** | 32.5% propose the method; 30.2% deepen a second pain point (with 2 pain points, put Pain Point 1 in S2, Pain Point 2 in S3, and the proposal in S4) | • `To address these challenges/issues/limitations, in this article, we propose [MethodName], a [core characterization] framework for [Task].` (Highest-frequency opener in the entire corpus: `In this paper/article, we...` + `To address these challenges/issues...`!) |
| **S4** | **Overview of core framework philosophy / unfold Core Module 1** | 52.4% enter technical mechanisms; 33.7% continue framework overview | • `Specifically, we first design a [Module 1] to [exact function solving Root Cause 1].`<br>• `The proposed network adopts a [dual-path / hierarchical / physics-guided] architecture consisting of...` |
| **S5** | **Unfold Core Module 2 / key interaction mechanism** | **70.2%** elaborate core technical mechanisms | • `Furthermore / Secondly, a [Module 2] is introduced to [exact function solving Root Cause 2].`<br>• `Then, [Mechanism] is employed to explicitly couple/fuse [A] and [B].` |
| **S6** | **Unfold Core Module 3 / loss function / physical prior or dataset construction** | **70.6%** cover technical mechanisms or supplementary innovations (e.g., loss/data scaling) | • `Finally / Moreover, combined with [Loss / Regularization / Dataset], [MethodName] produces/enables [Key Property].` |
| **S7** | **Synthesize synergistic benefit of the method (bridge to evaluation) or enter experimental validation** | Transitions to holistic advantages or starts experimental validation | • `By integrating [A] and [B], [MethodName] effectively [solves core trade-off] while maintaining [efficiency/interpretability].` |
| **S8 (Penultimate)** | **Experimental validation & headline results (dataset count + comparative conclusion + key quantitative edge)** | Penultimate sentence is the peak zone for experimental results (46.8%); falls in the final sentence when no code URL is included | • `Extensive experiments on [N] public/field datasets ([Names]) demonstrate that [MethodName] consistently outperforms state-of-the-art methods [by +X% / X× faster / +X dB].` |
| **S9 (Final)** | **Open-source code/dataset statement OR broader field significance** | **52.8% (133/252)** end directly with a code URL! The rest close with experimental conclusions or impact | • `The source code is available at https://github.com/xxx/xxx.`<br>• (If not open-sourced, split S8 into "overall superiority" + "ablation/field-data/robustness validation and field significance.") |

### 3. Published Sentence-by-Sentence Demonstration: `EdgeRefNet` (IEEE TGRS 2026, 190 words, 9 sentences, textbook standard!)

> - **[S1 Context + Tension Combined]** *Building change detection (BCD) has achieved remarkable progress with deep learning, yet precise boundary delineation remains a challenging problem.* (Establishes positioning and suspense in 1 sentence—zero fluff!)
> - **[S2 Root-Cause Diagnosis]** *Existing methods often produce blurry contours, incomplete outlines, and building adhesion, partly because structural edge cues are not sufficiently integrated with semantic change representations.* (Symptom: blurry contours/adhesion → Root cause: insufficient coupling between edge cues and semantic representations!)
> - **[S3 Overall Proposal]** *In this article, we propose EdgeRefNet, a hybrid CNN-transformer architecture for boundary-aware BCD.* (Note that IEEE journal articles prefer **`In this article`** over `In this paper`!)
> - **[S4 Macro Skeleton]** *The proposed network adopts a dual-path framework consisting of a context path for high-level semantic modeling and an edge path for fine-grained structural detail preservation.*
> - **[S5 Core Module 1 (Hits Root Cause)]** *Furthermore, a context-guided cross-attention refinement mechanism is introduced to explicitly couple semantic context and edge features, enabling the latter to be refined under semantic guidance for improved boundary localization.*
> - **[S6 Core Module 2]** *To further enhance the edge pathway, we design an edge detection block (EDB) and an edge enhancement module (EEM) to strengthen and refine structural features from shallow representations.*
> - **[S7 Joint Supervision Synthesis]** *Combined with joint supervision on change and edge predictions, EdgeRefNet produces change maps with improved semantic consistency and structural precision.*
> - **[S8 Experimental Validation]** *Experiments on the LEVIR-CD and WHU-CD datasets demonstrate that the proposed method outperforms existing approaches, particularly in preserving clearer, more complete, and more accurate building boundaries.* (Echoes the pain points in S1 and S2 seamlessly!)
> - **[S9 Open-Source Code]** *The code is available at https://github.com/Wafaa-Hima/EdgeRefNet.*

---

## Part III: Index Terms (Keywords) — Selection, Count, and the Hidden Alphabetical Sorting Rule

Outsiders often assume keywords can be tossed in casually. Wrong! In IEEE TGRS's submission portal, **`Index Terms` directly govern which Associate Editor (AE) and reviewer pool your paper is routed to, and directly drive discoverability in Google Scholar and IEEE Xplore!**

### 1. Exact Statistics & the "Hidden Typeset Journal Sorting Rule"
- **Count Distribution (n = 225)**: Median **5 terms**, mean **4.7 terms**, golden zone **4–5 terms** (typical range 3–6; ≥7 looks cluttered, <3 under-indexes).
- **Crucial Discovery (Published Journal PDFs vs. Preprints)**:
  - Only **6.6%** of arXiv preprints sort Index Terms alphabetically;
  - Yet in **officially typeset IEEE Xplore journal PDFs, 68.0% are ordered strictly A→Z alphabetically!** (IEEE's official editorial style manual stipulates: `Index Terms` should be listed in alphabetical order, first word capitalized, remaining terms lowercase except proper nouns/acronyms, comma-separated, ending with a period `.`).
  - **Correct Format Example**: `Index Terms—Alternate iterative optimization, Lp norm, sparse constraints, wavelet estimation.`

### 2. The "4-Layer Golden Term-Selection Method" for Outsiders (How to Pick the Best 5 Terms)
When assembling **4–5** keywords, pick 1–2 from each of the 4 layers below for maximum coverage and optimal reviewer matching:
1. **Layer 1: Core Task Term (1 term)** — pinpoints your exact sub-track (e.g., `change detection`, `hyperspectral image classification`, `infrared small target detection`, `seismic data reconstruction`, `landslide mapping`).
2. **Layer 2: Sensor / Data Modality Term (1 term)** — highlights TGRS identity (e.g., `synthetic aperture radar (SAR)`, `Sentinel-2`, `hyperspectral image`, `microseismic recordings`, `remote sensing images`).
3. **Layer 3: Core Method / Backbone Architecture Term (1–2 terms)** — matches methodology-savvy reviewers (e.g., `state space model`, `Mamba`, `diffusion model`, `vision-language model`, `Bayesian filtering`, `sparse constraints`).
4. **Layer 4: Signature Mechanism Term (1 term)** — spotlights your technical entry point (e.g., `feature disentanglement`, `cross-attention`, `physics-guided`, `unsupervised learning`, `wavelet estimation`).

- **High-Frequency Keyword Compass Across 260 Papers (2024–2026 Hottest TGRS Tracks)**: `remote sensing` (55), `deep learning` (34), `change detection` (15), `semantic segmentation` (14), `Mamba` / `state space model` (21), `infrared small target detection` (14), `hyperspectral image (classification)` (16), `attention mechanism` (7), `transformer` (6), `foundation model` (6), `diffusion model` (6), `oriented/object detection` (10), `SAR` (4), `contrastive learning` (4), `cloud removal` (4).

---

## Part IV: Complete Guide to Introduction and Related Work

This answers one of the most pressing structural questions: **"How do I write the Introduction? Should Introduction and Related Work be merged or separated? How should Contributions be phrased?"** Below are the exact answers from 260 full-text TGRS papers.

### 1. Hard Empirical Answer: Are Introduction and Related Work Written Together?

Based on 246 TGRS papers with cleanly parsed top-level section trees:

| Structural Pattern | Count & Share | Typical Section Flow | When to Choose This Structure |
| :--- | :---: | :--- | :--- |
| **Pattern A (Dominant Majority): Standalone `II. RELATED WORK`** | **186 papers (75.6%)** | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → V. Conclusion` (This exact skeleton alone accounts for **37.8%**, 93 papers!) | **Default first choice!** Especially for Track A (deep learning, multimodal, vision, foundation models, object detection, segmentation, change detection), where 2–3 technical threads need structured comparison. |
| **Pattern B: Merged into `I. INTRODUCTION`, jumping straight to Methodology in Section II** | **46 papers (18.7%)** | `I. Introduction → II. Methodology → III. Experiments/Examples → (IV. Discussion) → V. Conclusion` | **Very common in Track B (seismic denoising/inversion, microseismic, signal processing, physical models)!** When prior literature follows a single clear thread that can be reviewed in 400–600 words across paragraphs 2–3 of the Introduction before diving into math, merging is tighter and crisper. |
| **Pattern C: Section II begins with `Study Area / Data` or `Preliminaries`** | **14 papers (5.7%)** | `I. Introduction → II. Study Area and Data / Preliminaries → III. Methodology → IV. Experiments → V. Discussion → VI. Conclusion` | Geography/landslide/meteorology/satellite monitoring papers (needing complex study-area and multi-sensor data introductions) or math-heavy preliminaries (e.g., SSMs / graph signal processing). |

> **One-Sentence Decision Rule**: Unless your paper falls squarely in **traditional geophysics / single-thread inversion & denoising** (where Pattern B fits), when submitting to IEEE TGRS, **strongly adopt the safest default, Pattern A—a standalone `II. RELATED WORK`**!
> *Critical Reminder*: Even with a standalone `II. Related Work`, **`I. Introduction` must still devote 1–2 paragraphs to a highly condensed "paradigm-level literature arc"** to motivate the pain points, whereas `II. Related Work` expands details by technical line and ends each subsection with 1–2 sentences stating "the core difference from our method." **Never repeat the same text twice!**

---

### 2. Paragraph-by-Paragraph Map of the Introduction (Median 1,172 words, ~1.2–1.6 double-column pages)

The golden word-count range for the Introduction across 257 TGRS papers is **960–1,376 words** (median **1,172 words**). For complete beginners, split the Introduction cleanly into **5–6 logical paragraphs**, each with one strict mission:

- **Paragraph 1 (Macro Context + Task Definition + Real-World Value, ~150–200 words)**
  - Spend 1–2 sentences stating the RS/geoscience observation context (e.g., hundreds of hyperspectral bands, VHR optical imagery, microseismic monitoring, satellite SAR/optical), give an explicit **task definition** ("X aims to estimate/detect/segment ... from ..."), and list 3–4 real-world applications (urban planning, disaster response, resource exploration, environmental monitoring) backed by 3–6 authoritative surveys or classic citations `[1]–[6]`.
- **Paragraph 2 (Brief History of Field Evolution: Traditional Methods → Modern Deep Learning Paradigms, ~200–250 words)**
  - Summarize prior progress by "paradigm family" (e.g., handcrafted features / filtering / sparse transforms → CNN era → Transformer / foundation model era), **keep each group concise and immediately note its inherent limitation** (e.g., traditional methods rely on manual priors and generalize poorly; CNNs have limited receptive fields; Transformers suffer quadratic compute blow-up).
- **Paragraph 3 (Deep Pain-Point Dissection — The "Soul Paragraph" of the Entire Intro! ~250–350 words, strongly paired with Fig. 1 Motivation Figure!)**
  - **Zoom in on the 2–3 core bottlenecks your paper truly solves!** Ground them in RS/geoscience physics (or your empirical audit data, like `TGRS_004`'s 61.7% cloud statistics, `TGRS_060`'s Fig. 1 target-scale distribution, or `TGRS_212`'s Fig. 1 three-way local-vs-global-vs-linear-complexity diagram) so reviewers applaud why the best existing methods still fail.
  - **High-Scoring Technique**: Explicitly number the pain points as `1) ... 2) ...` or `First, ... Second, ...` (as in `TGRS_005`, `TGRS_204`, `TGRS_020`) for maximum visual clarity!
- **Paragraph 4 (Proposed Method + Overall Intuition & Mechanism Mapping, ~200–250 words)**
  - Launch with the classic pivot: `To address these challenges, in this article, we propose [MethodName], a ...`
  - Using formula-free, crystal-clear intuition, explain sequentially how your 2–3 core modules/mechanisms **map 1-to-1 to resolve the 2–3 pain points in Paragraph 3**.
- **Paragraph 5 (Explicit Contributions List, ~180–250 words)**
  - See Section 3 below!
- **Paragraph 6 (Optional: Paper Organization Roadmap, ~50–70 words)**
  - **23.7%** of the 260 papers include `The remainder of this article is organized as follows. Section II reviews...` **Practical Tip**: If space is ample or your paper is Track B (complex theoretical/traditional structure), include it for completeness; if space is tight, modern Track A papers can omit it without penalty.

---

### 3. How to Describe Contributions (Empirical Patterns from 257 Papers + High-Scoring Templates)

#### (1) Exact Empirical Rules
- **Explicit Contribution List Rate**: **57.2% (147/257 papers)** summarize contributions via an explicit **numbered list (`1) 2) 3)`)** or **bulleted list (`•`)**; 3.9% use a narrative summary paragraph; the rest (mostly traditional Track B papers) fold method value directly into the end of Paragraph 4.
- **Iron Rule on Item Count (Highly Concentrated!)**: Among the 147 papers with explicit contribution lists:
  - **3 contributions: 75 papers (51.0%)** — absolute #1 choice!
  - **4 contributions: 54 papers (36.7%)** — #2 mainstream choice (common when combining "new dataset/benchmark + framework + mechanism + experiments")
  - **3 or 4 items together account for 87.8%!** (Only 5 papers list 2 items; 9 list 5 items.) **Golden Rule: Strictly write 3 or 4 items—never exceed 4!**

#### (2) Two Highest-Scoring Contribution Styles in IEEE TGRS (Field-Tested Comparison)

- **Top High-Scoring Style 1: Numbered + Bold/Italic Core Short Title + Precise Action (Recommended ★★★★★)**
  > Modeled after `TGRS_004 (2026)`, `TGRS_015 (2025)`, `TGRS_024 (2025)`:
  > *The main contributions of this article are summarized as follows:*
  > 1) ***[Problem/Framework-Level Short Title]***: *We formulate/propose [MethodName], a [core positioning] framework that [resolves what essential pain point] by [macro strategy].*
  > 2) ***[Core Mechanism/Module 1 Short Title]***: *To tackle [specific Pain Point 1], we design a [Module 1] that [performs what concrete operation], thereby [delivering what mechanistic gain].*
  > 3) ***[Core Mechanism/Module 2 or Physical Prior/Dataset Short Title]***: *We introduce [Module 2 / Physical Prior / Benchmark], which [addresses Pain Point 2 / fills what data gap].*
  > 4) ***[Empirical Validation & Scientific Insight Short Title (Optional 4th Item)]***: *Extensive experiments on [N] benchmarks/field datasets demonstrate [quantified margin and efficiency/generalization edge], and controlled ablations reveal [counter-intuitive or key mechanistic insight].*

- **Clean Standard Style 2: Bulleted/Numbered Strong-Verb Openers (Recommended ★★★★☆)**
  > Modeled after `TGRS_012 (2026)`, `TGRS_035 (2025)`:
  > Open directly with strong action clauses: `We propose...` / `We design...` / `We construct...` / `Extensive experiments demonstrate...`, 2–3 sentences per item, ~45–65 words each.

#### (3) Four Major Minefields to Avoid in Contributions
1. **Never "shred a single network into tiny pieces to pad the count"**: Do not stretch Conv, BN, and Loss inside one network into 5 contributions.
2. **Never "substitute hollow adjectives for mechanisms"**: Do not write "proposed an accurate and robust new module"; specify **through which mechanism** (e.g., cross-scale channel cross-attention, nonconvex weighted tensor nuclear norm, orbit-relative normalized SAR reliability prior) the gain is achieved.
3. **Never "pad an item just by saying 'we ran many experiments'"**: If experiments get their own final bullet, state the **validation scale, core dimensions of superiority (cross-region zero-shot / efficiency / boundary precision), or mechanistic discoveries**.
4. **Never "disconnect contributions from Intro pain points"**: Contributions 1–3 must visibly align 1-to-1 with Pain Points 1–3 in the preceding paragraph!

---

### 4. How to Write `II. RELATED WORK` Without Sounding Like a "Literature Ledger"

The deadliest beginner mistake in Related Work is writing: *"Zhang et al. [10] proposed A. Li et al. [11] proposed B. Wang et al. [12] proposed C."*—reviewers immediately dismiss this as word-count padding.

**Top-Journal TGRS Standard Related Work Formula (2–3 Subsections `A. / B. / C.`, ~700–1,100 words total)**:
1. **Split into 2–3 clear thematic subsections along technical dimensions**:
   - Subsection `A`: Mainstream evolution of the target task (e.g., `A. Hyperspectral Image Classification` or `A. Remote Sensing Change Detection`);
   - Subsection `B`: The core technical tool/paradigm you build upon (e.g., `B. State Space Models in Vision` or `B. Physics-Guided Deep Learning`);
   - Subsection `C` (optional): The specialized sub-mechanism tied directly to your pain point (e.g., `C. Edge-Aware / Boundary Refinement Methods` or `C. Multi-Sensor Fusion`).
2. **Apply the 4-Step "Overview–Group–Critique–Pivot" Arc inside every subsection**:
   - **Overview**: 1 sentence classifying approaches in that thread into 2–3 schools (e.g., traditional filtering vs. CNN vs. Transformer);
   - **Group**: 2–3 sentences per school highlighting 3–5 representative works (especially **recent 2–3 year papers published in IEEE TGRS itself!**) and their core ideas;
   - **Critique**: Use `However / Nevertheless / Despite their progress` to pinpoint the shared structural bottleneck of that entire school;
   - **Pivot (the most critical single sentence!)**: The final sentence of every subsection must turn back to your work—`In contrast to these approaches, our [MethodName] explicitly ...` (drawing a crisp boundary against prior work!).

---

> **Next Manual**: Once the front matter and structural skeleton are in place, the hardcore substance and evidence lie in methodology abstraction, experimental design, figure construction and authentic color palettes, table design, results discussion, conclusion, and reference budgeting. Continue to [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md).
