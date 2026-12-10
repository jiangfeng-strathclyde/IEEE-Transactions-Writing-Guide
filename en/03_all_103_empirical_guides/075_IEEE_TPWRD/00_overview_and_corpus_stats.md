# IEEE Transactions on Power Delivery (TPWRD): Journal Profile & 45-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TPWRD (**1,174 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **45** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 22, 'oa_hal': 23}`; years: `{'2016': 2, '2017': 3, '2018': 1, '2019': 6, '2020': 3, '2021': 5, '2022': 5, '2023': 4, '2024': 9, '2025': 1, '2026': 6}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#75` IEEE Transactions on Power Delivery (TPWRD)
- **Positioning & Sponsoring Society**: IEEE PES's premier, long-standing flagship for transmission and distribution apparatus, protective relaying, and high-voltage transients. Active, serving as the ultimate venue for grid hardware and protection engineers.
- **Reviewer Mindset in One Sentence**: Anchored on **"every physical meter of the link delivering electrical power safely and reliably from generator to load"**—focusing on **electromagnetic transients (EMT), lightning overvoltages, high-frequency traveling-wave fault location, fast relay tripping, and insulation fault diagnostics** for HV transmission lines, HVDC converter stations, power transformers, switchgear, and cables.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Protective Relaying & Traveling-Wave Fault Location for Modern Grids**: Solving misoperation or failure-to-operate of conventional distance/differential relays caused by inverter-based resources (weak infeed, non-fundamental fault currents) to achieve millisecond fault clearing and pinpoint fault location.
  2. **VSC/MMC-HVDC & DC Grid Protection**: DC fault current limiters, HVDC circuit-breaker coordination, high-fidelity EMT modeling, and lightning/switching overvoltage suppression.
  3. **Online Condition Monitoring of T&D Assets & Power Quality**: Transformer winding deformation and partial-discharge diagnostics, electro-thermal coupling assessment of submarine/underground cables, and high-frequency harmonic source tracking.
- **Typical Structure & Make-or-Break Evidence**: 9–12 pages. Make-or-break currency includes **EMT-grade simulation (PSCAD/EMTDC, EMTP-RV) or real-time hardware-in-the-loop testing (RTDS + real physical protective relays) + high-voltage lab or substation field fault recordings (COMTRADE records)**, with intense scrutiny on **millisecond operating speed, fault-resistance tolerance, and robustness against noise and CT saturation**.
- **High-Frequency Rejection Red Lines**: (1) Using steady-state fundamental-frequency phasor models to study protection, traveling-wave, or overvoltage problems that inherently require microsecond/millisecond EMT analysis; (2) Failing to verify protection security (no false trips) under extreme conditions such as high-impedance faults, external faults with CT saturation, or inverter current limiting.
- **Sibling Routing**: Steady-state bulk-grid optimization and rotor-angle stability go to **TPWRS**; microscopic dielectric breakdown physics goes to **TDEI**; microgrids and demand response go to **TSG**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 45-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=45`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **11.2%** | 8.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **30.0 refs** | 28.5 refs | Target the unbiased population median (`30.0` references) |
| **Recent CC-OA Share** | 5.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (84), `fault` (55), `transmission` (38), `voltage` (36), `transformer` (32), `detection` (32), `protection` (30), `lines` (30), `distribution` (30), `line` (25), `control` (25), `considering` (23), `energy` (22), `transient` (22), `frequency` (22)

---

## 3. Full-Text Quantitative Benchmarks (`n = 45`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 10.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7591.0 words** | 5541.0–8944.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 8.9%** | 10.0–14.0 | Align with unbiased baseline (13.0w, 11.2%) |
| **Abstract Words / Sentences** | **168.5w / 7.0s** | 133.8–195.5 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **6.0 terms** | 5.0–6.2 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **2.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **19.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **953.0 words** | 752.0–1308.0 | Longer when Related Work is merged |
| **Numbered Equations** | **23.0 eqs** | 16.0–37.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **4.4% / 2.2%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **6.7% / 20.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **12.0 figs / 4.0 tabs** | Figs 9.0–15.0 · Tabs 2.0–5.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **2.2% / 0.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **217.5 words** | 151.8–271.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **28.5 / 30.0% / 43.6%** | 23.2–35.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
