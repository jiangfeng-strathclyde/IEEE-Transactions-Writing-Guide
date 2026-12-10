# IEEE Transactions on Medical Robotics and Bionics (TMRB): Journal Profile & 67-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMRB (**598 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **67** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 27, 'oa_arxiv': 28, 'oa_repo': 12}`; years: `{'2020': 6, '2021': 12, '2022': 3, '2023': 6, '2024': 15, '2025': 10, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#74` IEEE Transactions on Medical Robotics and Bionics (TMRB)
- **Positioning & Sponsoring Society**: Dedicated flagship for **medical robotics and bionic devices** co-sponsored by IEEE RAS, EMBS, and allied societies; active, squarely serving surgical robots, interventional catheters, and bionic prosthetics.
- **Reviewer Taste in One Sentence**: The make-or-break line is **"authentic clinical need + medical-grade safety/precision + phantom / ex-vivo / animal validation"**—slapping a "surgical" label onto an industrial robotic arm will never pass.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Minimally Invasive / Endoscopic / Vascular Interventional & Continuum Surgical Robots**: Modeling and precision navigation of concentric-tube or magnetically steered catheters, sensorless contact-force estimation, real-time tissue deformation tracking, and autonomous suturing/needle insertion.
  2. **Bionic Prosthetics, Exoskeletons & Micro/Nano Medical Devices**: EMG/neural-interface-driven dexterous bionic hands, lightweight compliant rehabilitation exoskeletons, swallowable capsule endoscopes, and targeted magnetically actuated microrobots.
  3. **Image-Guided Surgical Navigation & Human–Robot Shared Control**: Real-time registration of intraoperative ultrasound/MRI/endoscopy, surgeon intent recognition, and virtual fixtures for tissue protection.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–13 pages; hard currency includes **explicit clinical pain-point quantitative metrics (sub-millimeter positioning accuracy, force-feedback error, sterilization/MRI compatibility) + silicone phantom / ex-vivo animal tissue / in-vivo experiments + formal ethics/IRB/IACUC approval statements**.
- **High-Frequency Rejection Red Lines**: (1) Pure computer simulations with zero physical prototype or phantom testing; (2) Ignoring real surgical constraints (such as respiratory/cardiac tissue motion, visual occlusion, or safety redundancy).
- **Sibling Routing**: General robot platforms → **T-RO**; EEG decoding and clinical rehab assessment → **TNSRE**; pure medical imaging algorithms → **TMI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 67-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=67`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **28.5%** | 17.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **40.0 refs** | 39.0 refs | Target the unbiased population median (`40.0` references) |
| **Recent CC-OA Share** | 14.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`robotic` (40), `control` (27), `robot` (23), `exoskeleton` (16), `surgical` (16), `robotics` (15), `surgery` (15), `learning` (14), `robots` (14), `rehabilitation` (14), `soft` (12), `medical` (11), `tracking` (11), `magnetic` (10), `modeling` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 67`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 10.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8706.0 words** | 6822.0–9926.5 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 17.9%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 28.5%) |
| **Abstract Words / Sentences** | **193.0w / 8.5s** | 161.5–202.0 | Code URL in abstract: **4.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **17.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **65.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1034.0 words** | 811.0–1265.5 | Longer when Related Work is merged |
| **Numbered Equations** | **8.0 eqs** | 3.0–14.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **19.4% / 22.4%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 2.0 tabs** | Figs 6.5–12.0 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **10.4% / 20.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **198.0 words** | 148.0–279.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **39.0 / 29.5% / 45.5%** | 29.0–48.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
