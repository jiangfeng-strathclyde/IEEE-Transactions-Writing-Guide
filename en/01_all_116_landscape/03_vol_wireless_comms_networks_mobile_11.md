# Volume 03: Wireless Communications, Network Science, and Mobile Computing (11 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered Entries**: `#8` TWC ★, `#18` TMC ★, `#21` TCOM, `#25` TNSE, `#30` TVT, `#32` TCCN, `#34` TGCN, `#49` TNSM, `#83` TMBMC, `#111` ToN (renamed), `#115` TMLCN (new journal) (**11 journals** in total, among which **TWC and TMC** already have 220-paper full-text empirical deep-dive corpora in this workspace).

---

## I. Cross-Journal DNA Comparison Matrix for the 11 Journals in This Volume

| No. | Abbr. | Society / Status | Core Positioning | Standalone Related Work | Theory / Math Depth | Make-or-Break Currency (Top Priority) | Typical Length & Format |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#8** | **TWC** ★ | ComSoc/SPS / Active | Premier flagship for wireless physical layer and 6G | Very rare (7.8%) | Very high (65% theorems) | Wireless system model + `(P1)` non-convex optimization / convergence & complexity + spectral/energy efficiency curves | Median 14 pp., 50 eqs, 10 figs |
| **#18** | **TMC** ★ | CS/ComSoc / Active | Dual flagship for mobile computing and wireless sensing | Common (64.2%) | Medium-high (41.8% theorems) | **Real mobile hardware prototype measurements (Testbed/CDF)** or online edge optimization + 92% complexity analysis | Median 15 pp., 10 figs, 3 tables |
| **#21** | **TCOM** | ComSoc / Active | Classic flagship for communication theory, coding/decoding, and all-domain comms | Very rare (<15%) | Extremely high (closed-form analytical) | Fundamental communication theory, asymptotic/closed-form performance derivations (outage/BER/ergodic capacity) & optical/satellite comms | 12–15 pp., formula-dense, 2–3 tables |
| **#25** | **TNSE** | ComSoc/CS et al. / Active | Complex network science, propagation, and evolution | Common (~55%) | High (dynamics / graph theory) | Multi-layer/complex network dynamics, propagation thresholds, resilience, and cross-domain network empirics | 11–14 pp., heavy on topology & phase transitions |
| **#30** | **TVT** | VTS / Active | Vehicular networks, high-mobility comms, and transportation electronics | Less common (~30%) | Medium-high | High-speed channels, scheduling & navigation **anchored to mobile carriers / V2X / UAV / rail transit** | 11–14 pp., heavy on high-dynamics sim/measurement |
| **#32** | **TCCN** | ComSoc et al. / Active | Cognitive radio, spectrum intelligence, and adaptive networks | Less common (~35%) | Medium-high | Dynamic spectrum sharing, RF fingerprinting/modulation recognition, RL-driven intelligent spectrum decisions | 12–14 pp., heavy on dynamic adaptation |
| **#34** | **TGCN** | ComSoc et al. / Active | Green communications, energy efficiency, and carbon-aware networks | Less common (~30%) | Medium-high | **Rigorous energy/carbon physical models** + energy harvesting/sleep/joint green compute-comm optimization | 12–14 pp., heavy on EE (bits/J) / carbon emissions |
| **#49** | **TNSM** | ComSoc / Active | Network and service management, SDN/NFV/AIOps | Common (~65%) | Medium (systems-management oriented) | Network slicing, traffic anomaly detection, automated orchestration + real traffic datasets/Mininet/K8s validation | 12–15 pp., heavy on architecture & overhead |
| **#83** | **TMBMC** | ComSoc / Active | Molecular, biological, and multi-scale communications | Less common (~25%) | Very high (biophysics) | Physical equations for molecular diffusion/reaction channels, nano/neural comm capacity, and wet-lab/particle sims | 11–14 pp., heavy on diffusion channels & BER |
| **#111** | **ToN** | ComSoc/CS / Dropped ACM in 2025 | #1 top journal for computer networks and Internet protocols | Common (~70%) | High (theory + real networks) | Congestion control, routing, datacenter/P4 networks + **both rigorous proofs and large-scale real-network/sim evidence** | 14–16 pp., top-tier full-length benchmark |
| **#115** | **TMLCN** | ComSoc et al. / New journal | Flagship for ML in AI-native communications and networking | Common (~65%) | Medium-high | **Deep ML-comms fusion**: wireless foundation models, semantic comms, generalization, and online inference overhead | 12–15 pp., heavy on generalization / latency / ablations |

