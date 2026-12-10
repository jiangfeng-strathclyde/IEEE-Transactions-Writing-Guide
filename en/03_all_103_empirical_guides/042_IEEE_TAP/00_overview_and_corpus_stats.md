# IEEE Transactions on Antennas and Propagation (TAP): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAP (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 125, 'oa_arxiv': 95}`; years: `{'2021': 33, '2022': 40, '2023': 36, '2024': 60, '2025': 29, '2026': 22}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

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

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 11.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 10.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 35.0 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 9.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7684.0 words** | 5518.8–9641.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 10.5%** | 9.0–14.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **171.0w / 7.0s** | 139.0–200.0 | Code URL in abstract: **0.5%** |
| **Index Terms Count** | **5.0 terms** | 5.0–7.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **0.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **15.2%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **979.0 words** | 763.2–1235.5 | Longer when Related Work is merged |
| **Numbered Equations** | **16.0 eqs** | 7.0–29.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **3.6% / 1.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **7.7% / 25.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 2.0 tabs** | Figs 8.0–15.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.5% / 2.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **251.0 words** | 171.5–369.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **35.0 / 23.5% / 40.0%** | 25.0–47.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
