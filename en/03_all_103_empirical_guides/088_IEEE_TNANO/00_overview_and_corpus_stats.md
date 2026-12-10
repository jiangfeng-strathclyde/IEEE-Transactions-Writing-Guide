# IEEE Transactions on Nanotechnology (TNANO): Journal Profile & 52-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNANO (**267 total**, auditing the latest **267** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **52** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 38, 'oa_hal': 12, 'oa_repo': 2}`; years: `{'2016': 4, '2017': 4, '2018': 5, '2019': 4, '2020': 6, '2021': 1, '2023': 3, '2024': 22, '2025': 3}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#88` IEEE Transactions on Nanotechnology (TNANO)
- **Positioning & Sponsoring Society**: Core flagship of the IEEE Nanotechnology Council (NTC), active and healthy, spanning nanoelectronics, nanophotonics, nanosensing, micro/nanofabrication, and molecular/bionanosystems.
- **Reviewer Taste in One Sentence**: Emphasizes demonstrating **how quantum, surface, or local-field effects unique to the nanoscale (1–100 nm) translate into engineerable device, sensor, or system performance breakthroughs**, balancing physical/chemical characterization with engineering applicability.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Low-Dimensional Nanomaterial Electronic & Optoelectronic Devices**: CNTs, graphene, and TMDs in flexible electronics, high-frequency RF, and ultrasensitive gas/biosensing.
  2. **Microrobots, Nanomanipulation & Advanced Nanofabrication**: AFM nanomanipulation, e-beam/nanoimprint lithography, and optically/magnetically actuated micro/nanorobots.
  3. **Nanomagnetics, Nanoenergy & Nano-Interconnects**: Nanogenerators, high-speed CNT on-chip interconnects, and nanoscale optical metasurface modulation.
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–11 pages; hard currency includes **clear nanostructure morphology and material characterization (SEM, TEM, AFM, Raman, XPS) + repeatable device electrical/optical/sensing measurements (sensitivity, limit of detection LOD, response/recovery time, cycling stability)**.
- **High-Frequency Rejection Red Lines**: ① Conventional micron/macro-scale devices lacking nanoscale signatures; ② Pure material synthesis characterization without clear engineering device performance verification.
- **Sister-Journal Routing**: Standard silicon/power semiconductor device physics goes to **TED**; new electron-device materials journal goes to **TMED**; biomedical nano-applications go to **TNB**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 52-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=267`) | Legal OA Full-Text Corpus (`n=52`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **12.0%** | 19.2% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **35.0 refs** | 31.0 refs | Target the unbiased population median (`35.0` references) |
| **Recent CC-OA Share** | 5.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`sub` (42), `applications` (21), `transistors` (19), `sensing` (15), `ferroelectric` (14), `graphene` (14), `detection` (13), `neural` (12), `simulation` (12), `carbon` (11), `networks` (11), `optical` (11), `effect` (10), `photonic` (10), `memory` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 52`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **9.0 pages** | 7.8–12.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **5988.0 words** | 4707.8–7016.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 19.2%** | 9.0–12.0 | Align with unbiased baseline (12.0w, 12.0%) |
| **Abstract Words / Sentences** | **155.0w / 7.0s** | 122.0–191.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **2.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **39.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **781.0 words** | 537.5–1506.8 | Longer when Related Work is merged |
| **Numbered Equations** | **8.5 eqs** | 4.0–21.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **5.8% / 1.9%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **1.9% / 9.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 2.0 tabs** | Figs 5.0–10.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 1.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **176.0 words** | 142.0–230.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **31.0 / 22.9% / 41.0%** | 24.0–40.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
