# IEEE Transactions on Information Theory (TIT): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TIT (**1,783 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 25, 'oa_arxiv': 195}`; years: `{'2024': 58, '2025': 93, '2026': 69}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#81` IEEE Transactions on Information Theory (TIT)
- **Positioning & Sponsoring Society**: Published by the IEEE Information Theory Society (ITS) and widely recognized as **the journal with the highest mathematical bar across all of electrical engineering, information sciences, and data science**; active.
- **Reviewer Taste in One Sentence**: **"Without original, airtight mathematical theorems and complete proofs, acceptance is impossible."** At TIT, simulation plots are purely optional window dressing; survival hinges entirely on exact characterization of information-theoretic limits (matching achievability and converse theorems, tight bounds, code constructions, or statistical minimax risk bounds).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Shannon theory & network information theory limits**: Multi-user channel capacity regions, finite-blocklength asymptotic expansions, quantum information theory, and semantic/task-oriented rate-distortion functions.
  2. **Error-correcting codes & information-theoretic security/privacy**: Polar/LDPC/algebraic-geometry code constructions and decoding bounds, distributed storage regenerating codes, private information retrieval (PIR), and differential privacy bounds.
  3. **High-dimensional statistics & theoretical ML limits**: Phase-transition thresholds and minimax lower bounds for high-dimensional estimation/recovery, information bottleneck, and information-theoretic generalization error bounds.
- **Typical Structure & Empirical Evidence Currency**: 14–28 pages (extremely long derivations organized into extensive `Section / Subsection / Lemma / Theorem / Corollary / Proof / Appendix` chains); virtually never includes a standalone Related Work section (merged into the Introduction as a precise comparison table against prior bounds); **minimal or zero large empirical tables**—the sole currency is **axiomatic problem setup + airtight achievability and converse proofs**.
- **High-Frequency Rejection Red Lines**: ① Logical gaps in proofs, unstated implicit assumptions, or loose bounds; ② Submitting a heuristic algorithm backed by a few simulation curves (immediate Desk Reject); ③ Trivial corollary extensions of existing theorems.
- **Sibling Routing**: Combining nonconvex algorithms with engineering estimation simulations → **TSP**; practical communication system optimization → **TCOM / TWC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **9.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`9.0` words) |
| **Colon-Style Title Rate** | **15.8%** | 14.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **43.0 refs** | 44.0 refs | Target the unbiased population median (`43.0` references) |
| **Recent CC-OA Share** | 8.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`codes` (108), `information` (42), `quantum` (37), `bounds` (25), `theory` (22), `constructions` (20), `linear` (20), `coding` (16), `functions` (15), `learning` (15), `channels` (15), `binary` (14), `construction` (14), `distributed` (14), `communication` (13)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **25.0 pages** | 17.0–32.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **13180.0 words** | 9738.8–16858.8 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 14.1%** | 7.0–11.0 | Align with unbiased baseline (9.0w, 15.8%) |
| **Abstract Words / Sentences** | **184.0w / 7.0s** | 131.0–224.0 | Code URL in abstract: **0.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **5.1%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **13.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1755.0 words** | 1298.8–2016.0 | Longer when Related Work is merged |
| **Numbered Equations** | **63.5 eqs** | 28.0–99.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **98.2% / 93.6%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **26.4% / 40.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **4.0 figs / 2.0 tabs** | Figs 2.0–7.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.5% / 9.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **247.5 words** | 163.0–379.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **44.0 / 18.4% / 29.2%** | 32.0–62.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
