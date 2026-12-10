# Verbatim-Level Manual for IEEE TWC Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: Every quantitative metric, sentence-position distribution, and verbatim exemplar in this manual is derived from automated precision parsing and close verbatim reading of **220 verified IEEE TWC full-text papers (98.2% ultra-recent from 2024–2026)** in ``04_IEEE_TWC/papers/`` *(omitted in public release)*, with raw statistics archived in ``corpus_stats/corpus_summary.json``.

---

## Part 1: Title — Word Count, Naming Formulas, and IEEE TWC Pitfall Guide

At IEEE TWC, a reviewer glancing at your title does not care how flashy the branding is—they want to lock onto **three elements within 2 seconds**: **what the wireless system/physical architecture is + what the core technical mechanism/problem is + which 6G scenario or constraint it targets**.

### 1. Exact Word-Count Statistics Across 220 Papers (n = 220)

| Statistical Metric | Min | P10 | Q1 (25th) | **Median (Sweet Spot)** | Mean | Q3 (75th) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Words** | 4 words | 7 words | **8 words** | **10.0 words** | 10.3 words | **12 words** | 14 words | 18 words |

- **Golden Rule**: Keep the title strictly within **8–13 content words** (spanning 1.5–2 crisp lines in IEEE two-column layout; beyond 16 words feels bloated, while under 6 words often reads overly broad like a survey or book title).
- **Colon Usage Rate**: **34.5% (76/220 papers)** include a colon `:`—markedly lower than remote sensing or CV journals (56%+). **The reason is deeply characteristic of the field**: TWC is an engineering-physics and mathematical-optimization flagship where most authors prefer **stating the technology and system directly** rather than forcing a flashy coined neural-network acronym.

### 2. Six Title-Naming Structural Paradigms Extracted from 220 Authentic Corpus Papers

