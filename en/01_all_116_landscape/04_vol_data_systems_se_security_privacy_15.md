# Volume 04: Data Engineering, Distributed/Cloud/Sustainable Computing, Software Engineering, and Security & Privacy (15 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered Entries**: `#11` TKDE ★, `#24` TIFS, `#26` TDSC, `#39` TPDS, `#41` TSC, `#44` TR, `#46` TBD, `#47` TSE, `#48` TETC, `#54` TCC, `#64` TQE, `#72` TSUSC, `#73` TC, `#103` T-Priv (New Journal), `#109` TMSCS (Discontinued) (**15 journals** total, of which **TKDE** already has an empirical deep-dive corpus of 220 full-text papers in this workspace).

---

## 1. Cross-Journal DNA Comparison Table for the 15 Journals in This Volume

| # | Abbr. | Society / Status | Core Positioning | Standalone Related Work | Theoretical / Math Depth | Make-or-Break Currency (What Matters Most) | Typical Length & Genre |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#11** | **TKDE** ★ | CS / Active | #1 flagship for data mining, databases & knowledge engineering | Required (80.5%) | Medium-High (23.2% theorems) | Formal problem definition + `Big-O` complexity & scalability + `RQ1–RQ4` multi-benchmark evaluation | Median 14 pp., 6 tables, 7 figures |
| **#24** | **TIFS** | SPS / Active | Flagship for information forensics, cryptographic protocols & AI security | Common (~70%) | High (security proofs) | Clear threat model + cryptographic/statistical forensic security proof + multi-attack/stealthiness eval | 12–16 pp., heavy on security proofs & attack/defense |
| **#26** | **TDSC** | CS / Active | Flagship for systems security, fault-tolerant computing & dependable systems | Required (~80%) | Medium-High | **System-level threat model + real OS/cloud/hardware attack-defense measurements** + system overhead | 12–16 pp., heavy on prototypes & overhead eval |
| **#39** | **TPDS** | CS / Active | Flagship for parallel computing, HPC & distributed systems | Required (~75%) | Medium-High (complexity/bounds) | GPU/cluster parallel algorithms, distributed LLM training/storage + **real multi-node/multi-GPU scaling** | 12–15 pp., heavy on speedup/throughput curves |
| **#41** | **TSC** | CS / Active | Services computing, microservices & cloud-edge service orchestration | Required (~80%) | Medium | QoS/SLA guarantees, API/microservice governance, workflow scheduling + real service invocation traces | 12–14 pp., heavy on QoS & overhead |
| **#44** | **TR** | Reliability / Active | System/software/hardware reliability & remaining useful life prediction | Common (~60%) | High (stochastic/stats) | Degradation stochastic processes/reliability modeling, fault trees/PHM/RUL + confidence interval validation | 11–15 pp., heavy on failure distributions & maintenance |
| **#46** | **TBD** | CS / Active | Big data management, mining & cross-industry big data empirics | Required (~80%) | Medium | **Genuine large-scale/multi-source heterogeneous data challenges** (throughput, storage, distributed scaling & empirics) | 12–14 pp., heavy on scale & scalability |
| **#47** | **TSE** | CS / Active | Global #1 top journal in software engineering (CCF-A) | Required (~90%) | Medium (strict empirical methods) | **Large-scale real OSS repos/industrial code evaluation + `RQ1–RQ5` + rigorous Threats to Validity** | 15–20 pp., long-form deep empirical benchmark |
| **#48** | **TETC** | CS / Active | Emerging computing paradigms (CIM/neuromorphic/edge/quantum) | Required | Medium-High | Cross-layer innovation in next-gen non-traditional architectures/algorithms (arch + algo + energy co-design) | 11–14 pp., heavy on cross-layer trade-offs |
| **#54** | **TCC** | CS / Active | Cloud computing, serverless & cloud-edge collaborative architecture | Required (~75%) | Medium | Real cloud/container (K8s/OpenWhisk) resource scheduling, cold start, multi-tenant isolation & cost | 12–15 pp., heavy on real cloud traces/measurements |
| **#64** | **TQE** | Quantum et al. / Active | Quantum computing, quantum error correction & quantum network engineering | Common (~55%) | Very High (quantum info) | Quantum circuit compilation, fault-tolerant QEC, quantum algorithms/sensing + real QPU or noisy simulation | 10–15 pp., heavy on fidelity/gate depth |
| **#72** | **TSUSC** | CS / Active | Sustainable computing, carbon-aware & full-lifecycle energy optimization | Required | Medium-High | **Closed-loop carbon footprint & energy–performance modeling** for servers/DCs/AI training + real power meters | 11–14 pp., heavy on energy/carbon trade-offs |
| **#73** | **TC** | CS / Active | Computer architecture, arithmetic circuits & hardware accelerators | Common (~65%) | Medium-High (hardware metrics) | Processor microarchitecture, memory/cache/PIM, crypto/AI hardware accelerators + **PPA synthesis** | 12–14 pp., heavy on cycle/area/power |
| **#103** | **T-Priv** | CS et al. / New Journal | Full-stack flagship for privacy theory, engineering & governance | Required | High (DP/crypto proofs) | Differential privacy/federated/crypto privacy/AI privacy auditing: **formal privacy bounds + utility trade-off** | 11–15 pp., heavy on ε-δ privacy–utility curves |
| **#109** | **TMSCS** | CS / **Discontinued** | Multi-scale computing systems (2015–2018) | — | — | **Historical archive; closed to submissions**; modern equivalents go to TC / TPDS / TVLSI / TETC | Historical literature reference only |

