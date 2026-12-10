# Verbatim Writing Template & Revision Self-Check Checklist for IEEE TMC

> **How to Use This Manual**:
> - **Drafting from Scratch**: Replace every bracketed `[instruction]` sentence-by-sentence from top to bottom to assemble a structurally complete, idiomatically natural, full-length manuscript fully compliant with **IEEE Transactions on Mobile Computing (IEEE TMC, CCF-A / IEEE Computer Society)** standards (target: 13–17 pages, 10,300–13,000 words).
> - **Targeted Revision of an Existing Draft**: Place your draft beside each section template and audit every sentence's logical mission alongside the **30-Item TMC Submission Red-Line Checklist** at the end.
> - **Dual-Subculture Tagging**:
>   - Tags marked **`[Subculture A | Mobile Systems / On-Device AI / Wireless Sensing]`** apply to measurement-driven prototypes and smartphone/Jetson/UAV/radar/O-RAN testbed papers (**Related Work near the end** is recommended, with `Pilot Experiments & Analysis` in Section II);
>   - Tags marked **`[Subculture B | Edge Computing / Resource Optimization / FL]`** apply to MEC offloading, online optimization, UAV/LEO satellite, and split federated learning papers (**`II. Related Work`** or direct **`II. System Model & Problem Formulation`** is recommended, paired with theorem proofs and algorithmic complexity).

---

## 1. Title Template (Strictly 9–13 Words, Never >15 Words, No Trailing Period)

- **Template A (Subculture A Top Pick, 32.7% | System Brand + Colon Subtitle)**:
  > `[SystemName]: [Core Capability/Mechanism] for [Specific Mobile/Edge Task] on/Over [Target Mobile Platform]`
  > *Example*: `EdgeMoE: Empowering Sparse Large Language Models on Mobile Devices`
- **Template B1 (Subculture B Top Pick, 40.5% | Method/Optimization + `for/in` + Mobile Network Task)**:
  > `[Core Optimization/Learning Approach] for [Specific Mobile/Edge/UAV Task] in/Over [Realistic Constraint/Network]`
  > *Example*: `Distributionally Robust Optimization for Aerial Multi-Access Edge Computing via Cooperation of UAVs and HAPs`
- **Template B2 (Dual-Contribution or Measurement Study, 12.3% | Non-Acronym Two-Part Colon)**:
  > `[Core Mobile Architecture/Phenomenon]: [Convergence Analysis / Online Optimization / Performance Study] on/With [Key Feature]`
  > *Example*: `Hierarchical Split Federated Learning: Convergence Analysis and System Optimization`

---

## 2. Abstract Sentence-by-Sentence Fill-in Template (Strictly 185–230 Words, 8–9 Sentences, Single Paragraph, No Citations/Display Equations)

