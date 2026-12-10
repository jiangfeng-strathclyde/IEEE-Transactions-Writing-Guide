# IEEE Transactions on Sustainable Computing (TSUSC): Journal Profile & 25-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSUSC (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **25** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 13, 'oa_repo': 2, 'oa_hal': 10}`; years: `{'2017': 1, '2018': 2, '2019': 1, '2020': 1, '2022': 2, '2023': 6, '2024': 2, '2025': 4, '2026': 6}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#72` IEEE Transactions on Sustainable Computing (TSUSC)
- **Positioning & Sponsoring Society**: Core flagship for sustainable computing founded by the IEEE Computer Society (active), directly addressing the global AI compute energy crisis and carbon-neutrality mandates.
- **Reviewer Taste in One Sentence**: Elevates **"energy efficiency, carbon footprint (both operational carbon and hardware embodied carbon), thermal management, and e-waste lifecycle"** to first-class citizens equal to or above raw computational performance!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Carbon-Aware Data Centers & Green AI Scheduling**: Dynamic scheduling of LLM training/inference jobs coupled with spatiotemporal grid carbon intensity and wind/solar forecasts, alongside DVFS and liquid cooling / waste-heat recovery co-optimization.
  2. **Low-Carbon Hardware Architectures & Embodied Carbon Optimization**: Lifetime extension and reuse of aging heterogeneous servers, Chiplet manufacturing embodied-carbon modeling, and batteryless intermittent computing for edge/IoT.
  3. **Green Software Engineering & Energy Benchmarks**: Quantifying real joule-level energy and carbon trade-offs across algorithms, programming languages, model compression, and data pipelines.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency requires **real hardware power/temperature measurements (RAPL, NVML, external power meters) + simulations or field tests driven by real grid carbon-intensity databases (Electricity Maps / WattTime) + crisp "Energy/Carbon vs. Performance/Tail-Latency" Pareto frontier plots**.
- **High-Frequency Rejection Red Lines**: (1) Slapping a "Sustainable" title onto ordinary energy-saving scheduling without accurate hardware power/thermal/carbon models or real energy/carbon-intensity data; (2) Ignoring cooling power overhead (PUE) or performance degradation penalties.
- **Sibling Routing**: Green cellular base stations & communication networks → **TGCN**; renewable power grid dispatch → **TSTE**; standard cloud performance scheduling → **TCC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 25-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=25`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 12.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 44.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 46.5 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 25`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 13.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10493.0 words** | 9782.0–11565.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 44.0%** | 9.0–13.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **184.0w / 7.5s** | 147.5–211.8 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **61.5%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **15.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1710.0 words** | 939.0–1792.5 | Longer when Related Work is merged |
| **Numbered Equations** | **16.0 eqs** | 3.8–23.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **12.0% / 8.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **44.0% / 76.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 5.0 tabs** | Figs 6.0–10.0 · Tabs 3.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **4.0% / 44.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **276.0 words** | 187.5–355.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **46.5 / 30.6% / 55.0%** | 38.8–55.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
