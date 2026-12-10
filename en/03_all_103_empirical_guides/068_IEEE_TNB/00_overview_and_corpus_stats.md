# IEEE Transactions on NanoBioscience (TNB): Journal Profile & 41-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNB (**244 total**, auditing the latest **244** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **41** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 29, 'oa_hal': 12}`; years: `{'2016': 7, '2017': 5, '2018': 4, '2019': 5, '2020': 4, '2021': 3, '2022': 3, '2023': 1, '2024': 7, '2025': 1, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#68` IEEE Transactions on NanoBioscience (TNB)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE EMBS, NTC, and others; a **core interdisciplinary journal bridging nanotechnology and life sciences**; active and in good standing, focusing on micro/nanoscale biosensing, biochips, and molecular engineering.
- **Reviewer Taste in One Sentence**: Anchored on **"nanoscale materials/structures/microfluidics × biomolecular recognition/cell manipulation/targeted delivery"**—reviewers value translating micro/nanoscale physical-chemical mechanisms, precision biosensing detection (ultra-low limit of detection, high specificity), or micro/nanoscale biophysical computation into verifiable biomedical detection and therapeutic modalities.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultrasensitive Nanobiosensors & Microfluidic Chips**: Single-molecule DNA/protein/exosome detection based on graphene/nanowires/plasmonics/nanopores, microfluidic organ-on-a-chip systems, and single-cell micro/nano-manipulation.
  2. **Nanomedicine Delivery & Molecular-Scale Modeling**: Transport and release kinetics modeling of targeted nanoparticles in the tumor microenvironment, and physical analysis of magnetothermal/photothermal micro/nano-therapy.
  3. **Nanobioinformatics & Multiscale Biocomputation**: Combining molecular dynamics simulations with machine learning to elucidate nano-bio interface interactions and biomacromolecular recognition.
- **Typical Writing Skeleton & Evidence Hard Currency**: 9–12 pages; hard currency for experimental papers consists of **real biological sample detection performance curves (limit of detection LOD, linear dynamic range, selectivity / anti-interference specificity comparisons, reproducibility RSD, and real serum/cell validation)**; modeling and computational studies must be rigorously cross-validated against authoritative experimental literature data.
- **High-Frequency Rejection Red Lines**: ① Conventional macroscopic medical imaging or hospital big-data analytics (completely unrelated to NanoBioscience—desk-rejected immediately); ② Testing sensors only in ideal pure buffer solutions without specificity interference tests or real biological matrix validation.
- **Sibling Routing**: Pure non-biological nanoelectronic devices go to **TNANO**; pure molecular diffusion communication channel theory goes to **TMBMC**; macroscopic genomics and bioinformatics go to **TCBB**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 41-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=244`) | Legal OA Full-Text Corpus (`n=41`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **15.2%** | 19.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **41.0 refs** | 37.0 refs | Target the unbiased population median (`41.0` references) |
| **Recent CC-OA Share** | 5.7% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`nanobioscience` (27), `detection` (26), `molecular` (26), `information` (25), `dna` (23), `communication` (23), `nanoparticles` (22), `biosensor` (13), `table` (13), `authors` (12), `contents` (12), `publication` (12), `front` (12), `cover` (12), `storage` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 41`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 10.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8043.0 words** | 6383.0–10044.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 19.5%** | 8.0–12.0 | Align with unbiased baseline (11.0w, 15.2%) |
| **Abstract Words / Sentences** | **172.5w / 7.0s** | 137.8–207.2 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **12.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **19.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1082.5 words** | 884.2–1581.2 | Longer when Related Work is merged |
| **Numbered Equations** | **36.0 eqs** | 22.0–52.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **22.0% / 22.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **14.6% / 17.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 2.0 tabs** | Figs 6.8–10.2 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 7.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **249.0 words** | 207.0–330.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **37.0 / 29.7% / 44.4%** | 33.0–44.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
