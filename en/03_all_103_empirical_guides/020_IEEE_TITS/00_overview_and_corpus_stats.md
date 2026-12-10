# IEEE Transactions on Intelligent Transportation Systems (TITS): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TITS (**4,650 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 175, 'oa_hal': 44, 'oa_repo': 1}`; years: `{'2022': 14, '2023': 54, '2024': 60, '2025': 54, '2026': 38}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#20` IEEE Transactions on Intelligent Transportation Systems (TITS)
- **Positioning & Sponsoring Society**: The oldest and broadest **overall flagship for intelligent transportation systems** sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active (note: listed as "System" in some raw tables, officially "Systems").
- **Reviewer Taste in One Sentence**: Operates at a higher system altitude than a single vehicle, spanning the **full "Human–Vehicle–Road–Cloud–Network–City" intelligent transportation ecosystem**—from macro urban road-network spatiotemporal forecasting, regional signal timing, and ride-hailing/freight multimodal dispatch to rail/aviation/maritime ITS and connected automated traffic interaction.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **City-Scale Spatiotemporal Traffic Forecasting & Causal Anomaly Diagnosis**: Accurate network speed/flow/OD-demand prediction under missing sensors, holidays/incident disruptions, and cross-city zero-shot transfer.
  2. **Large-Scale Mixed Traffic Control & Dispatch Optimization**: Multi-intersection RL signal timing, smoothing control of mixed CAV + human-driven traffic flows, urban air mobility (UAM), and intermodal dispatch.
  3. **All-Weather Traffic Vision & Infrastructure Perception**: Roadside holographic perception, automatic traffic incident detection, V2X digital twins, and traffic safety risk early warning.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; standalone `Related Work` is standard; hard currency consists of **real large-scale urban traffic datasets (e.g., METR-LA, PEMS, NYC Taxi, NGSIM, HighD, or real road-network micro-simulation in SUMO/VISSIM) + multi-dimensional traffic engineering metrics (average delay, queue length, throughput, emissions/energy) + significance ablations and scalability analysis**.
- **High-Frequency Rejection Red Lines**: (1) Running a generic spatiotemporal GNN for a 0.3% nudge on stale PEMS04/08 without any traffic-physics insight (e.g., fundamental diagram, shockwave propagation, network causality); (2) Validating traffic control strategies only on a single intersection or 2 virtual lanes.
- **Sibling Routing**: Single-vehicle autonomous driving perception/planning/control details → **TIV**; vehicular wireless communications → **TVT**; generic spatiotemporal data mining → **TKDE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **42.5%** | 40.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **47.0 refs** | 50.0 refs | Target the unbiased population median (`47.0` references) |
| **Recent CC-OA Share** | 4.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (64), `autonomous` (48), `traffic` (46), `control` (45), `detection` (40), `driving` (39), `prediction` (39), `vehicle` (33), `reinforcement` (31), `vehicles` (30), `network` (29), `intelligent` (25), `transportation` (23), `trajectory` (23), `deep` (21)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.5 pages** | 12.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10324.0 words** | 8821.2–12252.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 40.9%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 42.5%) |
| **Abstract Words / Sentences** | **193.0w / 8.0s** | 172.0–222.0 | Code URL in abstract: **13.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **53.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **21.8%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1101.5 words** | 887.5–1466.5 | Longer when Related Work is merged |
| **Numbered Equations** | **15.0 eqs** | 9.0–27.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **13.2% / 12.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **37.3% / 53.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 5.0 tabs** | Figs 7.0–13.0 · Tabs 3.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **30.5% / 35.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **231.5 words** | 168.2–362.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **50.0 / 31.1% / 55.0%** | 40.0–66.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