| Rank | Naming Structural Paradigm | Count & Share | Structural Formula | Authentic Corpus Examples (All from Our 220-Paper Corpus) | Subgenre Fit & Advice |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Core Method/Architecture + `for / in` + System/Scenario** | **103 papers (46.8%)** | `[Method/Architecture] for/in [Wireless System/Scenario] (Under/in the Face of [Constraint])` | • `Stacked Intelligent Metasurfaces for Multiuser Downlink Beamforming in the Wave Domain` (11 words)<br>• `Holographic Metasurface-Based Beamforming for Multi-Altitude LEO Satellite Networks` (8 words)<br>• `Hybrid Precoding for WideBand Millimeter Wave MIMO Systems in the Face of Beam Squint` (14 words)<br>• `Hybrid Delay-Phase Precoding in Wideband UM-MIMO Systems Under True Time Delay and Phase Shifter Hardware Limitations` (16 words) | **Top default choice at TWC!** Sober, authoritative, free of hype; works universally for optimization and theory papers |
| **2** | **Two-Part Colon Structure (System/Problem : Perspective/Variables/Method)** | **58 papers (26.4%)** | `[Physical System or Core Problem]: [Metrics / Joint Variables / Solution Paradigm]` | • `Tri-Hybrid Beamforming for Radiation-Center Reconfigurable Antenna Array: Spectral Efficiency and Energy Efficiency` (12 words)<br>• `Multiuser Communications With Movable-Antenna Base Station: Joint Antenna Positioning, Receive Combining, and Power Control` (14 words)<br>• `Integrated Sensing and Communication With Massive MIMO: A Unified Tensor Approach for Channel and Target Parameter Estimation` (17 words)<br>• `Integrated Sensing and Communications for Low-Altitude Economy: A Deep Reinforcement Learning Approach` (12 words) | Ideal when your work features **multiple coupled optimization variables**, **dual metrics (e.g., SE & EE)**, or a **specific algorithmic/experimental angle** |
| **3** | **Preposition-Free Compound Noun Phrase** | **24 papers (10.9%)** | `[Enabling Tech]-Enabled/Aided/Assisted [Core Wireless System/Task]` | • `Movable Antenna Enabled Integrated Sensing and Communication` (7 words)<br>• `Movable Antenna-Aided Near-Field Integrated Sensing and Communication` (7 words)<br>• `Energy-Efficient Probabilistic Semantic Communication Over Space-Air-Ground Integrated Networks` (8 words)<br>• `Cooperative ISAC-Empowered Low-Altitude Economy` (4 words) | Best for pioneering early-mover papers introducing a **new physical combination**; punchy, but demands high novelty in the body |
| **4** | **Acronym/Concept + Colon + Full Specification** | **18 papers (8.2%)** | `[Acronym / Crisp Concept]: [Core Problem or Mechanism Description]` | • `LinFormer: A Linear-Based Lightweight Transformer Architecture for Time-Aware MIMO Channel Prediction` (11 words)<br>• `Sensing-Secure ISAC: Ambiguity Function Engineering for Impairing Unauthorized Sensing` (9 words)<br>• `Movable Antenna-Enabled ISAC: Tackling Slow Antenna Movement, Dynamic RCS, and Imperfect CSI via Two-Timescale Optimization` (15 words)<br>• `FAS Versus ARIS: Which Is More Important for FAS-ARIS Communication Systems?` (11 words) | Reserve strictly for **distinctive neural architectures (AI camp)**, **novel security/networking concepts**, or **comparative analytical questions**; optimization papers should avoid forcing awkward acronyms! |
| **5** | **Task/System + `With / Using / via` + Enabling Mechanism** | **15 papers (6.8%)** | `[Task or Network Scenario] With/Using/via [Core Physical or Algorithmic Mechanism]` | • `Near-Field Integrated Sensing and Communication With Extremely Large-Scale Antenna Array` (10 words)<br>• `Generating High Dimensional User-Specific Wireless Channels Using Diffusion Models` (9 words)<br>• `Near-Field Beam Tracking With Extremely Large Dynamic Metasurface Antennas` (9 words) | Prefer when your **physical task or 6G scenario** is the primary anchor |
| **6** | **Theoretical Statement / Conceptual Framing** | **2 papers (0.9%)** | `A [Physical/Math Property] Representation/Modulation for [System]` | • `A Physics-Compliant Diagonal Representation for Wireless Channels Parametrized by Beyond-Diagonal Reconfigurable Intelligent Surfaces` (13 words)<br>• `Pre-Chirp-Domain Index Modulation for Full-Diversity Affine Frequency Division Multiplexing Toward 6G` (11 words) | For papers with exceptionally pure electromagnetic physics modeling or novel waveform modulation |

### 3. Verbatim Pitfall Rules for IEEE TWC Titles
1. **Strict Title Case Convention**: Capitalize all content words and prepositions/conjunctions of ≥4 letters (`With`, `Over`, `Under`, `Using`, `From`, `Toward`, `Versus`); keep articles and short prepositions (`a, an, the, in, on, of, for, to, via, and`) lowercase; **always capitalize the first word after a colon**; never end with a period `.`.
2. **Restrained Abbreviations**: `MIMO`, `OFDM`, `UAV`, `LEO`, `RIS`, `ISAC`, `6G`, and `mmWave` are universally recognized in TWC and may appear directly; avoid putting obscure or self-coined abbreviations bare in the title (e.g., prefer `Movable Antenna` over bare `MA`).
3. **Eliminate Cheap Filler Words**: Never write `Study on...`, `Research on...`, or `A Novel and Efficient Algorithm for...` (to TWC reviewers, "Novel" and "Efficient" are not asserted in adjectives—they are proved via complexity bounds and simulation curves).

---

## Part 2: Abstract — Length, Sentence Count, and Sentence-by-Sentence Functional Map

IEEE TWC enforces strict length and information-density standards on the abstract (submission portals typically cap it at **≤250 words**, written as a single paragraph with no citation numbers `[1]`, no standalone numbered equations, and every acronym spelled out upon first occurrence).

