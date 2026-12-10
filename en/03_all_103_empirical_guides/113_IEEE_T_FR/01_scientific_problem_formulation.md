# IEEE Transactions on Field Robotics (T-FR): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with T-FR's empirical review DNA below.

---

## 1. T-FR Editorial Taste & High-Hit Problem Paradigms

### `#113` IEEE Transactions on Field Robotics (T-FR) [Recent New Journal]
- **Positioning & Sponsoring Society**: Dedicated **flagship new journal for field and extreme-environment robotics**, launched by upgrading the legendary open-access journal *Field Robotics* into IEEE RAS; active (rapidly established top-tier reputation in 2024–2025).
- **Reviewer Taste in One Sentence**: **"Step out of the air-conditioned lab! Confront dust, mud, darkness, GPS denial, high radiation, deep seas, mines, forests, and extraterrestrial environments in real long-term autonomous operation!"** T-FR strongly rejects 5-minute demos on flat lab floors and champions hardcore system- and algorithm-level work proven against harsh real-world field conditions.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Autonomous Navigation & SLAM in Extreme Unstructured Environments**: Underground mines/caves (DARPA SubT style), dense fog/smoke/rain/snow, dense forests, turbid underwater acoustic-optical fusion, and long-range robust mapping/localization for lunar/Martian rovers.
  2. **Field Physical Interaction & Multi-Robot Swarm Operations**: Precision agricultural/forestry harvesting or spraying robots, wilderness search-and-rescue and disaster response, deep-sea/extreme-wind-farm inspection system integration and self-recovery.
  3. **Long-Term Field Deployment Experience & Open Field Benchmarks**: Systematic analysis of hardware wear, sensor degradation, energy bottlenecks, and authentic Lessons Learned from extended field campaigns.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–22 pages (thorough engineering and field logs encouraged); hard currency is **real outdoor/extreme-field long-distance/long-duration field-trial data + detailed hardware platform architecture and quantitative environmental challenge characterization + candid failure-case postmortems + real field videos and open-source datasets**.
- **High-Frequency Rejection Red Lines**: (1) **Testing only in simulation or flat indoor lab environments** (100% mismatch with T-FR's core identity—direct rejection); (2) Lacking quantitative robustness statistics under authentic field disturbances (drastic lighting shifts, foliage occlusion, wheel slip, communication dropouts).
- **Sibling Routing**: High-precision lab general robotics theory → **T-RO**; structured factory production-line automation → **T-ASE**; urban road autonomous driving → **TIV**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `autonomous` (30), `field` (16), `planning` (15), `robotic` (13), `environments` (12), `robotics` (11), `navigation` (10), `localization` (10), `control` (8), `monitoring` (8), `inspection` (8), `learning` (8), `robot` (7), `vehicles` (7), `swarm` (6)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Digging for Data: Experiments in Rock Pile Characterization Using Only Proprioceptive Sensing in Excavation
  - Passivity-Based Tracking Control of a Planetary Rover With Robotic Arm
  - Swarm of Autonomous AAVs for Air Quality Estimation After an Industrial Fire
  - Dual-Modal Motion Planning and Control for Robotic Orchard Pruning Under Uncertainties
  - On the Characterization and Limits of 4-D Radar for Aided Inertial Navigation
  - Optimizing Indoor Farm Monitoring: Drone-Based Efficient Data Acquisition and 3-D Multiview Fusion for Instance-Level Strawberry Monitoring
  - WildOS: Open-Vocabulary Object Search in the Wild
  - MASH: MAstering Safe and High-Speed Quadruped Navigation With Adaptive Gait Transitions
  - An End-to-End Software Architecture Integrating Natural Language Mission Planning and Behavior Trees for Precision Agriculture
  - OmniPlanner: Universal Exploration and Inspection Path Planning Across Robot Morphologies
  - SKiD-SLAM: Resource-Aware Distributed Multirobot LiDAR SLAM for Planetary Missions With Field Deployments at Analog Sites
  - Open-Set 3-D Scene Graphs for Field Robotics: An Outdoor Case Study

---

## 3. Four Mandatory Pre-Writing Alignment Checks for T-FR

1. **Formalization Fit**: Median equations = **13.0**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **42.4%**, Complexity analysis = **60.6%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **3.0 figures** and **5.0 tables**, Ablation = **42.4%**, Open-source code = **57.6%**. Have you prepared the make-or-break evidence required by T-FR reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **T-FR** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