```text
[S1 Domain context & mobile scenario value (~20–25 words)]
[Mobile Edge Computing (MEC) / Federated Learning (FL) / Large Language Models (LLMs) / Millimeter-Wave Sensing] has emerged as a transformative paradigm for enabling [Target Mobile Application, e.g., real-time on-device intelligence / collaborative autonomous driving / post-disaster rescue] in [mobile/wireless/6G] networks.

[S2 Existing mainstream paradigm & real physical Pain Point 1 (~25–30 words)]
However, deploying [Paradigm] in practical mobile environments faces severe challenges due to [Real-World Hard Constraint 1, e.g., stringent onboard memory and battery limits / heterogeneous edge GPU capacities / imperfect channel state information (CSI) and dynamic user mobility], which inevitably leads to [Concrete Failure: prohibitive I/O swapping latency / straggler bottlenecks / high outage probability].

[S3 Deepen Pain Point 2 or target root cause (~20–25 words; skip to S4 if single pain point)]
Moreover, existing solutions predominantly rely on [Idealized Assumption, e.g., homogeneous static nodes / full-connectivity fair transmission / centralized snapshot routing], overlooking the tight coupling between [Physical/System Factor A] and [Task/Learning Factor B].

[S4 Present your solution (~20–25 words; corpus #1 opener "In this paper, we")]
To address these challenges, in this paper, we propose [SystemName / ApproachName], a [core characterization, e.g., storage-hierarchy inference engine / two-timescale online optimization framework / priority-aware collaborative framework] for [Specific Task].

[S5 Core insight + macro architecture / problem formulation (~25–30 words)]
[Subculture A] Motivated by our pilot observation that [Key Empirical Measurement Finding], [SystemName] [Core Architectural Principle, e.g., decouples X from Y across the storage/edge hierarchy].
[Subculture B] Specifically, we formulate a [joint MINLP / long-term stochastic / multi-objective] optimization problem to [maximize utility / minimize total latency and energy] subject to [realistic delay/energy/reliability constraints].

[S6 Core Technical Mechanism 1 — directly targeting Pain Point 1 (~25–30 words)]
[Subculture A] To mitigate [Bottleneck 1], we design a [Module 1 Name] that [exact low-overhead technical mechanism].
[Subculture B] Since the formulated problem is proved to be NP-hard and non-convex, we [derive its convergence bound / leverage Lyapunov optimization / decompose it into tractable subproblems] and develop [Algorithm 1] to solve [Subproblem 1].

[S7 Core Technical Mechanism 2 + theoretical/overhead guarantee (~25–30 words)]
[Subculture A] Furthermore, we incorporate [Module 2 Name] to [pipeline compute and I/O / adaptively compress features] with negligible runtime overhead.
[Subculture B] We further devise [Algorithm 2 / Diffusion-enhanced DRL / BCD iterative solver] for [Subproblem 2], and theoretically prove its [convergence / asymptotic optimality / polynomial-time complexity].

[S8 Real-testbed or trace-driven simulation headline results (~25–30 words)]
[Subculture A] Extensive evaluations on [COTS smartphones / Jetson edge devices / real-world radar testbed] demonstrate that [SystemName] reduces [end-to-end latency / memory footprint / energy] by up to [X%] while maintaining [comparable/superior accuracy] over state-of-the-art baselines.
[Subculture B] Extensive trace-driven simulations (and prototype experiments) demonstrate that [ApproachName] significantly outperforms state-of-the-art benchmarks in [latency, energy efficiency, and scalability], particularly under [high workloads / severe heterogeneity / CSI errors].

[S9 Robustness highlight OR open-source code URL (~12–20 words, optional)]
The implementation/code is publicly available at https://github.com/[user]/[repo].
(If not open-sourced, merge or rewrite as: Additional sensitivity analyses under dynamic mobility and varying network scales further verify the robustness and practicality of [ApproachName].)
```

---

## 3. Index Terms Template (4–5 Terms, IEEE Computer Society Style)

```text
Index Terms—[Domain: e.g., Mobile edge computing], [Task: e.g., task offloading], [Core Tech: e.g., large language models / split federated learning], [Constraint/Mechanism 1: e.g., heterogeneous devices / Lyapunov optimization], [Mechanism 2: e.g., energy efficiency / convergence analysis].
```
> **LaTeX Template Tip**: IEEE TMC uses `\documentclass[10pt,journal,compsoc]{IEEEtran}`. Place the 4–5 terms inside `\begin{IEEEkeywords}...\end{IEEEkeywords}`, and the class automatically renders the `Index Terms—` prefix and the signature `✦` diamond ornament.

---

## 4. Section I. INTRODUCTION Paragraph-by-Paragraph Fill-in Template (Target: 1,250–1,650 Words + Fig. 1!)

### Paragraph 1: Macro Trend + Authoritative/Hardware Evidence + Scenario Urgency (200–280 words)
```text
With the rapid proliferation of [smart mobile devices / IoT sensors / unmanned aerial vehicles (UAVs) / low earth orbit (LEO) satellites] and the advent of [6G wireless networks / edge AI], [Target Mobile Application] has gained unprecedented momentum across [Domain 1, e.g., smart healthcare], [Domain 2, e.g., intelligent transportation], and [Domain 3, e.g., post-disaster emergency response] [1]–[4]. According to [Authoritative Forecast/Report], [cite 1 concrete scale or hardware number, e.g., global IoT devices will reach X billion / deploying a 7B-parameter LLM requires X GB memory, far exceeding typical smartphone RAM] [5]. Consequently, shifting [inference / training / sensing / digital twin construction] from centralized remote clouds to proximate [mobile devices / edge servers] is indispensable for guaranteeing low response latency, data privacy, and service availability [6]–[8].
```

