# IEEE Transactions on Device and Materials Reliability (TDMR): Journal Profile & 26-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TDMR (**427 total**, auditing the latest **398** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **26** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 18, 'oa_repo': 4, 'oa_arxiv': 4}`; years: `{'2016': 1, '2017': 2, '2018': 2, '2019': 4, '2020': 2, '2022': 3, '2023': 1, '2024': 4, '2025': 3, '2026': 4}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#84` IEEE Transactions on Device and Materials Reliability (TDMR)
- **Positioning & Sponsoring Society**: Jointly sponsored by IEEE EDS and the Reliability Society — the **dedicated authoritative journal for semiconductor device and microelectronic materials reliability**, active and healthy.
- **Reviewer Taste in One Sentence**: Unlike macro-level system maintenance (TR), TDMR locks fiercely onto **why micron/nanoscale semiconductor devices and interconnect materials undergo microscopic physical degradation and failure over time under high temperature, high electric field, high current, or space radiation**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Advanced Logic & Power Semiconductor Degradation Physics**: BTI, HCI, and TDDB in GAA/FinFETs; dynamic $R_{on}$ degradation, short-circuit ruggedness, and gate-oxide reliability in SiC/GaN power devices.
  2. **Emerging Memory, Interconnect & Packaging Micro-Failures**: Endurance and retention degradation in RRAM/FeFET/MRAM, electromigration (EM), solder-joint thermomechanical fatigue, and ESD physical protection.
  3. **Space & Terrestrial Radiation Reliability**: Physical modeling and hardening evaluation of parameter drift induced by Single-Event Effects (SEE) and Total Ionizing Dose (TID).
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–11 pages; hard currency includes **accelerated stress aging curves (time evolution of $V_{th}$, $I_{on}$, $R_{on}$ under thermal/voltage/pulse stress) + activation energy / trap-kinetics physical modeling + Weibull statistical lifetime extrapolation verification**.
- **High-Frequency Rejection Red Lines**: ① Purely curve-fitting degradation data without explaining microscopic defect/carrier physics; ② Lacking real accelerated stress tests or physical failure analysis (PFA).
- **Sister-Journal Routing**: Novel device architectures and nominal electrical performance go to **TED**; macro-system/software reliability statistics go to **TR**; thermomechanical packaging engineering goes to **TCPMT**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 26-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=398`) | Legal OA Full-Text Corpus (`n=26`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **9.5%** | 23.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **30.0 refs** | 30.0 refs | Target the unbiased population median (`30.0` references) |
| **Recent CC-OA Share** | 3.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`reliability` (77), `sic` (40), `device` (37), `degradation` (36), `voltage` (29), `effects` (28), `gan` (27), `mosfets` (26), `power` (26), `modeling` (25), `materials` (25), `sub` (23), `mosfet` (22), `devices` (21), `stress` (21)

---

## 3. Full-Text Quantitative Benchmarks (`n = 26`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 10.0–12.8 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7015.0 words** | 5974.8–8611.2 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 23.1%** | 10.0–14.0 | Align with unbiased baseline (13.0w, 9.5%) |
| **Abstract Words / Sentences** | **161.0w / 7.0s** | 134.0–205.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.8–6.2 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **14.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **19.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **827.0 words** | 584.0–994.0 | Longer when Related Work is merged |
| **Numbered Equations** | **4.0 eqs** | 2.0–6.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **3.8% / 3.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **3.8% / 19.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 2.5 tabs** | Figs 8.0–14.8 · Tabs 1.2–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 3.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **265.0 words** | 204.2–345.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **30.0 / 23.5% / 35.9%** | 23.0–37.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
