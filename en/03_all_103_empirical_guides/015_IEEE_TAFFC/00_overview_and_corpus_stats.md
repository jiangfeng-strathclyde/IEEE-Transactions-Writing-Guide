# IEEE Transactions on Affective Computing (TAFFC): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TAFFC (**1,368 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 109, 'oa_hal': 32, 'oa_repo': 9}`; years: `{'2017': 1, '2018': 3, '2019': 12, '2020': 13, '2021': 14, '2022': 23, '2023': 20, '2024': 13, '2025': 25, '2026': 26}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#15` IEEE Transactions on Affective Computing (TAFFC)
- **Positioning & Sponsoring Society**: The world's #1 flagship in affective computing, jointly sponsored by the IEEE Computer Society and sibling societies (active and healthy), exemplifying **deep convergence between computer science and cognitive psychology**.
- **Reviewer Taste in One Sentence**: Never just "+1% facial expression accuracy"! Reviewers require your problem to be **anchored in psychological theories of emotion (discrete emotions / Valence-Arousal dimensions / cognitive appraisal theory)** and hold up under **cross-subject, cross-cultural, in-the-wild, and ethical/privacy scrutiny**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Multimodal Physiological & Behavioral Affect Fusion**: Jointly modeling modality asynchrony, missingness, and conflict across micro-expressions, vocal prosody, text semantics, and EEG/ECG/GSR physiological signals.
  2. **Subjective Annotation Noise & Individual-Difference Generalization**: Addressing intrinsic inter-rater disagreement, cultural bias, and cross-subject domain shift in affective labels.
  3. **Empathetic Dialogue, Affective Generation, & Human–AI Psychological Intervention**: Empathetic LLM interaction, mental-health screening support, emotion-regulation agents, and real user studies.
- **Canonical Structure & Evidentiary Currency**: 12–15 pages; mandatory `Related Work`. Experimental non-negotiables: **strict subject-independent splitting (LOSO / Subject-Independent Split—never let the same subject appear in both train and test!)**, multimodal ablations, class-imbalanced metrics (UAR/UF1/CCC), confusion matrices, and **ethics/bias/IRB compliance statements**.
- **High-Frequency Rejection Red Lines**: (1) Random dataset splitting causing subject leakage (automatic fatal flaw); (2) Disconnecting from psychology/affective essence by applying generic image classifiers to static expression benchmarks; (3) Ignoring label subjectivity and ethical risks.
- **Close-Sibling Routing**: General multimodal retrieval/generation → **TMM**; clinical EEG neural rehabilitation → **TNSRE**; human–machine cognitive workload & ergonomics → **THMS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **53.5%** | 40.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **60.0 refs** | 71.0 refs | Target the unbiased population median (`60.0` references) |
| **Recent CC-OA Share** | 9.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`recognition` (73), `emotion` (68), `multimodal` (42), `learning` (24), `detection` (24), `depression` (21), `facial` (20), `affective` (19), `sentiment` (18), `network` (18), `expression` (14), `models` (12), `mental` (12), `language` (11), `graph` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–18.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11733.5 words** | 10213.8–14238.2 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 40.7%** | 8.0–12.0 | Align with unbiased baseline (11.0w, 53.5%) |
| **Abstract Words / Sentences** | **196.0w / 8.0s** | 174.0–206.2 | Code URL in abstract: **10.1%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **67.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **66.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1696.0 words** | 1106.0–1748.0 | Longer when Related Work is merged |
| **Numbered Equations** | **12.0 eqs** | 5.0–17.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.0% / 2.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **14.7% / 25.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 6.0 tabs** | Figs 6.0–9.0 · Tabs 4.0–8.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **36.7% / 42.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **203.5 words** | 150.5–313.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **71.0 / 28.4% / 50.6%** | 54.0–93.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
