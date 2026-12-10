# IEEE TMC Journal Landscape Profile & Empirical Overview of 220 Full-Text Papers

> **Corpus Provenance & Transparency Statement**: All statistical metrics, structural patterns, case dissections, and vector color palettes in this folder are derived from **220 verified full-text PDFs from *IEEE Transactions on Mobile Computing* (IEEE TMC)** actually archived and individually inspected in `papers/` *(omitted in the public release)* (comprising 218 accepted full-text papers verified via OpenAlex/arXiv, 1 IEEE OA published version, and 1 institutional repository published version). Of these, **ultra-recent 2024–2026 literature accounts for 100.0%** (**103 papers** from 2026, **103 papers** from 2025, and **14 papers** from 2024; 2025–2026 alone accounts for **93.6%**). All per-paper raw manifests and structured metric tables are archived in `corpus_stats/` (under the mirrored Chinese directory) for verification at any time.

---

## 1. First Impressions for a Complete Outsider: What Kind of Flagship Journal Is IEEE TMC?

*IEEE Transactions on Mobile Computing* (**IEEE TMC**, CCF-A flagship journal, CAS Q1 TOP, sponsored by the **IEEE Computer Society**) is one of the most authoritative comprehensive flagship journals globally in **mobile computing, wireless networked systems, mobile edge intelligence, and the Internet of Things (IoT)**.

If we summarize the core taste of IEEE TMC reviewers in a single sentence for a complete outsider:

> **IEEE TMC is a flagship journal with a distinct "Systems Empiricism × Theoretical Optimization" double-helix DNA: unlike pure information-theory or mathematics journals, it does not indulge in abstract equations divorced from real mobile hardware, energy consumption, latency, and mobility constraints; nor is it like a pure engineering application report that piles up experiments without analyzing system bottlenecks and complexity. What TMC values most is: "a hardcore bottleneck rooted in the real mobile/wireless/edge physical world (resource scarcity, device heterogeneity, node mobility, time-varying wireless channels, privacy/Non-IID data) + an architectural system prototype or provable online optimization algorithm + full-dimensional system evaluation via real testbeds and/or trace-driven simulations."**

From the macro profile of 220 recent full-text papers, you can immediately see TMC's unmistakable "hybrid personality":
- **Long-form & depth-oriented**: Median **15.0 pages** and **11,755 words** (substantially heavier than many AI journals), with a median Introduction length of **1,504 words**;
- **Algorithms and complexity are near-mandatory gates**: **78.2%** include formal `Algorithm` pseudocode blocks, and **91.8%** provide explicit time/communication complexity or system runtime overhead analyses;
- **Theory and real-world measurement advance hand-in-hand**: **41.8%** contain formal `Theorem / Lemma` statements (median 4) with mathematical proofs (34.1%), while **55.9% (123/220 papers)** involve real hardware or physical testbeds (smartphones, Jetson boards, Raspberry Pis, USRPs, UAVs, mmWave radars, O-RAN/5G private networks, edge GPU clusters);
- **Figure-rich & table-concise**: Median **10 figures** (system architecture diagrams, CDF plots, latency/energy trade-off curves, grouped bar charts) paired with **3 tables** (hardware/testbed specification tables, simulation parameter tables, main comparison and overhead summary tables), and a median of **48 references**.

---

## 2. Deep-Reading Discovery: Two Coexisting "Writing Subcultures" Inside IEEE TMC

Many newcomers transplant pure machine learning or pure communications writing templates straight into TMC—only to be rejected by reviewers with comments like *"too theoretical without mobile system realism"* or *"lack of analytical rigor / system insight"*. The root cause is that **TMC converges two distinct lineages: top mobile computing systems conferences (MobiCom / MobiSys / SenSys / NSDI) and top networking optimization conferences (INFOCOM / MobiHoc)**. Before writing a single word, you must position which camp your paper belongs to:

| Comparison Dimension | Subculture A: Real Mobile Systems, Wireless Sensing & On-Device AI Prototypes<br>(MobiCom / MobiSys / SenSys / NSDI Lineage) | Subculture B: Mobile Edge Computing, Resource Allocation, Online Optimization & Mobile FL<br>(INFOCOM / MobiHoc / IEEE Wireless Networking Lineage) |
| :--- | :--- | :--- |
| **Typical Research Topics** | On-device LLM inference engines (e.g., `EdgeMoE`), smartphone LLM empirical profiling (`TMC_020`), low-latency drone LLM planning (`TypeFly`), mmWave radar contactless ECG sensing (`radarODE`), O-RAN/5G live network testbeds (`X5G`, `PACIFISTA`), mobile concurrency/energy/thermal optimization | Mobile Edge Computing (MEC) task offloading and service migration, space-air-ground/low-altitude economy UAV swarms and HAP cooperation, hierarchical/heterogeneous split federated learning (`EPSL`, `HSFL`, `FedPipe`, `HSplitLoRA`), digital twin edge deployment (`TACO`), connected autonomous vehicle collaborative perception (`PACP`), semantic communications & movable-antenna secure transmission |
| **Typical Title Style** | Strongly prefers **`SystemAcronym: Functional Subtitle`** (e.g., `EdgeMoE: ...`, `TypeFly: ...`, `X5G: ...`, `radarODE: ...`), emphasizing system identity and reproducible artifacts | Dominated by **`Method for Mobile/Edge Task`** (40.5% of the entire corpus) or **`Two-Part Colon Structure`** (e.g., `Hierarchical Split Federated Learning: Convergence Analysis and System Optimization`) |
| **Section Flow Differences** | Commonly **`I. Intro → II. Pilot Measurements / Background & Motivation → III. System Design → IV. Implementation → V. Evaluation → VI. Related Work → VII. Conclusion`** (putting empirical motivation in Section II and **placing Related Work near the end!**) | Overwhelmingly follows **`I. Intro → II. Related Work (or directly System Model) → III. System Model & Problem Formulation → IV. Algorithm Design & Theoretical Analysis → V. Performance Evaluation → VI. Conclusion`** |
| **Math & Equation Style** | Lean equations (typically 1–15), rarely stacks theorems; hardcore rigor comes from **Pilot Measurement findings + system pipeline/runtime/memory-hierarchy design + real hardware overhead profiling** | Equation-dense (typically **25–55 equations**); high frequency of **NP-hardness proofs, convergence bounds, Lyapunov drift-plus-penalty, game equilibria, submodular/convex optimization/SCA/BCD/DRL+Diffusion solvers, and polynomial-time complexity proofs** |
| **Core Verification Evidence** | **Commercial off-the-shelf (COTS) devices or prototype testbed measurements** (smartphones, Jetson Orin/Nano, UAVs, USRPs, mmWave radars) + micro-benchmarks + environmental robustness (distance/angle/NLOS/mobility speed/thermal throttling/power) | **Rigorous theoretical bound verification + large-scale trace-driven simulation + small-scale edge cluster/embedded hardware-in-the-loop prototypes (e.g., RTX 3090/Jetson/Raspberry Pi)** + multi-parameter scalability curves |
| **Open-Source Code / Testbed** | High rate (e.g., `EdgeMoE` and `X5G` provide GitHub links and system toolchains directly in the Abstract or Intro) | Rapidly rising in recent years (overall corpus open-source rate is **27.7%**, with DRL/Diffusion/FL papers increasingly attaching GitHub repositories) |

> **Golden Tip for Newcomers**: TMC **most warmly welcomes "hybrid cross-over" papers**—using Subculture A's **real-world measurements or small-scale hardware testbed** to validate Subculture B's **rigorous optimization theory and algorithms** (for example, `FedPipe` uses MILP to model heterogeneous edge-device fine-tuning while implementing a real pipeline across GPU edge nodes; `HSFL` derives convergence bounds + BCD joint optimization while landing a full `Implementation` section). Combining both lineages yields the highest acceptance probability!

---

## 3. Hot Topic Distribution Across 220 Recent IEEE TMC Papers (2024–2026 Bellwether)

Based on topic clustering of the 220 papers, the eight core flagship tracks in recent IEEE TMC issues are:

1. **IoT & Mobile Edge/Fog Computing**: **39 papers (17.7%)** — task offloading, service migration, digital twin edge deployment, container orchestration, edge AIGC services;
2. **Privacy-Preserving Computing & Distributed Mobile Intelligence (Mobile FL / Split Learning / On-Device PEFT)**: **39 papers (17.7%)** — federated learning, parallel/hierarchical split learning (PSL/HSFL), heterogeneous edge LLM LoRA fine-tuning;
3. **UAV & Low-Altitude Economy Network Optimization**: **18 papers (8.2%)** — multi-UAV collaborative beamforming, UAV-HAP space-air-ground MEC, post-disaster emergency communications and rescue;
4. **LEO Satellite & Space-Air-Ground Integrated Networks (LEO Satellite & NTN)**: **9 papers (4.1%)** — mega-constellation distributed routing, LEO split learning, satellite-terrestrial feature compression;
5. **Reconfigurable Intelligent Surfaces, Semantic Communications & Novel Wireless PHY (RIS / Semantic Comm / Movable Antenna)**: **9 papers (4.1%)**;
6. **Software-Defined Networking, 5G & Open Radio Access Networks (O-RAN / 5G Testbeds)**: **8 papers (3.6%)**;
7. **mmWave Propagation Modeling, Wireless Sensing & Contactless Vital-Sign Monitoring**: **13 papers (5.9%, including 8 mmWave + 5 vital-sign monitoring papers)**;
8. **On-Device LLM Inference, Wireless Security, Connected Vehicles (VANET/CAV) & Robotic RL**: **25+ papers** — spanning on-device MoE inference, collaborative BEV perception for CAVs, LLM-enabled UAV/autonomous-driving decision-making, and other rapidly emerging frontiers.

---

## 4. Master Quantitative Benchmark Table of 220 IEEE TMC Full-Text Papers (Direct Benchmarking Reference)

All figures in the table below are extracted from `corpus_stats/corpus_summary.json` (`P10–P90` denotes the typical range covering 80% of papers; `Q1–Q3` denotes the core "golden comfort zone"):

| Paper Element | Valid Sample Size `n` | Median | Mean | Golden Zone (Q1–Q3) | Normal Range (P10–P90) | Key Empirical Takeaways |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total Pages** (IEEE two-column) | 220 | **15.0 pp.** | 15.7 pp. | **13–17 pp.** | 12–18 pp. | IEEE CS TMC encourages thorough, rigorous long papers; 13–17 pages is the safest volume |
| **Total English Word Count** | 220 | **11,754.5 w** | 11,825.9 w | **10,336–13,080 w** | 8,836–14,782 w | Substantially longer than typical vision/remote-sensing journals; system modeling, theory, and experiments must all be fully fleshed out |
| **Title Word Count** | 220 | **11.0 w** | 10.9 w | **9–13 w** | 8–14 w | **45.0% use a colon**; `Method-for-Task` (40.5%) and `Acronym: Subtitle` (32.7%) are the twin dominant patterns |
| **Abstract Word Count** | 219 | **201.0 w** | 212.5 w | **181.5–227 w** | 166–254 w | Golden bullseye **185–230 words**; IEEE CS style favors precision and restraint |
| **Abstract Sentence Count** | 219 | **9.0 sent.** | 8.8 sent. | **8–10 sent.** | 7–11 sent. | Only **4.6%** state exact numerical gains in the abstract; **10.0%** include a code URL in the abstract (full-corpus open-source rate **27.7%**) |
| **Index Terms Count** | 201 | **5.0 terms** | 4.6 terms | **4–5 terms** | 3–6 terms | IEEE CS `compsoc` template automatically appends a `✦` diamond ornament at the end, introduced by `Index Terms—` |
| **Top-Level Sections** | 159 | **7.0 sec.** | 6.9 sec. | **6–8 sec.** | 5–9 sec. | **64.2%** have a standalone Related Work; **25.2%** enter System Model/Prelims directly in Sec. II; **11.9%** include a standalone Discussion |
| **Introduction Word Count** | 219 | **1,504.0 w** | 1,507.8 w | **1,146.5–1,747 w** | 937–1,868 w | **73.5% (161/219)** list contributions with explicit bullets/numbers, with **3–4 items accounting for 70.2%**; **35.2%** close with a paper organization paragraph |
| **Numbered Equations** | 217 | **27.0 eq.** | 31.1 eq. | **16–43 eq.** | 9–59 eq. | Markedly higher than vision journals! Optimization/theory papers commonly have 30–55 equations; system papers 5–20 |
| **Share with `Algorithm` Pseudocode** | 220 | — | **78.2%** | — | — | Nearly 4/5 of papers include formal pseudocode blocks—an "algorithmic map" loved by TMC reviewers |
| **Share with `Theorem/Lemma` & `Proof`** | 220 | **4.0 items** (among papers with theorems) | **41.8%** / **34.1%** | **2–7 items** (among papers with theorems) | 1–9 items | Over 40% of papers include theorems/lemmas (NP-hardness, convergence bounds, Lyapunov stability, optimality gaps) |
| **Complexity / Overhead Analysis Coverage** | 220 | — | **91.8%** | — | — | **Virtually universal!** Whether theoretical or systems-focused, time/communication complexity or hardware runtime overhead must be quantified |
| **Figure Count** | 220 | **10.0 figs.** | 10.9 figs. | **8–13 figs.** | 6–17 figs. | **55.5%** use multi-panel `(a)(b)(c)` layouts; median caption **30.3 words**; **51.8%** of Fig. 1s are system architecture/workflow diagrams |
| **Table Count** | 204 | **3.0 tables** | 4.0 tables | **2–5 tables** | 1–7 tables | Lean and utilitarian: concentrated on parameter/notation tables, testbed/benchmark tables, and main comparison & overhead/ablation tables |
| **Real Hardware / Testbed Mention Rate** | 220 | — | **55.9%** | — | — | 123/220 papers incorporate real hardware/testbeds; **43.6%** include Monte Carlo or theoretical-bound simulations; **35.9%** conduct explicit ablations |
| **Conclusion Words & Sentences** | 152 | **159.5 w / 7.0 sent.** | 184.9 w / 7.4 sent. | **129–214 w / 5–9 sent.** | 103–292 w / 4–12 sent. | **40.1%** mention Future Work; **13.8%** explicitly note Limitations |
| **Reference Count & Recency** | 217–220 | **48.0 refs.** | 51.1 refs. | **41–60 refs.** | 35–73 refs. | **Median share from last 3 years: 44.8%; from last 5 years: 66.3%** |

