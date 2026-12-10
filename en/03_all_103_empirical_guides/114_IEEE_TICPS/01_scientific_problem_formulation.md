# IEEE Transactions on Industrial Cyber-Physical Systems (TICPS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TICPS's empirical review DNA below.

---

## 1. TICPS Editorial Taste & High-Hit Problem Paradigms

### `#114` IEEE Transactions on Industrial Cyber-Physical Systems (TICPS) [Recent New Journal]
- **Positioning & Sponsoring Society**: Landmark **dedicated new flagship for Industrial Cyber-Physical Systems (ICPS)** launched by the IEEE Industrial Electronics Society (IES); active (directly aligned with Industry 4.0/5.0 and industrial digital twins).
- **Reviewer Taste in One Sentence**: Focuses on the **"deep bidirectional closed-loop coupling between industrial physical processes (control/equipment/manufacturing/energy) and cyber space (computing/communications/AI/security)"**—neither a standalone industrial algorithm nor a standalone communication protocol suffices; you must prove **mutual interaction and co-optimization between the cyber layer and the physical layer**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Industrial Digital Twins & Cyber-Physical Closed-Loop Regulation**: High-fidelity physics–data-fused digital twin construction, real-time state synchronization, and predictive closed-loop process optimization.
  2. **ICPS Cyber-Physical Security & Resilience**: Stealthy False Data Injection (FDI) and replay-attack detection, physical watermarking, and resilient recovery control for industrial control networks (SCADA / PLC / Time-Sensitive Networking TSN).
  3. **Industrial Edge–Cloud Collaboration, TSN & Autonomous Manufacturing Cells**: Co-design of deterministic low-latency industrial networks and control, industrial foundation models, and multi-agent flexible manufacturing coordination.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency is a **clear "cyber-layer–physical-layer" coupling architecture and mathematical model + Hardware-in-the-Loop (HIL) / industrial testbed (e.g., PLC / industrial fieldbus / microgrid or production-line bench) closed-loop experimental validation**.
- **High-Frequency Rejection Red Lines**: (1) Pure low-level physical control or pure software data mining with no visible "cyber-physical bidirectional coupling mechanism"; (2) Lacking validation against real industrial protocols, real-time constraints, or physical testbeds.
- **Sibling Routing**: Broad industrial big data and IIoT applications → **TII**; traditional industrial power electronics hardware → **TIE**; production-line scheduling efficiency science → **T-ASE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `cyber-physical` (84), `control` (50), `industrial` (39), `attacks` (33), `detection` (26), `distributed` (24), `learning` (22), `power` (21), `optimization` (16), `attack` (16), `digital` (16), `event-triggered` (15), `reinforcement` (14), `energy` (14), `microgrids` (13)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Embodied Intelligence for Power Systems Inspection and Maintenance: A Safety-Governed Closed-Loop Perspective
  - Reinforcement Learning-Based Dynamic Threshold Estimation for Cyber-Resilient Secondary Control of AC Microgrids Under False Data Injection Attacks
  - Differentiable Min–Max MHE-MPC for Uncertain Industrial Cyber-Physical Systems
  - A Preference-Aware Data Augmentation and DNN Optimization Framework for Multi-Stage DoS Detection in Power SCADA Systems
  - Funnel-Based Surrounding Control for Underactuated USVs With Performance and Safety Constraints
  - Secure State Estimation for AUVs via T-N-L Observer With an Improved Adaptive Approach and Zonotopic Analysis
  - Resilient Monotonic Tracking Control for Nonlinear MIMO Cyber-Physical Systems With Application to Four-Tank Processes
  - Wavelet Coherence-Based Anomaly Detection and Isolation in Industrial Control Systems
  - Resilient Asynchronous Event-Triggered Impulsive Control for Networked Markov Jump Systems Under Hybrid Cyber-Attacks
  - Resilient Time-Varying Containment Formation Control Over Cooperative-Competitive Networks Under Denial-of-Service Attacks
  - Event-Triggered Consensus of Multi-Agent Systems via Observation and Truncated Prediction
  - Distributed Adaptive Observer-Based Security Control of Power Buffers in DC Microgrids Under Hybrid Attacks

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TICPS

1. **Formalization Fit**: Median equations = **18.5**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **100.0%**, Complexity analysis = **50.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **14.5 figures** and **3.5 tables**, Ablation = **0.0%**, Open-source code = **0.0%**. Have you prepared the make-or-break evidence required by TICPS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TICPS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
