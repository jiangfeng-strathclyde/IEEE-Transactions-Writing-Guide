# IEEE Transactions on Emerging Topics in Computational Intelligence (TETCI): Journal Profile & 71-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TETCI (**1,590 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **71** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 66, 'oa_hal': 5}`; years: `{'2017': 2, '2018': 5, '2019': 1, '2020': 6, '2021': 8, '2022': 10, '2023': 9, '2024': 10, '2025': 10, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#36` IEEE Transactions on Emerging Topics in Computational Intelligence (TETCI)
- **Positioning & Sponsoring Society**: Emerging-topics interdisciplinary flagship of the IEEE Computational Intelligence Society (CIS) (active and healthy), welcoming frontier topics and cross-disciplinary intelligent paradigms.
- **Reviewer Taste in One Sentence**: Prizes **"Emerging (frontier novelty)" combined with cross-pollination across the three pillars of computational intelligence (neural networks, evolutionary computation, fuzzy systems)**—such as trustworthy/interpretable/green CI in the LLM era, privacy-preserving federated intelligence, embodied intelligence, and AI for science.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Emerging Security & Trustworthy CI**: Backdoor attacks/defenses, machine unlearning, fairness, robustness, and uncertainty quantification.
  2. **Interdisciplinary Emerging Application Modeling**: Bringing computational intelligence into smart healthcare, renewable energy, industrial digital twins, or bioinformatics while distilling transferable methodology.
  3. **Multi-Paradigm Hybrid Intelligence**: Cross-pillar hybrids such as neuroevolution (evolution + neural), fuzzy + deep representations, and LLM + swarm intelligence.
- **Canonical Structure & Evidentiary Currency**: 11–14 pages; standard AI paper structure (standalone `Related Work`, complete ablations, hyperparameter sensitivity analysis, complexity evaluation, and open-source links). Reviewers expect the Introduction to clearly justify *"why this is a genuinely emerging frontier problem rather than an old problem in new clothes."*
- **High-Frequency Rejection Red Lines**: (1) Both topic and method belong to a decade-old classical problem without an "Emerging" angle; (2) Pure application case report lacking CI-level methodological innovation; (3) Outdated experimental baselines.
- **Close-Sibling Routing**: Deep neural theory → **TNNLS**; broad AI & societal impact → **TAI**; pure classical evolutionary benchmarking → **TEVC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 71-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=71`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **25.5%** | 43.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **50.0 refs** | 52.0 refs | Target the unbiased population median (`50.0` references) |
| **Recent CC-OA Share** | 2.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (40), `optimization` (28), `neural` (25), `network` (20), `evolutionary` (19), `information` (16), `image` (16), `graph` (16), `networks` (14), `computational` (13), `intelligence` (13), `multi-objective` (13), `architecture` (12), `classification` (12), `feature` (12)

---

## 3. Full-Text Quantitative Benchmarks (`n = 71`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10291.0 words** | 8700.0–12111.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 43.7%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 25.5%) |
| **Abstract Words / Sentences** | **203.5w / 9.0s** | 190.8–223.8 | Code URL in abstract: **17.6%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **56.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **23.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1124.0 words** | 954.0–1407.5 | Longer when Related Work is merged |
| **Numbered Equations** | **13.0 eqs** | 7.5–24.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **11.3% / 8.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **52.1% / 62.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 5.0 tabs** | Figs 5.0–9.0 · Tabs 3.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **33.8% / 46.5%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **218.0 words** | 156.0–291.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **52.0 / 37.4% / 53.5%** | 42.0–75.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
