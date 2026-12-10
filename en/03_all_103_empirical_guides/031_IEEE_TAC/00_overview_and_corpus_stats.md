# IEEE Transactions on Automatic Control (TAC): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAC (**4,854 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 88, 'oa_arxiv': 132}`; years: `{'2024': 66, '2025': 85, '2026': 69}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#31` IEEE Transactions on Automatic Control (TAC)
- **Positioning & Sponsoring Society**: Founded in 1956 by the IEEE Control Systems Society (CSS), the **absolute #1 global sanctum of automatic control theory** (paired with *Automatica* as the twin crowns of control); active.
- **Reviewer Taste in One Sentence**: The "TIT" of control—**uncompromising mathematical depth, rigor, and originality!** Reviewers recognize only novel, non-trivial mathematical control theorems, watertight proofs without gaps, weaker assumptions, or tighter necessary and sufficient conditions; engineering simulations serve merely as small illustrative examples verifying the theorem.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Nonlinear, Stochastic, Hybrid & Distributed-Parameter Systems Control**: Novel Lyapunov stability theories, Control Barrier Function (CBF) safety control theory, stochastic differential equation optimal control, and PDE boundary control.
  2. **Rigorous Theory for Data-Driven & Learning Control**: Data-driven control via Willems' fundamental lemma, finite-sample system identification bounds for linear/nonlinear systems, safe/robust RL, and regret bounds for online non-stochastic control.
  3. **Networked, Information-Constrained & Large-Scale Game Control**: Ultra-low-bitrate quantized feedback control, CPS privacy and attack-resilience theory, Mean-Field Games, and distributed optimal control.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Published as Full Papers (12–16 pages) and Technical Notes (6–8 pages for crisp theorems); almost never includes a standalone Related Work (folded into the Introduction to compare assumption strength against prior theorems); structured throughout as **`Notation → Problem Formulation → Main Results (Assumption / Lemma / Theorem / Proof / Remark) → Illustrative Numerical Example`**.
- **High-Frequency Rejection Red Lines**: (1) Theorems that mechanically stitch together existing results by swapping a routine matrix inequality or adding a trivial term; (2) Mathematical proofs with hidden assumptions, sloppy boundary cases, or skipped key steps; (3) Substituting stacks of engineering simulation plots for rigorous proofs (send those to TCST instead).
- **Sibling Routing**: Control laws validated on real engineering testbeds → **TCST**; networked multi-node control theory → **TCNS**; fuzzy/neural intelligent control → **TCYB / TFS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **14.5%** | 14.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **35.0 refs** | 38.0 refs | Target the unbiased population median (`35.0` references) |
| **Recent CC-OA Share** | 12.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (69), `distributed` (33), `linear` (24), `nonlinear` (23), `stability` (16), `learning` (15), `functions` (13), `optimization` (13), `stochastic` (12), `data-driven` (12), `multiagent` (11), `games` (11), `networks` (11), `barrier` (10), `information` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 9.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9962.5 words** | 6790.5–12252.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 14.5%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 14.5%) |
| **Abstract Words / Sentences** | **146.0w / 6.0s** | 111.0–172.0 | Code URL in abstract: **1.4%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **5.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **7.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1213.0 words** | 939.5–1580.0 | Longer when Related Work is merged |
| **Numbered Equations** | **40.0 eqs** | 25.2–63.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **97.7% / 91.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **33.2% / 30.5%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **4.0 figs / 1.0 tabs** | Figs 3.0–6.0 · Tabs 1.0–2.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.9% / 19.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **161.0 words** | 116.0–241.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **38.0 / 17.0% / 32.0%** | 28.0–48.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