---

## 2. Precision Journal-Routing Decision Tree for Close Sibling Venues

```
Does your core contribution fall under Data, Computing Systems, Software Engineering, or Security & Privacy?
 ├─ Data mining, graph/time-series/recommendation, DB query indexing & large-scale knowledge engineering ──→ #11 TKDE
 ├─ Emphasis on massive cross-domain big data collection/governance/distributed mining empirics ────────────→ #46 TBD
 ├─ Full software development lifecycle (testing, APR, code LLMs, program analysis, OSS empirics) ───────→ #47 TSE
 ├─ Cryptographic protocols, multimedia/Deepfake forensics, steganography/watermarking, PHY/AI security ──→ #24 TIFS
 ├─ OS/cloud/hardware/network systems attack & defense, fuzzing, TEE & system fault tolerance ──────────→ #26 TDSC
 ├─ Dedicated to privacy metrics, differential privacy, PETs, AI data leakage auditing & compliance ────→ #103 T-Priv
 ├─ Software/hardware reliability theory, degradation modeling, RUL & maintenance optimization ──────────→ #44 TR
 ├─ Multi-node/multi-GPU HPC, distributed LLM training/inference scheduling, MPI/graph cluster speedup ───→ #39 TPDS
 ├─ Cloud data centers, serverless, virtualization, elastic container scheduling & cloud-edge cost ───────→ #54 TCC
 ├─ Microservice governance, Web API/cloud service recommendation, composition, SLA & Web3 services ────→ #41 TSC
 ├─ Carbon emissions, green scheduling, waste-heat recovery & lifecycle energy for DCs/AI compute ──────→ #72 TSUSC
 ├─ CPU/GPU microarchitecture, memory hierarchy, hardware arithmetic units, PIM & fault-tolerant logic ──→ #73 TC
 ├─ Qubit control, quantum error-correcting codes, quantum compilation & quantum network engineering ────→ #64 TQE
 └─ Cross-layer emerging non-traditional computing (neuromorphic/DNA/approximate/frontier edge) ────────→ #48 TETC
```

---

## 3. In-Depth Panoramic Profiles of All 15 Journals in Volume 04

### `#11` IEEE Transactions on Knowledge and Data Engineering (TKDE) ★ 220-Paper Deep Corpus Available
- **Positioning & Direct Workspace Link**: IEEE Computer Society's flagship for databases and data mining (CCF-A). This workspace has completed a 220-paper full-text empirical analysis and 5-volume handbook; see ``02_IEEE_TKDE/00_overview_and_corpus_stats.md``.
- **Reviewer Taste in One Sentence**: Never accepts pure leaderboard-chasing papers with a 1% accuracy gain at 10× slower runtime; prizes **rigorous `Problem Definition` + `Big-O` time/space complexity + large-scale data scalability + clear `RQ1–RQ4`-driven multi-benchmark evaluation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Large-Scale Graph / Spatiotemporal / Heterogeneous Data Mining & Efficient Indexing**: Breaking scalability bottlenecks in billion-edge GNN training, dynamic subgraph querying, vector similarity search (ANN), and graph anomaly detection.
  2. **Recommender Systems, Knowledge Graphs & LLM Data Engineering**: Debiased causal recommendation, knowledge-augmented retrieval (RAG/KGQA), streaming concept drift, and noisy/dirty data curation.
  3. **Database Kernels & Intelligent Data Management**: Learned indexes, cardinality estimation, distributed transactions, and lakehouse query optimization.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Empirical medians of **14.0 pages, 11,104 words, 59.5 references, 7 figures, and 6 tables**; **80.5%** include a standalone Related Work section (highest across the corpus!), **70.0%** include complexity analysis, and **62.3%** provide complete ablation studies and open-source code; experiments almost universally follow **`RQ1 (Main Performance) – RQ2 (Ablation) – RQ3 (Hyperparameters/Robustness) – RQ4 (Scalability/Runtime)`**.
