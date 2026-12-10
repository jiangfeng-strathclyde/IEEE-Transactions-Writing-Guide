# Verbatim Manual for IEEE TMC Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: All quantitative metrics in this manual are derived from per-paper parsing of **220 verified full-text IEEE TMC papers (100% published in 2024–2026, with 2025–2026 accounting for 93.6%)** archived in `05_IEEE_TMC/papers/` *(omitted in public release)*, synthesized with verbatim close reading of flagship exemplars across both writing subcultures.

---

## Part 1: Title — Word Count, Dual-Subculture Naming Rules, and Pitfall Prevention

The title is the very first line read by reviewers and the Associate Editor (AE). An IEEE TMC title must communicate three signals within **2 seconds**: **mobile/wireless/edge scenario** + **core system/optimization task** + **your breakthrough mechanism or system identity**.

### 1. Exact Word-Count Statistics (`n = 220`)

| Metric | Min | P10 | Q1 (Lower Quartile) | **Median (Sweet Spot)** | Mean | Q3 (Upper Quartile) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 4 w | 8 w | **9 w** | **11.0 w** | 10.9 w | **13 w** | 14.1 w | 18 w |

- **Golden Iron Rule**: Keep content-rich English words strictly within **9–13 words** (typically no more than 15 words; in IEEE two-column layout this spans **1.5–2 lines**, clean and punchy).
- **Colon Usage Rate**: **45.0% (99/220 papers)** contain a colon `:`—reflecting a crisp dual-track split where roughly half use colons (system prototype / two-part emphasis) and half omit them (classic optimization / resource allocation).

### 2. "6 Major Naming Paradigms" Extracted from 220 Papers & Subculture Matching

| Rank | Naming Structure Pattern | Count & Share | Structural Formula | Verbatim Published Examples (from `verbatims.txt`) | Best-Matched Subculture |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Method/Mechanism + `for / in` + Mobile Task/Network** | **89 papers (40.5%)** | `[Core Method/Optimization] for [Mobile/Edge Task] (via/in [System])` | • `Automated Federated Pipeline for Parameter-Efficient Fine-Tuning of Large Language Models` (10w)<br>• `Mobility-Aware Seamless Service Migration and Resource Allocation in Multi-Edge IoV Systems` (11w)<br>• `Distributionally Robust Optimization for Aerial Multi-Access Edge Computing via Cooperation of UAVs and HAPs` (14w) | **Subculture B Top Pick** (MEC resource allocation, FL, UAV/satellite optimization)—authoritative, steady, ultra-dense in information |
| **2** | **System/Framework Acronym + Colon + Functional Subtitle** | **72 papers (32.7%)** | `[SystemName]: [Core Capability/Framework] for/With/On [Mobile Platform]` | • `EdgeMoE: Empowering Sparse Large Language Models on Mobile Devices` (9w)<br>• `TypeFly: Low-Latency Drone Planning With Large Language Models` (8w)<br>• `HSplitLoRA: A Heterogeneous Split Parameter-Efficient Fine-Tuning Framework for Large Language Models` (11w)<br>• `X5G: An Open, Programmable, Multi-Vendor, End-to-End, Private 5G O-RAN Testbed With NVIDIA ARC and OpenAirInterface` (15w) | **Subculture A Top Pick** (mobile systems, on-device AI, wireless sensing, 5G/O-RAN prototypes, open-source systems)—builds instant brand recall |
| **3** | **Non-Acronym Two-Part Colon Structure** | **27 papers (12.3%)** | `[Problem/Phenomenon]: [Theoretical Analysis / Mechanism / Empirical Study]` | • `Hierarchical Split Federated Learning: Convergence Analysis and System Optimization` (9w)<br>• `Federated Digital Twin Construction via Distributed Sensing: A Game-Theoretic Online Optimization With Overlapping Coalitions` (14w)<br>• `Understanding Large Language Models in Your Pockets: Performance Study on COTS Mobile Devices` (13w) | Ideal for **"Architecture + Theoretical Optimization" dual contributions** or **Measurement Studies** |
| **4** | **Direct Compound Noun Phrase (No Colon, No Long Prepositional Chain)** | **16 papers (7.3%)** | `[Adjective/Domain] [Core Architecture/Problem] Over/Resilient to [Condition]` | • `Federated Learning Resilient to Byzantine Attacks and Data Heterogeneity` (9w)<br>• `Hierarchical Learning and Computing Over Space-Ground Integrated Networks` (8w)<br>• `Lightweight Federated Learning Over Wireless Edge Networks` (7w) | Clean and commanding; ideal for lightweight/resilient frameworks in new scenarios |
| **5** | **Task Goal + `With / via` + Key Mechanism** | **11 papers (5.0%)** | `[Specific Mobile Task] With/via [Core Mechanism]` | • `Optimizing Split Federated Learning With Unstable Client Participation` (8w)<br>• `Scheduling Drone and Mobile Charger via Hybrid-Action Deep Reinforcement Learning` (10w)<br>• `3D Cooperative Positioning via RIS and Sidelink Communications With Zero Access Points` (12w) | Best when your **specific constraint or scenario condition** (e.g., `Unstable Client Participation`, `Zero Access Points`) is the strongest hook |
| **6** | **Directional Manifesto / Question (`Toward / Can We...?`)** | **5 papers (2.3%)** | `Toward [Goal] Through [Mechanism]` or `Can We [Question]?` | • `Toward Communication-Efficient Decentralized Federated Graph Learning Over Non-IID Data` (9w)<br>• `Can We Enhance the Quality of Mobile Crowdsensing Data Without Ground Truth?` (12w) | Suited for exploratory frontier problems or mechanism studies challenging conventional wisdom |