### Paragraph 2: Evolution of Mainstream Paradigms (250–320 words; expand to two paragraphs ~500 words if no standalone Related Work)
```text
To support [Specific Task] in mobile networks, existing research has evolved along [two/three] primary directions. Early [centralized / static / fixed-position] approaches [9]–[12] gather raw data or global network states at a central coordinator, which incurs prohibitive uplink bandwidth overhead and fails to keep pace with dynamic topology variations. Recently, [federated learning / split learning / collaborative beamforming / on-device quantization / DRL-based offloading] paradigms [13]–[18] have been proposed to [core advantage]. For example, [Representative Work A] [15] introduces ..., while [Representative Work B] [17] explores ....
```

### Paragraph 3: Core Pain Points & Deep Anatomy of Real Mobile Constraints (300–400 words — Key Paragraph of Intro!)
```text
Despite these encouraging advances, deploying [Paradigm] in practical mobile computing environments still confronts [two/three] fundamental and tightly coupled challenges, as illustrated in Fig. 1:
1) [Challenge 1 bold physical/hardware hard constraint, e.g., Severe Resource Heterogeneity and Memory/I/O Wall / Imperfect CSI Under High Mobility]: In real-world mobile systems, [explain using hardware facts or physical laws why old assumptions fail, e.g., "edge nodes range from resource-scarce Jetson Nano to RTX GPUs, while wireless channels fluctuate rapidly with imperfect CSI"]. Existing approaches [14], [16] that assume [idealized assumption] inevitably suffer from [measurable collapse: e.g., severe straggler delays / excessive flash I/O swapping / high latency violation rates].
2) [Challenge 2 cross-layer coupling or decision overhead, e.g., Tight Cross-Layer Coupling and Multi-Timescale Dynamics / Token-Proportional Latency Bottleneck]: [Dissect clearly why single-layer patches fail—e.g., split points, wireless resources, and convergence rate are tightly coupled, or control signaling / token-by-token generation cancels optimization gains] [19], [20].
3) [Challenge 3 (optional) large-scale tractability or online uncertainty]: Furthermore, as network scale grows to [hundreds of devices / mega constellations], solving the resulting [non-convex MINLP / multi-objective] problem in real time becomes computationally intractable.
```

### Paragraph 4: Proposed Solution & Core Intuition Mapping (220–300 words, Anchored to Fig. 1!)
```text
To overcome the aforementioned challenges, in this paper, we propose [SystemName / FrameworkName], a [concise positioning] designed for [Specific Mobile Task]. Our key insight is that [one-sentence core insight—systems track states empirical finding; optimization track states mathematical decoupling/bridging law!]. As depicted in Fig. 1, [SystemName] operates through [two/three] synergistic mechanisms: First, to resolve [Challenge 1], we design [Module/Stage 1], which [equation-free intuitive explanation]. Second, to tackle [Challenge 2], we introduce [Module/Stage 2] that [intuitive mechanism + overhead control]. Finally, [Theoretical Bound / Pipeline Optimization / Prototype Integration] ties these components together to ensure [provable optimality / real-time execution on COTS hardware].
```

### Paragraph 5: Explicit Contributions List (220–300 words | Strictly 3 or 4 Items with Bold Lead-Ins!)
```text
The main contributions of this paper are summarized as follows:
• [Contribution 1 Lead-In: Empirical Insight/Architecture OR Theoretical Modeling]: [Subculture A] We conduct a comprehensive pilot measurement study on [COTS platforms], uncovering [key hardware/system bottleneck], and propose [SystemName], a [architecture] that [core breakthrough]. / [Subculture B] We establish a realistic [mobile/edge] system model incorporating [mobility/heterogeneity/imperfect CSI] and theoretically derive [convergence bound / NP-hardness / closed-form outage expression] to guide joint system optimization.
• [Contribution 2 Lead-In: Core Mechanism/Algorithm 1]: We design [Module 1 / Decomposition Algorithm 1] to [exact technical mechanism], effectively mitigating [Challenge 1] while [guaranteeing optimality / minimizing overhead].
• [Contribution 3 Lead-In: Core Mechanism/Algorithm 2 & Complexity/Implementation]: We further develop [Module 2 / Online Solver 2] to [handle Challenge 2], and prove its [polynomial-time complexity / asymptotic optimality / implement it with X lines of code on real hardware].
• [Contribution 4 Lead-In: Comprehensive Empirical Evaluation]: We evaluate [SystemName] through [real-world testbed experiments on X devices and large-scale trace-driven simulations], demonstrating [key improvements in latency, energy, accuracy, and scalability] over state-of-the-art baselines.
```

