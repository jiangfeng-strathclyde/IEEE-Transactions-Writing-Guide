# IEEE Transactions on Nuclear Science (TNS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TNS's empirical review DNA below.

---

## 1. TNS Editorial Taste & High-Hit Problem Paradigms

### `#91` IEEE Transactions on Nuclear Science (TNS)
- **Positioning & Sponsoring Society**: Founded in 1954 by the IEEE Nuclear and Plasma Sciences Society (NPSS) — the **absolute flagship in nuclear science, radiation detection, and radiation-hardened electronics**, active and healthy.
- **Reviewer Taste in One Sentence**: Hardcore stronghold of nuclear physics engineering and space radiation reliability! Reviewers strongly value **physics and front-end readout electronics of high-energy particle/gamma/neutron detectors, space-grade chip/system radiation hardening (RHBD/SEE/TID), PET/SPECT nuclear medicine hardware, and actual accelerator/reactor/isotope-source beamline irradiation test data**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Space & Extreme-Radiation Electronics Hardening**: Heavy-ion/proton SEU, SEB, and TID mechanisms and hardening designs for advanced FinFET/GAA/SiC/FPGA/AI accelerators.
  2. **Novel Radiation Detectors & Low-Noise Nuclear Electronics**: Scintillator/SiPM and wide-bandgap semiconductor (CZT/diamond/SiC) radiation detectors, ultra-high timing-resolution TOF-PET readout ASICs, and waveform digitization algorithms.
  3. **Nuclear Reactor I&C & Radiation Protection Simulation**: Accurate Monte Carlo particle transport modeling using Geant4/MCNP benchmarked against experiments.
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–12 pages; hard currency includes **real radioactive source or particle accelerator beam irradiation experimental data (energy resolution FWHM, coincidence timing resolution CRT, SEE cross-section curves vs. LET) + strict benchmarking against Geant4/MCNP Monte Carlo physics simulations**.
- **High-Frequency Rejection Red Lines**: ① Rad-hardening papers lacking real beam/pulsed-laser/irradiation tests and lacking physical fault-injection/cross-section grounding; ② Pure generic medical image post-processing unrelated to nuclear detectors or physics-based reconstruction (submit to TMI).
- **Sister-Journal Routing**: General non-radiation semiconductor reliability goes to **TDMR**; pure medical imaging algorithms go to **TMI**; nuclear fusion plasma goes to **TPS**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `nuclear` (43), `effects` (38), `neutron` (32), `radiation` (29), `science` (25), `single-event` (25), `detector` (24), `information` (24), `detectors` (21), `imaging` (19), `detection` (19), `cmos` (17), `power` (17), `x-ray` (16), `characterization` (15)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Member Get-A-Member (MGM) Program
  - Improvement of Spectroscopic Properties of PbS-Doped Silica Fibers After Gamma-Irradiation via Bi Co-Doping
  - Waveform Characterization of Parallel-Plate CZT Detectors
  - A High-Accuracy, Low-Temperature Drift, High-Current LDO With Fast Load Transient Response for Aerospace Applications
  - Table of Contents
  - A New MCP-PMT Design Based on the Orthogonal Experimental Method
  - Azimuth-Angle Dependence and Sensitive-Node-Spacing Effects on Heavy-Ion-Induced SEU in a 65-nm DICE SRAM
  - Introducing IEEE Collabratec
  - Development of a 19-Pixel Silicon Drift Detector Prototype for the eXTP Spectroscopy Focusing Array
  - IEEE Transactions on Nuclear Science Publication Information
  - <sup>60</sup> Co- <i>γ</i> Induced Displacement Damage on InGaAs Infrared Focal Plane Array
  - The Coincidence Readout of SiPM-Based Detector of DRO/GTM (GECAM-D): Design and Ground Test

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TNS

1. **Formalization Fit**: Median equations = **5.0**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **1.8%**, Complexity analysis = **16.8%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **11.0 figures** and **2.0 tables**, Ablation = **0.0%**, Open-source code = **8.2%**. Have you prepared the make-or-break evidence required by TNS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TNS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