---

## II. Precision Journal Selection Decision Tree for "Sibling" Journals in This Volume

```
Does your core contribution fall in communications and networking?
 ├─ New 6G wireless PHY architectures (XL-MIMO/RIS/ISAC/fluid antenna/semantic) + non-convex resource opt (P1) ──→ #8 TWC
 ├─ Fundamental comm theory, classic coding/decoding, exact closed-form or asymptotic optical/VLC/sat channel derivations ──→ #21 TCOM
 ├─ Tightly bound to "AI/LLMs/deep learning natively empowering comms & networks" (solves TWC's black-box rejection pain) ──→ #115 TMLCN
 ├─ Tightly bound to "V2X vehicular networks, UAV swarms, high-speed rail/high-mobility channels, or onboard localization/nav" ──→ #30 TVT
 ├─ Tightly bound to "dynamic spectrum sensing, spectrum sharing, intelligent anti-jamming decisions, or RF cognition" ──→ #32 TCCN
 ├─ Tightly bound to "energy models, carbon footprint, SWIPT/WPT, base-station sleep, and green sustainability" ──→ #34 TGCN
 ├─ Tightly bound to "smartphone/IoT/edge hardware prototype tests (Wi-Fi/mmWave sensing) or online mobile edge scheduling" ──→ #18 TMC
 ├─ Tightly bound to "Internet protocol stack, congestion control, routing, datacenter networks, programmable switches" ──→ #111 ToN
 ├─ Tightly bound to "SDN/NFV slicing, network traffic monitoring, intrusion/anomaly detection, and AIOps automation" ──→ #49 TNSM
 ├─ Tightly bound to "complex network propagation dynamics, evolutionary games, multi-layer coupled network resilience" ──→ #25 TNSE
 └─ Tightly bound to "molecular diffusion comms, nano-bio comms, neural signal channel modeling" ──→ #83 TMBMC
```

---

## III. In-Depth Panoramic Profiles of All 11 Journals in Volume 03

### `#8` IEEE Transactions on Wireless Communications (TWC) ★ 220-Paper Deep Corpus Available
- **Positioning & Workspace Direct Link**: The absolute #1 flagship in wireless communications co-sponsored by IEEE ComSoc and SPS. This workspace has completed a 220-paper full-text empirical study and 5 handbooks; see directly: ``04_IEEE_TWC/00_overview_and_corpus_stats.md``.
- **One-Sentence Reviewer Taste**: The bellwether for the wireless physical layer and emerging 6G enabling technologies; reviewers demand **a rigorous wireless channel/system model + a tightly coupled non-convex problem `(P1)` formulation + structured solvers (AO/SCA/BCD/MM/manifold optimization) with convergence/complexity proofs + highly convincing 6G system-level curves**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **New 6G PHY Hardware & Electromagnetic Fields**: Near-field ultra-massive MIMO, reconfigurable intelligent surfaces (RIS/BD-RIS/STAR-RIS), movable/fluid antennas, full-duplex, and non-terrestrial integrated networks (NTN).
  2. **Integrated Sensing, Communication, and Computing (ISAC / AirComp)**: Breaking Pareto trade-offs between communication rate and sensing CRB, or over-the-air aggregation error.
  3. **Non-Ideal Practical Constraint Modeling**: Imperfect CSI, hardware impairments, phase noise, low-bit quantization, and low-overhead beam training.
