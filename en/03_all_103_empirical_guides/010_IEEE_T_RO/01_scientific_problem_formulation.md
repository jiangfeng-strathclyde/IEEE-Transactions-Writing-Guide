# IEEE Transactions on Robotics (T-RO): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with T-RO's empirical review DNA below.

---

## 1. T-RO Editorial Taste & High-Hit Problem Paradigms

### `#10` IEEE Transactions on Robotics (T-RO)
- **Positioning & Sponsoring Society**: The undisputed **#1 global crown journal in robotics** sponsored by the IEEE Robotics and Automation Society (RAS); active, with unmatched rigor in review standards and paper substance across the robotics community.
- **Reviewer Taste in One Sentence**: **"Deep robotics principles (mathematics/geometry/physics/control/planning) + airtight Real-Robot Hardware Experiments!"** At T-RO, pure-simulation papers have near-zero acceptance (save for milestone pure mathematical kinematics or planning theory).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dexterous Manipulation, Embodied Intelligence & Contact Dynamics**: Visuo-tactile dexterous hand manipulation in unstructured environments, compliant force control, deformable-object manipulation, and long-horizon mobile manipulation.
  2. **High-Dynamic Locomotion/Flight & Bio-Inspired/Soft Robots**: Robust whole-body control (WBC / RL+MPC) for quadrupeds/humanoids on complex terrain, agile high-speed drone flight through clutter, continuum mechanics modeling and closed-loop control of soft robots.
  3. **Robust SLAM, Motion Planning & Multi-Robot Coordination**: Tightly coupled factor-graph/neural SLAM in perceptually degraded environments, real-time collision-free optimal planning in high-dimensional configuration spaces, and distributed multi-robot exploration.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–18 page long-form benchmark; must include a **high-quality complete real-robot Supplementary Video**; experimental hard currency is **multi-scenario, multi-trial success-rate statistics on physical robots + real-robot comparisons against top contemporary SOTA baselines + ablations and honest failure-case analyses**, with open-source code and hardware BOMs strongly favored.
- **High-Frequency Rejection Red Lines**: (1) **Only MuJoCo/Isaac Gym/Gazebo simulation with no physical robot hardware validation** (95% direct rejection); (2) Real-robot experiments that show a cherry-picked 1-shot demo video lacking repeatability statistics and strong real-robot baselines; (3) Missing foundational mechanics/geometry/algorithmic novelty—just system integration.
- **Sibling Routing**: Long-duration deployment in mines/forests/polar/deep-sea extreme field environments → **T-FR**; precision mechatronic structures and actuator hardware innovation → **TMECH**; factory production-line automation scheduling → **T-ASE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `control` (28), `learning` (25), `robotic` (22), `robot` (22), `robots` (21), `planning` (19), `motion` (16), `manipulation` (13), `estimation` (12), `navigation` (11), `soft` (11), `multirobot` (11), `environments` (9), `slam` (9), `target` (8)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - A Shared Control Framework for Mobile Robots With Planning-Level Intention Prediction
  - SCOPE: Surround-View Collision Prediction via Panoramic Oriented TTC Estimation
  - Multicopter Reinforcement Learning Control With Safety Guarantees
  - DeFM: Learning Foundation Representations From Depth for Robotics
  - RPT*: Global Planning With Probabilistic Terminals for Target Search in Complex Environments
  - HD-SLAM: Hash-Grid-Assisted Photometric-Geometric-Decoupled Continuous Gaussian Splatting SLAM
  - VLingNav: Embodied Navigation With Adaptive Reasoning and Visual-Assisted Linguistic Memory
  - Scalable Factor Graph-Based Heterogeneous Bayesian DDF for Dynamic Systems
  - QuadricsReg: Large-Scale Point Cloud Registration Using Semantic Quadric Primitives
  - Magnetization-Encoded Soft Millirobots: Parametric Decoupling and On-Demand Drug Delivery in Complex Environments
  - Curvature-Constrained Vector Field for Motion Planning of Nonholonomic Robots
  - Trajectory Prediction via Bayesian Intention Inference Under Unknown Goals and Kinematics

---

## 3. Four Mandatory Pre-Writing Alignment Checks for T-RO

1. **Formalization Fit**: Median equations = **25.0**, Theorem/Lemma prevalence = **27.3%**, Algorithm pseudocode = **53.2%**, Complexity analysis = **65.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **14.0 figures** and **5.0 tables**, Ablation = **29.5%**, Open-source code = **49.1%**. Have you prepared the make-or-break evidence required by T-RO reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **T-RO** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