### Paragraph 6: Paper Organization Roadmap (50–80 words, Used in 35.2% — Strongly Recommended for Long Papers!)
```text
The remainder of this paper is organized as follows. [Subculture B: Section II reviews related work. Section III presents the system model and problem formulation. Section IV details the algorithm design and theoretical analysis. Section V evaluates the performance, and Section VI concludes this paper.] / [Subculture A: Section II presents our pilot measurements and motivation. Section III elaborates on the design of [SystemName]. Section IV describes the implementation, followed by comprehensive evaluations in Section V. Section VI discusses limitations and related work, and Section VII concludes this paper.]
```

---

## 5. Dual-Track Core Design Templates (Pick One, or Combine Both!)

### Track A Template (Subculture A: Mobile Systems / On-Device AI / Wireless Sensing Prototypes)

```text
II. PILOT EXPERIMENTS AND MOTIVATION
To understand the practical bottlenecks of [Task] on real mobile hardware, we profile [Baseline System] on [COTS Device 1 & 2, e.g., Xiaomi 14 / Jetson Orin NX / TI mmWave Radar].
• Observation 1 ([Empirical Bottleneck 1 Lead-In]): As shown in Fig. 2(a), [exact percentage figure, e.g., "I/O swapping accounts for 74.2% of end-to-end latency"], revealing that [underlying hardware root cause].
• Observation 2 ([Empirical Law 2 Lead-In]): Fig. 2(b) further shows that [counter-intuitive exploitable regularity, e.g., "activation sparsity / sensitivity varies drastically across layers/experts"].
Design Implications: These observations motivate us to design [SystemName] around two principles: (1) ... and (2) ...

III. [SYSTEMNAME] DESIGN
A. System Overview
Fig. 3 illustrates the architecture of [SystemName], comprising an offline [profiler/configurator] and an online [runtime engine] with three core modules: [M1], [M2], and [M3]. [~200 words smoothly connecting data flow and control flow].

B. [Core Module 1 Name] (mapped to Observation 1)
[Design motivation] → [Compact mathematical definition & scheduling strategy] → [How self-runtime overhead is minimized] → [Include Algorithm 1 pseudocode if procedural].

C. [Core Module 2 Name] (mapped to Observation 2)
[Same structure as B, explaining pipelined/asynchronous synergy with M1].

D. System Overhead and Complexity Analysis (Mandatory in 91.8% of TMC!)
[Explicitly analyze memory overhead, control signaling bytes, and per-step decision time complexity O(·)].

IV. IMPLEMENTATION
We implement a full prototype of [SystemName] in approximately [X,XXX] lines of [C++/Python/CUDA/ROS] code atop [PyTorch/TensorRT/OpenAirInterface/Android NDK]. [Detail key engineering optimizations: async prefetch threads, zero-copy memory pools, hardware synchronization/packet headers, and power measurement setup].
```

---

### Track B Template (Subculture B: MEC / Online Optimization / FL / UAV–Satellite Networks)

```text
III. SYSTEM MODEL AND PROBLEM FORMULATION
A. Network Architecture and Mobility Model
Consider a [multi-tier edge / multi-UAV / LEO satellite / CAV] network consisting of a set of mobile devices $\mathcal{N} = \{1, \dots, N\}$ and edge servers $\mathcal{M} = \{1, \dots, M\}$ operating over discrete time slots $t \in \{1, \dots, T\}$. [Define realistic mobility model such as Gaussian-Markov or trajectory kinematics Eq. (1)–(3)]. Main notations are summarized in Table I.

B. Communication, Computation, and Energy Models
[Wireless channel & imperfect CSI / interference / rate equations Eq. (4)–(7)]
[Local compute latency/energy, edge offloading & migration overhead, or split/aggregation training equations Eq. (8)–(14)]

C. Problem Formulation and Hardness Analysis
Our objective is to jointly optimize [Decision Variables $\mathbf{x}, \mathbf{y}, \mathbf{f}, \mathbf{q}$] to [minimize time-average latency and energy / maximize system utility]:
    $\mathcal{P}1: \min_{\mathbf{x}, \mathbf{y}, \mathbf{f}} \lim_{T\to\infty} \frac{1}{T} \sum_{t=1}^{T} \mathbb{E}\left[ \dots \right]$   (Eq. 15)
    s.t. (C1) [Delay / QoS / Chance constraint], (C2) [Energy / Battery budget], (C3) [Resource capacity], (C4) [Binary/Integer association].
Theorem 1 (NP-Hardness): Problem $\mathcal{P}1$ is NP-hard (even in a single time slot).
Proof: By reducing the classical [Generalized Assignment / Knapsack / 3-SAT] problem to a special instance of $\mathcal{P}1$ in polynomial time... $\square$

IV. ALGORITHM DESIGN AND THEORETICAL ANALYSIS
A. [Problem Transformation: e.g., Lyapunov Drift-Plus-Penalty / Convergence Bound / CVaR-DRO Reformulation]
[Derive core theoretical bridge Eq. (16)–(24), converting long-term stochastic or black-box learning objectives into a tractable per-slot deterministic problem $\mathcal{P}2$].

B. [Decomposition and Subproblem Solvers: e.g., BCD / SCA / Matching Game / Diffusion-DRL]
[Cleanly split into subproblems $\mathcal{P}2.1$ and $\mathcal{P}2.2$, give closed-form KKT solutions or iterative approximation steps, and attach full `Algorithm 1` pseudocode block: Input / Output / Initialize / For loop / Update / Return].

C. Theoretical Performance Guarantees and Complexity Analysis (TMC High-Score Section!)
Theorem 2 (Convergence / Optimality Gap / Stability): Under Assumptions 1–2, [Algorithm 1] achieves an $[O(1/V), O(V)]$ utility-queue trade-off / converges to a stationary point / Nash equilibrium within $K$ iterations. (Proof in Appendix A or concise proof below.)
Theorem 3 (Computational Complexity): The per-slot worst-case time complexity of [Algorithm 1] is $\mathcal{O}(\dots)$, and the signaling overhead per slot is $\mathcal{O}(\dots)$, making it scalable for real-time edge deployment.
```

