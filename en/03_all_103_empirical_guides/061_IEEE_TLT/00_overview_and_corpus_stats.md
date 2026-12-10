# IEEE Transactions on Learning Technologies (TLT): Journal Profile & 29-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TLT (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **29** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 16, 'oa_repo': 7, 'oa_hal': 6}`; years: `{'2017': 1, '2018': 1, '2019': 2, '2020': 1, '2021': 3, '2022': 5, '2023': 5, '2024': 4, '2025': 6, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#61` IEEE Transactions on Learning Technologies (TLT)
- **Positioning & Sponsoring Society**: Jointly sponsored by the IEEE Education Society and Computer Society; active. It is the **world-leading flagship in educational technology (EdTech) and smart learning** (indexed in high-quartile SSCI and SCIE).
- **Reviewer Mindset in One Sentence**: **"The technology must genuinely prove it improves human learners' learning outcomes, engagement, or educational equity!"** TLT reviewers will not accept pure software papers that merely present a system architecture diagram or gain +0.5% AUC on an offline knowledge tracing (KT) dataset—they heavily emphasize **learning-science theoretical anchors + controlled instructional intervention experiments in authentic educational settings (K-12/higher ed/MOOCs/vocational training) with rigorous statistical testing**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Generative AI / LLM Intelligent Tutoring & Personalized Learning**: Domain-specific intelligent tutors featuring Socratic scaffolding, anti-spoon-feeding safeguards, and low hallucination, alongside interpretable personalized path recommendation via cognitive diagnosis and knowledge tracing.
  2. **Multimodal Learning Analytics (MMLA) & Early Intervention**: Fusing clickstream logs, eye-tracking, speech, and facial expressions to accurately detect learner frustration or mind-wandering and trigger timely adaptive interventions.
  3. **Immersive VR/AR/Gamified Training Systems**: Virtual laboratories, computer-supported collaborative learning (CSCL), and accessible learning technologies for learners with disabilities or underserved populations.
- **Typical Writing Skeleton & Hard Currency**: 11–14 pages. Hard currency: **clear learning-theory foundation (e.g., constructivism, self-regulated learning [SRL], cognitive load theory) + real student/teacher controlled studies (experimental vs. control groups, pre-/post-test ANCOVA/t-tests, effect size Cohen's d, learning experience scales, and qualitative interviews) + IRB ethics approval and minor-data protection statements**.
- **High-Frequency Rejection Red Lines**: (1) Designing a teaching app/VR scene or running an offline public KT benchmark without any comparative learning-outcome evaluation on real learners; (2) Lacking grounding in learning sciences or educational psychology.
- **Near-Neighbor Routing**: For curriculum and pedagogy reform within university engineering majors, route to **TE**; for serious game engines and game AI, route to **ToG**; for general HCI ergonomics, route to **THMS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 29-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=29`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 11.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 51.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 57.5 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 29`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 14.0–20.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11597.0 words** | 10045.0–13189.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 51.7%** | 8.0–13.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **189.0w / 8.0s** | 166.0–231.5 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 5.0–6.5 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **50.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **46.2%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1118.0 words** | 866.0–1707.0 | Longer when Related Work is merged |
| **Numbered Equations** | **4.5 eqs** | 2.8–16.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **10.3% / 24.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **6.0 figs / 5.0 tabs** | Figs 3.8–9.2 · Tabs 3.5–7.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **6.9% / 27.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **357.0 words** | 260.0–546.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **57.5 / 25.8% / 45.2%** | 47.0–69.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
