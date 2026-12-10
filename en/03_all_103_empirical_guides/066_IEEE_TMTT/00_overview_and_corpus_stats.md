# IEEE Transactions on Microwave Theory and Techniques (TMTT): Journal Profile & 162-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMTT (**2,571 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **162** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 57, 'oa_hal': 82, 'oa_repo': 23}`; years: `{'2016': 13, '2017': 10, '2018': 12, '2019': 11, '2020': 18, '2021': 11, '2022': 12, '2023': 16, '2024': 28, '2025': 16, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#66` IEEE Transactions on Microwave Theory and Techniques (TMTT)
- **Positioning & Sponsoring Society**: IEEE Microwave Theory and Technology Society (MTT-S) — the **absolute #1 global flagship in microwave, millimeter-wave, and RF circuits**, active and healthy, on par with IMS.
- **Reviewer Taste in One Sentence**: **"High-frequency circuit physics and design theory + measured record-breaking RF metrics (PAE efficiency, linearity, bandwidth, insertion loss, phase noise, integration density)"**! From PCB microstrip/SIW filters and GaN broadband high-efficiency PAs (Doherty/LMBA) to mmWave CMOS/SiGe MMICs and microwave biomedical/industrial radar sensing, **fabrication and measurement are virtually an iron law**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Efficiency Broadband RF PAs & mmWave Transceiver ICs**: Back-off high-efficiency PAs for high-PAPR 5G/6G signals, digital predistortion (DPD) linearization, and D-band/sub-THz transceiver MMICs.
  2. **High-Performance Passive Microwave Circuits & Reconfigurable Filters**: Miniaturized UWB/multi-band/non-reciprocal filters, metamaterial waveguides, and high-power microwave switches.
  3. **Precision Microwave Sensing, Radar & Wireless Power Transfer**: Contactless vital-sign microwave radar, microfluidic dielectric sensing chips, and high-efficiency microwave rectenna arrays for wireless power transfer.
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–13 pages; hard currency includes **rigorous transmission-line/coupling-matrix/load-pull analytical derivations + fabricated PCB or taped-out chip die photos + measured high-frequency data (VNA S-parameters, large-signal PAE/ACLR, noise figure, phase noise) + detailed benchmark table against recent 3-year TMTT/JSSC designs**.
- **High-Frequency Rejection Red Lines**: ① Only ADS/HFSS simulations without fabricated test data; ② Tuning parameters to hit specs without reproducible synthesis procedures or theoretical formulas; ③ Radiating antennas as the primary focus (submit to TAP instead).
- **Sister-Journal Routing**: Radiating antennas and metasurfaces go to **TAP**; THz band goes to **T-TST**; low/mid-frequency analog ICs go to **TCAS-I**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 162-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=162`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **8.8%** | 9.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **38.0 refs** | 34.0 refs | Target the unbiased population median (`38.0` references) |
| **Recent CC-OA Share** | 9.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (53), `ghz` (37), `microwave` (32), `amplifier` (30), `network` (29), `phase` (26), `filters` (25), `bandpass` (23), `broadband` (23), `wideband` (23), `frequency` (20), `radar` (20), `filter` (20), `waveguide` (20), `compact` (19)

---

## 3. Full-Text Quantitative Benchmarks (`n = 162`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 10.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7969.0 words** | 6279.5–9487.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 9.9%** | 9.0–15.0 | Align with unbiased baseline (12.0w, 8.8%) |
| **Abstract Words / Sentences** | **172.0w / 7.0s** | 145.0–207.0 | Code URL in abstract: **1.9%** |
| **Index Terms Count** | **6.0 terms** | 5.0–7.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **1.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **22.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **994.5 words** | 761.8–1248.8 | Longer when Related Work is merged |
| **Numbered Equations** | **16.0 eqs** | 7.0–25.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.6% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **4.9% / 11.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **13.0 figs / 2.0 tabs** | Figs 10.0–17.0 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 0.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **210.0 words** | 150.5–314.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **34.0 / 26.4% / 40.1%** | 25.2–42.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
