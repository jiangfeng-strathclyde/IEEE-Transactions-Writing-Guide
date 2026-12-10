# IEEE Transactions on AgriFood Electronics (TAFE): Journal Profile & 4-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAFE (**258 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **4** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 4}`; years: `{'2024': 1, '2025': 1, '2026': 2}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#96` IEEE Transactions on AgriFood Electronics (TAFE) [Recent New Journal]
- **Positioning & Sponsoring Society**: Newly launched flagship dedicated to **electronics hardware across the entire agriculture and food value chain**, jointly founded by IEEE CASS, Sensors Council, RAS, and other societies, active, directly serving smart agriculture, food safety, and sustainable development.
- **Reviewer Taste in One Sentence**: Zero tolerance for pure-software fluff like "running a standard CNN on PlantVillage leaf images"! The soul of TAFE is **`Electronics` (circuits, low-power sensors, edge hardware, wirelessly powered nodes, spectroscopic/impedance/ultrasonic non-destructive testing instruments, and agricultural robotics electronic systems)**—and it must survive the real-world gauntlet of **high field humidity, temperature swings, soil/mud, and ultra-low-cost deployment**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Precision Agriculture Ultra-Low-Power Sensing & Battery-Free IoT**: In-situ electrochemical sensing front-ends for soil moisture/nutrients, flexible wearable leaf patches for plant electrophysiology, and solar/soil-microbial-fuel-cell energy-harvesting circuits.
  2. **Rapid Non-Destructive Quality Inspection Electronics for Agricultural & Food Products**: Portable NIR/THz/dielectric-spectroscopy/e-nose integrated hardware circuits, smart cold-chain freshness RFID tags, and real-time edge sorting hardware.
  3. **Smart Greenhouse, Livestock & Field Robotics Sensing Electronics**: Harsh-weather-resilient multi-sensor fusion hardware for agricultural machinery and wearable livestock health-monitoring collar electronics.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–13 pages; hard currency consists of **complete electronic circuit/sensor/embedded hardware system design + quantitative power/cost/accuracy/interference-immunity metrics + real field trials on farmland, greenhouses, or actual food samples**.
- **High-Frequency Rejection Red Lines**: (1) Pure computer-vision deep learning classifying public plant/fruit photos with zero circuit, sensor, or hardware system contribution (direct Desk Reject!); (2) Ideal laboratory simulations lacking real agricultural products, soil, or field measurements.
- **Sibling Routing**: For general precision metrology instrumentation, route to **TIM**; for pure field agriculture/forestry robot navigation and control, route to **T-FR**; for general consumer devices, route to **TCE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 4-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=4`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **29.5%** | 25.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **38.0 refs** | 40.5 refs | Target the unbiased population median (`38.0` references) |
| **Recent CC-OA Share** | 14.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`detection` (41), `monitoring` (22), `agriculture` (20), `plant` (19), `network` (18), `learning` (17), `estimation` (13), `precision` (12), `soil` (12), `prediction` (11), `smart` (11), `real-time` (11), `agricultural` (10), `deep` (10), `spectroscopy` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 4`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 12.0–12.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8512.5 words** | 8044.2–9150.8 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 25.0%** | 11.0–12.5 | Align with unbiased baseline (12.0w, 29.5%) |
| **Abstract Words / Sentences** | **243.5w / 10.5s** | 219.2–267.5 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **4.5 terms** | 3.0–6.2 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **50.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **50.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1120.0 words** | 1097.2–1174.0 | Longer when Related Work is merged |
| **Numbered Equations** | **7.0 eqs** | 6.5–8.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **50.0% / 75.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.5 figs / 7.0 tabs** | Figs 6.8–10.5 · Tabs 5.8–9.2 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **50.0% / 25.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **264.0 words** | 176.8–434.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.5 / 70.2% / 78.4%** | 38.8–46.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