- **Typical Writing Skeleton & Hard Evidence Currency**: Empirical medians of **14.0 pages, 49.5 equations, 10 figures, and only 2 tables**; only **7.8%** include a standalone Related Work section (92% merge it into the Introduction); **65.0%** contain theorems/lemmas, **71.8%** contain algorithm pseudocode, **83.6%** include `Big-O` complexity, and references from the past 3 years reach **50.0%**.
- **Frequent Rejection Red Lines**: ① Taking a classic far-field ideal assumption, swapping in a trivial constraint, and running off-the-shelf CVX again; ② Failing to analyze convergence and computational complexity; ③ Pure black-box neural networks lacking PHY communication insights (submit to TMLCN instead).
- **Sibling Routing**: For communication coding / optical comms / closed-form analytical performance, go to **TCOM**; for pure AI-empowered communications, go to **TMLCN**; for vehicular / high-speed rail mobility scenarios, go to **TVT**.

---

### `#18` IEEE Transactions on Mobile Computing (TMC) ★ 220-Paper Deep Corpus Available
- **Positioning & Workspace Direct Link**: Joint flagship of IEEE CS and ComSoc, and the absolute #1 journal in mobile systems and ubiquitous computing (CCF-A). This workspace has completed a 220-paper full-text empirical study and 5 handbooks; see directly: ``05_IEEE_TMC/00_overview_and_corpus_stats.md``.
- **One-Sentence Reviewer Taste**: **A dual-track champion uniting the "real mobile hardware systems camp (inheriting MobiCom/MobiSys)" and the "mobile edge theoretical scheduling camp (inheriting INFOCOM)"**—whichever track you take, reviewers intensely scrutinize **on-device latency, power consumption, bandwidth overhead, and scalable complexity**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Device-Free / Active Wireless Sensing & Mobile Localization**: Respiration monitoring, gesture recognition, indoor localization, and anti-interference testbed prototypes built on commodity Wi-Fi, mmWave, acoustic, UWB, or RFID.
  2. **Mobile Edge Computing (MEC), Federated Learning, and Device-Cloud LLM Collaboration**: Designing online Lyapunov/competitive-ratio optimization algorithms with performance bounds under terminal heterogeneity, mobility handovers, and energy limits.
  3. **Mobile Security, Privacy, and Crowdsensing**: Anti-PHY-eavesdropping, trajectory privacy preservation, and low-power on-device inference acceleration.
- **Typical Writing Skeleton & Hard Evidence Currency**: Empirical medians of **15.0 pages, 10 figures, 3 tables**; **64.2%** include a standalone Related Work, **78.2%** include pseudocode, **91.8%** include complexity analysis (highest among the ten flagship journals!), and **41.8%** contain theorems; hard currency is **real hardware Testbed measurement (55.9%, e.g., smartphone/Jetson/USRP measured CDF curves, power draw, and end-to-end latency breakdown)** or rigorous online competitive-ratio/regret bounds.
- **Frequent Rejection Red Lines**: ① Wireless sensing papers relying solely on MATLAB simulation with no commodity hardware measurements; ② Edge scheduling papers lacking both theoretical approximation/convergence bounds and real trace/device deployment evaluations; ③ Missing system-level overhead analysis.
- **Sibling Routing**: For pure PHY beamforming, go to **TWC**; for backbone/datacenter routing protocols, go to **ToN**; for high-dynamics vehicular communications, go to **TVT**.

---

