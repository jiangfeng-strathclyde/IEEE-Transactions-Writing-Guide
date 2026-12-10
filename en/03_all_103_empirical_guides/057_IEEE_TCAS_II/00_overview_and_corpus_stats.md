# IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II): Journal Profile & 63-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCAS-II (**4,740 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **63** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 32, 'oa_hal': 28, 'oa_repo': 3}`; years: `{'2016': 1, '2017': 4, '2018': 2, '2019': 8, '2020': 6, '2021': 10, '2022': 9, '2023': 12, '2024': 8, '2025': 1, '2026': 2}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#57` IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II)
- **Positioning & Sponsoring Society**: IEEE CASS's renowned **high-speed short-brief flagship**, active, famous across the circuits community for its **strict 5-page limit, ultra-high information density, and rapid review cycle**.
- **Reviewer Taste in One Sentence**: **"A surgical, single-point ingenious circuit or system innovation!"** Zero fluff—half a page of Introduction hits the pain point directly, 2 pages nail the equations of a clever new circuit topology/compensation technique/hardware architecture, and 2 pages deliver solid simulation or tape-out measurements plus an FoM comparison table.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ingenious Improvements to Key Analog/Power/RF Sub-Blocks**: Ultra-low temperature-drift compensation for bandgap references, LDO transient response enhancement, charge pump efficiency boosting, and high-precision comparator offset cancellation.
  2. **Compact Hardware Acceleration for Digital/Signal/Control Algorithms**: Low-area hardware tricks for FIR/FFT/cryptography/coding and concise event-triggered nonlinear circuit control.
- **Typical Writing Skeleton & Hard Evidence Currency**: **Strictly ≤5 pages** (over-length manuscripts are almost immediately returned); no standalone Related Work; hard currency consists of **crystal-clear circuit schematics + core performance derivation equations + process-corner/Monte Carlo verification (or tape-out measurements) + a compact, prominent State-of-the-Art comparison table**.
- **High-Frequency Rejection Red Lines**: (1) Trying to cram a sprawling 12-page system into 5 pages, causing skipped derivations and irreproducible details; (2) Incremental novelty where metrics even lag behind existing baselines; (3) Violating the 5-page hard ceiling.
- **Sibling Routing**: When full-length derivations and large-system validation are needed, route to **TCAS-I**; for large digital chip architectures, route to **TVLSI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 63-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=63`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **11.5%** | 14.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **18.0 refs** | 19.5 refs | Target the unbiased population median (`18.0` references) |
| **Recent CC-OA Share** | 5.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`circuits` (19), `ghz` (19), `power` (18), `control` (18), `information` (16), `amplifier` (16), `cmos` (16), `compensation` (13), `current` (12), `converter` (11), `network` (10), `accelerator` (9), `calibration` (8), `society` (8), `briefs` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 63`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **6.0 pages** | 5.0–6.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **4054.0 words** | 3748.0–4291.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 14.3%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 11.5%) |
| **Abstract Words / Sentences** | **145.0w / 6.0s** | 109.0–161.0 | Code URL in abstract: **1.6%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **5.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **16.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **562.0 words** | 472.0–716.0 | Longer when Related Work is merged |
| **Numbered Equations** | **7.5 eqs** | 4.0–14.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **14.3% / 6.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **14.3% / 38.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **5.0 figs / 2.0 tabs** | Figs 4.0–8.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **4.8% / 6.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **121.0 words** | 89.8–151.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **19.5 / 32.6% / 52.2%** | 17.0–24.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
