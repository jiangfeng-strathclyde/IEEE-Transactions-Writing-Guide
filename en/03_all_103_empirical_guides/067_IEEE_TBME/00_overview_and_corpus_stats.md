# IEEE Transactions on Biomedical Engineering (TBME): Journal Profile & 213-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TBME (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **213** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 106, 'oa_hal': 105, 'oa_repo': 2}`; years: `{'2016': 12, '2017': 12, '2018': 25, '2019': 25, '2020': 11, '2021': 25, '2022': 25, '2023': 21, '2024': 19, '2025': 25, '2026': 13}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#67` IEEE Transactions on Biomedical Engineering (TBME)
- **Positioning & Sponsoring Societies**: The oldest (founded in 1953) and most historically distinguished **general overarching flagship of biomedical engineering** sponsored by IEEE EMBS; active and in good standing, renowned for rigor and solidity.
- **Reviewer Taste in One Sentence**: Return to **"Biomedical Engineering—using hardcore physics, mathematics, signal processing, and engineering instrumentation to solve real physiological and clinical measurement/therapeutic problems"**! Compared with JBHI's emphasis on informatics and big data, TBME strongly favors **physical modeling of bioelectrophysiology and hemodynamics, novel biomedical sensor/device prototypes, complex physiological signal denoising/unmixing, and in-vitro/animal/human experimental validation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physiological Signal Physical Modeling & Precision Extraction**: Non-invasive fetal ECG separation, contactless radar/video vital-sign extraction, wearable physiological signal reconstruction under severe motion artifacts, and physical inversion of non-invasive intracranial pressure / blood glucose / continuous blood pressure.
  2. **Bioelectromagnetics, Acoustic/Thermal Therapy & Biomechanics**: RF/microwave tumor ablation thermal field modeling, electrical impedance tomography (EIT), cardiovascular computational fluid dynamics (CFD) simulation, and tissue optical diagnostics.
  3. **Novel Medical Instrumentation & Clinical Translation Prototypes**: Portable point-of-care testing (POCT) optoelectronic instruments, smart auscultation/endoscopic sensing, and animal/clinical feasibility measurements.
- **Typical Writing Skeleton & Evidence Hard Currency**: 9–12 pages (concise and rigorous); hard currency consists of **clear physiological-physical equations or system hardware block diagrams + phantom / ex-vivo / animal or real human subject controlled experiments (benchmarked against gold-standard clinical reference instruments such as arterial catheter blood pressure or polysomnography PSG) + Bland-Altman agreement plots and statistical confidence intervals**.
- **High-Frequency Rejection Red Lines**: ① Applying generic deep learning to public medical datasets without explaining physiological or physical mechanisms; ② Lacking a gold-standard medical reference instrument benchmark or omitting Bland-Altman error agreement analysis; ③ Missing ethics approval statements.
- **Sibling Routing**: Large-scale EHR and cloud health informatics go to **JBHI**; major medical image analysis goes to **TMI**; neurorehabilitation goes to **TNSRE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 213-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=213`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 12.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 25.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 45.0 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 213`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8409.0 words** | 7235.0–9792.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 25.8%** | 10.0–14.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **212.0w / 9.0s** | 175.0–247.0 | Code URL in abstract: **5.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **15.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **72.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **951.5 words** | 784.8–1331.8 | Longer when Related Work is merged |
| **Numbered Equations** | **11.0 eqs** | 6.0–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **1.9% / 1.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **15.0% / 23.5%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 3.0 tabs** | Figs 6.0–10.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **11.3% / 21.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **180.0 words** | 124.8–261.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.0 / 23.2% / 38.7%** | 36.0–54.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