---

## 5. Complete Learning & Revision Roadmap for This Folder

Follow the manuals in this folder in the sequence below (if you first need foundational training on "what a research paper is" from scratch, start with the introductory guide in the parent directory):

1. **First, Establish the Problem (the deepest, most critical volume in the series)**: [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
   - Dismantles 4 TMC-specific "pseudo-problem rejection traps", dissects TMC's signature "Five-Step Problem Formulation Logic Chain", analyzes **7 high-acceptance new-problem entry paradigms** using real flagship papers from this corpus (`EdgeMoE`, `TypeFly`, `FedPipe`, `HSFL`, `EPSL`, `TACO`, `PACP`, `DRO Aerial MEC`, `Movable Antennas`, `KNBG-MHCE`, `Federated DT`, etc.), and provides a 5-step zero-to-one topic-selection workshop plus a "Measurement/Bottleneck–System/Algorithm–Testbed Triadic Alignment Matrix".
2. **Second, Craft the Front-End & Structural Skeleton**: [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
   - Details title naming laws across 220 TMC papers, the `S1→S_last` sentence-by-sentence abstract functional map with dual-subculture full-text dissections, IEEE CS `Index Terms` selection rules, the **1,504-word Introduction golden paragraph blueprint**, **the subculture decision on placing Related Work in Section II vs. at the end**, and verbatim Contribution formulas.
3. **Third, Forge the Hardcore Methodology & Visuals**: [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
   - Dual-track methodology distillation (system prototype track vs. optimization theory track), dual-track testbed + trace-driven experimental design, **HEX color palettes empirically extracted from 48 real TMC vector PDFs** with TMC-ready Matplotlib plotting scripts (CDFs / grouped bar charts / latency-energy trade-off plots), 3 high-frequency table designs, and Discussion/Conclusion/References guidelines.
4. **Fourth, Draft Directly & Run Pre-Submission Self-Checks**: [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
   - Complete fill-in-the-blank verbatim templates covering both subcultures + a **30-item IEEE TMC Submission Red-Line Self-Check Checklist** from the reviewer's perspective.
5. **Verify Underlying Corpus & Statistical Evidence at Any Time**:
   - `papers/` *(omitted in public release)*: 220 verified full-text IEEE TMC PDFs;
   - `corpus_stats/corpus_manifest.csv`: complete manifest of 220 papers (including DOI, citation counts, topics);
   - `corpus_stats/per_paper_metrics.csv`: 24+ structured metrics per paper across all 220 papers;
   - `corpus_stats/corpus_summary.json`: complete aggregated statistics and raw vector color extraction JSON.
