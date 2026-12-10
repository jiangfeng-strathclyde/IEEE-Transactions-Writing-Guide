# IEEE Transactions on Evolutionary Computation (TEVC): Journal Profile & 106-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TEVC (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **106** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 26, 'oa_arxiv': 70, 'oa_repo': 10}`; years: `{'2016': 5, '2017': 3, '2018': 5, '2019': 7, '2020': 8, '2021': 11, '2022': 12, '2023': 11, '2024': 15, '2025': 19, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#4` IEEE Transactions on Evolutionary Computation (TEVC)
- **Positioning & Sponsoring Society**: The undisputed #1 journal in evolutionary computation and metaheuristic optimization, sponsored by the IEEE Computational Intelligence Society (CIS) (active and healthy), renowned across the optimization community for its review standards and mathematical/experimental rigor.
- **Reviewer Taste in One Sentence**: Flatly rejects "animal-name bio-inspired swarm papers" (e.g., yet another whale/penguin optimizer); reviewers only accept **genuinely new evolutionary mechanisms that reveal search-space geometry and break fundamental bottlenecks in high-dimensional, many-objective, expensive, dynamic, or constrained combinatorial optimization**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Large-Scale / Many-Objective / Complex-Constrained Pareto Front Breakthroughs**: Tackling high-dimensional variable coupling (LSGO), irregular Pareto fronts, and traversing large infeasible regions.
  2. **Data-Driven Surrogate-Assisted Evolutionary Optimization (SAEA)**: Low-sample-complexity surrogate models and acquisition criteria for expensive black-box simulations (aerodynamic design, circuits, HPO/NAS).
  3. **Learning/LLM + Evolutionary Synergy (LLM + EC / Meta-Black-Box Optimization)**: Leveraging learning models or LLMs to automatically evolve heuristic operators, hyper-heuristics, or transfer evolutionary knowledge.
  4. **Theoretical Analysis of Evolutionary Algorithms**: Expected running time bounds, convergence probability proofs, and population-diversity dynamics theorems.
- **Canonical Structure & Evidentiary Currency**: Typically 12–15 pages; standalone `Related Work` or `Background`; methods include clean pseudocode and complexity analysis. Experimental non-negotiables: **authoritative benchmark suites (CEC, DTLZ, WFG, MaF, BBOB) + mean and std over 30 independent runs + non-parametric statistical significance tests (Wilcoxon rank-sum / Friedman test, annotated with `+ / - / ≈`) + at least one real-world engineering optimization case**.
- **High-Frequency Rejection Red Lines**: (1) Inventing a "novel natural organism metaphor" that is mathematically equivalent to a PSO/DE variant (instant desk/fast reject); (2) Failing to run 20–30 independent trials with statistical tests; (3) Comparing only against outdated baselines (e.g., vanilla NSGA-II) while omitting recent 2-year TEVC/TCYB SOTA.
- **Close-Sibling Routing**: Neural learning systems → **TNNLS**; fuzzy logic → **TFS**; control-theoretic & multi-agent cooperative control → **TCYB**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 106-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=106`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 9.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 26.4% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 52.5 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 106`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 14.0–21.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11551.5 words** | 9075.0–13190.8 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 26.4%** | 7.0–11.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **188.5w / 8.0s** | 162.2–213.0 | Code URL in abstract: **8.8%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **39.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **20.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1165.0 words** | 929.0–1684.0 | Longer when Related Work is merged |
| **Numbered Equations** | **10.0 eqs** | 4.0–19.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **27.4% / 24.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **62.3% / 66.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 4.0 tabs** | Figs 5.0–10.0 · Tabs 2.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **12.3% / 38.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **344.0 words** | 241.0–501.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **52.5 / 25.9% / 37.9%** | 38.0–64.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
