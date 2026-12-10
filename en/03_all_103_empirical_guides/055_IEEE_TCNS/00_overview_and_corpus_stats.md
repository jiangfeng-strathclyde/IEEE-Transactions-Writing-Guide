# IEEE Transactions on Control of Network Systems (TCNS): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCNS (**709 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 114, 'oa_hal': 34, 'oa_repo': 2}`; years: `{'2018': 9, '2019': 18, '2020': 16, '2021': 13, '2022': 15, '2023': 11, '2024': 29, '2025': 24, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#55` IEEE Transactions on Control of Network Systems (TCNS)
- **Positioning & Sponsoring Society**: Core theoretical flagship for networked control led by IEEE CSS in partnership with ComSoc/SPS and other societies; active, with mathematical standards closely trailing TAC.
- **Reviewer Taste in One Sentence**: **A dual threshold of "Graph Theory / Network Topology + Rigorous Control and Game Dynamics Theorems"!** Problems must stem from **how local interactions over a networked interconnection give rise to global control, optimization, or game-theoretic behavior**—non-networked single-plant control problems are rejected.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Distributed Optimization & Multi-Agent Cooperative Control**: Distributed convex/non-convex optimization over directed/time-varying/stochastic communication networks, accelerated consensus, and exact convergence-rate proofs under event-triggered/quantized communication.
  2. **Network Games & Socio-Technical Infrastructure Control**: Network population games, networked feedback regulation of traffic routing / power microgrids / epidemic spreading, and distributed Generalized Nash Equilibrium (GNE) seeking.
  3. **Networked Estimation, Identification & Security Resilience**: Distributed state estimation over sensor networks, network structural identifiability, and resilient consensus theory against Byzantine nodes or topology attacks.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; style closely mirrors TAC (rare standalone Related Work, high theorem/equation density, exhaustive rigorous proofs + quantitative simulations clearly revealing how graph spectral eigenvalues / algebraic connectivity $\lambda_2$ govern convergence speed).
- **High-Frequency Rejection Red Lines**: (1) Adding node subscripts $i=1,\dots,N$ while the inter-node network topology is essentially superfluous; (2) Proofs relying on stale assumptions (e.g., static undirected connected graphs) without theoretical breakthroughs under realistic non-ideal network constraints (delays, directedness, asynchrony, packet drops).
- **Sibling Routing**: Single-system pure math control → **TAC**; graph signal processing & estimation → **TSIPN**; empirical spreading on complex networks → **TNSE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **10.0%** | 11.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **38.0 refs** | 35.0 refs | Target the unbiased population median (`38.0` references) |
| **Recent CC-OA Share** | 6.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (74), `distributed` (59), `multiagent` (32), `networks` (26), `consensus` (21), `attacks` (20), `optimization` (18), `event-triggered` (18), `nonlinear` (15), `time-varying` (14), `linear` (14), `networked` (14), `stochastic` (14), `resilient` (13), `learning` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9152.0 words** | 7909.0–10258.2 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 11.3%** | 8.0–11.0 | Align with unbiased baseline (11.0w, 10.0%) |
| **Abstract Words / Sentences** | **156.0w / 7.0s** | 127.0–188.0 | Code URL in abstract: **0.7%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **8.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **11.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1119.0 words** | 937.0–1490.5 | Longer when Related Work is merged |
| **Numbered Equations** | **33.0 eqs** | 21.0–48.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **93.3% / 79.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **34.0% / 36.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **6.0 figs / 2.0 tabs** | Figs 4.0–7.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **1.3% / 13.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **175.0 words** | 127.5–245.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **35.0 / 18.9% / 35.5%** | 30.2–41.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
