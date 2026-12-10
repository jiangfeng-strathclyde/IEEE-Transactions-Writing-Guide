# IEEE Transactions on Intelligent Vehicles (TIV): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TIV (**1,507 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 121, 'oa_hal': 23, 'oa_repo': 6}`; years: `{'2020': 4, '2021': 9, '2022': 19, '2023': 34, '2024': 64, '2025': 11, '2026': 9}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#2` IEEE Transactions on Intelligent Vehicles (TIV)
- **Positioning & Sponsoring Society**: Dedicated journal for intelligent vehicles and autonomous driving sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active and tightly aligned with the core L3–L5 autonomous driving technology stack.
- **Reviewer Taste in One Sentence**: Anchored on **"ego-vehicle intelligence and driving safety closed loops"**—whether the work tackles multimodal perception (BEV/Occupancy), interaction intent prediction, end-to-end autonomous driving, or extreme-condition chassis control and V2X cooperation, reviewers always ask: **"Under real long-tail hazardous scenarios (Corner Cases) and real-time compute constraints, how does the closed-loop safety performance hold up?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **End-to-End Autonomous Driving & Closed-Loop Planning/Control**: Overcoming compounding errors in open-loop imitation learning by combining world models, safety guardrails (CBF/MPC), and foundation-model reasoning to solve long-tail interactive games.
  2. **On-Board Multi-Sensor Robust Perception & Localization**: LiDAR–radar–camera fusion under extreme rain/fog/snow or sensor failure, 4D occupancy grid prediction, and HD mapping.
  3. **Human–Machine Co-Driving, Platooning & High-Dynamic Chassis Control**: Stability control on low-friction/extreme-adhesion roads, cooperative lane changing in mixed traffic flow, and smooth authority takeover.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency consists of **closed-loop simulation evaluation (CARLA / nuPlan / Waymax—reporting only open-loop L2 errors is strictly unacceptable!) + authoritative public autonomous driving datasets (nuScenes / Waymo / Argoverse) + collision rate / comfort / real-time millisecond inference latency**, with **Real-Vehicle Experiments** providing a massive boost.
- **High-Frequency Rejection Red Lines**: (1) Planning/control papers that only fit open-loop trajectories or run toy 2D point-mass simulations while ignoring vehicle dynamics constraints and interactive closed loops; (2) Generic image object detectors mechanically swapped onto KITTI without autonomous-driving-specific design.
- **Sibling Routing**: Macro road-network traffic flow and traffic signal dispatch → **TITS**; V2X wireless physical-layer communications → **TVT**; EV powertrain/battery/motor hardware → **TTE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **33.5%** | 44.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **43.0 refs** | 49.0 refs | Target the unbiased population median (`43.0` references) |
| **Recent CC-OA Share** | 8.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`vehicles` (59), `intelligent` (42), `autonomous` (39), `vehicle` (32), `control` (28), `information` (24), `notice` (22), `retraction` (22), `driving` (18), `learning` (18), `detection` (14), `publication` (12), `table` (12), `contents` (12), `electric` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 12.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9938.0 words** | 8344.8–11854.8 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 44.0%** | 9.0–13.0 | Align with unbiased baseline (11.0w, 33.5%) |
| **Abstract Words / Sentences** | **193.0w / 8.0s** | 165.5–217.5 | Code URL in abstract: **17.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **54.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **20.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1075.0 words** | 861.0–1366.0 | Longer when Related Work is merged |
| **Numbered Equations** | **15.0 eqs** | 9.0–28.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **16.0% / 14.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **32.7% / 58.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 4.0 tabs** | Figs 7.0–12.0 · Tabs 3.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **32.7% / 33.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **224.0 words** | 159.0–345.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **49.0 / 41.8% / 63.7%** | 39.0–68.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
