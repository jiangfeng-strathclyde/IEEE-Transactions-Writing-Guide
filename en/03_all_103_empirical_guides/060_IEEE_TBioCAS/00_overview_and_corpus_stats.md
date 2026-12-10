# IEEE Transactions on Biomedical Circuits and Systems (TBioCAS): Journal Profile & 30-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TBioCAS (**375 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **30** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 21, 'oa_repo': 3, 'oa_hal': 6}`; years: `{'2016': 2, '2018': 3, '2019': 4, '2020': 4, '2021': 3, '2022': 2, '2023': 2, '2024': 6, '2025': 2, '2026': 2}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#60` IEEE Transactions on Biomedical Circuits and Systems (TBioCAS)
- **Positioning & Sponsoring Society**: Co-sponsored by IEEE CASS and EMBS, the **undisputed #1 top journal for biomedical integrated circuits and microsystems**, active.
- **Reviewer Taste in One Sentence**: **"Extreme circuit power efficiency & microvolt-level noise performance × stringent biological safety and real biological interface validation"!** The chip must not only sip power (microwatt-level) with ultra-low noise (microvolt-level input-referred noise), but also withstand **electrode-tissue impedance drift, motion artifacts, biological tissue thermal rise limits (<1°C), and human electromagnetic safety standards (SAR)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Implantable Brain-Computer Interfaces & Closed-Loop Neuromodulation Chips**: High-channel-count (hundreds/thousands of channels) ultra-low-noise neural recording AFEs, on-chip spike compression/real-time seizure detection & decoding, and charge-balanced safe electrical stimulators.
  2. **Wearable/Unobtrusive Biosensing & Electrochemical Microsystems**: High-CMRR dry-electrode ECG/EEG/EMG front-ends, and CMOS sensing chips for impedance spectroscopy, bio-fluorescence, or microfluidics.
  3. **Implantable Wireless Power Transfer (WPT) & High-Speed Low-Power In-Body Communication**: Trans-tissue ultrasonic, inductive, or human-body-coupled (HBC) simultaneous power and data transfer circuits.
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–13 pages; hard currency consists of **an actual taped-out chip (Die Photo + full schematics + measured noise spectral density/CMRR/NEF/PEF) + saline/phantom/ex-vivo tissue or animal/human in-vivo validation (In-vitro / In-vivo Validation) + an FoM comparison table against recent JSSC/ISSCC/TBioCAS chips**.
- **High-Frequency Rejection Red Lines**: (1) Pure software AI classification of biomedical signals with zero circuit or hardware system design (belongs in JBHI/TBME); (2) Chip designs ignoring electrode offset voltage, charge-balancing safety, or tissue temperature rise constraints; (3) Ideal circuit simulations only, with neither tape-out nor board-level biological measurements.
- **Sibling Routing**: For pure biomedical signal software algorithms, route to **TBME / JBHI**; for pure BCI rehabilitation paradigm experiments, route to **TNSRE**; for general non-biomedical chips, route to **TCAS-I**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 30-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=30`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **11.0%** | 23.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **41.0 refs** | 45.5 refs | Target the unbiased population median (`41.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`neural` (35), `circuits` (30), `wireless` (24), `biomedical` (22), `information` (22), `wearable` (15), `monitoring` (14), `channel` (14), `power` (13), `publication` (11), `table` (11), `contents` (11), `society` (11), `stimulation` (11), `recording` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 30`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9342.0 words** | 8371.8–12144.8 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 23.3%** | 9.2–14.0 | Align with unbiased baseline (12.0w, 11.0%) |
| **Abstract Words / Sentences** | **203.0w / 8.0s** | 156.2–230.8 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **6.0 terms** | 5.0–8.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **10.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **30.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1122.0 words** | 842.0–1361.0 | Longer when Related Work is merged |
| **Numbered Equations** | **9.0 eqs** | 3.0–16.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **6.7% / 50.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **13.0 figs / 3.0 tabs** | Figs 8.0–17.0 · Tabs 1.2–4.8 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **3.3% / 16.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **200.0 words** | 125.0–251.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.5 / 38.4% / 56.2%** | 37.0–56.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
