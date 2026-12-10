# IEEE Transactions on Emerging Topics in Computing (TETC): Journal Profile & 71-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TETC (**833 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **71** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 51, 'oa_hal': 15, 'oa_repo': 5}`; years: `{'2016': 6, '2018': 1, '2019': 3, '2020': 1, '2021': 8, '2022': 14, '2023': 11, '2024': 9, '2025': 8, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#48` IEEE Transactions on Emerging Topics in Computing (TETC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's flagship for frontier computing crossovers (active), designed to capture **emerging computing architectures and cross-disciplinary paradigms that are not yet rigidified but will define the next decade**.
- **Reviewer Taste in One Sentence**: Enthusiastically welcomes **"cross-layer hardware–software co-designed emerging computing paradigms"**—such as Computing-in-Memory (CIM), neuromorphic spiking computing, approximate computing, DNA/biocomputing, edge LLM inference architectures, and secure emerging computing.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Non-von Neumann & Novel Hardware Computing Paradigms**: Accuracy–energy–robustness co-design for RRAM/ferroelectric CIM, photonic computing, and stochastic computing.
  2. **Edge / Ubiquitous Emerging Intelligence**: Ultra-low-bit inference on severely resource-constrained IoT devices, event-driven neuromorphic perception, and embodied edge computing.
  3. **Frontier Crossover Computing Systems**: Quantum–classical hybrid computing systems, sustainable/reversible computing, and emerging hardware security primitives.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; the Introduction must clearly articulate the paradigm's "emerging" frontier and cross-layer bottlenecks; hard currency is **cross-layer quantitative evaluation (algorithmic accuracy + architectural cycle-level simulation / energy / area / throughput trade-offs using e.g. NeuroSim, gem5, or FPGA prototypes)**.
- **High-Frequency Rejection Red Lines**: (1) Submitting conventional CPU algorithms or standard deep learning models lacking forward-looking "Emerging Computing" novelty; (2) Discussing only software algorithms or only device physics without end-to-end computing-system-level benefit evaluation.
- **Sibling Routing**: Conventional processor microarchitecture → **TC**; pure AI chip circuit design → **TCASAI / TVLSI**; pure quantum engineering → **TQE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 71-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=71`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **39.0%** | 35.2% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **42.0 refs** | 40.0 refs | Target the unbiased population median (`42.0` references) |
| **Recent CC-OA Share** | 11.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (28), `computing` (20), `detection` (16), `networks` (15), `federated` (14), `edge` (12), `neural` (12), `network` (11), `quantum` (10), `graph` (9), `training` (8), `architecture` (8), `scheduling` (7), `privacy-preserving` (7), `through` (7)

---

## 3. Full-Text Quantitative Benchmarks (`n = 71`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.5–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10553.0 words** | 9393.5–12375.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 35.2%** | 8.0–12.0 | Align with unbiased baseline (10.0w, 39.0%) |
| **Abstract Words / Sentences** | **194.5w / 8.0s** | 170.0–208.5 | Code URL in abstract: **1.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **64.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **26.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1730.0 words** | 1165.0–1813.0 | Longer when Related Work is merged |
| **Numbered Equations** | **6.0 eqs** | 4.0–11.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **15.5% / 12.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **43.7% / 54.9%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 4.0 tabs** | Figs 7.0–12.5 · Tabs 3.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **7.0% / 39.4%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **229.5 words** | 187.2–288.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.0 / 31.2% / 49.1%** | 32.0–45.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