---

## 6. EVALUATION (Experiments, Core Table Skeletons, Captions & Four-Step Discussion Template)

### 1. Three Standard TMC Core Table Skeletons (Median 3 Tables — Lean and Practical!)

#### (1) Table I: Hardware Testbed Specifications (Subculture A) OR Key Simulation Parameters (Subculture B)
> **TABLE I**  
> HARDWARE TESTBED SPECIFICATIONS / KEY SIMULATION PARAMETERS

| Parameter / Device | Symbol / Spec | Default Value / Configuration |
| :--- | :---: | :--- |
| Edge Server (Tier-2) | GPU / RAM / OS | NVIDIA RTX 4090 (24 GB), Ubuntu 22.04 |
| Mobile Edge Nodes (Tier-1) | Heterogeneous Hardware | Jetson Orin NX (16 GB), Jetson Nano (4 GB), Pixel 8 |
| Wireless Bandwidth & Noise | $B$, $N_0$ | $20\text{ MHz}$, $-174\text{ dBm/Hz}$ |
| CSI Estimation Error Variance | $\sigma_e^2$ | $[0.01, 0.15]$ (default $0.05$) |
| Mobility / Trace Dataset | Real-World Trace | [5G Cellular Trace / Taxi GPS / Non-IID Dir($\alpha=0.3$)] |

#### (2) Table II: Main Comparison & System Overhead Summary (Accuracy/Utility + Latency + Energy + Complexity Together!)
> **TABLE II**  
> END-TO-END PERFORMANCE AND RUNTIME OVERHEAD COMPARISON ACROSS [SCENARIOS/MODELS]. BEST IN **BOLD**, SECOND-BEST <u>UNDERLINED</u>.

| Method | Category | Latency (ms) ↓ | P95 Tail (ms) ↓ | Energy (J) ↓ | Accuracy / Utility ↑ | Solver / Control Overhead |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline-A [xx] | Heuristic / Static | 142.5 ± 8.1 | 218.4 | 18.6 | 76.4% | 0.8 ms ($\mathcal{O}(N)$) |
| Baseline-B [xx] | SOTA TMC'24 | 96.3 ± 5.2 | 148.0 | 13.2 | 83.1% | 12.4 ms ($\mathcal{O}(N^2)$) |
| Baseline-C [xx] | SOTA MobiCom'25 | <u>78.4 ± 3.9</u> | <u>115.6</u> | <u>10.5</u> | <u>86.5%</u> | 9.1 ms ($\mathcal{O}(N \log N)$) |
| **[SystemName] (Ours)** | **Co-Designed** | **48.2 ± 2.1** | **69.5** | **6.8** | **89.7%** | **2.3 ms ($\mathcal{O}(N \log N)$)** |

