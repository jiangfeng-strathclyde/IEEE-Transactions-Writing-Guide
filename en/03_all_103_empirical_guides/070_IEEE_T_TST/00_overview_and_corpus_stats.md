# IEEE Transactions on Terahertz Science and Technology (T-TST): Journal Profile & 48-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in T-TST (**554 total**, auditing the latest **395** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **48** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 29, 'oa_arxiv': 19}`; years: `{'2016': 1, '2017': 4, '2018': 2, '2019': 2, '2020': 6, '2021': 2, '2022': 2, '2023': 7, '2024': 10, '2025': 9, '2026': 3}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#70` IEEE Transactions on Terahertz Science and Technology (T-TST)
- **Positioning & Sponsoring Society**: Sponsored by IEEE MTT-S — the **interdisciplinary flagship for terahertz (0.1–10 THz) science and technology**, active and healthy, bridging the "THz Gap" between microwave electronics and infrared photonics.
- **Reviewer Taste in One Sentence**: Strictly focused on **physical and engineering frontier breakthroughs in the 0.1–10 THz band** — because high-frequency loss is severe, output power is tiny, and calibration is notoriously difficult, reviewers prize **solid experimental characterization of THz sources, detectors, on-chip waveguides, spectroscopy/imaging, or communication links with rigorous loss and noise calibration**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Solid-State & Photonic THz Sources, Multipliers & Ultrasensitive Detectors**: CMOS/InP/GaN sub-THz transceivers, quantum cascade lasers (QCLs), superconducting HEB/SIS mixers, and 2D-material room-temperature THz detection.
  2. **THz Metasurfaces, Waveguides & On-Chip Integrated Systems**: Low-loss silicon-based THz waveguides, high-speed electrically/optically reconfigurable THz beam-steering devices.
  3. **THz Time-Domain Spectroscopy (THz-TDS), NDT Imaging & Ultra-High-Speed Links**: Biomolecular fingerprint identification, non-destructive inspection imaging, and >100 Gbps THz wireless link measurements.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–12 pages; hard currency includes **calibrated data from real THz optical/electronic testbeds (output power, conversion efficiency, NEP, spectral dynamic range, measured eye diagrams or imaging resolution) + complete loss and calibration error analysis**.
- **High-Frequency Rejection Red Lines**: ① Operating frequencies clearly below 0.1 THz (e.g., standard 28 GHz mmWave — belongs in TMTT/TAP); ② Idealized simulated metamaterial absorbers ignoring realistic metal skin-depth losses and fabrication tolerances without experimental measurement.
- **Sister-Journal Routing**: Sub-100 GHz microwave/mmWave goes to **TMTT / TAP**; underlying carrier physics of devices goes to **TED**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 48-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=395`) | Legal OA Full-Text Corpus (`n=48`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **8.9%** | 8.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **35.0 refs** | 30.5 refs | Target the unbiased population median (`35.0` references) |
| **Recent CC-OA Share** | 19.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`terahertz` (164), `thz` (59), `technology` (56), `information` (56), `ghz` (47), `science` (41), `antenna` (27), `power` (20), `authors` (18), `microwave` (18), `theory` (18), `society` (18), `table` (18), `contents` (18), `publication` (18)

---

## 3. Full-Text Quantitative Benchmarks (`n = 48`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **10.0 pages** | 9.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **6917.0 words** | 5430.2–8472.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 8.3%** | 9.0–14.2 | Align with unbiased baseline (10.0w, 8.9%) |
| **Abstract Words / Sentences** | **150.0w / 7.0s** | 131.0–187.0 | Code URL in abstract: **8.9%** |
| **Index Terms Count** | **5.0 terms** | 4.5–7.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **0.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **908.0 words** | 624.0–1142.0 | Longer when Related Work is merged |
| **Numbered Equations** | **7.5 eqs** | 3.0–11.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **0.0% / 6.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 2.0 tabs** | Figs 8.0–12.8 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 6.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **213.5 words** | 160.5–314.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **30.5 / 25.0% / 35.4%** | 24.8–40.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