### 3. Verbatim Pitfall Rules for IEEE TMC Titles
1. **Strict Title Case**: Capitalize all content words and prepositions of ≥4 letters (`With`, `Over`, `From`, `Through`, `Without`); keep articles and short prepositions lowercase (`a, an, the, in, on, of, for, to, via, and`); **always capitalize the first word after a colon**.
2. **Acronym Restraint**: Standard community acronyms (`UAV`, `5G`, `6G`, `LEO`, `MEC`, `O-RAN`, `RIS`, `IoV`, `COTS`) may appear directly in the title; place your own invented system name before the colon (`EdgeMoE:`, `PACP:`, `radarODE:`), and never force readers to guess obscure acronyms in a subtitle.
3. **Three Point-Deducting Anti-Patterns**: Never write `Study on... / Research on...`; never stack empty adjectives (`A Novel, Efficient, and Robust Framework...`); never end a title with a period `.`.

---

## Part 2: Abstract — Length, Sentence Count, and Sentence-by-Sentence Functional Map (`S1→S_last`)

An IEEE TMC abstract must be a **single paragraph**, free of citation brackets `[1]` and complex display equations. Every technical acronym must be spelled out on first appearance (e.g., `mobile edge computing (MEC)`, `federated learning (FL)`).

### 1. Exact Quantitative Profile Across 219 TMC Abstracts

| Metric | P10 | Q1 | **Median** | Mean | Q3 | P90 | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 166 w | **181.5 w** | **201.0 w** | 212.5 w | **227.0 w** | 254.2 w | **Golden Bullseye: 185–230 words** (IEEE CS style favors tight density, zero fluff) |
| **Sentence Count** | 7 sent. | **8 sent.** | **9.0 sent.** | 8.8 sent. | **10 sent.** | 11 sent. | **Golden Bullseye: 8–10 sentences**, averaging 22–25 words each |
| **Share Containing Exact Numerical Gains** | — | — | **4.6%** | — | — | — | **Crucial journal difference!** Unlike CV/TGRS, most TMC optimization abstracts state rigorous qualitative/theoretical takeaways (`significantly reduces training latency`, `asymptotic optimum within polynomial-time complexity`); however, for **systems/measurement papers** (like `TypeFly` stating `reduce up to 62% response time`, or `PACP` stating `8.27% and 13.60%`), citing 1–2 headline numbers is a strong plus! |
| **Share Including Code URL in Abstract** | — | — | **10.0%** | — | — | — | Overall corpus open-source rate is **27.7%**, with 10.0% (e.g., `EdgeMoE`, `AGOD`) placing the GitHub link directly in the final sentence of the abstract |

### 2. Sentence-by-Sentence Functional Map: What Every Sentence Does Across 219 Abstracts

Based on `corpus_summary.json` role annotations across all 219 abstracts from `S1` to `S_last`, TMC's most reliable **"8–9 Sentence Golden Rhythm"** is:

