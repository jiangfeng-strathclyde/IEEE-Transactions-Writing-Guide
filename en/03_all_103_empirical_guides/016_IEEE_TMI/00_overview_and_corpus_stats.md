# IEEE Transactions on Medical Imaging (TMI): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMI (**1,300 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 51, 'oa_arxiv': 169}`; years: `{'2021': 25, '2022': 45, '2023': 24, '2024': 50, '2025': 43, '2026': 33}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#16` IEEE Transactions on Medical Imaging (TMI)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE EMBS, SPS, NPSS, UFFC, and others; the **undisputed global #1 crown jewel in medical imaging** (paired with *Medical Image Analysis* as the twin peaks of medical imaging); active and in good standing.
- **Reviewer Taste in One Sentence**: **"Never accept SOTA-chasing fluff that just renames a natural-image CV model and gains 0.5% Dice on a single public medical segmentation dataset!"** TMI reviewers (half algorithm scientists, half medical physicists and clinical experts) place the highest value on **imaging physics priors (k-space / projection domain / optical scattering), anatomical structure priors, domain generalization across hospitals/scanners/scanning protocols, and rigorous statistical significance plus clinical interpretation**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Medical Imaging Physics Reconstruction & Inverse Problems**: Low-dose CT denoising and reconstruction, fast undersampled MRI accelerated reconstruction (k-space physical consistency constraints), PET attenuation correction, and motion artifact removal.
  2. **Precision Medical Image Segmentation, Registration & Computational Pathology**: Gigapixel whole-slide image (WSI) multiple-instance learning, cross-modal deformable registration (topology-preserving / diffeomorphic constraints), weakly supervised / zero-shot medical foundation models.
  3. **Multi-Center Clinical Diagnosis, Prognosis & Uncertainty Quantification**: Addressing inter-hospital scanner domain shifts, inter-rater annotation disagreement, and well-calibrated uncertainty estimation for high-risk clinical decisions.
- **Typical Writing Skeleton & Evidence Hard Currency**: 11–14 pages; hard currency consists of **multiple public benchmarks + independent external validation cohort testing + strict patient-level splitting (Patient-Level Split, strictly preventing slice-level data leakage!) + statistical significance testing (paired Wilcoxon / DeLong test p-values) + crisp anatomical boundary overlay visualizations and clinician evaluation / error analysis**.
- **High-Frequency Rejection Red Lines**: ① **Random slice-level splitting that puts images from the same patient into both training and test sets** (instant death sentence!); ② Lack of imaging physics or anatomical medical priors, merely stitching together generic CV modules; ③ Testing only on a single small single-center dataset without statistical significance tests or failure case dissection.
- **Sibling Routing**: Non-imaging clinical health data / EHR / multimodal wearables go to **JBHI**; pure natural image restoration goes to **TIP**; pure optical computational imaging hardware goes to **TCI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **44.2%** | 37.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **50.0 refs** | 52.0 refs | Target the unbiased population median (`50.0` references) |
| **Recent CC-OA Share** | 9.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`image` (88), `segmentation` (83), `learning` (74), `medical` (62), `reconstruction` (37), `network` (36), `imaging` (33), `brain` (32), `mri` (30), `diffusion` (26), `prediction` (20), `multimodal` (19), `ultrasound` (19), `classification` (18), `fusion` (18)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9887.0 words** | 8907.2–11089.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 37.3%** | 9.0–12.0 | Align with unbiased baseline (11.0w, 44.2%) |
| **Abstract Words / Sentences** | **215.5w / 9.0s** | 185.0–247.2 | Code URL in abstract: **30.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **55.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **73.8%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1051.5 words** | 867.2–1247.5 | Longer when Related Work is merged |
| **Numbered Equations** | **12.0 eqs** | 7.0–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **5.0% / 5.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **26.8% / 43.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 5.0 tabs** | Figs 7.0–11.0 · Tabs 3.0–8.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **57.3% / 58.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **147.0 words** | 112.0–247.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **52.0 / 39.5% / 61.5%** | 44.0–63.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