- **High-Frequency Rejection Red Lines**: (1) Missing scalability and runtime comparisons (stress tests on million/ten-million-scale records); (2) Validation on only 1–2 small datasets; (3) Conference extensions (KDD/ICDE/SIGMOD) lacking a 30% substantive algorithmic or systems increment.
- **Sibling Routing**: Pure massive cross-domain industrial data engineering → **TBD**; pure visual pattern recognition → **TPAMI**; pure low-level parallel cluster optimization → **TPDS**.

---

### `#24` IEEE Transactions on Information Forensics and Security (TIFS)
- **Positioning & Sponsoring Society**: IEEE Signal Processing Society's #1 flagship for information security and forensics (CCF-A), spanning cryptography, multimedia forensics, biometric security, and AI model security.
- **Reviewer Taste in One Sentence**: **"Without a clearly formalized Threat Model and security proofs or statistical distinguishability bounds, do not expect to pass TIFS!"** Compared with systems security top venues, TIFS carries deep **information-theoretic, signal-processing, cryptographic, and statistical-detection DNA**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Cryptographic Protocols & Privacy-Preserving Security**: Searchable encryption, attribute-based encryption, zero-knowledge proofs, post-quantum cryptography, and secure aggregation for federated learning (accounting for malicious adversary models).
  2. **Multimedia Forensics, Steganography & Generative AI Watermarking**: Copyright watermarking for AIGC/LLM text and images, Deepfake attribution, compression/recapture-robust steganography, and tampering localization.
  3. **AI Adversarial Attack/Defense & Physical-Layer Information Security**: Backdoor implantation/purification, membership inference defense, physical-layer secret key generation, and wiretap channel secrecy capacity.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–16 pages; must include a standalone **`System Model & Threat Model` (adversary capabilities, attack goals, security definitions)**; cryptography papers must provide random-oracle/standard-model reduction proofs (Security Proofs) and exact computation/communication bit-overhead tables; forensics/AI-security papers must provide cross-unknown-generator and cross-post-processing robustness curves (AUC/EER) as well as adaptive white-box attack tests.
- **High-Frequency Rejection Red Lines**: (1) Vague threat model (assuming an unrealistically weak adversary or an omniscient defender); (2) AI defenses not tested against an **adaptive adversary** aware of the defense mechanism; (3) Cryptographic schemes lacking formal security reduction proofs or exhibiting obvious logical flaws.
- **Sibling Routing**: OS/cloud/binary vulnerabilities & system fault tolerance → **TDSC**; dedicated privacy metrics & regulatory compliance → **T-Priv**; pure biometric recognition algorithms → **TBIOM**.

---

### `#26` IEEE Transactions on Dependable and Secure Computing (TDSC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for security and dependable computing (CCF-A), focusing on the **security and fault-tolerant dependability of real-world computing systems**.
- **Reviewer Taste in One Sentence**: If TIFS leans toward "information/signal/cryptography," TDSC is hardcore **"Systems Security & Fault Tolerance"**—reviewers demand real-world attack/defense and ultra-low runtime overhead in actual operating systems, hardware microarchitectures, blockchain/distributed consensus, IoT firmware, browsers, and cloud infrastructure.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **System & Hardware Security Attack/Defense**: Side-channel attacks and defenses (cache/EM/power), Trusted Execution Environment (SGX/TDX/TrustZone) vulnerabilities and hardening, and kernel/firmware fuzzing.
  2. **Distributed & Blockchain Dependable Consensus**: High-throughput, low-latency Byzantine Fault Tolerance (BFT) protocols, smart-contract vulnerability detection, and distributed fault-recovery mechanisms.
  3. **Practical Network & AI Systems Security**: Cloud-native container escape defense, system-level poisoning defense for federated/distributed AI systems, and end-to-end measured latency-overhead optimization.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–16 pages; must feature `Threat Model`, `System Design`, and **`Security Analysis + Performance Overhead Evaluation`**; hard currency includes **real prototype system deployment (Linux kernel patches, real chips/TEEs, live blockchain testnets, number of CVEs discovered) + runtime CPU/memory/throughput overhead comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Paper-only architecture diagrams and toy Python simulations without a real system prototype or runtime overhead profiling; (2) Security analysis reduced to qualitative verbal claims; (3) Ignoring deployment compatibility and false-positive costs.
- **Sibling Routing**: Multimedia forensics/cryptographic signals → **TIFS**; static software testing & SE → **TSE**; pure privacy-preserving frameworks → **T-Priv**.

---