#### (3) Table III: Core Mechanism Ablation Table (Strictly Mapped to Intro's 2–3 Innovations!)
> **TABLE III**  
> ABLATION STUDY ISOLATING THE CONTRIBUTION OF EACH PROPOSED COMPONENT

| Variant | Mechanism 1 | Mechanism 2 | Latency (ms) ↓ | Memory / Comm ↓ | Accuracy / Utility ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base (No Co-Design) | ✗ | ✗ | 108.6 | 4.82 GB | 82.4% |
| Ours w/o Mechanism 2 | ✓ | ✗ | <u>71.5</u> | <u>2.35 GB</u> | 87.9% |
| Ours w/o Mechanism 1 | ✗ | ✓ | 84.2 | 4.82 GB | <u>88.3%</u> |
| **Full [SystemName]** | **✓** | **✓** | **48.2** | **2.35 GB** | **89.7%** |

### 2. Self-Contained Figure Caption Templates (Median 30.3 Words)
- **Fig. 1 System Architecture / Topology**:
  > `Fig. 1. Overview of the proposed [SystemName] architecture in [mobile/edge scenario]. (1)–(3) illustrate the [offline/uplink/control] workflow, while (4)–(6) depict the [online execution/pipelined optimization] loop across heterogeneous mobile nodes.`
- **Fig. X CDF Tail Latency / Sensing Error Plot**:
  > `Fig. 5. Cumulative distribution function (CDF) of end-to-end [latency / localization error] across [N] real-world trials. Horizontal dotted lines highlight the median (P50) and 90th-percentile (P90) tail performance.`
- **Fig. Y Multi-Parameter Robustness / Breakdown Bar Chart**:
  > `Fig. 7. Impact of [number of mobile users / mobility speed / CSI error variance] on (a) average task completion latency, (b) total energy consumption, and (c) latency breakdown across computation, communication, and I/O stages.`

### 3. Four-Step Attribution Discussion Paragraph Template (Never Recite Numbers Aimlessly!)
```text
[Step 1 Headline Verdict] As shown in Fig. 5 and Table II, [SystemName] consistently outperforms all baselines in both average and tail latency while significantly lowering energy consumption.
[Step 2 Anchor Key Metrics] Specifically, [SystemName] reduces median latency by [38.5%] and P95 tail latency by [39.9%] compared to the strongest baseline [Baseline-C], while cutting energy per task by [35.2%] with only [2.3 ms] runtime scheduling overhead.
[Step 3 System/Math Mechanistic Attribution] This gain stems from two synergistic effects: first, [Module 1] eliminates [root bottleneck, e.g., redundant I/O swapping / straggler waiting] as confirmed by the breakdown in Fig. 7(c); second, [Module 2] dynamically adapts to [channel/load fluctuations] rather than relying on static worst-case provisioning.
[Step 4 Boundary Stress & Trade-Off Analysis] Notably, when [stress condition: e.g., user density exceeds 80 or CSI error variance increases to 0.15], all methods experience moderate degradation due to [physical capacity limit]; nevertheless, [SystemName] exhibits the gentlest slope owing to its [CVaR-DRCC / adaptive preloading] safeguard.
```

---

## 7. RELATED WORK Template (Standalone in 64.2%: Sec. II for Subculture B, Post-Evaluation for Subculture A)

```text
RELATED WORK

A. [Thread 1: Target Mobile/Edge Task, e.g., On-Device LLM Inference / Mobile Edge Task Offloading]
Existing studies on [Topic 1] can be broadly categorized into [Category 1] and [Category 2]. Early works [21]–[24] focus on ..., yet suffer from [limitation 1] under dynamic mobile conditions. Recent advances such as [Method A] [25] and [Method B] [26] improve ... by ..., but still assume [idealized constraint] or incur high [overhead]. In contrast, our [SystemName] explicitly [core differentiator].

B. [Thread 2: Core Algorithm/System Mechanism, e.g., Heterogeneous Split Federated Learning / Diffusion-Aided Network Optimization]
[Strictly follow the 4-step loop: taxonomic opening → last-3-year TMC/MobiCom/INFOCOM milestones → shared gap → final boundary-drawing sentence pivoting back to this paper!]
```

---

## 8. DISCUSSION & CONCLUSION Template (Conclusion Strictly 130–215 Words, 6–8 Sentences)

