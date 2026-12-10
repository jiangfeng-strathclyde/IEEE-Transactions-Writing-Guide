# IEEE Transactions on Energy Conversion (TEC): Journal Profile & 25-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TEC (**1,839 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **25** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 10, 'oa_hal': 15}`; years: `{'2016': 1, '2018': 4, '2019': 3, '2020': 2, '2021': 6, '2022': 2, '2023': 1, '2024': 4, '2025': 1, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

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

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 25-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=25`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **14.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`14.0` words) |
| **Colon-Style Title Rate** | **5.0%** | 8.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **30.0 refs** | 28.0 refs | Target the unbiased population median (`30.0` references) |
| **Recent CC-OA Share** | 2.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (48), `magnet` (42), `permanent` (39), `motor` (35), `synchronous` (32), `current` (22), `machines` (19), `motors` (18), `optimization` (18), `pmsm` (18), `power` (17), `fault` (17), `energy` (17), `magnetic` (17), `rotor` (16)

---

## 3. Full-Text Quantitative Benchmarks (`n = 25`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 10.0–12.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **6627.0 words** | 6200.0–8153.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 8.0%** | 10.0–14.0 | Align with unbiased baseline (14.0w, 5.0%) |
| **Abstract Words / Sentences** | **172.0w / 7.0s** | 136.5–196.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **0.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **29.2%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1016.5 words** | 754.0–1404.0 | Longer when Related Work is merged |
| **Numbered Equations** | **19.0 eqs** | 11.0–30.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **8.0% / 4.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **12.0% / 8.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.5 figs / 3.0 tabs** | Figs 9.0–15.0 · Tabs 1.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 0.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **203.0 words** | 132.0–370.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **28.0 / 29.6% / 51.1%** | 25.0–34.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