| Sentence Slot | Core Logical Mission | Empirical Distribution (219 Papers) | Highest-Frequency Published TMC Openers (from `top_openers_by_role`) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor mobile/edge domain context & task value** | **79.0% (173/219)** establish domain context & importance; 9.1% open straight with the pain point | • `Unmanned aerial vehicles (UAVs) / Mobile Edge Computing (MEC) / Federated learning (FL) / Large language models (LLMs) ...`<br>• `The rapid advancement of [Mobile Tech] has enabled [Application].` |
| **S2** | **Introduce existing paradigm and immediately expose core pain point/bottleneck** | **47.0% (103/219)** summarize existing paradigms; **39.3% (86/219)** pivot immediately to the core pain point | • `However, due to the [limited battery / bulky weights / dynamic channel / heterogeneous resources], existing [methods] suffer from [Bottleneck].`<br>• `While [FL/MEC/LLM] offers ..., [Real-world Constraint] makes it challenging to ...` |
| **S3** | **Deepen second pain point OR reveal your proposed solution** | **28.8% (63/219)** formally propose the solution; **28.3% (62/219)** add a second pain point; **42.5%** begin outlining the core mechanism | • **`In this paper, we`** (highest-frequency opener in the entire corpus, **51 papers**!) `propose/present [SystemName], a ...`<br>• **`To address these challenges / this issue / this challenge,`** (**59 papers combined**!) `we propose ...`<br>• `In this work, we ...` (12 papers) |
| **S4** | **Overview system architecture OR formulate the optimization problem** | **52.1% (114/219)** enter technical mechanism/modeling; **32.9%** carry forward the solution proposal | • `Specifically, we first formulate a [joint optimization / two-timescale / MILP] problem to [Objective] subject to [Constraints].`<br>• `[SystemName] achieves [Goal] by [Core Architectural Idea].` |
| **S5** | **Unpack Core Mechanism 1 (or decomposition / theoretical derivation)** | **59.8% (131/219)** detail core mechanisms or theoretical results | • `To this end, we ...` / `To solve the problem, we decompose it into ...`<br>• `This design is motivated by a key observation that ...` |
| **S6** | **Unpack Core Mechanism 2 (subproblem solver / pipeline / prefetch / quantization)** | **60.7% (133/219)** advance core algorithms or system modules | • `Furthermore / Moreover, we incorporate / develop [Technique 2] to ...`<br>• `In the first stage, ... In the second stage, ...` |
| **S7** | **State theoretical properties (convergence / complexity / equilibrium) OR Mechanism 3** | **62.1% (136/219)** technical mechanism & theoretical takeaways; **12.8%** enter evaluation early | • `Based on the theoretical analysis, we prove that [Algorithm] achieves [convergence bound / asymptotic optimality / polynomial-time complexity].`<br>• `Finally, [Mechanism 3] is designed to further reduce [Overhead].` |
| **S8 (`S_penultimate`)** | **Experimental platform / simulation validation & headline comparison** | Evaluation share jumps to **24.7% (54/219)** at the penultimate slot; if there is no code-link sentence, this holds the final pre-closing mechanism or result | • **`Simulation results demonstrate/show that`** (13 papers) `the proposed [Method] significantly outperforms state-of-the-art benchmarks in [Latency/Energy/Accuracy].`<br>• **`Extensive/Experimental results demonstrate that`** (13 papers) `on [real-world testbed / COTS devices / datasets], [SystemName] achieves ...` |
| **S9 (`S_last`)** | **Closing experimental takeaway / robustness / or open-source URL** | **38.4% (84/219)** close with experimental results; **9.6% (21/219)** close with open-source URL; **8.7% (19/219)** highlight robustness or broader impact | • `The code is available at https://github.com/xxx/xxx.`<br>• `Moreover, extensive evaluations under [varying network scales / unexpected conditions] verify the scalability and robustness of [Method].` |

### 3. Verbatim Sentence-by-Sentence Dissection of Published Abstracts from Both Subcultures

