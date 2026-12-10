# IEEE Transactions on Intelligent Vehicles (TIV): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TIV's empirical review DNA below.

---

## 1. TIV Editorial Taste & High-Hit Problem Paradigms

### `#2` IEEE Transactions on Intelligent Vehicles (TIV)
- **Positioning & Sponsoring Society**: Dedicated journal for intelligent vehicles and autonomous driving sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active and tightly aligned with the core L3–L5 autonomous driving technology stack.
- **Reviewer Taste in One Sentence**: Anchored on **"ego-vehicle intelligence and driving safety closed loops"**—whether the work tackles multimodal perception (BEV/Occupancy), interaction intent prediction, end-to-end autonomous driving, or extreme-condition chassis control and V2X cooperation, reviewers always ask: **"Under real long-tail hazardous scenarios (Corner Cases) and real-time compute constraints, how does the closed-loop safety performance hold up?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **End-to-End Autonomous Driving & Closed-Loop Planning/Control**: Overcoming compounding errors in open-loop imitation learning by combining world models, safety guardrails (CBF/MPC), and foundation-model reasoning to solve long-tail interactive games.
  2. **On-Board Multi-Sensor Robust Perception & Localization**: LiDAR–radar–camera fusion under extreme rain/fog/snow or sensor failure, 4D occupancy grid prediction, and HD mapping.
  3. **Human–Machine Co-Driving, Platooning & High-Dynamic Chassis Control**: Stability control on low-friction/extreme-adhesion roads, cooperative lane changing in mixed traffic flow, and smooth authority takeover.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency consists of **closed-loop simulation evaluation (CARLA / nuPlan / Waymax—reporting only open-loop L2 errors is strictly unacceptable!) + authoritative public autonomous driving datasets (nuScenes / Waymo / Argoverse) + collision rate / comfort / real-time millisecond inference latency**, with **Real-Vehicle Experiments** providing a massive boost.
- **High-Frequency Rejection Red Lines**: (1) Planning/control papers that only fit open-loop trajectories or run toy 2D point-mass simulations while ignoring vehicle dynamics constraints and interactive closed loops; (2) Generic image object detectors mechanically swapped onto KITTI without autonomous-driving-specific design.
- **Sibling Routing**: Macro road-network traffic flow and traffic signal dispatch → **TITS**; V2X wireless physical-layer communications → **TVT**; EV powertrain/battery/motor hardware → **TTE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `vehicles` (59), `intelligent` (42), `autonomous` (39), `vehicle` (32), `control` (28), `information` (24), `notice` (22), `retraction` (22), `driving` (18), `learning` (18), `detection` (14), `publication` (12), `table` (12), `contents` (12), `electric` (10)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Bounded Fault-Tolerant Formation Control of NMSVs for Capturing Non-Cooperative Target With Cyber and Actuator Failures
  - Enhancing State Estimator for Autonomous Racing: Leveraging Multi-Modal System and Managing Computing Resources
  - To New Beginnings: A Survey of Unified Perception in Autonomous Vehicle Software
  - An Efficient Wide-Range Pseudo-3D Vehicle Detection Using A Single Camera
  - Saliency Guided Siamese Attention Network for Infrared Ship Target Tracking
  - IEEE Transactions on Intelligent Vehicles Publication Information
  - Unreliable Pedestrian Detection and Driver Alerting in Intelligent Vehicles
  - Design of Vehicle Image Stabilization System and Imaging Quality Impact Test for Typical Grasslands
  - Table of Contents
  - The Transactions on Intelligent Vehicles Information
  - RL-$H_{\!\infty }$ Formation Containment for HITL-AUVs With Predefined-Time-Accuracy Observer
  - From Local to Global: A Vectorized HD Map Construction System for Intelligent Vehicles

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TIV

1. **Formalization Fit**: Median equations = **15.0**, Theorem/Lemma prevalence = **16.0%**, Algorithm pseudocode = **32.7%**, Complexity analysis = **58.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **4.0 tables**, Ablation = **32.7%**, Open-source code = **33.3%**. Have you prepared the make-or-break evidence required by TIV reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TIV** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
