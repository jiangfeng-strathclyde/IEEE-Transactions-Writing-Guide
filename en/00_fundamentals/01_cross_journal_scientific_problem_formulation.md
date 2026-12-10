# Cross-Journal Scientific Problem Formulation and New Entry-Point Master Guide (Empirical Analysis of 1,992 Papers Across 10 Top Journals)

> **Workspace Core Positioning**: You have repeatedly emphasized — **"The most critical issue is formulating a new problem: how do other scientists formulate their problems, and how do we find entry points for new problems?"**
> Synthesizing a comprehensive analysis of **1,992 recently published full-text articles across 10 top-tier journals** (spanning signal processing, wireless communications, network and graph signal processing, data mining, pattern recognition, neural networks, mobile computing, instrumentation and measurement, geoscience and remote sensing, and Nature Machine Intelligence), this master guide distills the underlying mindset used by top-journal scientists to formulate scientific problems, **8 cross-disciplinary master paradigms for entering new problems**, and a practical comparison table showing **how to reframe the exact same piece of research for 10 different journals**.

---

## 1. The Fundamental Truth for Complete Beginners: What Is a "Scientific Problem," and How Does It Differ from an "Engineering Task"?

The root cause behind repeated rejections for most novices (and even many graduate students) is mistaking an **"engineering task / operational requirement"** for a **"scientific problem"**:

- **Engineering Task (Not a Scientific Problem)**: "I want to build a system to identify mining-area landslides / industrial defects / wireless signal noise faster and more accurately."
- **Pseudo-Scientific Problem (The Most Common Cause of Rejection)**: "Nobody has combined Mamba with attention mechanisms for task X yet, so I stitched them together to boost accuracy."
- **Genuine Top-Journal Scientific Problem**:
  > **Under a clearly bounded set of physical, mathematical, or data constraints, why do the underlying assumptions or core mechanisms of the current state-of-the-art paradigm inevitably break down (causal root cause), and how can we construct a generalizable, testable, and boundary-guaranteed new principle or modeling paradigm to break through this fundamental bottleneck?**

Use this "Four-Tier Ladder Table" to see at a glance which level your idea currently sits at:

| Tier | Typical Phrasing | Reviewer's Internal Monologue | Submission Fate |
| :---: | :--- | :--- | :--- |
| **L1 Engineering Implementation** | "We built a PyTorch model and achieved 95% accuracy on our self-collected dataset." | This is a course term project or an engineering acceptance report. | **Immediate Desk Reject** |
| **L2 Stitch-and-Assemble** | "We combined the latest modules A + B + C and improved accuracy by 1.2% on two datasets." | Incremental / Ad-hoc; lacks scientific insight. | **High-Probability Direct Reject** |
| **L3 Targeted Pain-Point Fix** | "Existing methods suffer from [explicit root cause] under [real physical/structural pain point]; we propose a targeted mechanism to resolve this root cause and verify it directly via ablations and visualizations." | Closed logical loop, solid motivation, disciplined execution. | **Solid Fit for IEEE TGRS / TIM / TNNLS / TKDE / TMC** |
| **L4 Paradigm / Theoretical Breakthrough** | "We uncover a long-overlooked [breakdown of an implicit assumption / theoretical lower-bound gap / cross-task unifying principle], reformulate the problem, and provide [rigorous theoretical guarantees or cross-domain universal breakthroughs]." | Eye-opening; will inspire follow-up research across the entire direction! | **Direct Fast-Track to IEEE TSP / TWC / TSIPN / TPAMI / Nature MI** |

---

## 2. The "Four Quadrants of Scientific Problem DNA" Across the 10 Top Journals — Effort in the Wrong Track Is Wasted!

Based on deep statistical profiling and close reading of 1,992 real full-text papers, the 10 journals hold starkly different criteria for "what counts as a good scientific problem," naturally clustering into **four major camps**:

### Camp I: The Iron Triangle of Mathematical Theory and Communication Bounds (`IEEE TSP`, `IEEE TSIPN`, `IEEE TWC`)
- **Core Problem Appetite**: **"Does the model have a rigorous mathematical definition? Are there fundamental performance limits (CRB / degrees of freedom / capacity / convergence rate)? For non-convex or distributed coupled challenges, is there a solver with provable convergence and complexity guarantees?"**
- **Signature Empirical Markers**: Theorem/lemma coverage reaches **65.0%–85.9%**, equation counts hit **41–55**, standalone Related Work sections are almost absent (TWC 7.8%, TSP 9.0%, TSIPN 25.7%), and Section II jumps straight into `System / Signal / Graph Model & Problem Formulation`.
- **Nuanced Differences**:
  - **`TSP`**: Statistical estimation, radar / array / ISAC, non-convex optimization, deep unfolding, and strict theoretical bounds (85.9% theorems);
  - **`TSIPN`**: Every problem must be anchored in **network and graph topological structures** (Graph Signal Processing [GSP], Graph Shift Operator [GSO], distributed consensus and decentralized optimization, topology identification; 82.5% theorems);
  - **`TWC`**: Every problem must be anchored in a **realistic wireless physical-layer / 6G communication system model** (near-field XL-MIMO, RIS / fluid antennas, ISAC, semantic communications, imperfect CSI / hardware impairments, and `(P1)` optimization solving; 65.0% theorems).

### Camp II: The AI / Data / Vision / Neural Networks Flagship Matrix (`IEEE TPAMI`, `IEEE TKDE`, `IEEE TNNLS`)
- **Core Problem Appetite**: **"Are you solving a shared core learning or data bottleneck of the field (generalization, sparsity, forgetting, distribution shift, multimodal alignment, scalability)? Is there a unifying principle beyond a single narrow scenario, backed by overwhelming multi-benchmark validation?"**
- **Signature Empirical Markers**: Heavy reliance on a dedicated `Related Work` section (**67.6%–80.5%**), dense tables (**6–8 tables**), very high ablation and open-source rates (code release 52%–69%), and selective theoretical proofs (20%–27%).
- **Nuanced Differences**:
  - **`TPAMI`**: **Monograph-scale (median 18 pages, 88 references)**! Places extreme value on unifying paradigms, cross-task generality, deep diagnostic insights, and substantial principled leaps (>30% extension) over top-tier conference papers (CVPR/ICCV/NeurIPS);
  - **`TKDE`**: **Data engineering and scalability (median 14 pages, 70% complexity analysis, 58% algorithm pseudocode)**! Strongly favors crisp `Problem Definition` + `Big-O` complexity + `RQ1–RQ4` research-question-driven experiments;
  - **`TNNLS`**: **Learning-system mechanisms and stability (27.3% theorems)**! Values a dual-engine drive combining "algorithmic mechanism + theoretical backing (generalization bounds / convergence / stability) + multi-benchmark statistical robustness (31.4% `mean±std`)."

### Camp III: Physical Observation, Hardware Measurement, and Mobile Systems Grounding (`IEEE TGRS`, `IEEE TIM`, `IEEE TMC`)
- **Core Problem Appetite**: **"Is your problem rooted in real physical imaging, sensor measurement errors, or latency/energy/hardware constraints of real mobile terminals? Pure metric-chasing papers divorced from physics and real-world measurements are rejected across the board!"**
- **Nuanced Differences**:
  - **`TGRS`**: Tightly bound to **remote sensing imaging and geophysical mechanisms** (hyperspectral band coupling, arbitrary top-down orientation, cloud cover co-occurring with disasters, SAR geometric layover, seismic waveband overlap); emphasizes multi-benchmark + real-world/field dual-track validation + zoomed-in visual crops (9 figures, 7 tables, only 2.3% theorems);
  - **`TIM`**: **The strictest Scope red line**! Must explicitly tie to a **physical measurand, sensor calibration / error propagation, measurement uncertainty / repeatability (38.2% `mean±std`), and a real hardware testbed (56.8%)**; most compact length (12 pages), with virtually no pure mathematical theorems (1.8%);
  - **`TMC`**: **Dual-habitat powerhouse** — one side inherits MobiCom/MobiSys-style real mobile hardware prototypes and wireless sensing measurements (55.9% Testbed), while the other inherits INFOCOM-style edge resource allocation, online optimization, and regret-bound proofs (41.8% theorems, 78.2% algorithms, 91.8% complexity analysis).