### `#21` IEEE Transactions on Communications (TCOM)
- **Positioning & Sponsoring Society**: The oldest (founded in 1953) and highly prestigious all-domain communication flagship of the IEEE Communications Society, active, renowned for **mathematical analytical rigor and exacting peer review**.
- **One-Sentence Reviewer Taste**: Compared with TWC's focus on 6G concepts and alternating optimization, TCOM deeply prizes **"fundamental communication theory, exact or asymptotic closed-form analytical derivations (Closed-Form / Asymptotic Analysis), modern error-correcting coding/decoding, and hardcore theoretical breakthroughs in generalized communications (optical fiber, free-space optical FSO, visible light VLC, underwater, satellite, and molecular)"**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Exact Performance Bounds & Stochastic Geometry / Statistical Channel Analysis**: Deriving closed-form/asymptotic expressions for outage probability, average BER, diversity gain order, and ergodic capacity under complex fading channels, satellite/optical links, and large-scale random networks.
  2. **Advanced Modulation, Waveforms, and Channel Coding/Decoding**: High-Doppler waveforms (OTFS/AFDM), non-orthogonal multiple access, finite-blocklength short-packet transmission (URLLC), low-complexity Polar/LDPC decoding, and joint source-channel coding (JSCC).
  3. **Non-RF & Extreme-Channel Communications**: Nonlinearity compensation in high-speed optical comms, atmospheric turbulence FSO, underwater acoustic comms, and deep-space comms.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–15 pages; rarely features a standalone Related Work (usually merged into Introduction); extremely dense equations and mathematical derivations; core hard currency is **airtight agreement between Analytical curves and Monte Carlo Simulated curves across low and high SNR regimes**, plus physical insights revealed by high-SNR asymptotic slopes (e.g., diversity order / array gain).
- **Frequent Rejection Red Lines**: ① Piling up complicated multi-fold integral formulas without delivering asymptotic physical insights ("Formula dumping without insights"); ② Mismatch between theoretical and simulated curves, or wrapping a simple standard problem in an off-the-shelf optimizer; ③ Novelty limited to parameter substitution rather than communication-mechanism breakthroughs.
- **Sibling Routing**: For 6G wireless resource/beamforming alternating optimization, go to **TWC**; for pure Shannon capacity and pure mathematical proofs, go to **TIT**; for pure wireless ML architectures, go to **TMLCN**.

---

### `#25` IEEE Transactions on Network Science and Engineering (TNSE)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE ComSoc, CS, SPS, and other societies; core interdisciplinary flagship in network science, active, with steadily rising impact in recent years.
- **One-Sentence Reviewer Taste**: Focuses on **"universal network-science laws and engineering control spanning communication, social, biological, transportation, power, and financial networks"**—reviewers value generalizable modeling of network topology, propagation dynamics, evolutionary games, cascading failures, and large-scale graph inference.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Network Propagation & Intervention Control**: Deriving propagation thresholds and optimal immunization/steering control for information, rumors, or epidemics on higher-order networks (hypergraphs, multi-layer coupled networks, temporal networks).
  2. **Network Resilience, Games, and Collective Coordination**: Modeling cascading failures in critical infrastructure, cyber attack-defense games, decentralized consensus, and phase transitions in complex systems.
  3. **Large-Scale Network Representation Learning & Community Mining**: Heterogeneous/dynamic graph structure inference, link prediction, and interpretable network anomaly detection.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages; commonly includes `Related Work` or `Preliminaries`; theoretical dynamics papers emphasize ODE/mean-field/Markov threshold theorems and phase-transition diagrams; graph-data papers emphasize cross-domain validation on real-world networks (social/citation/biological/transportation) and ablations.
- **Frequent Rejection Red Lines**: ① Writing an ordinary GNN for a single narrow application without extracting "network-science-level" structural laws or generalizable models; ② Dynamics derivations ignoring higher-order/heterogeneous structures and merely repeating classic SIS/SIR conclusions.
- **Sibling Routing**: For strong signal-processing graph spectral operators (GSP), go to **TSIPN**; for strong social-psychology and public-opinion perspectives, go to **TCSS**; for strong control-theoretic Lyapunov proofs, go to **TCNS**.

