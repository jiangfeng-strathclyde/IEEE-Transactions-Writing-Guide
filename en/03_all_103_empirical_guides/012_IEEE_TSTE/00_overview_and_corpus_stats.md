# IEEE Transactions on Sustainable Energy (TSTE): Journal Profile & 46-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSTE (**916 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **46** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 34, 'oa_hal': 12}`; years: `{'2016': 2, '2018': 9, '2019': 5, '2020': 2, '2021': 6, '2022': 5, '2023': 4, '2024': 8, '2025': 4, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#12` IEEE Transactions on Sustainable Energy (TSTE)
- **Positioning & Sponsoring Society**: The undisputed #1 flagship of the IEEE Power & Energy Society (PES) for renewable and sustainable energy. Active, and together with TPWRS, TSG, TPWRD, and TEC forms the "Big Five of PES."
- **Reviewer Mindset in One Sentence**: Every problem must be **rooted in the distinct physical and statistical characteristics of renewable resources such as wind, solar PV, marine energy, biomass, large-scale energy storage, and green hydrogen** (e.g., strong stochastic volatility, low-inertia grid-forming inverter dynamics, multi-season storage degradation)—papers that merely slap a renewable-energy label onto standard grid optimization are rejected outright.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Penetration Renewable Grid Integration Stability & Grid-Forming Control**: Frequency stability in low-inertia systems, wideband oscillation suppression for grid-forming converters, and coordinated support across multi-plant wind/solar farms.
  2. **Spatiotemporal Meteorological–Power Probabilistic Forecasting & Dispatch Under Uncertainty**: Probabilistic renewable output forecasting under extreme weather fusing Numerical Weather Prediction (NWP) with spatiotemporal graph networks, and distributionally robust optimization (DRO) co-scheduled with energy storage.
  3. **Integrated Electricity–Hydrogen–Heat Sustainable Energy Systems**: Dynamic variable-load modeling of electrolyzers, full-chain green hydrogen planning, and offshore wind transmission via VSC-HVDC.
- **Typical Structure & Make-or-Break Evidence**: 10–13 pages (standard compact PES style, with literature review mostly woven into the Introduction). Make-or-break currency includes **real meteorological and historical wind/solar measurements (NREL / Elia / real wind-farm telemetry) + standard IEEE test-system validation + uncertainty calibration metrics (CRPS / Pinball Loss) or dynamic electromagnetic/electromechanical transient simulations**.
- **High-Frequency Rejection Red Lines**: (1) Forecasting papers that merely run off-the-shelf LSTM/Transformer models on a wind-power CSV and report RMSE (without physical/meteorological feature fusion, prediction intervals, or grid-dispatch value); (2) Overly idealized storage/electrolyzer models that ignore efficiency nonlinearity and degradation constraints.
- **Sibling Routing**: Classical bulk-grid stability or OPF goes to **TPWRS**; customer-side microgrids and distribution interaction go to **TSG**; electricity/carbon market economics go to **TEMPR**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 46-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=46`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **13.5%** | 19.6% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **36.0 refs** | 33.5 refs | Target the unbiased population median (`36.0` references) |
| **Recent CC-OA Share** | 2.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (64), `wind` (52), `control` (49), `energy` (40), `storage` (22), `frequency` (19), `optimization` (18), `offshore` (17), `stability` (17), `regulation` (16), `learning` (15), `integrated` (15), `distributed` (15), `grid-forming` (14), `considering` (14)

---

## 3. Full-Text Quantitative Benchmarks (`n = 46`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **10.0 pages** | 10.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7723.0 words** | 6763.0–9563.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 19.6%** | 10.0–14.0 | Align with unbiased baseline (13.0w, 13.5%) |
| **Abstract Words / Sentences** | **171.5w / 7.0s** | 150.2–197.8 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **6.0 terms** | 4.5–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **2.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1078.0 words** | 935.8–1285.5 | Longer when Related Work is merged |
| **Numbered Equations** | **24.5 eqs** | 14.2–39.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **19.6% / 13.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **32.6% / 34.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.5 figs / 3.0 tabs** | Figs 8.0–12.0 · Tabs 2.0–5.8 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **2.2% / 8.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **231.0 words** | 158.8–326.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **33.5 / 43.1% / 57.7%** | 28.0–39.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
