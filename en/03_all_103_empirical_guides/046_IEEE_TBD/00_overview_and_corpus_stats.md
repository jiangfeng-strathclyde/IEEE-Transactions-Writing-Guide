# IEEE Transactions on Big Data (TBD): Journal Profile & 71-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TBD (**867 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **71** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 58, 'oa_hal': 12, 'oa_repo': 1}`; years: `{'2016': 4, '2017': 4, '2018': 7, '2019': 2, '2020': 4, '2021': 5, '2022': 9, '2023': 6, '2024': 12, '2025': 8, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#46` IEEE Transactions on Big Data (TBD)
- **Positioning & Sponsoring Society**: Big data flagship jointly founded by the IEEE Computer Society and partner societies (active), dedicated to **methods, systems, and interdisciplinary large-scale empirics across the big data lifecycle**.
- **Reviewer Taste in One Sentence**: Reviewers ask one central question—**"Where exactly does 'Big Data' (massive Volume, high-speed Velocity, multi-source Variety, noisy Veracity) manifest in your problem?"** If your method works just as well on a small table with a few thousand rows, it does not belong in TBD.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultra-Large-Scale Data Management & Parallel Mining**: Distributed streaming sketches, approximate search over massive high-dimensional data, cross-modal/cross-institutional data fusion, and federated big data analytics.
  2. **Deep Empirics in Urban, Healthcare, Financial & Scientific Big Data**: Mining macroscopic patterns from real hundred-million-scale trajectories, EHRs, power grids, or social logs while distilling generalizable spatiotemporal, graph, or LLM data-processing frameworks.
  3. **Big Data Quality, Privacy & Fair Governance**: Deduplication and cleaning, synthetic big data generation, distributed privacy compliance, and data asset pricing.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; requires `Related Work`; experimental hard currency relies on **genuinely large real-world datasets + explicit data-scale/throughput/memory scaling curves + complete ablation and baseline comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Using only small toy public datasets of a few thousand rows that bear no relation to "Big Data"; (2) Pure domain data-analysis reports without distilling transferable data algorithms or systems methodology.
- **Sibling Routing**: Core database algorithms & deep complexity theory → **TKDE**; low-level multi-node parallel cluster systems → **TPDS**; computational social science & crowd behavior → **TCSS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 71-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=71`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **41.0%** | 49.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **50.0 refs** | 53.0 refs | Target the unbiased population median (`50.0` references) |
| **Recent CC-OA Share** | 5.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (49), `graph` (33), `network` (19), `detection` (16), `networks` (14), `neural` (13), `representation` (13), `recommendation` (13), `clustering` (13), `contrastive` (12), `multimodal` (11), `federated` (11), `temporal` (10), `information` (10), `knowledge` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 71`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–19.5 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10971.0 words** | 9366.0–13403.0 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 49.3%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 41.0%) |
| **Abstract Words / Sentences** | **192.5w / 8.0s** | 156.0–219.5 | Code URL in abstract: **5.7%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **71.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1705.0 words** | 1019.0–1822.5 | Longer when Related Work is merged |
| **Numbered Equations** | **12.0 eqs** | 5.5–22.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **21.1% / 16.9%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **49.3% / 67.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 5.0 tabs** | Figs 5.5–11.0 · Tabs 2.8–7.2 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **31.0% / 38.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **196.0 words** | 147.0–294.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **53.0 / 34.4% / 57.6%** | 42.0–70.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