---

### `#30` IEEE Transactions on Vehicular Technology (TVT)
- **Positioning & Sponsoring Society**: #1 flagship of the IEEE Vehicular Technology Society (VTS), active, high publication volume and fast review turnaround, spanning three pillars: **wireless mobile communications, vehicular networks / intelligent connected vehicle electronics, and rail/aviation mobile carriers**.
- **One-Sentence Reviewer Taste**: Although it accepts broad wireless communications, its core identity is **"mobile carriers and high-dynamics environments (High Mobility / Vehicular / UAV / Railway / Maritime)"**! Reviewers strongly value practicality and robustness under **high-speed Doppler, rapid topology changes, strict latency, and limited onboard compute**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Vehicular Networks (V2X) & Air-Ground Cooperative Communications**: URLLC vehicle-to-infrastructure comms, joint UAV relay trajectory and comms optimization, and high-Doppler channel estimation for high-speed rail / LEO satellites (OTFS / radar-aided beam tracking).
  2. **Sensing, Localization, and Cooperative Control for Connected Carriers**: Onboard mmWave/LiDAR cooperative perception, multi-vehicle platooning control, and vehicular edge offloading and compute routing.
  3. **Vehicular Power Electronics & Powertrain Management** (traditional VTS pillar): Wireless EV charging, onboard energy scheduling, and vehicle-to-grid (V2G) interaction.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages (plus short Correspondence papers); ~30% include a standalone Related Work, with comms papers styled like a streamlined TWC; experiments strongly emphasize **realistic mobility-dynamics parameters** (vehicle velocity, Doppler shift, road-topology SUMO simulation, 3GPP V2X channel models) alongside computational complexity and real-time evaluation.
- **Frequent Rejection Red Lines**: ① Slapping "in Vehicular Networks" onto a generic static-scene algorithm without modeling mobility, velocity, Doppler, or vehicle-dynamics constraints; ② Overly incremental tweaks.
- **Sibling Routing**: For pure advanced 6G theoretical optimization, go to **TWC**; for closed-loop autonomous driving planning/control, go to **TIV**; for macro road-network traffic scheduling, go to **TITS**; for EV electric drive and battery hardware, go to **TTE**.

---

### `#32` IEEE Transactions on Cognitive Communications and Networking (TCCN)
- **Positioning & Sponsoring Societies**: Authoritative flagship on cognitive communications and intelligent spectrum networks founded by IEEE ComSoc and partner societies, active, recently a premier venue for **intelligent wireless sensing and spectrum decision-making**.
- **One-Sentence Reviewer Taste**: Its core soul is the **"cognitive cycle (Sense → Learn/Reason → Adapt)"**! A communication system cannot be statically preconfigured; it must perceive dynamic electromagnetic/spectrum/interference environments and autonomously decide and adapt via ML, RL, or game-theoretic inference.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dynamic Spectrum Sharing & Electromagnetic Spectrum Cognition**: Satellite-terrestrial spectrum coexistence, unlicensed band access, radio environment / spectrum cartography, automatic modulation classification (AMC), and RF fingerprinting identification (RFFI).
  2. **Anti-Jamming & Cognitive Secure Communications**: Multi-agent reinforcement learning (MARL) anti-jamming frequency hopping and power games against intelligent/reactive jammers.
  3. **Cognitive Semantic & Intent-Driven 6G Networks**: Task-aware context-adaptive semantic coding, cognitive radio resource allocation, and zero-touch self-organizing networks.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; closely couples mathematical comms models with RL/ML algorithms; experimental hard currency includes **fast convergence and adaptation curves in dynamic non-stationary environments (recovery speed after abrupt shifts), spectrum-sensing ROC/false-alarm rates, and—hugely rewarded for AMC/RFFI—validation on real USRP/SDR-captured RF datasets (e.g., RadioML / real-world I/Q captures)**.
