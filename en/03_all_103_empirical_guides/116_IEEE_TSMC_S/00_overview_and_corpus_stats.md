# IEEE Transactions on Systems, Man, and Cybernetics: Systems (TSMC:S): Journal Profile & 80-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSMC:S (**4,915 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **80** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 66, 'oa_hal': 12, 'oa_repo': 2}`; years: `{'2020': 7, '2021': 2, '2022': 12, '2023': 12, '2024': 15, '2025': 19, '2026': 13}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#116` IEEE Transactions on Systems, Man, and Cybernetics: Systems (TSMC: Systems)
- **Positioning & Sponsoring Society**: The orthodox core flagship of IEEE SMCS (formerly IEEE TSMC-Part A, forming the SMCS triumvirate alongside TCYB and THMS); active and consistently ranked among top systems engineering and control journals.
- **Reviewer Taste in One Sentence**: Spotlights **"Systems (Systems Engineering & Complex Large-Scale Systems)"**—valuing system modeling, supervisory control, scheduling optimization, fault diagnosis, and decision theory for large-scale complex engineering systems, discrete-event systems, cyber-physical-social systems, and multi-agent networks.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Discrete-Event Systems (DES) & Petri Net Supervisory Control**: Deadlock prevention in manufacturing systems, opacity security verification, diagnosability theory, and fault recovery.
  2. **Complex Large-Scale Systems & Multi-Agent Cooperative Optimization**: Distributed control, dynamic resource scheduling, game-theoretic decision-making, and resilience/robustness analysis for nonlinear/switched/stochastic complex networked systems.
  3. **Interdisciplinary Systems Engineering & Intelligent Decision-Making**: Modeling, evaluation, and multi-criteria group decision-making under uncertainty for complex industrial, energy, transportation, and supply-chain systems.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; balances theoretical theorems (stability / deadlock-freeness / convergence proofs) with system-level case simulations; emphasizes abstracting a **generally applicable system-theoretic framework** from concrete applications.
- **High-Frequency Rejection Red Lines**: (1) Remaining stuck at micro-level single-part/module tweaking without a "System-level" cooperative perspective or theoretical depth; (2) Stacking pure application case studies devoid of formal system models and mathematical proofs.
- **Sibling Routing**: Intelligent algorithms / neural-fuzzy cybernetics → **TCYB**; human-in-the-loop ergonomics/human factors → **THMS**; pure low-level control mathematics → **TAC**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 80-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=80`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **35.0%** | 27.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **47.0 refs** | 46.0 refs | Target the unbiased population median (`47.0` references) |
| **Recent CC-OA Share** | 4.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (60), `learning` (23), `nonlinear` (19), `optimization` (17), `attacks` (16), `survey` (16), `multiagent` (15), `information` (14), `reinforcement` (14), `cybernetics` (13), `man` (13), `event-triggered` (13), `distributed` (11), `estimation` (10), `networks` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 80`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 13.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10381.5 words** | 9112.0–11475.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 27.5%** | 9.0–13.2 | Align with unbiased baseline (11.0w, 35.0%) |
| **Abstract Words / Sentences** | **185.0w / 8.0s** | 162.0–218.0 | Code URL in abstract: **2.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **30.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **22.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1285.5 words** | 1018.8–1545.2 | Longer when Related Work is merged |
| **Numbered Equations** | **24.0 eqs** | 10.0–39.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **48.8% / 48.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **51.2% / 46.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 3.0 tabs** | Figs 6.0–12.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **8.8% / 18.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **265.0 words** | 172.5–377.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **46.0 / 25.8% / 43.5%** | 38.0–54.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
