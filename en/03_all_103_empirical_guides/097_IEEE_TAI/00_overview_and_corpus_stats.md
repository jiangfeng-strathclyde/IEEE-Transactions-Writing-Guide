# IEEE Transactions on Artificial Intelligence (TAI): Journal Profile & 135-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAI (**1,501 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **135** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 125, 'oa_hal': 8, 'oa_repo': 2}`; years: `{'2020': 3, '2021': 18, '2022': 9, '2023': 21, '2024': 32, '2025': 26, '2026': 26}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#97` IEEE Transactions on Artificial Intelligence (TAI)
- **Positioning & Sponsoring Society**: Broad-scope AI flagship launched in 2020 by the IEEE Computational Intelligence Society (CIS) (active and rapidly rising), spanning the full spectrum from foundational AI theory to vertical real-world deployment.
- **Reviewer Taste in One Sentence**: Emphasizes **"AI methodological rigor + real-world value + transparent societal and engineering impact assessment"**; a signature mandatory section in TAI's official template is the **`Impact Statement` (120–150 words)**, requiring authors to directly confront technical value and potential societal risks.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Foundation Models & Efficient/Trustworthy AI**: LLM alignment, retrieval augmentation, lightweight inference, causal reasoning, explainable AI (XAI), and AI safety governance.
  2. **Interdisciplinary AI for Science / Industry**: Deep deployment of modern AI into healthcare, energy, manufacturing, climate, and finance while solving domain-specific low-data, reliability, or interpretability pain points.
  3. **Multi-Agent & Autonomous Decision Systems**: Reinforcement learning, multi-agent coordination, embodied planning, and human–AI collaborative intelligence.
- **Canonical Structure & Evidentiary Currency**: 10–14 pages; mandatory standalone `Related Work` and **TAI's dedicated `Impact Statement` box**; experiments emphasize cross-dataset generalization, ablations, computational efficiency, and reproducibility (full code and hyperparameter disclosure).
- **High-Frequency Rejection Red Lines**: (1) Omitting the `Impact Statement` or writing empty hype slogans; (2) Thin wrapper scripts calling external APIs without generalizable AI algorithmic or systems methodology; (3) Missing modern SOTA comparisons and statistical ablations.
- **Close-Sibling Routing**: Neurodynamics & theoretical bounds → **TNNLS**; massive vision monographs → **TPAMI**; tech ethics, policy, & socio-technical studies → **TTS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 135-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=135`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **43.2%** | 45.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **49.0 refs** | 53.0 refs | Target the unbiased population median (`49.0` references) |
| **Recent CC-OA Share** | 6.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (114), `detection` (39), `reinforcement` (29), `neural` (27), `models` (26), `feature` (24), `networks` (24), `federated` (23), `network` (22), `language` (21), `deep` (20), `prediction` (19), `control` (18), `image` (18), `optimization` (17)

---

## 3. Full-Text Quantitative Benchmarks (`n = 135`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10295.0 words** | 8311.5–12254.0 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 45.9%** | 8.0–12.0 | Align with unbiased baseline (10.0w, 43.2%) |
| **Abstract Words / Sentences** | **310.5w / 14.0s** | 242.2–417.8 | Code URL in abstract: **17.2%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **50.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **33.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **938.5 words** | 699.2–1232.5 | Longer when Related Work is merged |
| **Numbered Equations** | **10.0 eqs** | 6.0–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **15.6% / 17.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **43.7% / 49.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 5.0 tabs** | Figs 5.0–10.0 · Tabs 3.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **34.8% / 55.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **199.0 words** | 139.0–302.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **53.0 / 35.5% / 57.9%** | 41.0–71.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