- **Frequent Rejection Red Lines**: ① Conventional static-channel convex optimization with zero "cognition/sensing/environmental adaptation" closed loop (belongs in TWC); ② Naively applying off-the-shelf DQN/PPO to a discrete toy environment without mechanism design addressing continuous/constrained/partially observable wireless challenges.
- **Sibling Routing**: For general wireless AI / foundation models, go to **TMLCN**; for pure traditional PHY optimization, go to **TWC**; for network operations and slicing, go to **TNSM**.

---

### `#34` IEEE Transactions on Green Communications and Networking (TGCN)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for green sustainable communications and networking, active, aligned with global carbon neutrality and 6G zero-power IoT.
- **One-Sentence Reviewer Taste**: **"Green / energy-efficiency / carbon-awareness cannot be an empty slogan!"** Reviewers strictly audit whether your **physical energy model is realistic and complete** (it must include static circuit power, nonlinear PA efficiency, compute/cooling/backhaul energy, or grid carbon intensity—never just transmit power $P_t$!).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Zero-Power & Energy-Harvesting Communications**: Backscatter communications, simultaneous wireless information and power transfer (SWIPT/WPT), nonlinear RF energy-harvesting circuit modeling, and battery-free IoT scheduling.
  2. **Green 6G & Carbon-Aware Compute-Network Co-Optimization**: Deep BS sleep strategies, renewable-powered (solar/wind microgrid) base stations, and carbon-footprint minimization for green-electricity-following edge computing / federated learning.
  3. **Multi-Dimensional EE–SE–Latency Pareto Optimization**: Ultra-large-scale antenna selection, energy-saving near-field beamforming, and green datacenter optical interconnects.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; core hard currency includes **rigorous multi-component power/carbon equations**, fractional programming (Dinkelbach / Quadratic Transform) EE derivations, and **energy efficiency (bits/Joule), total carbon emissions (kg CO₂), and QoS trade-off curves**; incorporating real grid carbon-intensity or PV generation traces is a major plus.
- **Frequent Rejection Red Lines**: ① Merely replacing "maximize rate" with "rate divided by transmit power" while ignoring real hardware static/computing power; ② Slapping on a "Green" label with no physical energy/carbon mechanism.
- **Sibling Routing**: For datacenter server/chip-level green computing, go to **TSUSC**; for general 6G wireless optimization, go to **TWC**; for pure power-grid renewable microgrids, go to **TSTE / TSG**.

---

### `#49` IEEE Transactions on Network and Service Management (TNSM)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for network and service management, active, bridging communications networking engineering, software-defined networking (SDN/NFV), and enterprise/carrier operations.
- **One-Sentence Reviewer Taste**: Views problems from the **"Network Operator & Service Orchestrator"** perspective—how to enable ultra-large-scale heterogeneous networks (5G/6G core, cloud-network convergence, IoT) to achieve **low-cost automated configuration, SLA assurance, accurate fault root-cause localization, and anomalous traffic defense**?
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Network Slicing, VNF/SFC Orchestration, and Intent-Based Networking (IBN)**: Multi-tenant end-to-end slice resource isolation, dynamic service function chain placement, and LLM-assisted network intent translation.
  2. **AIOps & Network Traffic Analytics**: Encrypted traffic classification, zero-day intrusion/DDoS detection, in-band network telemetry (INT) overhead compression, and root-cause analysis.
  3. **Programmable Networks & Resilient Self-Healing Management**: P4/SDN data-plane state management, multi-domain coordinated routing policies, and sub-second self-healing.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–15 pages; commonly features a standalone `Related Work`; experimental hard currency is **real network traffic and operations datasets (e.g., CAIDA, CIC-IDS, UNSW-NB15, real operator topologies from Topology Zoo) + prototype simulation/container testbeds (Mininet, Kubernetes, OpenAirInterface, P4 bmv2) + control-plane overhead / inference latency and scalability evaluation**.
