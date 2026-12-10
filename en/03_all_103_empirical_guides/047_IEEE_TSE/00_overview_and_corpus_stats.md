# IEEE Transactions on Software Engineering (TSE): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSE (**680 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 213, 'oa_hal': 7}`; years: `{'2023': 10, '2024': 70, '2025': 77, '2026': 63}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#47` IEEE Transactions on Software Engineering (TSE)
- **Positioning & Sponsoring Society**: Founded by the IEEE Computer Society, **widely recognized as the global #1 top journal in software engineering (CCF-A)**, setting the gold standard for academic prestige and review rigor in SE.
- **Reviewer Taste in One Sentence**: **"Real large-scale software engineering pain points + uncompromising empirical rigor + thorough, candid Threats to Validity + a complete Replication Package."**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **AI4SE & Code LLM Engineering**: Repository-level code generation, automated program repair (APR), unit-test generation, code review, vulnerability detection, and LLM hallucination / data-leakage governance.
  2. **Program Analysis, Testing & Formal Verification**: Static/dynamic taint analysis, symbolic execution, fuzzing, concurrency-bug detection, and specialized testing for complex systems (e.g., autonomous driving / AI frameworks).
  3. **Software Evolution, Maintenance & Empirical SE**: Open-source community governance, technical debt, dependency supply-chain security, developer productivity, and large-scale industrial empirical studies (including developer interviews/surveys).
- **Typical Writing Skeleton & Hard-Currency Evidence**: 15–20 pages (typically dense and thorough); nearly 100% adopt an **`RQ1–RQ5` research-question-driven structure**, with a standalone `Related Work` and mandatory **`Threats to Validity` (4-dimensional analysis: Internal, External, Construct, Conclusion Validity)**; hard currency includes **real large-scale OSS benchmarks (Defects4J, SWE-bench, major real GitHub repositories) + rigorous statistical tests and effect sizes (Cliff's Delta / Wilcoxon) + publicly reproducible scripts and artifacts**.
- **High-Frequency Rejection Red Lines**: (1) Omitting or glossing over `Threats to Validity`; (2) Evaluating code LLMs without addressing training-set data contamination; (3) Validating only on synthetic toy programs without real industrial or large open-source projects.
- **Sibling Routing**: Binary/kernel system security attack & defense → **TDSC**; pure ML algorithm theory → **TNNLS / TPAMI**; cloud microservice operations → **TSC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **56.0%** | 55.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **66.0 refs** | 73.5 refs | Target the unbiased population median (`66.0` references) |
| **Recent CC-OA Share** | 10.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`code` (78), `detection` (42), `language` (40), `generation` (38), `software` (37), `models` (36), `learning` (31), `testing` (30), `test` (28), `automated` (27), `vulnerability` (21), `empirical` (20), `smart` (18), `localization` (16), `llm-based` (13)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **26.0 pages** | 18.0–33.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **15970.5 words** | 13443.5–19000.2 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 55.0%** | 8.0–12.0 | Align with unbiased baseline (11.0w, 56.0%) |
| **Abstract Words / Sentences** | **199.5w / 9.0s** | 145.8–256.8 | Code URL in abstract: **4.1%** |
| **Index Terms Count** | **4.0 terms** | 3.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **83.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **43.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1694.0 words** | 1617.0–1768.0 | Longer when Related Work is merged |
| **Numbered Equations** | **5.0 eqs** | 3.0–10.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.7% / 3.2%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **28.2% / 65.9%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 8.0 tabs** | Figs 5.0–10.0 · Tabs 5.0–11.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **27.7% / 80.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **171.5 words** | 131.0–274.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **73.5 / 45.6% / 66.0%** | 57.0–90.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
