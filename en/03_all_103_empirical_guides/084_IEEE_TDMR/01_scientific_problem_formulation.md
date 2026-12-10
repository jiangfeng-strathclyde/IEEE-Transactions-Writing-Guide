# IEEE Transactions on Device and Materials Reliability (TDMR): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TDMR's empirical review DNA below.

---

## 1. TDMR Editorial Taste & High-Hit Problem Paradigms

### `#84` IEEE Transactions on Device and Materials Reliability (TDMR)
- **Positioning & Sponsoring Society**: Jointly sponsored by IEEE EDS and the Reliability Society — the **dedicated authoritative journal for semiconductor device and microelectronic materials reliability**, active and healthy.
- **Reviewer Taste in One Sentence**: Unlike macro-level system maintenance (TR), TDMR locks fiercely onto **why micron/nanoscale semiconductor devices and interconnect materials undergo microscopic physical degradation and failure over time under high temperature, high electric field, high current, or space radiation**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Advanced Logic & Power Semiconductor Degradation Physics**: BTI, HCI, and TDDB in GAA/FinFETs; dynamic $R_{on}$ degradation, short-circuit ruggedness, and gate-oxide reliability in SiC/GaN power devices.
  2. **Emerging Memory, Interconnect & Packaging Micro-Failures**: Endurance and retention degradation in RRAM/FeFET/MRAM, electromigration (EM), solder-joint thermomechanical fatigue, and ESD physical protection.
  3. **Space & Terrestrial Radiation Reliability**: Physical modeling and hardening evaluation of parameter drift induced by Single-Event Effects (SEE) and Total Ionizing Dose (TID).
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–11 pages; hard currency includes **accelerated stress aging curves (time evolution of $V_{th}$, $I_{on}$, $R_{on}$ under thermal/voltage/pulse stress) + activation energy / trap-kinetics physical modeling + Weibull statistical lifetime extrapolation verification**.
- **High-Frequency Rejection Red Lines**: ① Purely curve-fitting degradation data without explaining microscopic defect/carrier physics; ② Lacking real accelerated stress tests or physical failure analysis (PFA).
- **Sister-Journal Routing**: Novel device architectures and nominal electrical performance go to **TED**; macro-system/software reliability statistics go to **TR**; thermomechanical packaging engineering goes to **TCPMT**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `reliability` (77), `sic` (40), `device` (37), `degradation` (36), `voltage` (29), `effects` (28), `gan` (27), `mosfets` (26), `power` (26), `modeling` (25), `materials` (25), `sub` (23), `mosfet` (22), `devices` (21), `stress` (21)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Electrical Behavior at Cryogenic Temperature of the Radiation-Tolerant Hourglass MOS Transistor
  - Influence of Gate Insulator Modulation on the Electrical and Material Properties of Dual-Gate InGaZnO Thin-Film Transistors
  - Investigation of AlSb Monolayer and Its Application in Single-Electron Transistor for Low-Power Switching and Toxic Gas Sensing
  - Field- and Temperature-Induced Drift in Multi-Level Al-Doped HfO <sub>2</sub> RRAM
  - Modeling and Evaluation of Single Event Effects on Hafnia-Based FeRAM
  - Reliability-Assisted Electro-Physical Modeling of Radiation-Induced Resistance Fluctuation in Nanosheet FET
  - 3D NAND Scaling Performance Enhancement Using 2D MoS <sub>2</sub> Channel
  - Influence of Epitaxial Layer Thickness on the Holding Voltage Scalability of Bi-Directional SCR Devices
  - Reliability-Aware Structural and Spacer Optimization of E-Shaped CombFET for Advanced CMOS Nodes
  - Effect of Transistor and Interconnect Scaling on Aging in Advanced SRAM
  - PVTVAD: PVT-Variation-Aware Fault Diagnosis in ReRAM-Based CAM Arrays
  - Influence of Short-Circuit Time on Short-Circuit Failure Modes of Planar Silicon Carbide MOSFETs

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TDMR

1. **Formalization Fit**: Median equations = **4.0**, Theorem/Lemma prevalence = **3.8%**, Algorithm pseudocode = **3.8%**, Complexity analysis = **19.2%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **11.0 figures** and **2.5 tables**, Ablation = **0.0%**, Open-source code = **3.8%**. Have you prepared the make-or-break evidence required by TDMR reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TDMR** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