### Optional Subsection: Discussion and Limitations (Standalone in 11.9%; Strongly Recommended for Systems/Measurement Papers!)
```text
DISCUSSION AND LIMITATIONS
Deployment Scalability and Overhead: [Discuss signaling/energy boundaries under large-scale expansion and protocol compatibility in real deployments].
Limitations Under Extreme Conditions: [Candidly identify 1–2 boundary cases such as severe NLOS blockage / extreme thermal throttling / adversarial clients, and outline practical mitigation paths].
```

### CONCLUSION (Never Copy the Abstract! Summarize in Past Tense + Elevate Insights + Concrete Future Work)
```text
In this paper, we proposed [SystemName / ApproachName] to address [Core Mobile Computing Problem] under realistic [heterogeneity / mobility / imperfect CSI / memory] constraints. Specifically, we first [summarize key modeling/pilot insight], and then developed [Core Mechanism 1] and [Core Mechanism 2] to jointly optimize [Key Objectives] while keeping runtime overhead minimal. [Subculture B add 1 theory sentence: We further established theoretical guarantees on convergence, optimality gap, and polynomial-time complexity.] Extensive [real-world testbed evaluations and/or trace-driven simulations] verified that [SystemName] achieves substantial improvements in [latency, energy efficiency, accuracy, and robustness] over state-of-the-art baselines. Beyond immediate performance gains, our study highlights that [1 sentence capturing a system-level or theoretical scientific insight beyond raw numbers]. While [SystemName] currently focuses on [1 honest scope boundary], in future work we plan to extend this framework to [concrete direction 1, e.g., multi-device collaborative inference / non-stationary open-world mobility] and investigate [concrete direction 2, e.g., hardware-in-the-loop 6G/O-RAN deployment].
```

---

## 9. "30-Item Reviewer Red-Line Self-Check Checklist" Before Submitting to IEEE TMC

### A. Scientific Problem, Realism & Logical Closure (1–8)
- [ ] **1. Rooted in real mobile physical constraints**: Does the core problem tightly engage real hardware/wireless/mobile constraints (RAM, battery, heterogeneous compute, dynamic mobility, imperfect CSI, Non-IID, tail latency), with zero hint of "toy static ideal simulation"?
- [ ] **2. Exact pain-point-to-mechanism alignment**: Do the 2–3 hard bottlenecks raised in the Intro (or Pilot Study) map **strictly 1-to-1** onto the 2–3 core modules/decomposed algorithms in the Method section?
- [ ] **3. Explicit subculture positioning**: Have you committed to **Subculture A (mobile systems / empirical prototype)** or **Subculture B (edge optimization / theoretical algorithms)** (or a hybrid of both) with a matching section flow?
- [ ] **4. Pain points backed by hard evidence**: Do systems papers include pilot profiling plots and `Observation` callouts, and do optimization papers prove analytically/empirically why prior ideal assumptions collapse?
- [ ] **5. Honest, bounded control/runtime overhead**: Are the compute latency, VRAM footprint, and control signaling overhead introduced by your own method explicitly quantified, proving gains far outweigh costs?
- [ ] **6. 100% cross-section consistency**: Do the claims and numbers across Abstract, Intro Contributions, Method mechanisms, Ablation tables, and Conclusion match with zero contradictions?
- [ ] **7. Zero overclaiming**: Have unsubstantiated absolutes (`first ever`, `completely eliminates`, `always optimal`) been deleted so claims match experimental scope strictly?
- [ ] **8. Candid boundaries & limitations**: Have 1–2 realistic deployment boundaries or future extensions been noted objectively in Discussion or Conclusion?

### B. Front Matter, Skeleton & IEEE CS Formatting (9–16)
- [ ] **9. Title golden length & rules**: Is the title **9–13 words** (≤15 words), formatted in proper Title Case (prepositions ≥4 letters and post-colon word capitalized), free of `Study on / Research on`, and without a trailing period?
- [ ] **10. Abstract golden volume**: Is it a single paragraph of **185–230 words (8–10 sentences)**, free of `[1]` citations and complex display equations, with all acronyms defined on first use?
- [ ] **11. Abstract completes the full logical arc**: Does it step cleanly through `Context → Real-Constraint Pain Point → Proposal (In this paper, we) → Core Mechanisms/Theory → Empirical/Simulation Results (+ optional code URL)`?
- [ ] **12. Compliant Index Terms**: Are there **4–5 terms** covering "macro domain + task + core tech + signature constraint/mechanism", typeset with the IEEE Computer Society `compsoc` class?
- [ ] **13. Introduction volume & depth**: Is the Intro **1,150–1,750 words** (median 1,504), anchored upfront by authoritative data or real hardware facts, and paired with an informative **Fig. 1** hook?
- [ ] **14. Optimal Related Work placement & structure**: Is standalone Related Work placed in Section II (Subculture B) or post-Evaluation (Subculture A), with every subsection closing on an explicit boundary-drawing sentence (`In contrast, our ...`)?
- [ ] **15. Crisp, forceful Contributions list**: Are **3 or 4** contributions listed explicitly (recommended: bullets/numbers + bold lead-ins), followed by a concise paper organization paragraph (especially for ≥6 top-level sections)?
- [ ] **16. Conclusion does not parrot the Abstract**: Is it **130–215 words (5–9 sentences)**, written in past tense to summarize contributions, distill system/theoretical insight, and state concrete Future Work?

