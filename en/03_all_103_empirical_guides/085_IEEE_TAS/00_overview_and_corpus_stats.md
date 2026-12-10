# IEEE Transactions on Applied Superconductivity (TAS): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAS (**2,920 total**, auditing the latest **399** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 77, 'oa_arxiv': 141, 'oa_repo': 2}`; years: `{'2019': 6, '2020': 14, '2021': 18, '2022': 19, '2023': 22, '2024': 71, '2025': 22, '2026': 48}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#85` IEEE Transactions on Applied Superconductivity (TAS)
- **Positioning & Sponsoring Society**: The sole core flagship of the IEEE Council on Superconductivity (CSC), active and healthy, deeply linked with ASC and MT conferences.
- **Reviewer Taste in One Sentence**: Covers both **large-scale high-current superconducting equipment (nuclear fusion tokamak magnets, high-energy physics accelerators, MRI magnets, HTS cables/motors) and weak-current superconducting electronics (Josephson junctions, SFQ logic, superconducting qubits, SNSPDs)**; the hard currency is **liquid-helium/liquid-nitrogen cryogenic measurements and physical verification of critical current, AC loss, and quench protection**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Field HTS (REBCO/Bi-2223) Magnets & Quench Protection**: Coupled electromagnetic-thermal-mechanical modeling of high-field no-insulation (NI) magnets, quench detection/protection, and accurate AC loss calculation/suppression.
  2. **Superconducting Power & Transportation Applications**: Superconducting fault current limiters (SFCL), all-superconducting aviation motors, maglev, and high-ampacity superconducting DC cables.
  3. **Superconducting Electronics & Quantum Devices**: Ultra-low-power RSFQ/AQFP logic circuits, SQUIDs, and high-efficiency SNSPD single-photon detectors.
- **Typical Writing Skeleton & Hard Evidence Currency**: 6–10 pages (concise and pragmatic); hard currency includes **cryogenic (4.2 K / 77 K, etc.) measured critical current $I_c(B, T)$, $n$-value, AC loss, magnetic field homogeneity, or high-frequency/noise measurements of superconducting circuits**, paired with multiphysics EM-thermal FEM verification.
- **High-Frequency Rejection Red Lines**: ① Ignoring core superconducting physics such as cryogenic thermal stability, mechanical strain degradation, or field-angle anisotropy; ② Pure conceptual proposals without cryogenic experiments or fine-grained EM-thermal coupled verification.
- **Sister-Journal Routing**: Quantum algorithms and fault-tolerant compilation systems go to **TQE**; conventional non-superconducting power equipment goes to **TEC / TPWRD**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=399`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **10.0%** | 15.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **21.0 refs** | 21.0 refs | Target the unbiased population median (`21.0` references) |
| **Recent CC-OA Share** | 8.3% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`superconducting` (83), `hts` (49), `rebco` (32), `magnetic` (28), `current` (27), `field` (27), `sub` (24), `development` (24), `magnet` (22), `coils` (21), `characterization` (21), `cryogenic` (21), `optimization` (20), `readout` (20), `coil` (19)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **6.0 pages** | 5.0–7.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **3877.5 words** | 3172.2–4820.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 15.0%** | 10.0–14.0 | Align with unbiased baseline (12.0w, 10.0%) |
| **Abstract Words / Sentences** | **163.5w / 7.0s** | 131.5–201.2 | Code URL in abstract: **0.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **0.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **32.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **532.5 words** | 369.5–730.8 | Longer when Related Work is merged |
| **Numbered Equations** | **4.0 eqs** | 2.0–11.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.5% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **0.0% / 2.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **6.0 figs / 2.0 tabs** | Figs 5.0–9.0 · Tabs 1.0–2.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 5.5%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **179.0 words** | 129.0–252.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **21.0 / 30.2% / 44.4%** | 15.0–29.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