### 1. Exact Quantitative Profile of 220 TWC Abstracts

| Metric | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation & Target |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Words** | 168.8 words | **182.0 words** | **206.0 words** | 224.8 words | **246.2 words** | 288.5 words | **Golden target: 190–245 words** (never exceed IEEE's 250-word hard limit!) |
| **Total Sentences** | 6.0 sents | **7.0 sents** | **8.0 sents** | 8.7 sents | **10.0 sents** | 12.0 sents | **Golden target: 8–10 sentences**, averaging 24–27 words per sentence |
| **Includes Exact % / Multiplier Gains** | — | — | **8.2%** | — | — | — | Most TWC abstracts conclude with qualitative superiority statements; however, if you have a striking hardware/rate/latency leap (e.g., `10× lower latency`, `59.8% gain`, `half pilot overhead`), including one concrete figure is a strong bonus! |
| **Ends with Open-Source Code URL** | — | — | **1.8%** | — | — | — | Still rare (unlike 50%+ in CV), yet sharing MATLAB/Python simulation code at the end of the abstract wins substantial reviewer goodwill in SIM/MA/AI tracks |

### 2. Sentence-by-Sentence Decryption: The Logical Job of Every Sentence in 220 TWC Abstracts

Through automated sentence-level functional annotation (`S1` → `S_last`) across **220 TWC abstracts**, we extracted the canonical **IEEE TWC "8-Sentence Golden Architecture"** (the biggest difference from CV/remote-sensing journals is that **the middle of a TWC abstract devotes 3–5 full sentences to detailing system modeling, optimization problem `(P1)`, and non-convex decomposition steps**!):

| Position | Core Logical Mission | Empirical Distribution Across 220 Papers | Highest-Frequency Idiomatic Openers (Ready to Reuse!) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor 6G/wireless background & value** (or open directly with the proposed architecture) | **68.6% (151/220)** establish domain background & significance; 16.4% introduce existing paradigms directly | • `Integrated sensing and communication (ISAC) / Movable antenna (MA) is an emerging technology that...`<br>• `Unmanned aerial vehicles (UAVs) / Low Earth Orbit (LEO) satellite networks...`<br>• *(Fast-paced opener, 8.2%)*: `In this paper, we propose/investigate a [System] based on...` |
| **S2** | **Introduce limitations of prior paradigms / core physical or hardware pain points** (or specify study target) | 46.4% set system/paradigm context; **27.3% pivot immediately to the core pain point** (S2–S4 form the pain-point & formulation bridge) | • `However, [beam squint effect / existing hybrid precoding / prior studies / limited radio resources]...`<br>• `Despite their potential, [joint design / practical deployment] remains a formidable challenge due to...` |
| **S3** | **Formally introduce the proposed system / research objective** (the pivotal turn!) | **29.1%** formally unveil the proposal; **59.1%** enter technical modeling & formulation directly | • **`In this paper, we`** `study/investigate/propose...` (#1 most frequent opener across the corpus, appearing **51 times**!)<br>• `To address this issue / these challenges, we propose...` |
| **S4** | **State the mathematical model and core optimization problem `(P1)`** (objective + variables + constraints!) | **64.1%** unpack technical modeling and problem formulation | • `Specifically, we first model [the channel / system] and formulate an optimization problem to maximize/minimize [Objective] by jointly optimizing [Variables], subject to [Constraints].`<br>• `We aim to maximize [Metric] by jointly optimizing...` |
| **S5** | **Diagnose non-convexity/coupling and present the overall solution framework** | 63.6%+ introduce the core solver architecture | • `To solve/tackle this challenging non-convex optimization problem with coupled variables, we propose a [two-loop / alternating / penalty-based / Lyapunov] iterative algorithm.` |
| **S6** | **Unpack key subproblem techniques, closed-form updates, or theoretical Result 1** | 59.5%+ detail mathematical techniques (FP/SCA/MM/PDD/KKT/Theorem) | • `Specifically, in the inner/outer loop, [Variable A] is updated via [closed-form KKT / BCD / PDD], while [Variable B] is optimized via [MM / PGA / SCA].` |
| **S7 (Penultimate)** | **Add low-complexity variant / theoretical bound proof / or initiate validation** | 60.0% wrap up technical mechanisms (complexity/convergence/extensions); 21.8% begin numerical validation early | • `To further reduce computational complexity, we develop a [low-complexity / closed-form] scheme...`<br>• `Furthermore, we analyze the [convergence / uniqueness condition / effective Rayleigh distance / upper bound]...` |
| **S8 (Final)** | **Numerical simulation validation & key performance takeaway** (closing the loop on the pain point!) | **43.6% (96/220)** report simulation validation & outcomes; 41.4% blend mechanism + findings; 9.1% state broader impact | • **`Simulation results show/validate/demonstrate that`** `...` (the #1 canonical closing opener!)<br>• **`Numerical results demonstrate/show that`** `the proposed scheme significantly outperforms [benchmarks] and approaches [upper bound].` |

### 3. Sentence-by-Sentence Walkthrough of Two Authentic Published Abstracts

#### Exemplar A (Standard 8-Sentence Median Length): `TWC_216` (2024, 249 words, 8 sentences — textbook optimization structure!)
> - **[S1 Domain Background]** *Movable antenna (MA) is an emerging technology which enables a local movement of the antenna in the transmitter/receiver region for improving the channel condition and communication performance.*
> - **[S2 Research Target]** *In this paper, we study the deployment of multiple MAs at the base station (BS) for enhancing the multiuser communication performance.*
> - **[S3 Channel Modeling]** *First, we model the multiuser channel in the uplink to characterize the wireless channel variation due to MAs' movements at the BS.*
> - **[S4 Core Optimization Problem `(P1)` (objective + 3 variable blocks + 3 physical constraints in one crisp sentence!)]** *Then, an optimization problem is formulated to maximize the minimum achievable rate among multiple users for MA-aided uplink multiuser communications by jointly optimizing the MAs' positions, their receive combining at the BS, and the transmit power of users, under the constraints of finite moving region for MAs, minimum inter-MA distance, and maximum transmit power of each user.*
> - **[S5 Overall Algorithmic Framework]** *To solve this challenging non-convex optimization problem, a two-loop iterative algorithm is proposed by leveraging the particle swarm optimization (PSO) method.*
> - **[S6 Outer-Loop Mechanism]** *Specifically, the outer-loop updates the positions of a set of particles, where each particle's position represents one realization of the antenna position vector (APV) of all MAs.*
> - **[S7 Inner-Loop Mechanism]** *The inner-loop implements the fitness evaluation for each particle in terms of the max-min achievable rate of multiple users with its corresponding APV, where the receive combining matrix of the BS and the transmit power of each user are optimized by applying the block coordinate descent (BCD) technique.*
> - **[S8 Simulation Conclusion]** *Simulation results show that the antenna position optimization for MAs-aided BSs can significantly improve the rate performance as compared to conventional BSs with fixed-position antennas (FPAs).*

#### Exemplar B (Ultra-Crisp 6-Sentence Regular Issue): `TWC_004` (IEEE TWC 2026 published, 181 words, 6 sentences — model of conciseness for dual SE+EE objectives!)
> - **[S1 Direct Architectural Proposal]** *In this paper, we propose a tri-hybrid beamforming (THBF) architecture based on the radiation-center (RC) reconfigurable antenna array (RCRAA), including the digital beamforming, analog beamforming, and electromagnetic (EM) beamforming, where the EM beamformer design is modeled as RC selection.*
> - **[S2 Problem 1 (SE) + Algorithm 1]** *Aiming at spectral efficiency (SE) maximization subject to the hardware and power consumption constraints, we propose a tri-loop alternating optimization (TLAO) scheme for the THBF design, where the digital and analog beamformers are optimized based on the penalty dual decomposition in the inner and middle loops, and the RC selection is determined through the coordinate descent method in the outer loop.*
> - **[S3 Problem 2 (EE) + Algorithm 2]** *Aiming at energy-efficiency (EE) maximization, we develop a dual quadratic transform-based fractional programming (DQTFP) scheme, where the TLAO scheme is readily used for the THBF design.*
> - **[S4 Low-Complexity Closed-Form Variant]** *To reduce the computational complexity, we propose the Lagrange dual transform-based fractional programming (LDTFP) scheme, where each iteration has a closed-form solution.*
> - **[S5 Overall Simulation Finding]** *Simulation results demonstrate the great potential of the RCRAA in improving both SE and EE.*
> - **[S6 Algorithmic Trade-Off Insight]** *Compared to the DQTFP scheme, the LDTFP scheme significantly reduces the computational complexity with only minor performance loss.*

> **Essential Note for Novices**: In TWC submissions, **`In this paper`** holds an overwhelming majority (51 leading occurrences), while IEEE copyeditors sometimes normalize it to `In this article` during final production. In your submitted draft, simply **maintain 100% internal consistency** (use `In this paper` throughout or `In this article` throughout—never mix the two!).

---

## Part 3: Index Terms — Count, Ordering Norms, and Four-Tier Precision Selection

In IEEE TWC's submission system (ScholarOne / Author Portal), Index Terms directly govern which Associate Editor (AE) and reviewer pool receive your manuscript.

### 1. Exact Statistics Across 203 Papers and Official IEEE Formatting Rules
- **Count Statistics (n = 203)**: Median **5.0 terms**, mean **4.8 terms**, **golden range 4–5 terms** (P10–P90: 4–7 terms; fewer than 3 is too narrow, more than 7 dilutes focus).
- **Alphabetical Ordering Rule**: Although authors frequently list keywords arbitrarily in preprints (only 14.4% alphabetical in arXiv versions and 20.0% in our 5 local regular-issue PDFs), **official IEEE author guidelines recommend ordering `Index Terms` alphabetically A→Z**, capitalizing only the first letter of the first term (plus proper nouns and uppercase acronyms like `MIMO`, `ISAC`, `LEO`, `UAV`, `6G`), separating terms with commas, and **ending with a period `.`**. Sorting them cleanly looks polished and avoids proof-stage edits.
  - **Standard Example**: `Index Terms—Beamforming, integrated sensing and communication (ISAC), movable antenna (MA), physical-layer security (PLS), reconfigurable intelligent surface (RIS).`

### 2. The "Four-Tier Golden Selection Method" for Novices (Pick 4–5 Terms)
1. **Tier 1 — Core Wireless System / Architecture (1–2 terms)**: Declare your 6G track (e.g., `integrated sensing and communication (ISAC)`, `movable antenna (MA)`, `stacked intelligent metasurfaces (SIM)`, `cell-free massive MIMO`, `reconfigurable intelligent surface (RIS)`, `space-air-ground integrated network`).
2. **Tier 2 — Core Physical Task / Communication Function (1 term)**: Specify what is optimized or estimated (e.g., `beamforming`, `channel estimation`, `resource allocation`, `power allocation`, `physical layer security`, `semantic communication`, `antenna position optimization`).
3. **Tier 3 — Key Physical Phenomenon / Constraint (1 term)**: Signal problem depth (e.g., `beam squint`, `near-field`, `mutual coupling`, `wideband`, `imperfect CSI`, `Cramér-Rao bound`, `energy efficiency`).
4. **Tier 4 — Core Mathematical / Algorithmic Tool (1 term)**: Match reviewers fluent in your solver (e.g., `non-convex optimization`, `fractional programming`, `tensor decomposition`, `stochastic geometry`, `deep reinforcement learning`, `diffusion models`, `compressed sensing`).

### 3. 2024–2026 IEEE TWC Top High-Frequency Keyword Leaderboard (From 220 Papers)
- **Tier-1 Blockbusters**: `integrated sensing and communication (ISAC)` (28 across variants), `movable antenna (MA)` (20), `beamforming` (12), `semantic communication` (9), `channel estimation` (8), `reconfigurable intelligent surface (RIS)` (8), `deep learning` (7), `antenna position optimization` (7).
- **Strong Tier-2 Mainstays**: `6G` (6), `MIMO` (6), `stacked intelligent metasurfaces (SIM)` (5), `physical layer security` (5), `performance analysis` (5), `machine learning` (5), `power allocation` (4), `resource allocation` (4), `cell-free massive MIMO` (4), `fluid antenna system (FAS)` (4), `mutual coupling` (4).
- **High-Potential Emerging Frontiers**: `beam squint`, `wideband`, `hybrid beamforming`, `stochastic geometry`, `diffusion models`, `wave-based beamforming`, `pinching antennas`, `affine frequency division multiplexing (AFDM)`, `digital twin`, `unmanned aerial vehicle (UAV)`, `energy efficiency`.

---

## Part 4: Introduction & Related Work — TWC's Striking "Merge Rule" and Paragraph-by-Paragraph Dissection of the 1,600-Word Introduction

This is the single most common structural trap for cross-disciplinary newcomers: **"Should my IEEE TWC paper have a standalone `II. RELATED WORK` section?"**

### 1. The Striking Empirical Answer Across 219 Full-Text Papers: Only 7.8% Have a Standalone Related Work!

| Top-Level Section Structure Pattern | Sample Share (n = 219) | Typical Section Flow (from `corpus_summary.json`) | Definitive Author Recommendation |
| :--- | :---: | :--- | :--- |
| **Pattern A (Overwhelming Mainstream): Literature review embedded in `I. INTRODUCTION`, Section II goes straight to `SYSTEM MODEL`** | **64.8%** (System Model) + **27.4%** (direct method/domain section) = **92.2% total with NO separate Related Work!** | `I. INTRODUCTION → II. SYSTEM MODEL (AND PROBLEM FORMULATION) → III. PROPOSED ALGORITHM / METHODOLOGY → IV. SIMULATION RESULTS → V. CONCLUSION` | **The default rule for IEEE TWC!** The top Section II titles are `II. SYSTEM MODEL` (81 papers) and `II. SYSTEM MODEL AND PROBLEM FORMULATION` (34 papers)! |
| **Pattern B (Rare Exception): Standalone `II. RELATED WORK(S)`** | **Only 7.8%** (~17 papers: 7 `RELATED WORKS`, 6 `RELATED WORK`, plus minor variants) | `I. Introduction → II. Related Work → III. System Model → IV. Proposed Method → V. Results → VI. Conclusion` | Consider only if your paper spans **cross-disciplinary AI / federated learning / semantic communication** with 3 completely separate literature threads that cannot fit cleanly inside the Introduction. |

> **Immediately Connect a Linked Statistic**: Why is the median Introduction length at IEEE TGRS 1,172 words, whereas **the median Introduction length at IEEE TWC reaches 1,606.0 words (mean 1,614.4 words, golden zone 1,381–1,835 words, P10–P90: 1,199–2,031 words)**?
> **The answer is crystal clear!** Precisely because TWC embeds the entire ~500–700-word literature review directly inside `I. INTRODUCTION` (sometimes using internal subsections such as `A. Background` / `A. Prior Work` / `A. Related Work` / `B. Motivation and Contributions`, as in `TWC_002`, `TWC_008`, `TWC_217`, `TWC_219`), TWC Introductions are naturally much richer and deeper!

### 2. TWC's Secret Weapon Inside `I. Introduction`: Embedding a `TABLE I` Literature Comparison Matrix!

Inspecting high-scoring TWC papers (such as `TWC_007` and `TWC_008` in our corpus) reveals a remarkably effective tactic: right after reviewing prior literature in the Introduction, insert a **compact, laser-focused `TABLE I`** comparing 5–8 representative top-journal papers across 4–6 critical physical/technical dimensions using `✓` and `✗`—with **`Our Work` / `This Paper` at the bottom checking every `✓`**!
- Example 1: `TWC_007`, `TABLE I: A COMPARISON BETWEEN WAVE-BASED BEAMFORMING AND OTHER BEAMFORMING SCHEMES` (contrasting hardware implementation, RF chains, computational latency, and wave-domain processing);
- Example 2: `TWC_008`, `TABLE I: CONTRASTING THE NOVELTY OF OUR PAPER TO THE EXISTING LEO SATELLITE COMMUNICATIONS LITERATURE [7]–[11], [21], [22]`.
- **Reviewer Payoff**: Instead of wading through 1,000 words of dense prose to guess your delta, a reviewer grasps your exact marginal contribution in 3 seconds!

### 3. Paragraph-by-Paragraph Precision Blueprint for the 1,600-Word IEEE TWC Introduction (7 Building Blocks)

Whether or not you use `A./B.` subheadings, a top-tier TWC `I. INTRODUCTION` is built strictly from the following **7 logical blocks**:

| Paragraph | Target Length | Logical Mission & Drafting Guidelines |
| :--- | :---: | :--- |
| **Para. 1: 6G Macro Context & Rise of Core Technology** | 180–250 words | Anchor 6G demands (ultra-high throughput, low-altitude economy, space-air-ground integration, ISAC, sustainable energy efficiency) → naturally introduce your primary carrier technology (ISAC / MA / SIM / ELAA / LEO / FedFT), citing 3–6 high-impact surveys and foundational papers. |
| **Paras. 2–3: Grouped Literature Review (Not a Laundry List!)** | 450–650 words | **Replaces standalone Related Work!** Organize prior works along 2 clean threads (e.g., Para. 2 covers Thread 1 such as existing RIS/ISAC studies; Para. 3 covers Thread 2 such as beamforming/parameter estimation/channel modeling); group references concisely as `[7]–[11]`, summarizing each cluster's core contribution and underlying assumptions. |
| **Para. 4: Pain-Point Eruption & Physical/Math Gap Diagnosis (Motivation)** | 250–350 words | **The highest-value paragraph in the Introduction!** Pivot sharply with `However / Nevertheless / Despite these pioneering efforts`, exposing **2–3 hardcore physical, hardware, or algorithmic gaps** overlooked by prior works (e.g., wideband near-field beam split, ignoring finite TTD range and quantization, unobtainable full CSI, single-layer RIS inability to cancel interference, target eavesdropping leakage), optionally introducing the `TABLE I` comparison matrix. |
| **Para. 5: Proposed Overall Framework & Core Intuition** | 150–200 words | Transition with `Motivated by the aforementioned challenges, in this paper, we investigate/propose...` to unveil your system architecture and core breakthrough idea, building intuition before listing details. |
| **Para. 6: Explicit Main Contributions List** | 250–350 words | **74.5% (164/220 papers) use explicit numbered `1), 2), 3)` or bulleted `•` lists!** **3 items (31.7%) and 4 items (38.4%) together account for 70.1%** (never list only 1–2 thin bullets or pad to 6–7!). Give each item an **italicized/bold short lead-in title**, progressing cleanly from "system architecture & formulation → core algorithm/closed-form updates → theoretical proofs/complexity or low-overhead extensions → simulations & engineering insights." |
| **Para. 7: Paper Organization + Mathematical Notations** | 120–180 words | **45.9% of TWC papers include an Organization paragraph** (`The remainder of this paper is organized as follows...`); **most top TWC papers immediately follow it (or conclude the Introduction) with a dedicated `Notations:` paragraph** defining boldface uppercase/lowercase matrices and vectors, transpose $(\cdot)^T$, Hermitian $(\cdot)^H$, trace $\mathrm{Tr}(\cdot)$, norms $\|\cdot\|_2$, CSCG $\mathcal{CN}(\mu,\sigma^2)$, and $\mathrm{diag}(\cdot)$—keeping Section II equations spotless! |

### 4. Verbatim `Contributions` Exemplars from Authentic TWC Papers

Three distinct high-scoring TWC contribution styles curated from ``corpus_stats/verbatims.txt`` *(omitted in public release)*:

1. **Thematic Bold-Italic Lead-In Bullets (`TWC_011`, 2025, Holistic Analysis Camp — crystal-clear hierarchy!)**:
   > *The main contributions can be summarized as follows:*
   > - ***Sensing with Varying-Amplitude Data in OFDM ISAC (Time-Frequency Trade-Offs):*** *We introduce a novel MIMO-OFDM radar sensing algorithm based on an LMMSE estimate of the time-frequency domain radar channel, specifically tailored for detection with varying-amplitude random communication data...*
   > - ***ISAC Transmission Strategies (Spatial Trade-Offs):*** *To analyze the spatial domain trade-offs, we investigate two ISAC transmission strategies...*
2. **Architecture–Formulation–Algorithm–Simulation Four-Hit Bullets (`TWC_012`, 2025, Joint Optimization Camp — canonical template!)**:
   > *The main contributions of this paper are summarized as follows:*
   > - *We consider an MAs-aided RIS-ISAC system in the presence of an eavesdropping target, aiming at enhancing the PLS. Then, we formulate an optimization problem to maximize the sum-rate of all users by jointly optimizing... while ensuring...*
   > - *A two-layer iterative algorithm based on the penalty method is proposed to tackle the formulated non-convex optimization problem. In the inner-layer iterations...*
3. **Numbered Progression Style (`TWC_007` SIM Wave-Domain Beamforming & `TWC_013` DRL Low-Altitude ISAC, 2025)**:
   > *The main contributions of this paper are summarized as follows:*
   > *1) An SIM-based transceiver is designed for the downlink of a multiuser MISO wireless system... As a result, conventional beamforming schemes based on digital signal processing and high-resolution DACs are completely eliminated from the BS.*
   > *2) We formulate an optimization problem aiming at maximizing the sum rate of all UEs via jointly optimizing the transmit power allocation at the BS and the wave-based beamforming...*

### 5. Ready-to-Reuse Idiomatic `Notations` Paragraph Template for TWC

```text
Notations: Throughout this paper, scalars, vectors, and matrices are denoted by italic letters, boldface lowercase letters, and boldface uppercase letters, respectively. $(\cdot)^T$, $(\cdot)^*$, $(\cdot)^H$, and $(\cdot)^{-1}$ denote the transpose, conjugate, conjugate transpose (Hermitian), and inverse operations, respectively. $\mathbb{C}^{M \times N}$ and $\mathbb{R}^{M \times N}$ represent the spaces of $M \times N$ complex-valued and real-valued matrices, respectively. $|\cdot|$ and $\|\cdot\|_2$ denote the modulus of a complex scalar and the Euclidean norm of a vector, respectively, while $\|\cdot\|_F$ and $\mathrm{Tr}(\cdot)$ stand for the Frobenius norm and trace of a matrix. $\mathrm{diag}(\mathbf{a})$ denotes a diagonal matrix with the entries of $\mathbf{a}$ on its main diagonal. $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ represents the circularly symmetric complex Gaussian (CSCG) distribution with mean vector $\boldsymbol{\mu}$ and covariance matrix $\boldsymbol{\Sigma}$, and $\mathbb{E}[\cdot]$ denotes the statistical expectation.
```

With the front matter and 1,600-word Introduction locked in, proceed immediately to the hardcore core-body manual: [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)!
