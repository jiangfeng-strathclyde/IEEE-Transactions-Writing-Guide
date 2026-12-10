# IEEE Transactions on Energy Conversion (TEC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TEC's empirical review DNA below.

---

## 1. TEC Editorial Taste & High-Hit Problem Paradigms

### `#50` IEEE Transactions on Energy Conversion (TEC)
- **Positioning & Sponsoring Society**: A long-standing flagship of IEEE PES for energy conversion and electric machinery, active, centered on **electromagnetic physics of rotating machines and electromechanical energy conversion**.
- **Reviewer Mindset in One Sentence**: Focuses on **physical energy-conversion apparatus ("mechanical/thermal/chemical energy $\rightleftarrows$ electrical energy")**—especially analytical electromagnetic modeling and multiphysics FEA optimization (electromagnetic–thermal–structural/NVH) of novel PM, flux-switching, vernier, superconducting, and brushless doubly fed machines, as well as wind/hydro/thermal generators and physical energy-storage transducers.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Novel High-Performance Machine Topologies & Magnetic Field Modulation**: Unveiling air-gap harmonic field-modulation principles to break trade-offs among high torque density, low torque ripple, rare-earth-free low cost, and wide speed range.
  2. **High-Accuracy Multiphysics Analytical Modeling & Fast Optimization**: Hybrid analytical–FEA models accounting for magnetic saturation, eddy-current losses, demagnetization risk, acoustic noise/vibration (NVH), and temperature rise.
  3. **Specialized Generation, Storage & Electromagnetic Energy-Harvesting Devices**: Direct-drive large offshore wind generators, flywheel energy-storage machines, and novel high-efficiency electromechanical transducers.
- **Typical Structure & Make-or-Break Evidence**: 9–12 pages (highly concise). Make-or-break currency includes **rigorous analytical magnetic-field / equivalent-magnetic-circuit derivations + 2D/3D FEA cross-verification + back-to-back dynamometer testing on a real fabricated machine prototype (back-EMF waveforms, static/dynamic torque, temperature rise, and efficiency maps)**.
- **High-Frequency Rejection Red Lines**: (1) Pure external motor control algorithms with zero involvement in machine electromagnetic design or conversion physics (belongs in TIE); (2) Mere geometric parameter sweeps with no field-modulation insight and no physical prototype validation.
- **Sibling Routing**: Pure converters and control laws go to **TPEL / TIE**; microscopic magnetic material physics goes to **TMAG**; integrated EV traction systems go to **TTE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `control` (48), `magnet` (42), `permanent` (39), `motor` (35), `synchronous` (32), `current` (22), `machines` (19), `motors` (18), `optimization` (18), `pmsm` (18), `power` (17), `fault` (17), `energy` (17), `magnetic` (17), `rotor` (16)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Rotor Built-in Flux Barriers for Improving the Power Quality of Aircraft Wound Rotor Synchronous Generators
  - Open-Circuit Fault Diagnosis of Five-Phase Permanent Magnet Fault-Tolerant Motor System Based on Model-Data Hybrid Drive
  - Risk-Aware Time-Adaptive Conformal Quantile Regression for SoC Interval Estimation in Battery Energy Storage Systems
  - Modeling and Analysis of a Novel Cascaded Brushless Power-Fed PM Adjustable Speed Coupler
  - A Subdivision Analytical Model for Accurate Prediction, Rapid Positioning and Degree Evaluation of Irreversible Demagnetization of Permanent Magnets in Surface-Mounted Permanent Magnet Motors
  - Evaluation of Rotor Tolerances in Iron- and Air-Cored Halbach PM Machines
  - Constraint Control Strategy of Radial Active Magnetic Bearings for Maglev Flywheel Rotors: Modeling, Experiment and Prototype
  - Adaptive Phase Selection for Stator High-Impedance Grounding Fault Considering Winding Parameter Asymmetry and Nonlinear Potential Distribution
  - Enhanced Speed Control of SPMSMs via Physics-Informed Neural Network-Based Active Disturbance Rejection Control
  - A Virtual Flux Oscillator-Based Grid-Forming Control Strategy for DFIG
  - High Dynamic Cooperative Voltage Stabilization Control for the Generator and Energy Storage Based Aircraft Hybrid Electric Power System With Millisecond Class Transient Load Interference
  - Maximum Torque Enhancement Capability for Stator Modular Machines With Single-Tooth- and Multi-Tooth-Wound Modules

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TEC

1. **Formalization Fit**: Median equations = **19.0**, Theorem/Lemma prevalence = **8.0%**, Algorithm pseudocode = **12.0%**, Complexity analysis = **8.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **11.5 figures** and **3.0 tables**, Ablation = **0.0%**, Open-source code = **0.0%**. Have you prepared the make-or-break evidence required by TEC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TEC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
