# IEEE Transactions on Control Systems Technology (TCST): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCST (**706 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 71, 'oa_arxiv': 77, 'oa_repo': 2}`; years: `{'2019': 3, '2020': 26, '2021': 21, '2022': 16, '2023': 22, '2024': 27, '2025': 22, '2026': 13}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#71` IEEE Transactions on Control Systems Technology (TCST)
- **Positioning & Sponsoring Society**: The other core flagship of IEEE CSS (forming CSS's "Theory + Engineering" twin pillars alongside TAC); active.
- **Reviewer Taste in One Sentence**: **"Make advanced control theory actually run on hardcore physical plants!"** TCST is the highest-honor venue for translating control theory into high-end engineering (aerospace, autonomous driving, wind/power grids, semiconductor lithography, robotics, chemical reactors, biomedical devices)—**requiring both rigorous control-theoretic foundations and proof of real-time computational feasibility, robustness, and measured gains on real hardware or high-fidelity industrial-grade models**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Deployment of Advanced MPC & Safety-Critical Control**: Real-time millisecond embedded explicit/stochastic/learning-based MPC, and online collision-avoidance validation of Control Barrier Functions (CBF) on real UAVs, UGVs, or manipulators.
  2. **High-Precision Control of Complex Industrial & Energy Equipment**: Electrochemical-model-based online state estimation and fast-charging control for Li-ion batteries, wind-turbine load mitigation, magnetic levitation, and precision motion stages.
  3. **Engineering of Data-Driven Identification, Fault Tolerance & Active Disturbance Rejection**: Online system identification under model mismatch, actuator faults, and measurement noise with hardcore testbench benchmark comparisons.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–14 pages; core hard currency is **accurate physical plant modeling and parameter identification + rigorous control-law design (with stability/feasibility guarantees) + real physical testbed experimental results (or industrial-grade high-fidelity validation) + profiling of per-step millisecond computation time on embedded controllers**.
- **High-Frequency Rejection Red Lines**: (1) **Only abstract first/second-order toy numerical simulations $\dot{x}=Ax+Bu$** (direct rejection—violates TCST's "Technology" mandate!); (2) Proposing a complex optimal control law that takes seconds to solve while claiming applicability to millisecond real-time mechatronic systems.
- **Sibling Routing**: Pure math theorems with no physical plant → **TAC**; mechanical structure innovation → **TMECH**; power electronics converters → **TPEL / TIE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **22.5%** | 18.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **36.0 refs** | 37.0 refs | Target the unbiased population median (`36.0` references) |
| **Recent CC-OA Share** | 15.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (108), `predictive` (26), `vehicles` (15), `autonomous` (14), `data-driven` (13), `management` (11), `distributed` (10), `energy` (10), `applications` (10), `tracking` (9), `estimation` (9), `fault` (9), `constraints` (8), `planning` (8), `barrier` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9458.5 words** | 6930.8–10989.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 18.0%** | 10.0–13.0 | Align with unbiased baseline (12.0w, 22.5%) |
| **Abstract Words / Sentences** | **156.0w / 7.0s** | 126.0–200.5 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **3.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **10.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1195.5 words** | 979.0–1540.0 | Longer when Related Work is merged |
| **Numbered Equations** | **38.0 eqs** | 26.0–53.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **68.0% / 54.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **24.7% / 28.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 2.0 tabs** | Figs 8.0–13.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 12.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **220.0 words** | 156.5–299.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **37.0 / 19.1% / 33.3%** | 31.0–47.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
