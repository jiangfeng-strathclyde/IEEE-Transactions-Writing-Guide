# IEEE Transactions on Intelligent Transportation Systems (TITS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TITS's empirical review DNA below.

---

## 1. TITS Editorial Taste & High-Hit Problem Paradigms

### `#20` IEEE Transactions on Intelligent Transportation Systems (TITS)
- **Positioning & Sponsoring Society**: The oldest and broadest **overall flagship for intelligent transportation systems** sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active (note: listed as "System" in some raw tables, officially "Systems").
- **Reviewer Taste in One Sentence**: Operates at a higher system altitude than a single vehicle, spanning the **full "Human–Vehicle–Road–Cloud–Network–City" intelligent transportation ecosystem**—from macro urban road-network spatiotemporal forecasting, regional signal timing, and ride-hailing/freight multimodal dispatch to rail/aviation/maritime ITS and connected automated traffic interaction.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **City-Scale Spatiotemporal Traffic Forecasting & Causal Anomaly Diagnosis**: Accurate network speed/flow/OD-demand prediction under missing sensors, holidays/incident disruptions, and cross-city zero-shot transfer.
  2. **Large-Scale Mixed Traffic Control & Dispatch Optimization**: Multi-intersection RL signal timing, smoothing control of mixed CAV + human-driven traffic flows, urban air mobility (UAM), and intermodal dispatch.
  3. **All-Weather Traffic Vision & Infrastructure Perception**: Roadside holographic perception, automatic traffic incident detection, V2X digital twins, and traffic safety risk early warning.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; standalone `Related Work` is standard; hard currency consists of **real large-scale urban traffic datasets (e.g., METR-LA, PEMS, NYC Taxi, NGSIM, HighD, or real road-network micro-simulation in SUMO/VISSIM) + multi-dimensional traffic engineering metrics (average delay, queue length, throughput, emissions/energy) + significance ablations and scalability analysis**.
- **High-Frequency Rejection Red Lines**: (1) Running a generic spatiotemporal GNN for a 0.3% nudge on stale PEMS04/08 without any traffic-physics insight (e.g., fundamental diagram, shockwave propagation, network causality); (2) Validating traffic control strategies only on a single intersection or 2 virtual lanes.
- **Sibling Routing**: Single-vehicle autonomous driving perception/planning/control details → **TIV**; vehicular wireless communications → **TVT**; generic spatiotemporal data mining → **TKDE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `learning` (64), `autonomous` (48), `traffic` (46), `control` (45), `detection` (40), `driving` (39), `prediction` (39), `vehicle` (33), `reinforcement` (31), `vehicles` (30), `network` (29), `intelligent` (25), `transportation` (23), `trajectory` (23), `deep` (21)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Forecast-PEFT: Parameter-Efficient Fine-Tuning for Pre-Trained Motion Forecasting Models
  - On the Tradeoff at Autonomous Intersections: Mobility Versus Sustainability
  - Proactive Personalized Car-Following Behavior Generation: A Lateral-Safety-Prior Approach Based on Inverse Reinforcement Learning
  - Electric Vehicle Fleet Routing Using Deep Reinforcement Learning With Graph Convolutional Networks and Attention
  - Balanced Decoding of Constructive Neural Solvers for Vehicle Routing Problems
  - Fast Background Construction and Accurate Filtering Method for Roadside LiDAR
  - Scanning the Issue
  - Adaptive Event-Triggered Formation Control of Autonomous Vehicles
  - Performance Monitoring-Based Fault-Tolerant Control for Vehicular Platoons: Unified Failure Accommodation and Multi-Level Recovery
  - MMGA: A Multi-Scale Multi-Layer Gated Attention Mechanism for Train Number Recognition
  - Table of Contents
  - Maritime Intelligent Transportation Systems in Extreme Weather: A Dual-Enhanced Deep Q-Network Approach for Dynamic Vessel Routing

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TITS

1. **Formalization Fit**: Median equations = **15.0**, Theorem/Lemma prevalence = **13.2%**, Algorithm pseudocode = **37.3%**, Complexity analysis = **53.2%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **10.0 figures** and **5.0 tables**, Ablation = **30.5%**, Open-source code = **35.0%**. Have you prepared the make-or-break evidence required by TITS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TITS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