#### Exemplar A (Subculture A: Mobile Systems / On-Device AI) — `EdgeMoE` (`TMC_001`, 2025, 203 words, 8 sentences)
> - **[S1 Domain Anchor]** *Large language models (LLMs) such as GPTs and Mixtral-8x7B have revolutionized machine intelligence due to their exceptional abilities in generic ML tasks.*
> - **[S2 Mobile Pain Point]** *Transiting LLMs from datacenters to edge devices brings benefits like better privacy and availability, but is challenged by their massive parameter size and thus unbearable runtime costs.*
> - **[S3 System Proposal]** *To this end, we present EdgeMoE, an on-device inference engine for mixture-of-expert (MoE) LLMs – a popular form of sparse LLM that scales its parameter size with almost constant computing complexity.*
> - **[S4 Core Architectural Overview]** *EdgeMoE achieves both memory- and compute-efficiency by partitioning the model into the storage hierarchy: non-expert weights are held in device memory; while expert weights are held on external storage and fetched to memory only when activated.*
> - **[S5 Empirical Motivation Anchor]** *This design is motivated by a key observation that expert weights are bulky but infrequently used due to sparse activation.* (**Masterstroke!** Captures the Pilot Measurement's core finding inside the abstract in a single sentence!)
> - **[S6 Two Key System Mechanisms]** *To further reduce the expert I/O swapping overhead, EdgeMoE incorporates two novel techniques: (1) expert-wise bitwidth adaptation that reduces the expert sizes with tolerable accuracy loss; (2) expert preloading that predicts the activated experts ahead of time and preloads it with the compute-I/O pipeline.*
> - **[S7 Real-Device Results]** *On popular MoE LLMs and edge devices, EdgeMoE showcase significant memory savings and speedup over competitive baselines.*
> - **[S8 Open-Source Code]** *The code is available at https://github.com/UbiquitousLearning/mllm.*

#### Exemplar B (Subculture B: Mobile Edge Online Optimization) — `TACO` (`TMC_209`, 2024, 200 words, 7 sentences)
> - **[S1 Domain Anchor]** *Human digital twin (HDT) is an emerging paradigm that bridges physical twins (PTs) with powerful virtual twins (VTs) for assisting complex task executions in human-centric services.*
> - **[S2 Research Thread]** *In this paper, we study a two-timescale online optimization for building HDT under an end-edge-cloud collaborative framework.*
> - **[S3 Domain-Specific System Feature]** *As a unique feature of HDT, we consider that PTs’ corresponding VTs are deployed on edge servers, consisting of not only generic models placed by downloading experiential knowledge from the cloud but also customized models updated by collecting personalized data from end devices.*
> - **[S4 Constraints & Joint Objective]** *To maximize task execution accuracy with stringent energy and delay constraints, and by taking into account HDT’s inherent mobility and status variation uncertainties, we jointly and dynamically optimize VTs’ construction and PTs’ task offloading, along with communication and computation resource allocations.*
> - **[S5 Core Insight + Algorithm Proposal]** *Observing that decision variables are asynchronous with different triggers, we propose a novel two-timescale accuracy-aware online optimization approach (TACO).*
> - **[S6 Mathematical Solution Path]** *Specifically, TACO utilizes an improved Lyapunov method to decompose the problem into multiple instant ones, and then leverages piecewise McCormick envelopes and block coordinate descent based algorithms, addressing two timescales alternately.*
> - **[S7 Theoretical Bound + Simulation Closure]** *Theoretical analyses and simulations show that the proposed approach can reach asymptotic optimum within a polynomial-time complexity, and demonstrate its superiority over counterparts.*

> **Self-Reference Tip**: Across the 219 TMC abstracts, `In this paper, we` (51 papers) and `In this work, we` (12 papers) dominate overwhelmingly (unlike IEEE GRSS journals, IEEE Computer Society does not enforce `this article`; simply use `this paper` consistently throughout the manuscript and never mix the two).

---

## Part 3: Index Terms — IEEE CS Conventions & 4-Layer Precision Term Selection

### 1. Exact Statistics & IEEE Computer Society Formatting (`n = 201`)
- **Count Distribution**: Median **5.0 terms**, mean **4.6 terms**, golden range **4–5 terms** (normal 3–6 terms).
- **IEEE Computer Society Visual Signature**: TMC uses the IEEE CS template (`\documentclass[10pt,journal,compsoc]{IEEEtran}`). Keywords are introduced by **`Index Terms—`**, and published issues typically conclude the block with an automatic solid diamond ornament **`✦`** (auto-generated by the LaTeX class—do not manually insert symbols).
- **Ordering Habit**: Only **5.5%** of arXiv preprints in our corpus sort terms strictly alphabetically. Most TMC authors follow a logical progression: **"Macro Domain → Core Scenario → Backbone Method → Signature Mechanism"** (strict A–Z alphabetical ordering is also completely valid, as long as formatting is uniform: capitalize only the first word of the first term unless proper nouns/acronyms, comma-separated, ending with a period).

### 2. The "4-Layer Golden Term-Selection Method" (4–5 Terms to Route to the Right Reviewers)
1. **Layer 1: Macro Mobile/Edge Domain (1 term)** — determines which AE pool handles your paper (e.g., `Mobile edge computing`, `Federated learning`, `Low-altitude economy`, `LEO satellite network`, `Wireless sensing`).
2. **Layer 2: Core Task / Resource Object (1 term)** — anchors the task (`task offloading`, `resource allocation`, `on-device inference`, `collaborative perception`, `vital sign monitoring`, `service migration`).
3. **Layer 3: Underlying Technology / Optimization Paradigm (1–2 terms)** — matches reviewer expertise (`large language models`, `split learning`, `deep reinforcement learning`, `diffusion models`, `Lyapunov optimization`, `game theory`, `submodular optimization`).
4. **Layer 4: Signature Constraint or Mechanism (1 term)** — highlights differentiation (`convergence analysis`, `two-timescale online optimization`, `energy efficiency`, `channel state information`, `mixture of experts`, `heterogeneous devices`).

- **Top-Frequency Keywords Across 220 TMC Papers (2024–2026 Bellwether)**: `federated learning` (16), `large language model(s)` (13), `unmanned aerial vehicle(s) / UAV` (13), `resource allocation` (12), `mobile edge computing` (11), `edge computing` (11), `deep reinforcement learning` (10+4), `semantic communication` (8), `diffusion model(s)` (8), `split learning` (7), `task offloading` (7), `6G` (7), `multi-agent reinforcement learning` (6), `fine-tuning` (5), `generative AI` (5), `split federated learning` (4), `digital twin` (4), `convergence analysis` (4), `Lyapunov optimization` (3), `energy efficiency` (3).

---

## Part 4: Paragraph-by-Paragraph Blueprint for Introduction and Related Work

### 1. Hard Empirical Evidence: Should Related Work Sit in Section II, at the End, or Inside the Introduction?

This is the structural decision that confuses newcomers most—and best showcases TMC's "dual-subculture" character! Based on `corpus_summary.json` across **159 papers with clean section trees**, TMC has a median of **7.0 top-level sections** (`Q1–Q3`: **6–8 sections**), with **3 fully canonical section flows**:

| Structural Flow Pattern | Empirical Share | Complete Top-Level Section Flow | When to Choose This Structure |
| :--- | :---: | :--- | :--- |
| **Pattern A: Standalone `II. RELATED WORK` in Section II** (Highest total share!) | Standalone RW total **64.2%**; Section II titled `RELATED WORK(S)` alone accounts for **72 papers** (54+18) | `I. Introduction → II. Related Work → III. System Model & Problem Formulation → IV. Algorithm Design / Theoretical Analysis → V. Performance Evaluation → VI. Conclusion` (#1 single flow across the corpus, 17 papers) | **Subculture B default!** Ideal for systematically contrasting 2–3 prior lines of work (with an optional comparison table) before introducing your formal math model. |
| **Pattern B: Put `II. PILOT / MOTIVATION` First, Place `RELATED WORK` Near the End (Before Conclusion)!** | Classic mobile systems variant of standalone RW (see `top_12_section_flows` #10, `EdgeMoE`, `FedPipe`) | `I. Introduction → II. Pilot Experiments and Analysis / Background & Motivation → III. System Design → IV. Implementation → V. Evaluation → VI. Related Work → VII. Conclusion` | **Strongly recommended for Subculture A (mobile systems / on-device AI / wireless sensing / O-RAN testbeds)!** Inherited from MobiCom / MobiSys / SenSys—readers want your empirical motivation and system design right after the Intro, not two pages of literature survey! Placing RW after Evaluation also lets you contrast cleanly against your concrete system mechanisms. |
| **Pattern C: No Standalone Related Work; Jump Straight to `II. SYSTEM MODEL`** | Direct System Model/Prelims in Sec. II accounts for **25.2%**; merged RW into Intro/Method accounts for **10.7%** | `I. Introduction → II. System Model & Problem Formulation → III. Theoretical Analysis / Algorithm Design → IV. Simulation Results → V. Conclusion` (#2 single flow, 16 papers) | Tightly mathematical PHY/routing/theory papers with a single focused prior lineage (e.g., `TMC_217 Movable Antennas`, `TMC_220 KNBG-MHCE`), finishing all literature positioning inside paragraphs 2–3 of `I. Introduction`. |

> **One-Sentence Decision Rule**:
> - Doing **on-device system prototypes / wireless sensing / measurement-driven research** → pick **Pattern B without hesitation (Pilot Study/Motivation in Sec. II, Related Work near the end)**;
> - Doing **MEC / FL / UAV / vehicular optimization algorithms** → default to **Pattern A (standalone `II. RELATED WORK`)**; only use Pattern C if 2 full Intro paragraphs cleanly cover prior work and many heavy math sections follow.

---

### 2. Introduction Golden Volume & Paragraph Blueprint (Median 1,504 Words!)

Take note of a vital quantitative fact: **the median IEEE TMC Introduction is 1,504 words (mean 1,507.8 words, golden zone 1,147–1,747 words, P10–P90: 937–1,868 words)**—markedly longer than typical vision or short-letter venues! Why? TMC reviewers expect the Introduction to thoroughly lay out **real-world scenarios, industry/hardware empirical evidence, deep technical challenges, non-mathematical system intuition, and substantive contributions**—never a rushed two-paragraph skim.

#### TMC's "Six-Paragraph Golden Introduction Skeleton" (~1,250–1,650 words + strongly recommended Fig. 1 on Page 1 or 2)

1. **Paragraph 1: Macro Trend + Concrete Quantitative/Hardware Anchor + Scenario Urgency (200–280 words)**
   - **TMC Top-Tier Secret**: Never open with vague clichés like *"With the rapid development of 5G/AI..."*—drop **1–2 authoritative industry numbers or real device hardware facts** immediately!
   - *Published Examples*: `EPSL` (`TMC_208`) opens by citing 29 billion IoT devices by 2030 and notes VGG16 has 138M parameters (528 MB FP32); `EdgeMoE` (`TMC_001`) cites Qualcomm deploying 1B+ text-to-image models and Huawei deploying multimodal LLMs on smartphones, then does the hardware economics (105B GLaM needs 1 TB external storage costing < \$100, yet running it in memory requires 5 high-end GPUs costing \$65K); `FedPipe` (`TMC_004`) points directly to non-shareable hospital private data and edge servers equipped only with consumer RTX 3090-Ti GPUs.
2. **Paragraph 2: Evolution of Mainstream Paradigms & "Why Existing Routes Hit a Wall" (250–320 words)**
   - Trace prior work chronologically or by technical paradigm (e.g., centralized cloud training → federated learning FL → split federated learning SFL; or centralized snapshot routing → global-info distributed routing).
   - If using **Pattern C (no standalone Related Work)**, expand this into 2 paragraphs (~500 words) covering all baseline lineages.
3. **Paragraph 3: Core Pain Points & Deep Anatomy of Real Mobile Physical/System Challenges (300–400 words — Soul of the Intro!)**
   - Use crisp numbering (`First/Second/Third` or `Challenge 1 / Challenge 2`) to dissect **2–3 tightly coupled hard bottlenecks**, explaining why existing patches treat symptoms rather than root causes.
   - **Systems-Track Killer Bonus**: Anchor your **Fig. 1 (system overview or pilot bottleneck figure—51.8%+ of all Fig. 1s in TMC)** in Paragraph 3 or 4 so reviewers grasp the system landscape and pain points at a glance!
4. **Paragraph 4: Proposed Solution + Core Intuition Mapping (220–300 words)**
   - Explicitly declare `In this paper, we propose [SystemName/ApproachName]...`, explaining in **equation-free system intuition** how your core design unlocks each Challenge from Paragraph 3 one-by-one (for instance, `TypeFly` walks cleanly through `(1)–(6)` along Fig. 1 so even an outsider grasps the end-to-end flow in seconds!).
5. **Paragraph 5: Explicit Contributions List (220–300 words)**
   - **73.5% (161/219 papers)** of TMC papers use explicit bullets `•` or numbered lists `1) 2) 3)`; **3 items (30.4%, 49 papers) and 4 items (39.8%, 64 papers) total 70.2%**—the undisputed golden count!
6. **Paragraph 6: Paper Organization Roadmap (50–80 words)**
   - **35.2%** of TMC papers close the Intro with `The remainder of this paper is organized as follows. Section II ...` (given TMC's median **7 sections** and 15-page length, keeping this roadmap paragraph is strongly recommended!).

---

### 3. High-Scoring Contribution Styles & Published Verbatim Exemplars

According to `verbatims.txt`, TMC's highest-rated contribution style pairs **"Bold Lead-In + Concrete Action Verb + Technical Mechanism + Theoretical/Empirical Value"**. Never pad an empty bullet with *"We conduct simulations"* alone!

#### Published Exemplar 1 (Optimization Theory Track `TMC_003 HSFL` — Bound → Joint Formulation → Decomposition → Evaluation, 4-Item Golden Loop)
> *The key contributions of this paper are summarized as follows:*
> - *Given any number of network tiers, we theoretically derive the convergence bound of HSFL to quantify the impact of MS and MA on training performance under multi-tier systems. The theoretical analysis provides a foundation for system optimization of HSFL.*
> - *Based on the derived upper bound, we formulate a joint optimization problem for MA and MS, aiming to minimize training latency for achieving the target learning performance.*
> - *We decompose the joint optimization problem into two tractable sub-problems for MS and MA and develop efficient algorithms to solve them optimally, respectively. Then, we devise a block coordinate descent (BCD) based method to obtain efficient sub-optimal solutions to the joint optimization problem.*
> - *We implement and evaluate HSFL ... demonstrating significant reductions in training latency ...*

#### Published Exemplar 2 (System Modeling Track `TMC_005` / `TMC_023` — Bold Lead-Ins Anchoring Modules, Crystal Clear!)
> *The main contributions of this work can be detailed as follows:*
> - ***Framework / System Model:*** *We propose/model a representative [mobile/edge system] ... incorporating realistic [Gaussian-Markov mobility / heterogeneous edge servers] ...*
> - ***Algorithm / Core Mechanism:*** *We adopt/design [Core Mechanism] to [exact technical operation solving Challenge 2] ...*
> - ***Theoretical / System Guarantee & Evaluation:*** *We prove [complexity/convergence/equilibrium] and validate through [testbed/trace-driven evaluation] ...*

#### Published Exemplar 3 (Empirical Measurement Track `TMC_020` — Measure → Attribute → Guide Future Engines, 3 Razor-Sharp Bullets!)
> *We summarize our contributions as follows:*
> *1) We present a comprehensive measurement study of LLM inference on mobile platforms. We present not only metrics relevant to user experience, but also hardware and system characteristics that are critical to developers.*
> *2) We provide a thorough analysis of how hardware attributes and system dynamics impact on-device LLM performance and highlight potential bottlenecks in mobile LLM applications.*
> *3) Based on our measurement results, we propose several potential directions to accelerate on-device LLM inference.*

---

### 4. High-Scoring Related Work Organization (Standalone Section in 64.2% of Papers)

The worst mistake in TMC's Related Work is writing a laundry list: *"A did X [1], B did Y [2], C did Z [3]."* High-scoring Related Work strictly executes **"2–3 Thematic Subsections × Four-Step Critical Loop"** (~**700–1,100 words** total):

1. **Split into 2–3 clear thematic subsections by technical dimension** (e.g., for federated LLM fine-tuning at the edge: `A. On-Device & Edge LLM Adaptation`, `B. Parameter-Efficient Federated Fine-Tuning`, `C. Resource Allocation in Heterogeneous Edge Networks`);
2. **Execute the "Four-Step Loop" inside every subsection**:
   - (1) **Taxonomic opening** (1 sentence): group prior work in that sub-area into 2–3 design categories;
   - (2) **Representative trajectory** (3–5 sentences): distill representative methods using action-object phrasing (prioritizing last-3-year TMC / MobiCom / MobiSys / INFOCOM / JSAC works);
   - (3) **Shared limitation synthesis** (1–2 sentences): pinpoint which real mobile constraint this entire class overlooks (static homogeneity, unbounded signaling overhead, missing convergence guarantees, un-decoupled hardware I/O);
   - (4) **Pivot back to draw the boundary** (mandatory final sentence!): `In contrast to the above studies, our [SystemName] explicitly ...`
3. **Advanced Bonus Technique**: Place a compact **Qualitative Comparison Matrix Table** at the end of Related Work with 5–6 key columns (e.g., `Heterogeneity`, `Mobility`, `Imperfect CSI`, `Convergence Proof`, `Real Testbed`, `Overhead-Aware`), marking `✓ / ✗` for prior works and all `✓` in the bottom row for your method—reviewers grasp your irreplaceability in 3 seconds!