### `#39` IEEE Transactions on Parallel and Distributed Systems (TPDS)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for parallel and distributed systems (CCF-A), serving as a premier venue for extended and original full-length papers alongside SC, PPoPP, HPDC, and ICDCS.
- **Reviewer Taste in One Sentence**: **"Speedup, Scalability, and Low-Level Hardware/Software Efficiency" are the sole hard currencies!** Whether optimizing 10,000-GPU LLM training, sparse GPU matrix kernels, distributed graph processing, or RDMA key-value stores, reviewers expect **strong/weak scaling curves on real multi-node/multi-GPU clusters plus microarchitectural bottleneck profiling (Roofline / Breakdown)**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Performance Parallelism for LLMs & Scientific Computing**: Custom GPU Tensor Core operator optimization, pipeline/tensor/expert-parallel (MoE) compute–communication overlap, heterogeneous memory offloading, and checkpoint fault tolerance.
  2. **Distributed Storage, Consensus & Graph/Stream Processing**: Low-latency distributed transactions and storage engines over RDMA/CXL/NVM, and large-scale dynamic graph partitioning and load balancing.
  3. **Parallel Algorithm Theory & Scheduling**: Communication-avoiding parallel algorithms, theoretically guaranteed heterogeneous cluster task scheduling, and energy–performance trade-offs.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; hard currency includes a **detailed hardware configuration table for real multi-node/multi-GPU platforms + strong-scaling and weak-scaling speedup curves + granular time-breakdown bar charts (compute/communication/synchronization/I/O) + comparisons against strong industrial baselines (e.g., DeepSpeed/Megatron/NCCL/cuSPARSE)**.
- **High-Frequency Rejection Red Lines**: (1) Parallel computing papers evaluated only on single-machine simulators or toy scripts (almost certain desk/round-1 rejection); (2) Comparing only against self-written naive baselines rather than mainstream high-performance libraries; (3) Missing bottleneck breakdown (profiling), leaving readers unable to tell where the speedup comes from.
- **Sibling Routing**: Pure single-node processor microarchitecture → **TC**; cloud multi-tenant elastic scheduling & billing → **TCC**; network protocol stack congestion control → **ToN**.

---

### `#41` IEEE Transactions on Services Computing (TSC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for services computing (CCF-A), targeting the modeling, composition, governance, and intelligent evolution of Internet, cloud-edge, and enterprise service ecosystems.
- **Reviewer Taste in One Sentence**: The core lens is **"Everything-as-a-Service"**—reviewers value **QoS prediction, SLA violation mitigation, multi-party incentive mechanisms, and high-concurrency robustness** across microservice architectures, Web API ecosystems, workflow/service composition, edge service caching, and Web3/blockchain services.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Microservice & Cloud-Native Service Governance**: Microservice call-trace anomaly detection and root-cause localization, elastic service-mesh autoscaling, and cross-cloud/cloud-edge hybrid service placement.
  2. **Intelligent Service Recommendation, Composition & Workflow Scheduling**: LLM-integrated API auto-orchestration and tool invocation, large-scale service composition optimization under dynamic QoS constraints, and privacy-preserving QoS prediction.
  3. **Decentralized & Trustworthy Service Economies**: Blockchain incentives, pricing games, and service-reputation auditing for AI Model-as-a-Service (MaaS) or IoT data services.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; requires `Related Work` and formal service problem definitions; hard currency includes **real large-scale service datasets (e.g., WS-DREAM, Alibaba/Google/ByteDance microservice traces, ProgrammableWeb API ecosystem) or real Kubernetes microservice benchmarks (DeathStarBench/TrainTicket)** measuring throughput, SLA compliance rate, cold-start/tail response latency, and algorithmic overhead.
- **High-Frequency Rejection Red Lines**: (1) Generic recommender algorithms or plain GNNs merely renaming "user–item" to "user–service" without real QoS/SLA/service-dependency constraints; (2) Experiments confined to synthetic, randomly generated toy service graphs.
- **Sibling Routing**: Underlying VM/container resources & cloud hardware → **TCC**; carrier network slicing & traffic operations → **TNSM**; general data mining → **TKDE**.

---

