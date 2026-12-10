# IEEE Transactions on Green Communications and Networking (TGCN): Journal Profile & 92-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TGCN (**704 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **92** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 68, 'oa_hal': 19, 'oa_repo': 5}`; years: `{'2017': 7, '2018': 10, '2019': 7, '2020': 6, '2021': 11, '2022': 9, '2023': 12, '2024': 10, '2025': 9, '2026': 11}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#34` IEEE Transactions on Green Communications and Networking (TGCN)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for green sustainable communications and networking, active, aligned with global carbon neutrality and 6G zero-power IoT.
- **One-Sentence Reviewer Taste**: **"Green / energy-efficiency / carbon-awareness cannot be an empty slogan!"** Reviewers strictly audit whether your **physical energy model is realistic and complete** (it must include static circuit power, nonlinear PA efficiency, compute/cooling/backhaul energy, or grid carbon intensity—never just transmit power $P_t$!).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Zero-Power & Energy-Harvesting Communications**: Backscatter communications, simultaneous wireless information and power transfer (SWIPT/WPT), nonlinear RF energy-harvesting circuit modeling, and battery-free IoT scheduling.
  2. **Green 6G & Carbon-Aware Compute-Network Co-Optimization**: Deep BS sleep strategies, renewable-powered (solar/wind microgrid) base stations, and carbon-footprint minimization for green-electricity-following edge computing / federated learning.
  3. **Multi-Dimensional EE–SE–Latency Pareto Optimization**: Ultra-large-scale antenna selection, energy-saving near-field beamforming, and green datacenter optical interconnects.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; core hard currency includes **rigorous multi-component power/carbon equations**, fractional programming (Dinkelbach / Quadratic Transform) EE derivations, and **energy efficiency (bits/Joule), total carbon emissions (kg CO₂), and QoS trade-off curves**; incorporating real grid carbon-intensity or PV generation traces is a major plus.
- **Frequent Rejection Red Lines**: ① Merely replacing "maximize rate" with "rate divided by transmit power" while ignoring real hardware static/computing power; ② Slapping on a "Green" label with no physical energy/carbon mechanism.
- **Sibling Routing**: For datacenter server/chip-level green computing, go to **TSUSC**; for general 6G wireless optimization, go to **TWC**; for pure power-grid renewable microgrids, go to **TSTE / TSG**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 92-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=92`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **23.0%** | 30.4% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **40.0 refs** | 40.5 refs | Target the unbiased population median (`40.0` references) |
| **Recent CC-OA Share** | 6.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (44), `energy-efficient` (30), `communication` (23), `energy` (23), `optimization` (21), `joint` (19), `communications` (17), `wireless` (17), `learning` (16), `power` (16), `beamforming` (15), `iot` (15), `green` (14), `estimation` (13), `uav` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 92`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–28.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10081.5 words** | 8971.8–11509.5 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 30.4%** | 9.0–13.0 | Align with unbiased baseline (11.0w, 23.0%) |
| **Abstract Words / Sentences** | **197.0w / 8.0s** | 177.0–222.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **24.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **10.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1341.0 words** | 1094.2–1764.5 | Longer when Related Work is merged |
| **Numbered Equations** | **39.0 eqs** | 23.0–53.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **45.7% / 44.6%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **56.5% / 70.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 2.0 tabs** | Figs 7.0–11.2 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 8.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **214.5 words** | 162.0–271.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.5 / 41.5% / 64.3%** | 32.0–50.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