### Camp IV: Cross-Disciplinary Scientific Discovery Flagship (`Nature Machine Intelligence (NMI)`)
- **Core Problem Appetite**: **"What unprecedented scientific capability, natural/clinical/physical discovery, or society-level trustworthiness principle does this AI work unlock? Why should leading scientists outside computer science care?"**
- **Signature Empirical Markers**: **A complete departure from the "+1.5% leaderboard-chasing" mindset!** Extremely short titles with almost no colons (11.5%), no Keywords and no standalone Related Work in the final layout, **`Results` placed before `Methods`**, and strong emphasis on rigorous external/prospective/cross-cohort validation, mechanistic interpretability, candid limitations, and mandatory open Data/Code science.

---

## 3. Eight Cross-Disciplinary "Master Paradigms for Entering New Problems" (Your Arsenal for Finding New Problems)

Regardless of your discipline, placing the following **8 scalpels** sequentially onto the subfield you know best will almost certainly carve out a defensible, top-journal-worthy new scientific problem:

| No. | Entry Master Paradigm | Thinking Formula (Fill in the Blanks to Find Your Problem!) | Best-Matched Journal Camp |
| :---: | :--- | :--- | :--- |
| **1** | **Implicit Ideal-Assumption Breakdown**<br>*(Assumption Breakdown)* | Existing methods all default to an ideal assumption $H$ (e.g., cloud-free imagery, stationary noise, perfect CSI, static graphs, IID data, offline access to future frames), yet in the real world $H$ systematically fails → **First quantify/prove the consequences of failure, then relax $H$ to reformulate the problem**. | **Universal Across All 10 Journals (#1 Hit Rate!)** |
| **2** | **Foundation-Model vs. Domain-Physics Mismatch**<br>*(Domain-Architecture Mismatch)* | Transplanting general-purpose foundation models/architectures (ViT/Mamba/Diffusion/LLM/GNN) directly into a specialized domain causes native incompatibility due to **domain physical structure, sensor geometry, or hardware compute limits** → **Pinpoint the mismatch mechanism and perform native architectural redesign**. | TGRS, TIM, TMC, TPAMI, TNNLS, TKDE |
| **3** | **Hard Pareto Trade-off Breaking**<br>*(Fundamental Trade-off Breaking)* | The field is long trapped in "cannot have both A and B" (accuracy vs. on-device latency/energy; denoising vs. weak-signal fidelity; global context vs. $O(N^2)$ complexity; privacy vs. utility; sensing CRB vs. communication rate) → **Uncover the root cause of the trade-off and construct a new Pareto frontier**. | TWC, TMC, TSP, TGRS, TPAMI, TIM |
| **4** | **Limit-to-Algorithm Gap Bridging**<br>*(Limit-to-Algorithm Gap)* | Classical problems have heuristic algorithms, yet **their information-theoretic or statistical limits (CRB / sample complexity / optimal convergence rate) remain unknown**, or existing algorithms lack provable convergence guarantees under high-dimensional, non-convex, decentralized, or communication-compressed regimes. | **TSP, TSIPN, TWC**, TMC, TNNLS |
| **5** | **Silo-to-Collaboration / Unification Leap**<br>*(Isolation-to-Unification)* | Previously, single stations, single modalities, and single tasks operated in isolation, fragmenting shared priors and complementary physical information → **Construct a unified multi-source, multi-sensor, or multi-task representation, prompting, or collaborative architecture**. | TPAMI, TGRS, TKDE, TMC, NMI |
| **6** | **Hidden Blind-Spot / Shortcut / Bias Diagnosis**<br>*(Diagnostic / Counter-Intuitive Discovery)* | Everyone looks only at average metrics, yet deep forensic diagnostics reveal that existing SOTAs secretly exploit shortcuts, exhibit cliff-edge/long-tail/fairness/over-smoothing/drift collapses, or rely on a taken-for-granted operation (such as hard masking) that actually backfires → **Deliver a striking diagnostic discovery first, then cure the root cause**. | **NMI, TPAMI**, TNNLS, TKDE, TGRS |
| **7** | **Physical Scarcity of Data / Annotations**<br>*(Supervision-Scarcity / Unsupervised)* | In real-world scenarios, obtaining noise-free ground truth or massive expert annotations is extremely difficult or impossible (field seismic waves, rare clinical diseases, novel high-dimensional industrial operating conditions) → **Build self-supervised, physics-prior-guided, weakly supervised, zero-shot transfer, or high-value benchmark datasets**. | TGRS, TIM, NMI, TPAMI, TKDE |
| **8** | **Real-System Metrology & Non-Ideal Hardware Grounding**<br>*(Hardware-in-the-Loop & Metrology)* | 99% of algorithms that work in simulation collapse once deployed on real sensors, smartphones, UAVs, or industrial production lines due to clock synchronization drift, quantization noise, NLoS, thermal drift, or memory bandwidth bottlenecks → **Measure and dissect bottlenecks + hardware-aware co-design + real testbed validation**. | **TIM, TMC**, TWC, TGRS |

---

## 4. [Practical Trump Card] How to Reframe the Exact Same Core Research for 10 Different Journals?

To help you fully grasp "where the logic differs across journals," suppose you have one core technical foundation — **"Weak-Signal Monitoring and Intelligent Prediction on a Multi-Sensor Distributed Network."** Watch how top-journal masters precisely rewrite it to fit 10 completely different journals:

| Target Journal | Reframed "Core Scientific Problem Angle" | Mandatory "Make-or-Break Evidence" |
| :--- | :--- | :--- |
| **IEEE TSP** | Rigorously model the statistical distributions of sensor-network observations and non-stationary interference, derive the **Cramér–Rao Lower Bound (CRB)** for unknown parameter/waveform estimation, and propose a distributed optimization or deep-unfolding estimator with provable convergence. | 40+ equations + 4–6 theorems with proofs + Monte Carlo log-scale curves approaching the CRB. |
| **IEEE TSIPN** | Abstract the multi-sensor network as a time-varying/weighted/directed graph $\mathcal{G}=(\mathcal{V},\mathcal{E},\mathbf{W})$, and study the spectral stability and convergence rate of **graph filters / distributed consensus learning** under graph topology perturbations or communication constraints. | Graph spectral theory / consensus convergence theorems + dual validation on synthetic graphs (ER/SBM) and real sensor networks. |
| **IEEE TWC** | Focus on non-convex resource allocation and beamforming optimization `(P1)` for **Integrated Sensing, Communication, and Computation (ISAC / Over-the-Air Computation)** when sensor data are transmitted back to a fusion center over wireless channels. | Wireless channel model + `(P1)` AO/SCA solver with complexity analysis + rate/MSE/energy curves. |
| **IEEE TKDE** | Focus on **concept drift, asynchronous missingness, and large-scale scalable forecasting/anomaly mining** over massive multivariate sensor streams, providing a formal data problem definition, `Big-O` complexity, and `RQ1–RQ4` evaluations. | 4–6 large-scale public time-series/graph benchmarks + `RQ1–RQ4` + statistical significance tests + scalability curves. |
| **IEEE TPAMI** | Distill a **unifying principle for general multimodal representation learning / foundation modeling** across sensing, vision, and time series, proving that one core mechanism simultaneously advances benchmarks across multiple major subfields and uncovers universal generalization laws. | 18-page monograph scale + large-scale multi-task/multi-domain validation + deep ablations + authoritative literature synthesis of 80+ references. |
| **IEEE TNNLS** | Dissect the **mechanisms of representation degradation, overfitting, or catastrophic forgetting** of neural networks on non-stationary/low-SNR multi-sensor data, and propose a novel neural learning architecture backed by generalization bounds or stability analysis. | Theoretical analysis (convergence/generalization/stability) + multi-seed `mean±std` + feature visualizations. |
| **IEEE TMC** | Focus on real-time multi-sensor perception and offloading scheduling deployed on **smartphones / UAVs / edge nodes**, empirically profiling power consumption, end-to-end latency, and memory bottlenecks, and proposing a system-level co-design framework. | Real hardware prototype testbed (Jetson / smartphone / USRP) empirical CDFs + latency/energy profiling. |
| **IEEE TIM** | Lock onto **precision measurement accuracy of physical measurands, sensor error traceability, calibration, and uncertainty/repeatability evaluation**, proving that measurement error under real varying industrial/engineering conditions falls significantly below reference-instrument error limits. | Photos of the real hardware test rig + high-precision reference benchmark instrument + RMSE/MAE/repeatability Std. |
| **IEEE TGRS** | Lock onto **physical mechanisms of spaceborne/airborne remote sensing or geophysical monitoring** (e.g., GNSS/SAR/microseismic wavefield physical priors, strict causal disaster monitoring under cloud/terrain occlusion), fusing physical priors with deep learning. | Public geoscience benchmarks + dual-track field/spaceborne validation + zoomed-in visual crops and physical error residual maps. |
| **Nature MI** | Elevate the work into a **cross-disciplinary scientific discovery or major society-level breakthrough in disaster prevention, clinical medicine, or scientific forecasting** — proving that the new AI paradigm breaks physical/predictive limits that have long stalled that scientific domain while revealing interpretable scientific laws. | Prospective / cross-region zero-shot extrapolation + rigorous statistical testing + mechanistic interpretability + full open data and code. |

---

## 5. The "7-Step Standard SOP" for Complete Beginners to Forge a New Problem from 0 to 1

1. **Lock the Track**: First lock onto your target journal among the four camps above (never "write the paper first and then randomly try a journal for luck").
2. **Read 20 Papers from the Last 3 Years in That Journal**: Pick the 15–20 recent papers closest to your topic directly from the corresponding journal's `papers/` directory in this workspace, and read specifically their **Title + Abstract + Introduction Paragraph 3 (pain point) + Fig. 1 + Limitations**.
3. **Conduct a "Failure-Case Autopsy"**: Run 2–3 of the field's latest SOTA baselines, pull out the top 10% of samples/scenarios where they perform worst or incur the largest errors, and perform root-cause attribution statistics (this is the most prolific source of inspiration!).
4. **Apply the 8 Master Paradigms to Cut In**: Ask "why" three times in a row to dig past surface symptoms down to the underlying root cause of **assumption breakdown / physical mismatch / theoretical gap / hardware bottleneck**.
5. **Draw a Locked 3-Column "Problem–Method–Evidence" Table**: Ensure that 2–3 pain-point root causes, 2–3 methodological innovations, and 2–3 sets of core experiments/theorems map strictly one-to-one, and **cut out every redundant module**.
6. **Run a "10-Point Quality Self-Audit"** (2 points per item; **do not rush into drafting the main text if your score is below 8**):
   - ① Is the pain point real and backed by data or theoretical evidence? (0–2 pts)
   - ② Does the root cause touch the physical, mathematical, or system essence rather than superficial clichés? (0–2 pts)
   - ③ Is the solution irreplaceable by "simply adding parameters or swapping in a bigger backbone"? (0–2 pts)
   - ④ Is it 100% aligned with the target journal's reviewing DNA? (0–2 pts)
   - ⑤ Can you explain it in 4 plain sentences so that an outsider understands and nods within 30 seconds? (0–2 pts)
7. **Enter the Target Journal's Subfolder**: Proceed directly to drafting and polishing using that journal's handbooks `01`–`04` and word-by-word templates!