### `#44` IEEE Transactions on Reliability (TR)
- **Positioning & Sponsoring Society**: The sole core flagship of the IEEE Reliability Society (active), bridging **reliability engineering, applied probability and statistics, industrial prognostics, and software reliability**.
- **Reviewer Taste in One Sentence**: Demands both **rigorous stochastic-process / statistical reliability mathematics** and grounding in **failure mechanisms, remaining useful life (RUL) prediction, maintenance policy optimization, and confidence assessment for real complex equipment** (aero-engines, wind turbines, Li-ion batteries, semiconductors, safety-critical software).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Complex System Degradation Modeling & RUL Prediction (PHM/RUL)**: Combining Wiener/Gamma/inverse Gaussian stochastic degradation processes with physics-informed deep learning to characterize competing failure modes and uncertainty quantification (confidence intervals) under dynamic operating conditions.
  2. **Condition-Based Maintenance (CBM) & Resilience Optimization**: Markov Decision Process (MDP) optimal maintenance policies and structural threshold theorems considering imperfect inspection, spare-parts inventory, economic dependence, and multi-component dependencies.
  3. **Software / AI System & Network Reliability**: Software reliability growth models, formal reliability evaluation for autonomous driving / safety-critical AI, and multi-state network reliability computation algorithms.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–15 pages; solid mathematical derivations (likelihood estimation for stochastic processes, failure distributions, expected maintenance cost theorems); experimental hard currency requires **reporting not only point prediction error (RMSE/Score) but also probabilistic interval coverage/calibration (PICP/CRPS)**, validated on mainstream public degradation datasets (e.g., NASA C-MAPSS, PRONOSTIA, XJTU-SY, Li-ion battery cycling datasets) and real industrial cases.
- **High-Frequency Rejection Red Lines**: (1) Pure black-box time-series forecasting applied to bearing/battery data reporting only RMSE, devoid of reliability statistical distributions, uncertainty quantification, or maintenance decision value; (2) Ignoring censored data and small-sample accelerated degradation test statistics.
- **Sibling Routing**: Real-time sensor hardware metrology & testbeds → **TIM**; microscale device/material degradation physics → **TDMR**; system fault-tolerant security → **TDSC**.

---

### `#46` IEEE Transactions on Big Data (TBD)
- **Positioning & Sponsoring Society**: Big data flagship jointly founded by the IEEE Computer Society and partner societies (active), dedicated to **methods, systems, and interdisciplinary large-scale empirics across the big data lifecycle**.
- **Reviewer Taste in One Sentence**: Reviewers ask one central question—**"Where exactly does 'Big Data' (massive Volume, high-speed Velocity, multi-source Variety, noisy Veracity) manifest in your problem?"** If your method works just as well on a small table with a few thousand rows, it does not belong in TBD.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultra-Large-Scale Data Management & Parallel Mining**: Distributed streaming sketches, approximate search over massive high-dimensional data, cross-modal/cross-institutional data fusion, and federated big data analytics.
  2. **Deep Empirics in Urban, Healthcare, Financial & Scientific Big Data**: Mining macroscopic patterns from real hundred-million-scale trajectories, EHRs, power grids, or social logs while distilling generalizable spatiotemporal, graph, or LLM data-processing frameworks.
  3. **Big Data Quality, Privacy & Fair Governance**: Deduplication and cleaning, synthetic big data generation, distributed privacy compliance, and data asset pricing.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; requires `Related Work`; experimental hard currency relies on **genuinely large real-world datasets + explicit data-scale/throughput/memory scaling curves + complete ablation and baseline comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Using only small toy public datasets of a few thousand rows that bear no relation to "Big Data"; (2) Pure domain data-analysis reports without distilling transferable data algorithms or systems methodology.
- **Sibling Routing**: Core database algorithms & deep complexity theory → **TKDE**; low-level multi-node parallel cluster systems → **TPDS**; computational social science & crowd behavior → **TCSS**.

---

### `#47` IEEE Transactions on Software Engineering (TSE)
- **Positioning & Sponsoring Society**: Founded by the IEEE Computer Society, **widely recognized as the global #1 top journal in software engineering (CCF-A)**, setting the gold standard for academic prestige and review rigor in SE.
- **Reviewer Taste in One Sentence**: **"Real large-scale software engineering pain points + uncompromising empirical rigor + thorough, candid Threats to Validity + a complete Replication Package."**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **AI4SE & Code LLM Engineering**: Repository-level code generation, automated program repair (APR), unit-test generation, code review, vulnerability detection, and LLM hallucination / data-leakage governance.
  2. **Program Analysis, Testing & Formal Verification**: Static/dynamic taint analysis, symbolic execution, fuzzing, concurrency-bug detection, and specialized testing for complex systems (e.g., autonomous driving / AI frameworks).
  3. **Software Evolution, Maintenance & Empirical SE**: Open-source community governance, technical debt, dependency supply-chain security, developer productivity, and large-scale industrial empirical studies (including developer interviews/surveys).
