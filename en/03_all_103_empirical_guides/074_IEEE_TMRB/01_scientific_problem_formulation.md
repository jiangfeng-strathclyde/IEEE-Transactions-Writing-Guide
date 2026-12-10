# IEEE Transactions on Medical Robotics and Bionics (TMRB): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TMRB's empirical review DNA below.

---

## 1. TMRB Editorial Taste & High-Hit Problem Paradigms

### `#74` IEEE Transactions on Medical Robotics and Bionics (TMRB)
- **Positioning & Sponsoring Society**: Dedicated flagship for **medical robotics and bionic devices** co-sponsored by IEEE RAS, EMBS, and allied societies; active, squarely serving surgical robots, interventional catheters, and bionic prosthetics.
- **Reviewer Taste in One Sentence**: The make-or-break line is **"authentic clinical need + medical-grade safety/precision + phantom / ex-vivo / animal validation"**—slapping a "surgical" label onto an industrial robotic arm will never pass.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Minimally Invasive / Endoscopic / Vascular Interventional & Continuum Surgical Robots**: Modeling and precision navigation of concentric-tube or magnetically steered catheters, sensorless contact-force estimation, real-time tissue deformation tracking, and autonomous suturing/needle insertion.
  2. **Bionic Prosthetics, Exoskeletons & Micro/Nano Medical Devices**: EMG/neural-interface-driven dexterous bionic hands, lightweight compliant rehabilitation exoskeletons, swallowable capsule endoscopes, and targeted magnetically actuated microrobots.
  3. **Image-Guided Surgical Navigation & Human–Robot Shared Control**: Real-time registration of intraoperative ultrasound/MRI/endoscopy, surgeon intent recognition, and virtual fixtures for tissue protection.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–13 pages; hard currency includes **explicit clinical pain-point quantitative metrics (sub-millimeter positioning accuracy, force-feedback error, sterilization/MRI compatibility) + silicone phantom / ex-vivo animal tissue / in-vivo experiments + formal ethics/IRB/IACUC approval statements**.
- **High-Frequency Rejection Red Lines**: (1) Pure computer simulations with zero physical prototype or phantom testing; (2) Ignoring real surgical constraints (such as respiratory/cardiac tissue motion, visual occlusion, or safety redundancy).
- **Sibling Routing**: General robot platforms → **T-RO**; EEG decoding and clinical rehab assessment → **TNSRE**; pure medical imaging algorithms → **TMI**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `robotic` (40), `control` (27), `robot` (23), `exoskeleton` (16), `surgical` (16), `robotics` (15), `surgery` (15), `learning` (14), `robots` (14), `rehabilitation` (14), `soft` (12), `medical` (11), `tracking` (11), `magnetic` (10), `modeling` (10)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Robotic Needle–Tissue Interaction: Real-Time Friction and Preoperative Stiffness Estimation
  - Prototype-Enhanced Experience Replay for Domain Incremental Sleep Stage Classification
  - An Adaptive Assistance Strategy Based on Handling Load and Kinematics to Control a Back Exoskeleton for Lifting Assistance
  - Remote Catheter System With Enhanced Haptic Feedback for Use in Endovascular Procedures
  - Safe Variable-Force Control for Robotic Ultrasound Scanning via ℓ <sub>2</sub> -Regularized Fuzzy Broad Offline Reinforcement Learning
  - Autonomous Localization of Renal Ultrasound Scan Planes Using Sim-to-Real Reinforcement Learning With Image-Based Rewards
  - Motion Analysis of a Multi-Stiffness Concentric Tube Magnetic Continuum Robot and Its Remote Constraint Application for Minimally Invasive Surgical Operations
  - A Cyclic Negative Pressure Therapeutic Robotic Approach With Contact Pose Correction and Adaptive Mouthpart Variation for Limbs Suction
  - Residual-Limb Movement-Based Embedded Sensing System for Prosthetic Devices
  - Estimating Gait Parameters Using a Smart Walker With Human–Robot Interaction and Machine Learning Models
  - Trans-Intestinal Port for Periodic Drug Refilling: Bridging Ingestible Capsules and Implantable Devices
  - Automatic OCT Scanning of Moving Soft Tissue Using Continuum Endoscopic Robots

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TMRB

1. **Formalization Fit**: Median equations = **8.0**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **19.4%**, Complexity analysis = **22.4%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **2.0 tables**, Ablation = **10.4%**, Open-source code = **20.9%**. Have you prepared the make-or-break evidence required by TMRB reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TMRB** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
