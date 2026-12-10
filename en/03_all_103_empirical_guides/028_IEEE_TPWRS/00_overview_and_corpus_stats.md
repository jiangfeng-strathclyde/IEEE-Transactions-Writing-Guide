# IEEE Transactions on Power Systems (TPWRS): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TPWRS (**1,634 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 180, 'oa_hal': 37, 'oa_repo': 3}`; years: `{'2018': 8, '2019': 27, '2020': 29, '2021': 20, '2022': 22, '2023': 19, '2024': 54, '2025': 26, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#28` IEEE Transactions on Power Systems (TPWRS)
- **Positioning & Sponsoring Society**: IEEE PES's oldest and most prestigious **#1 crown journal in power systems**—active, holding a stature in power engineering analogous to TAC in control and TSP in signal processing.
- **Reviewer Mindset in One Sentence**: Exacting scrutiny of **"bulk-grid physical essence + rigorous mathematical programming / dynamical systems theory + computational scalability on large-scale grids."** Reviewers only respect hard-core breakthroughs capable of handling the nonconvexity of AC power flow, strong nonlinear transient stability, and strict $N-1$ security criteria across thousands of buses.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Large-Scale Grid Mathematical Optimization & Physics-Guided Learning**: Tightened convex relaxations and feasibility guarantees for AC Optimal Power Flow (AC-OPF), accelerated decomposition for large-scale Security-Constrained Unit Commitment (SCUC), and physics-informed ML dispatch with strict physical feasibility guarantees.
  2. **Stability Analysis & Control of Modern Inverter-Dominated Power Systems**: Wideband/subsynchronous oscillation mechanisms under high power-electronics penetration, and large-disturbance transient angle/voltage stability region estimation (Lyapunov / Koopman / differential-algebraic equations, DAEs).
  3. **Extreme-Event Grid Resilience & Bulk Transmission Planning**: Two-stage stochastic preventive-restoration planning under extreme weather, and coordinated operation of large hybrid AC/DC grids across regions.
- **Typical Structure & Make-or-Break Evidence**: 10–13 pages (every sentence counts; standalone Related Work is very rare). Make-or-break currency includes **rigorous power-system DAE/AC-OPF mathematical formulations + theoretical proofs of optimality, feasibility, or convergence + large-scale standard IEEE / PEGASE / ActivSg benchmarks (do not stop at 14/39-bus systems—validate scalability on 118/300/2000+ buses!)**.
- **High-Frequency Rejection Red Lines**: (1) **Running simple metaheuristics / swarm intelligence on approximate DC-OPF or 9/14-bus toy networks** (instant rejection); (2) Pure black-box AI dispatch that cannot guarantee 100% satisfaction of physical power-flow equations and security inequalities; (3) Distribution/microgrid topics (route to TSG) or power-economics policy topics (route to TEMPR).
- **Sibling Routing**: Active distribution/microgrids go to **TSG**; high-renewable generation characteristics go to **TSTE**; protective relaying and HV equipment go to **TPWRD**; market/regulatory policy goes to **TEMPR**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.5 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **14.8%** | 15.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **37.0 refs** | 36.0 refs | Target the unbiased population median (`37.0` references) |
| **Recent CC-OA Share** | 4.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (156), `distribution` (54), `control` (46), `flow` (46), `frequency` (45), `stability` (44), `energy` (38), `optimization` (28), `considering` (24), `networks` (23), `network` (23), `distributed` (22), `load` (22), `estimation` (22), `learning` (22)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 10.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8575.0 words** | 7172.0–9935.8 | Keep high information density |
| **Title Words / Colon %** | **11.5w / 15.5%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 14.8%) |
| **Abstract Words / Sentences** | **169.0w / 7.0s** | 141.0–196.0 | Code URL in abstract: **0.9%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.5 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **6.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **12.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1131.0 words** | 863.0–1461.0 | Longer when Related Work is merged |
| **Numbered Equations** | **23.0 eqs** | 15.0–33.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **32.7% / 27.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **32.3% / 30.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 3.0 tabs** | Figs 6.0–12.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **2.3% / 16.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **221.0 words** | 151.5–322.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **36.0 / 32.1% / 50.0%** | 28.0–46.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
