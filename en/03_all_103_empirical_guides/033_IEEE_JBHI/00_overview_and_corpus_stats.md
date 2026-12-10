# IEEE Journal of Biomedical and Health Informatics (JBHI): Journal Profile & 219-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in JBHI (**3,184 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **219** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 173, 'oa_hal': 45, 'oa_repo': 1}`; years: `{'2016': 3, '2017': 7, '2018': 10, '2019': 11, '2020': 26, '2021': 24, '2022': 28, '2023': 21, '2024': 31, '2025': 30, '2026': 28}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#33` IEEE Journal of Biomedical and Health Informatics (JBHI) [Formerly TITB]
- **Positioning & Sponsoring Societies**: Core high-impact flagship of IEEE EMBS (**formerly *IEEE Transactions on Information Technology in Biomedicine (TITB)***; although the current title includes "Journal," in academic evaluation and within IEEE it is fully equivalent to top-tier IEEE Transactions venues); active and in good standing.
- **Reviewer Taste in One Sentence**: Anchored on **"full-lifecycle health informatics and trustworthy clinical AI from hospital bedside to home care"**—unlike TMI's strict focus on imaging itself, JBHI warmly welcomes **electronic health records (EHR), ICU time-series monitoring, wearable sensor physiological monitoring, multimodal medical foundation models, federated healthcare privacy preservation, and clinical decision support systems (CDSS)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Multimodal Clinical Decision-Making & Electronic Health Record Intelligence**: Fusing clinical text, lab time series, medical imaging, and genomics for early disease screening, sepsis/readmission early warning, and modeling irregularly sampled time series with missingness.
  2. **Unobtrusive Wearable Health Monitoring & Chronic Disease Management**: Atrial fibrillation detection, cuffless continuous blood pressure estimation, sleep apnea assessment, and home-based Parkinson's gait evaluation using PPG/ECG/IMU wearables.
  3. **Trustworthy, Explainable & Privacy-Preserving Medical AI**: Cross-hospital federated learning to resolve data silos and non-IID distributions, hallucination-mitigated evidence-based reasoning in medical LLMs, model fairness, and clinically interpretable attribution.
- **Typical Writing Skeleton & Evidence Hard Currency**: 10–13 pages; mandatory `Related Work`; hard currency consists of **strict cross-subject / cross-hospital split protocols + validation on authoritative clinical cohorts (MIMIC-III/IV, eICU, UK Biobank, PhysioNet, or multi-center real clinical data with IRB ethics approval numbers) + AUROC/AUPRC/calibration curves + clinical explainability case studies (e.g., aligning feature attributions with clinical guidelines)**.
- **High-Frequency Rejection Red Lines**: ① Running a small generic image/text algorithm on a tiny single-center medical dataset with neither a "health informatics / clinical workflow" perspective nor cross-subject leakage-free validation; ② Reporting only Accuracy on severely imbalanced disease prediction tasks without AUPRC, sensitivity, and specificity.
- **Sibling Routing**: Deep medical image reconstruction and anatomical registration go to **TMI**; underlying physics and hardware of physiological sensing go to **TBME**; brain-computer interfaces and rehabilitation go to **TNSRE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 219-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=219`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **42.2%** | 39.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **49.0 refs** | 48.0 refs | Target the unbiased population median (`49.0` references) |
| **Recent CC-OA Share** | 10.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (84), `segmentation` (60), `network` (56), `prediction` (50), `medical` (41), `image` (37), `detection` (37), `fusion` (30), `feature` (25), `deep` (25), `classification` (25), `diagnosis` (24), `multimodal` (22), `images` (21), `attention` (20)

---

## 3. Full-Text Quantitative Benchmarks (`n = 219`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8924.0 words** | 7863.0–10026.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 39.3%** | 9.0–14.0 | Align with unbiased baseline (12.0w, 42.2%) |
| **Abstract Words / Sentences** | **210.0w / 9.0s** | 180.8–244.0 | Code URL in abstract: **15.1%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **52.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **66.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1056.0 words** | 832.8–1356.2 | Longer when Related Work is merged |
| **Numbered Equations** | **10.0 eqs** | 5.0–15.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **1.8% / 0.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **21.9% / 37.4%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 5.0 tabs** | Figs 5.0–9.0 · Tabs 3.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **41.6% / 47.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **177.0 words** | 133.0–289.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **48.0 / 39.3% / 59.4%** | 37.0–57.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
