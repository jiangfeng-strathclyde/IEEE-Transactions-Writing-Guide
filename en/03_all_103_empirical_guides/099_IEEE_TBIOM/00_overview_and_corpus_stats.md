# IEEE Transactions on Biometrics, Behavior, and Identity Science (TBIOM): Journal Profile & 51-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TBIOM (**299 total**, auditing the latest **297** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **51** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 44, 'oa_repo': 4, 'oa_hal': 3}`; years: `{'2019': 2, '2020': 2, '2021': 12, '2022': 8, '2023': 8, '2024': 3, '2025': 4, '2026': 12}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#99` IEEE Transactions on Biometrics, Behavior, and Identity Science (TBIOM)
- **Positioning & Sponsoring Society**: Dedicated biometrics and identity science flagship sponsored by the IEEE Biometrics Council (active and healthy), anchored by the core IJCB/BTAS biometrics research community.
- **Reviewer Taste in One Sentence**: **"Identity authentication security, robustness, anti-spoofing, and demographic fairness" are the absolute core**—all vision, speech, gait, or behavioral modeling must directly serve **identity verification/recognition, Presentation Attack Detection (PAD/Deepfake), or behavioral identity understanding**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Unconstrained Biometric Recognition**: Occluded, cross-age, or low-resolution face recognition; long-range gait; and emerging or cross-modal biometrics (iris, palmprint, vein, ECG).
  2. **Presentation Attack Detection (PAD) & Deepfake Anti-Spoofing**: Zero-shot generalization against unseen mask materials and cross-generator synthetic forgeries (Diffusion/GAN).
  3. **Biometric Privacy Protection & Fairness (Bias & Fairness)**: Cancelable biometrics, homomorphic encrypted matching, and error equalization across gender, race, and age demographics.
- **Canonical Structure & Evidentiary Currency**: 11–14 pages; mandatory `Related Work`. Non-negotiable evidence: **biometric-specific evaluation protocols and metrics (TAR@FAR=1e-4/1e-5, EER, HTER, ACER, ROC/DET curves) + strict cross-dataset / leave-one-attack-out protocols + demographic fairness bias analysis**.
- **High-Frequency Rejection Red Lines**: (1) Reporting 99.9% accuracy solely under intra-dataset / known-attack protocols without cross-dataset, cross-sensor, or unseen-attack generalization tests; (2) Ignoring standard biometric metrics (reporting only classification Accuracy without FAR/FRR/EER); (3) Neglecting ethical compliance and licensing of sensitive facial/biometric datasets.
- **Close-Sibling Routing**: Cryptographic forensics & general information security → **TIFS**; generic visual representations → **TPAMI**; affective psychology computing → **TAFFC**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 51-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=297`) | Legal OA Full-Text Corpus (`n=51`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **39.7%** | 49.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **55.5 refs** | 56.5 refs | Target the unbiased population median (`55.5` references) |
| **Recent CC-OA Share** | 10.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`recognition` (72), `face` (64), `biometrics` (45), `detection` (39), `learning` (37), `identity` (37), `behavior` (33), `science` (30), `information` (27), `network` (24), `fingerprint` (23), `attack` (19), `person` (18), `biometric` (17), `feature` (17)

---

## 3. Full-Text Quantitative Benchmarks (`n = 51`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10129.0 words** | 8518.0–11425.0 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 49.0%** | 7.5–10.0 | Align with unbiased baseline (10.0w, 39.7%) |
| **Abstract Words / Sentences** | **197.0w / 8.0s** | 179.0–219.5 | Code URL in abstract: **21.6%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **81.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **36.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1716.0 words** | 946.0–1769.5 | Longer when Related Work is merged |
| **Numbered Equations** | **7.0 eqs** | 3.2–13.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.0% / 2.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **21.6% / 35.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 7.0 tabs** | Figs 6.0–11.5 · Tabs 5.0–10.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **43.1% / 60.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **279.0 words** | 178.0–301.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **56.5 / 33.3% / 53.2%** | 46.2–64.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
