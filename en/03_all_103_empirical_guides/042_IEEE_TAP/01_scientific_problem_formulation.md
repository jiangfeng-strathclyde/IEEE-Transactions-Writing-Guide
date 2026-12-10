# IEEE Transactions on Antennas and Propagation (TAP): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TAP's empirical review DNA below.

---

## 1. TAP Editorial Taste & High-Hit Problem Paradigms

### `#42` IEEE Transactions on Antennas and Propagation (TAP)
- **Positioning & Sponsoring Society**: IEEE Antennas and Propagation Society (AP-S) — the **undisputed global #1 crown jewel in antennas, metasurfaces, and electromagnetic wave propagation**, active and healthy.
- **Reviewer Taste in One Sentence**: **"Explain the profound electromagnetic radiation physics clearly + fabricate a physical prototype and measure its S-parameters and radiation patterns in an anechoic chamber!"** At TAP, hardware antenna papers without physical fabrication and anechoic chamber measurements are virtually guaranteed rejection.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Novel Antennas & Smart Electromagnetic Metasurfaces**: Ultra-wideband/dual-polarized/low-profile phased arrays, reconfigurable intelligent surfaces (RIS / space-time modulated metasurfaces), tightly coupled UWB arrays, and Characteristic Mode Theory (TCM) physics-guided decoupling and design.
  2. **Computational Electromagnetics (CEM) & Inverse Scattering Imaging**: Fast integral-equation/finite-element acceleration algorithms for ultra-large multiscale targets, and deep-learning-assisted nonlinear electromagnetic inverse scattering.
  3. **6G mmWave/THz & Near-Field Channel Propagation Measurements**: Empirical physical statistical models of EM wave propagation in complex scenarios (urban, indoor, high-speed rail, human body, space).
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–13 pages (plus 5-page short Communications); hard currency includes **clear physical mechanism explanation (surface current distributions, characteristic modes, equivalent circuit analysis) + fabricated prototype photographs + overlaid simulated vs. anechoic-chamber measured curves ($S_{11}/S_{21}$, realized gain, radiation efficiency, co-/cross-pol radiation patterns) + a comprehensive comparison table against the past 3 years of TAP antennas on size/bandwidth/gain**.
- **High-Frequency Rejection Red Lines**: ① **Only running HFSS/CST parameter sweeps without fabricating and measuring a physical prototype** (#1 cause of rejection); ② Purely stacking patches and slots without explaining the EM physics ("Cut-and-try without physical insight"); ③ Severe unexplained discrepancies between measured and simulated results.
- **Sister-Journal Routing**: Microwave PAs/filters/passive circuits go to **TMTT**; dedicated 0.1–10 THz studies go to **T-TST**; wireless communication beamforming algorithms go to **TWC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for TAP

1. **Formalization Fit**: Median equations = **16.0**, Theorem/Lemma prevalence = **3.6%**, Algorithm pseudocode = **7.7%**, Complexity analysis = **25.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **11.0 figures** and **2.0 tables**, Ablation = **0.5%**, Open-source code = **2.3%**. Have you prepared the make-or-break evidence required by TAP reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TAP** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
