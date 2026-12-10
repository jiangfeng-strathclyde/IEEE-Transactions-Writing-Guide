# IEEE Transactions on Computational Biology and Bioinformatics (TCBB): Journal Profile & 46-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCBB (**590 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **46** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 45, 'oa_repo': 1}`; years: `{'2016': 3, '2017': 1, '2018': 4, '2019': 4, '2020': 3, '2021': 4, '2022': 3, '2023': 3, '2024': 11, '2025': 5, '2026': 5}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#108` IEEE Transactions on Computational Biology and Bioinformatics (TCBB)
- **Positioning & Sponsoring Societies**: Sponsored by IEEE Computer Society, CIS, EMBS, and others (**officially transitioned from *IEEE/ACM TCBB* to *IEEE TCBB* starting in 2025**); the **longest-standing premier CS–life sciences bridge journal in computational biology and bioinformatics**.
- **Reviewer Taste in One Sentence**: **"You must not only win on computational metrics (AUC/F1), you must answer: 'What real biological insights did your algorithm actually uncover?'"** Pure CS score-chasing papers that treat drug–target or gene–disease pairs as abstract bipartite graphs for link prediction are increasingly difficult to get accepted at TCBB!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Single-Cell Multi-Omics & Spatial Transcriptomics Computation**: Single-cell batch-effect removal, cell trajectory inference, cell–cell communication network reconstruction, spatial domain identification, and gene regulatory network (GRN) inference.
  2. **Protein Structure/Function Prediction & AI-Aided Drug Discovery (AIDD)**: Protein–ligand binding affinity/pocket prediction, de novo molecular generation (satisfying druggability and synthesizability constraints), drug repurposing, and drug–drug interaction (DDI).
  3. **Genomics, Systems Biology & Precision Oncology**: Sequence alignment acceleration, cancer multi-omics subtyping, survival analysis, and discovery of key disease biomarkers.
- **Typical Writing Skeleton & Evidence Hard Currency**: 12–15 pages; mandatory `Related Work` and crisp biocomputational problem formulation; hard currency consists of **strict cold-start splits (Cold-Drug / Cold-Target / cross-cohort external validation to prevent homologous protein or similar-molecule leakage!) + real downstream biological functional validation (GO/KEGG pathway enrichment analysis, Kaplan-Meier survival curves, molecular docking simulations, or independent literature/wet-lab corroboration) + open-source code and reproducible data**.
- **High-Frequency Rejection Red Lines**: ① **Randomly splitting DTI/PPI data, causing leakage of highly similar molecules or homologous proteins** (reviewers spot this instantly and reject); ② Only abstract accuracy tables with zero biological pathway, gene, or target case interpretation throughout the paper; ③ Comparing only against outdated bioinformatics baselines from many years ago.
- **Sibling Routing**: Clinical imaging diagnosis goes to **TMI**; hospital EHR and wearable health go to **JBHI**; generic graph mining without biological validation goes to **TKDE**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 46-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=46`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **49.5%** | 30.4% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **46.0 refs** | 40.0 refs | Target the unbiased population median (`46.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`prediction` (124), `learning` (96), `graph` (70), `network` (66), `deep` (46), `single-cell` (36), `drug` (35), `cancer` (34), `protein` (32), `gene` (30), `interaction` (30), `networks` (27), `predicting` (26), `clustering` (25), `fusion` (22)

---

## 3. Full-Text Quantitative Benchmarks (`n = 46`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 11.0–18.5 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8409.0 words** | 7422.2–10450.8 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 30.4%** | 7.2–11.0 | Align with unbiased baseline (12.0w, 49.5%) |
| **Abstract Words / Sentences** | **178.5w / 8.0s** | 149.8–200.0 | Code URL in abstract: **4.8%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **25.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **33.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1686.5 words** | 1083.5–1826.8 | Longer when Related Work is merged |
| **Numbered Equations** | **7.5 eqs** | 3.0–13.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **37.0% / 30.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **32.6% / 47.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **5.0 figs / 4.5 tabs** | Figs 4.0–8.2 · Tabs 2.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **15.2% / 32.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **318.0 words** | 198.0–487.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.0 / 22.4% / 46.4%** | 25.8–47.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