- **Frequent Rejection Red Lines**: ① Evaluating traffic anomaly detection accuracy only on obsolete KDD99/NSL-KDD (almost guaranteed rejection!); ② Pure PHY waveforms or pure theoretical graph theory lacking a "network management / orchestration / monitoring" perspective; ③ Failing to evaluate the extra network overhead introduced by the monitoring/orchestration algorithm itself.
- **Sibling Routing**: For underlying Internet protocol design and deep systems proofs, go to **ToN**; for cloud microservice/API service orchestration, go to **TSC**; for system vulnerabilities and low-level security, go to **TDSC**.

---

### `#83` IEEE Transactions on Molecular, Biological, and Multi-Scale Communications (TMBMC)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for frontier interdisciplinary molecular, biological, and multi-scale communications, active, the dedicated venue for **the Internet of Bio-Nano Things (IoBNT) and biophysical information transmission**.
- **One-Sentence Reviewer Taste**: Reconstructs Shannon's classical communication framework within **micro/nano physicochemical and living biological environments**—channels are no longer electromagnetic fading, but **Brownian diffusion, fluid advection, chemical reaction kinetics, ligand-receptor binding noise, neural synaptic transmission, and multi-scale biological coupling**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Modeling & Information-Theoretic Analysis of Molecular Channels**: Channel impulse response (CIR) and capacity bounds considering inter-symbol interference (ISI), finite molecule budgets, enzymatic degradation, 3D vascular flow, and reaction-diffusion boundary conditions.
  2. **Biocompatible Modulation, Detection, and Nanonetwork Protocols**: Concentration/type/release-time modulation, cooperative targeted drug delivery by nanomachines, and in-vivo biosensor anomaly detection (lesion localization).
  3. **Neural Communications & Multi-Scale Cross-Interface Bridging**: Synaptic/axonal spike transmission modeling and bio-cyber interfaces converting biomolecular signals into electronic/EM macro-scale signals.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages; derivation-heavy (reaction-diffusion PDEs, stochastic processes, Poisson/binomial counting statistics); experimental hard currency is **particle-based stochastic simulation (e.g., Smoldyn/AcCoRD) validating analytical derivations**, while including **real macro/microfluidic wet-lab platforms (e.g., acid-base, magnetic nanoparticles, or fluorescent fluidic pipe testbeds)** confers an overwhelming advantage.
- **Frequent Rejection Red Lines**: ① Directly imposing conventional RF additive white Gaussian noise (AWGN) on molecular channels while ignoring Poisson counting noise and heavy-tailed ISI physics; ② Bio/chemical parameters violating physical orders of magnitude (e.g., unrealistic diffusion coefficients or reaction rates).
- **Sibling Routing**: For pure nano-biosensing hardware chips, go to **TNB**; for pure conventional EM/optical communications, go to **TCOM**; for pure bioinformatics/genomic algorithms, go to **TCBB**.

---