### C. Methodology, Experiments, Figures, Colors & References (17–30)
- [ ] **17. Leak-proof notation system**: Is `Table I: Summary of Notations` included when variables are dense, with uniform matrix/vector/scalar/set styling and every symbol defined upon first use?
- [ ] **18. Complete theoretical & algorithmic skeleton**: Does the Method include formal **`Algorithm` pseudocode blocks** (78.2% of corpus), and for optimization papers, problem hardness (e.g., NP-hard) plus key convergence/optimality/equilibrium theorems and proofs (concise in main text, long proofs in Appendix)?
- [ ] **19. Mandatory complexity/overhead analysis (91.8% red line!)**: Are explicit time complexity $O(\cdot)$, signaling complexity, or on-device runtime overhead (ms/MB/mJ) analyzed?
- [ ] **20. Real testbed or real-trace grounding**: Does Subculture A feature a real COTS hardware prototype testbed and spec table, and does Subculture B use at least real mobility/bandwidth/workload traces (ideally with small-scale hardware validation)?
- [ ] **21. Strong, up-to-date baselines**: Are at least 4–8 strong baselines compared—covering classics and recent 1–2 year flagship works (TMC / MobiCom / MobiSys / INFOCOM / JSAC)—with fair hyperparameter tuning?
- [ ] **22. Micro-benchmarks, ablations & stress tests complete**: Beyond overall comparisons, have you included latency/energy breakdowns, module ablations, and robustness sweeps over scale, speed, heterogeneity, CSI error, distance, and NLOS?
- [ ] **23. Key statistical figures in place**: Are there **8–13 figures** (median 10), properly using **CDF curves (with P50/P90 tail markers)**, error-bar/hatched grouped bar charts, and Pareto trade-off plots?
- [ ] **24. Lean, high-density tables**: Are there **2–5 tables** (median 3) formatted as booktabs three-line tables with titles centered above (`TABLE I`), units in column headers, `↑/↓` arrows, and bold best / underlined second-best?
- [ ] **25. Zero "number-reading" in results discussion**: Is every core figure/table discussed via the four-step structure: "Headline verdict → Key quantitative gains → Underlying system/math attribution → Boundary stress analysis"?
- [ ] **26. Low-saturation 48-PDF palette in architecture diagrams**: Do boxes use high-value pastel fills (`#FCE4D4`, `#FCF4CC`, `#DCECF4`, `#DCE4F4`, `#E4F4DC`) paired with darker thin borders, avoiding harsh neon primaries?
- [ ] **27. Clear visual hierarchy & grayscale safety in plots**: Is your method highlighted with the empirical crimson **`#C40404`** bold solid line, while baselines use `#1C74B4`, `#2CA42C`, `#FC7C0C`, `#9464BC` differentiated by line styles, markers, and hatches?
- [ ] **28. Crisp vector graphics & self-contained captions**: Are all diagrams and plots exported as vector `.pdf/.eps` (`pdf.fonttype=42`), remaining ≥7.5–8 pt at printed column width with ~30-word self-contained captions?
- [ ] **29. Reference volume, recency & flagship mix**: Are there **45–60 references** (median 48), with **≥40% from the last 3 years (median 44.8%) and ≥65% from the last 5 years (median 66.3%)**, well-balanced across **IEEE TMC (8–15 refs)** plus MobiCom / MobiSys / SenSys / INFOCOM / NSDI / JSAC / ToN?
- [ ] **30. Flawless IEEE citation formatting**: Numbered in order of appearance, grouped as `[1], [2]` or `[1]–[5]` (never `[1, 2]`), never using `[12]` as a grammatical subject, with all published `arXiv` preprints updated to their official publication venues?