- **Typical Writing Skeleton & Hard-Currency Evidence**: 15–20 pages (typically dense and thorough); nearly 100% adopt an **`RQ1–RQ5` research-question-driven structure**, with a standalone `Related Work` and mandatory **`Threats to Validity` (4-dimensional analysis: Internal, External, Construct, Conclusion Validity)**; hard currency includes **real large-scale OSS benchmarks (Defects4J, SWE-bench, major real GitHub repositories) + rigorous statistical tests and effect sizes (Cliff's Delta / Wilcoxon) + publicly reproducible scripts and artifacts**.
- **High-Frequency Rejection Red Lines**: (1) Omitting or glossing over `Threats to Validity`; (2) Evaluating code LLMs without addressing training-set data contamination; (3) Validating only on synthetic toy programs without real industrial or large open-source projects.
- **Sibling Routing**: Binary/kernel system security attack & defense → **TDSC**; pure ML algorithm theory → **TNNLS / TPAMI**; cloud microservice operations → **TSC**.

---

### `#48` IEEE Transactions on Emerging Topics in Computing (TETC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's flagship for frontier computing crossovers (active), designed to capture **emerging computing architectures and cross-disciplinary paradigms that are not yet rigidified but will define the next decade**.
- **Reviewer Taste in One Sentence**: Enthusiastically welcomes **"cross-layer hardware–software co-designed emerging computing paradigms"**—such as Computing-in-Memory (CIM), neuromorphic spiking computing, approximate computing, DNA/biocomputing, edge LLM inference architectures, and secure emerging computing.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Non-von Neumann & Novel Hardware Computing Paradigms**: Accuracy–energy–robustness co-design for RRAM/ferroelectric CIM, photonic computing, and stochastic computing.
  2. **Edge / Ubiquitous Emerging Intelligence**: Ultra-low-bit inference on severely resource-constrained IoT devices, event-driven neuromorphic perception, and embodied edge computing.
  3. **Frontier Crossover Computing Systems**: Quantum–classical hybrid computing systems, sustainable/reversible computing, and emerging hardware security primitives.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; the Introduction must clearly articulate the paradigm's "emerging" frontier and cross-layer bottlenecks; hard currency is **cross-layer quantitative evaluation (algorithmic accuracy + architectural cycle-level simulation / energy / area / throughput trade-offs using e.g. NeuroSim, gem5, or FPGA prototypes)**.
- **High-Frequency Rejection Red Lines**: (1) Submitting conventional CPU algorithms or standard deep learning models lacking forward-looking "Emerging Computing" novelty; (2) Discussing only software algorithms or only device physics without end-to-end computing-system-level benefit evaluation.
- **Sibling Routing**: Conventional processor microarchitecture → **TC**; pure AI chip circuit design → **TCASAI / TVLSI**; pure quantum engineering → **TQE**.

---

### `#54` IEEE Transactions on Cloud Computing (TCC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for cloud computing (active), covering public/hybrid clouds, serverless, cloud-native infrastructure, and cloud-edge collaboration.
- **Reviewer Taste in One Sentence**: Anchored on **"elasticity, isolation, cost, and performance guarantees in hyperscale multi-tenant cloud infrastructure"**—reviewers strongly dislike abstract mathematical bin-packing papers wrapped in a "Cloud" shell, favoring **system designs and platform measurements grounded in real cloud provider workload traits (burstiness, heterogeneity, cold starts, spot instances, energy billing)**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Serverless / FaaS & Cloud-Native Container Optimization**: Eliminating function cold starts, fine-grained memory/GPU virtualization sharing, stateful workflow orchestration, and autoscaling.
  2. **Cloud-Edge Collaboration & Cloud LLM Inference Scheduling**: Prefill/Decode disaggregated LLM inference scheduling, cross-node KV-cache management, and multi-region Sky Computing cost–latency placement.
  3. **Multi-Tenant Cloud Security & Verifiable Outsourced Computing**: Cloud encrypted search, cross-tenant side-channel isolation, data integrity auditing, and disaster-recovery migration.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; hard currency comprises **real cloud platform or container prototype evaluation (AWS/Azure/Kubernetes/OpenWhisk/Docker clusters) + authoritative production cloud workload traces (Alibaba Cluster Trace, Azure Functions Trace, Google Borg Trace) + comparisons of P95/P99 tail latency, resource utilization, and monetary cost**.
- **High-Frequency Rejection Red Lines**: (1) Running swarm-intelligence heuristics on dozens of fabricated tasks solely in CloudSim (nearly automatic rejection!); (2) Ignoring real cloud scheduling overhead, cold starts, and multi-tenant interference.
- **Sibling Routing**: HPC / multi-GPU parallel kernels → **TPDS**; API / microservice business-logic orchestration → **TSC**; data center carbon emissions & green power → **TSUSC**.

---

### `#64` IEEE Transactions on Quantum Engineering (TQE)
- **Positioning & Sponsoring Society**: **Gold Open Access (Gold OA) flagship for quantum engineering** jointly founded by the IEEE Quantum Initiative and partner societies (active), positioned to **"bring quantum physics out of the lab and into usable quantum engineering systems."**
- **Reviewer Taste in One Sentence**: Unlike pure theoretical physics journals, TQE relentlessly emphasizes **"Engineering (practical realizability)"**—in the current NISQ era and transition toward fault-tolerant quantum computing (FTQC), how do your quantum circuit compilation, QEC decoding, control/readout hardware, quantum networking protocols, or hybrid quantum algorithms run and demonstrate advantages under **realistic noise, limited connectivity topologies, decoherence times, and cryogenic control overhead**?
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Quantum Compilation, Error Correction & Fault-Tolerant Architecture**: Qubit mapping and gate-depth compression tailored to superconducting/trapped-ion/neutral-atom topologies; real-time low-latency hardware decoders for surface codes and qLDPC codes.
  2. **Quantum Networking, Communication & Sensing Engineering**: Quantum repeater entanglement-distribution protocols, QKD engineering integration, and quantum magnetic/inertial precision sensing systems.
  3. **Practical Quantum Algorithms & Quantum Software Engineering**: Barren-plateau mitigation in variational quantum algorithms (VQA), quantum error mitigation (QEM), and quantum program testing/verification toolchains.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–15 pages; hard currency includes **validation on real quantum cloud hardware (IBM Quantum / IonQ / QuEra, etc.) or simulations driven by real calibrated noise models + circuit depth, two-qubit gate counts (CNOT/CZ Count), fidelity, and resource estimates (logical qubits / T-gate overhead)**.
- **High-Frequency Rejection Red Lines**: (1) Assuming noiseless ideal qubits and all-to-all connectivity without realistic physical noise or hardware overhead analysis; (2) Wrapping a 4-qubit toy quantum layer onto classical ML and claiming "quantum advantage" without theoretical or physical speedup justification.
- **Sibling Routing**: Pure quantum information-theoretic capacity proofs → **TIT**; cryogenic materials & Josephson junction physics → **TAS**; classical high-performance computing → **TPDS**.

---

### `#72` IEEE Transactions on Sustainable Computing (TSUSC)
- **Positioning & Sponsoring Society**: Core flagship for sustainable computing founded by the IEEE Computer Society (active), directly addressing the global AI compute energy crisis and carbon-neutrality mandates.
- **Reviewer Taste in One Sentence**: Elevates **"energy efficiency, carbon footprint (both operational carbon and hardware embodied carbon), thermal management, and e-waste lifecycle"** to first-class citizens equal to or above raw computational performance!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Carbon-Aware Data Centers & Green AI Scheduling**: Dynamic scheduling of LLM training/inference jobs coupled with spatiotemporal grid carbon intensity and wind/solar forecasts, alongside DVFS and liquid cooling / waste-heat recovery co-optimization.
  2. **Low-Carbon Hardware Architectures & Embodied Carbon Optimization**: Lifetime extension and reuse of aging heterogeneous servers, Chiplet manufacturing embodied-carbon modeling, and batteryless intermittent computing for edge/IoT.
  3. **Green Software Engineering & Energy Benchmarks**: Quantifying real joule-level energy and carbon trade-offs across algorithms, programming languages, model compression, and data pipelines.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency requires **real hardware power/temperature measurements (RAPL, NVML, external power meters) + simulations or field tests driven by real grid carbon-intensity databases (Electricity Maps / WattTime) + crisp "Energy/Carbon vs. Performance/Tail-Latency" Pareto frontier plots**.
- **High-Frequency Rejection Red Lines**: (1) Slapping a "Sustainable" title onto ordinary energy-saving scheduling without accurate hardware power/thermal/carbon models or real energy/carbon-intensity data; (2) Ignoring cooling power overhead (PUE) or performance degradation penalties.
- **Sibling Routing**: Green cellular base stations & communication networks → **TGCN**; renewable power grid dispatch → **TSTE**; standard cloud performance scheduling → **TCC**.

---

### `#73` IEEE Transactions on Computers (TC)
- **Positioning & Sponsoring Society**: The IEEE Computer Society's oldest (since 1952) **crown flagship for computer architecture and hardware systems (CCF-A)**, standing alongside ISCA, MICRO, HPCA, and ASPLOS.
- **Reviewer Taste in One Sentence**: Deeply prizes **"hardcore quantitative gains in low-level hardware architecture, microarchitecture, memory systems, computer arithmetic, domain-specific accelerators, and hardware fault tolerance"**—every byte of bandwidth, clock cycle, milliwatt of power, and square millimeter of silicon area must be accounted for with precision!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Processor Microarchitecture & Novel Memory Hierarchies**: Security hardening for out-of-order execution / branch prediction, CXL memory pooling, Processing-in-Memory (PIM/CIM), non-volatile memory, and heterogeneous cache coherence.
  2. **Domain-Specific Accelerators & Computer Arithmetic**: Custom hardware architectures for LLMs, sparse matrices, graph analytics, Fully Homomorphic Encryption (FHE), and Post-Quantum Cryptography (PQC), as well as low-power approximate arithmetic and floating-point/Posit units.
  3. **Hardware Fault Tolerance, Testing & Reliable Architectures**: Soft-error-resilient processor designs, chip aging mitigation, and high-reliability real-time embedded architectures.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; hard currency includes **authoritative cycle-accurate architectural simulators (gem5, GPGPU-Sim, Accel-Sim, DRAMSim3) + RTL hardware synthesis / place-and-route metrics (ASIC technology-node area, frequency, power PPA, or FPGA LUT/DSP/BRAM utilization and TOPS/W efficiency)**.
- **High-Frequency Rejection Red Lines**: (1) Pure software algorithmic rewrites lacking any hardware microarchitectural or circuit-level quantitative analysis; (2) Estimating speedups via high-level analytical formulas alone without RTL synthesis or cycle-accurate simulation; (3) Ignoring on-chip/off-chip memory bandwidth bottlenecks.
- **Sibling Routing**: Low-level VLSI circuits / SRAM physical implementation → **TVLSI**; EDA place-and-route tooling → **TCAD**; new AI circuits flagship → **TCASAI**.

---

### `#103` IEEE Transactions on Privacy (T-Priv) [Recent New Journal]
- **Positioning & Sponsoring Society**: A major **full-stack dedicated privacy flagship newly launched** by the IEEE Computer Society and partner societies (active; squarely targeting the explosion of privacy challenges in the AI and big-data era).
- **Reviewer Taste in One Sentence**: Rather than treating privacy as a sidekick inside security journals, T-Priv demands **full-spectrum depth into the essence of privacy**—spanning rigorous mathematical privacy definitions (differential privacy, information-theoretic privacy, cryptographic privacy), privacy attack/defense auditing for LLMs/federated learning/IoT, and the practical usability and regulatory mapping of Privacy-Enhancing Technologies (PETs).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **LLM & Machine Learning Privacy Attack/Defense**: Training-data extraction and memorization risk auditing, membership/attribute inference attacks and defenses, verifiable machine unlearning, and differentially private LLM fine-tuning (DP-SGD optimization).
  2. **Engineering Breakthroughs in Modern PETs**: Hybrid architectures combining Secure Multi-Party Computation (MPC), Fully Homomorphic Encryption (FHE), and Trusted Execution Environments (TEE), plus high-utility Local Differential Privacy (LDP).
  3. **Interdisciplinary Usable Privacy & Compliance Governance**: Privacy budget visualization, de-identification and re-identification risk for trajectory/medical/biometric data, and automated privacy-by-design verification driven by GDPR/AI Acts.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–15 pages; must contain rigorous **adversary background-knowledge assumptions + formal privacy guarantee proofs (e.g., $(\epsilon, \delta)$-DP bounds, security reductions) or strict empirical privacy auditing (TPR at low FPR such as 0.1%) + clear "Privacy Budget $\epsilon$ vs. Task Utility" trade-off curves and computational overhead**.
- **High-Frequency Rejection Red Lines**: (1) Heuristic data perturbation or anonymization with neither mathematical privacy proofs nor strong empirical reconstruction attacks; (2) Prohibitive privacy overhead (utility collapse or million-fold slowdown) without analyzing usability boundaries.
- **Sibling Routing**: Multimedia forensics & broad cryptographic security → **TIFS**; OS kernel attack/defense & vulnerabilities → **TDSC**; macro socio-technical ethics & policy → **TTS**.

---

### `#109` IEEE Transactions on Multi-Scale Computing Systems (TMSCS) [Discontinued · Historical Archive]
- **Positioning & Status Verification**: Formerly co-sponsored by the IEEE Computer Society and partner societies, published **2015–2018 (Vol. 1–4)**; **officially discontinued and closed to submissions**.
- **Historical Scope & Modern Routing Alternatives**: Originally aimed to bridge cross-scale computing research across nanodevices, multi-core chips, system software, and large-scale distributed systems; manuscripts in this scope should now be routed directly to **`#73` IEEE TC (architecture)**, **`#39` IEEE TPDS (parallel & distributed)**, **`#77` IEEE TVLSI (VLSI)**, or **`#48` IEEE TETC (emerging computing)**.