### `#111` IEEE Transactions on Networking (ToN)
- **Positioning & Sponsoring Societies**: Sponsored by IEEE ComSoc and CS (**officially transitioned from *IEEE/ACM ToN* to *IEEE ToN* starting in 2025**, remaining the world's #1 top journal in computer networks, CCF-A), directly hosting journal extensions and original full-length papers stemming from SIGCOMM, NSDI, MobiCom, and INFOCOM.
- **One-Sentence Reviewer Taste**: The "TPAMI" of computer networking—**demands both hardcore system design tackling real pain points in the Internet / datacenters / wireless core protocols, and top-tier mathematical theory (convergence, fairness, queueing/competitive-ratio/optimality proofs) OR large-scale real-network/hardware testbed validation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Transport Layer, Routing, and Datacenter Networks**: Lossless RDMA/RoCE congestion control for AI LLM training clusters, collective communication topology scheduling, BGP security, and WAN traffic engineering (TE).
  2. **Programmable Data Planes & In-Network Computing**: Line-rate high-precision network telemetry (Sketch), load balancing, and distributed acceleration on P4/SmartNICs.
  3. **Network Algorithm Theory & Queueing Optimization**: Online resource allocation, cache replacement competitive ratios, network games, and strict performance bounds for multi-hop wireless scheduling.
- **Typical Writing Skeleton & Hard Evidence Currency**: 14–16 pages; commonly features a standalone `Related Work`; conference extensions must clearly demonstrate ≥30% substantial new contributions (e.g., rigorous theorem proofs, brand-new real hardware testbeds, or cross-scenario extensions); hard currency includes **real clusters / programmable switches (Tofino) / large-scale packet-level ns-3 simulations + realistic traffic distributions (WebSearch/Hadoop/AI AllReduce) + tail latency (P99/P99.9) and throughput comparisons + complete theoretical proofs**.
- **Frequent Rejection Red Lines**: ① Relying only on simplified flow-level toy scripts without packet-level protocol stack interactions and tail-latency analysis; ② Theoretical assumptions detached from modern network protocol mechanics; ③ Thin conference-to-journal delta.
- **Sibling Routing**: For mobile terminal hardware sensing and edge devices, go to **TMC**; for carrier slice monitoring and O&M management, go to **TNSM**; for wireless PHY waveforms, go to **TWC**.

---

### `#115` IEEE Transactions on Machine Learning in Communications and Networking (TMLCN) [New Journal]
- **Positioning & Sponsoring Societies**: A flagship journal dedicated to **AI/ML in communications and networking**, co-launched in recent years by IEEE ComSoc together with SPS, CIS, ITS, and other major societies, active (high early-mover advantage and high academic rigor).
- **One-Sentence Reviewer Taste**: Specifically resolves the long-standing dilemma where "applying deep learning to communications gets rejected at TWC/TCOM for lacking analytical proofs, and rejected at TPAMI/TNNLS for overly narrow communication scenarios"! Yet it is never a "dumping ground for shallow models"—TMLCN reviewers rigorously ask: **"Why must this problem use ML (instead of conventional optimization)? How does your ML model hold up under channel distribution shift, unseen topologies, sample scarcity, online inference latency, and interpretability?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Domain-Native Architectures & Foundation Models (Wireless Foundation Models / LLM for Telecom)**: PHY/network-layer foundation models capable of zero-shot/few-shot generalization across frequency bands, antenna counts, user counts, and scenarios.
  2. **Physics-Informed & Model-Driven ML**: Integrating EM/channel physical constraints, GNN permutation equivariance, deep unfolding, and constraint-preserving feasibility projections (guaranteeing strict power/QoS constraint satisfaction).
  3. **Distributed / Semantic Learning Under Communication Constraints**: Communication-efficient wireless federated learning, end-to-end semantic communications (JSCC), low-complexity quantization/pruning deployment, and trustworthy/adversarially robust wireless AI.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–15 pages; universally includes a standalone `Related Work`; experimental hard currency includes **head-to-head benchmarks against the strongest traditional model-driven optimization baselines (e.g., WMMSE/SCA) + out-of-distribution (OOD) generalization tests (changing antenna counts / user counts / channel models without retraining!) + training sample cost, millisecond-level online inference latency, ablation studies, and open-source code**.
- **Frequent Rejection Red Lines**: ① Slapping a generic MLP/CNN/Transformer onto a small static channel scenario with neither domain-specific inductive bias nor OOD generalization tests; ② Claiming "efficiency" when inference latency is slower than conventional optimization; ③ Omitting comparisons against strong classical analytical/optimization baselines.
- **Sibling Routing**: For pure traditional non-convex optimization and closed-form analysis, go to **TWC / TCOM**; for spectrum cognition and dynamic access, go to **TCCN**; for pure general ML theory, go to **TNNLS**.
