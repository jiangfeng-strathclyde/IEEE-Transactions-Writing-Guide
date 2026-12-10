# IEEE Transactions on Image Processing (TIP): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TIP (**3,747 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 30, 'oa_arxiv': 189, 'oa_repo': 1}`; years: `{'2022': 9, '2023': 47, '2024': 59, '2025': 50, '2026': 55}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#3` IEEE Transactions on Image Processing (TIP)
- **Positioning & Sponsoring Society**: Flagship image processing journal of the IEEE Signal Processing Society (active and healthy). Paired with TPAMI as the twin pillars of vision and imaging, but stamped with the **distinctive mathematical rigor of the Signal Processing Society (SPS)**.
- **Reviewer Taste in One Sentence**: TIP reviewers deeply care that **"an image is fundamentally a 2D/high-dimensional physical and statistical signal"**—your method must be rooted in an explicit mathematical model of image degradation, sampling, frequency/geometry, sparsity, diffusion, or compression, rather than an engineering backbone swap.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Degradation Modeling for Restoration & Enhancement**: Real non-uniform blur, low-light noise distributions, underwater/haze scattering, blind super-resolution, and joint degradation-kernel estimation.
  2. **Image/Point-Cloud/3D Compression & Image Quality Assessment (IQA)**: Rate-distortion (R-D) optimal coding, perceptual quality metrics, and Human Visual System (HVS) modeling.
  3. **Theory-Driven Visual Representation, Segmentation, Registration, & Generation**: Embedding variational models, optimal transport, implicit neural representations, diffusion priors, or deep unrolling into image-processing inverse problems.
- **Canonical Structure & Evidentiary Currency**: Typically 12–15 pages; ~60% include a standalone `II. Related Work` (pure mathematical signal-modeling papers often fold it into the Introduction); equation density is noticeably higher than general CV venues (frequently accompanied by optimization derivations or convergence/error bounds). Experiments must include **objective metrics (PSNR/SSIM/LPIPS/FID) + high-res zoomed-in visual comparisons (with error residual maps) + real-world degraded captures + runtime/parameter-count tables**.
- **High-Frequency Rejection Red Lines**: (1) Testing solely on synthetic Gaussian noise or bicubic downsampling without real-world degraded image validation; (2) Visual comparison crops showing no perceptible improvement or introducing obvious artifacts; (3) Lack of mathematical motivation, e.g., grafting generic CV attention blocks onto a restoration backbone.
- **Close-Sibling Routing**: Hardware-optics co-design → **TCI**; high-level semantic general recognition → **TPAMI**; video coding standards & implementation → **TCSVT**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **47.5%** | 39.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **65.0 refs** | 65.0 refs | Target the unbiased population median (`65.0` references) |
| **Recent CC-OA Share** | 0.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`image` (40), `learning` (32), `segmentation` (22), `video` (17), `network` (16), `detection` (16), `models` (15), `domain` (15), `diffusion` (14), `alignment` (13), `generation` (11), `semantic` (11), `fusion` (11), `adaptation` (10), `recognition` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10373.0 words** | 9300.5–11507.2 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 39.1%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 47.5%) |
| **Abstract Words / Sentences** | **209.0w / 9.0s** | 180.0–234.5 | Code URL in abstract: **45.0%** |
| **Index Terms Count** | **4.0 terms** | 3.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **84.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **19.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1157.5 words** | 986.2–1358.8 | Longer when Related Work is merged |
| **Numbered Equations** | **15.0 eqs** | 10.2–22.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **15.9% / 11.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **35.9% / 60.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 7.0 tabs** | Figs 7.0–11.0 · Tabs 5.0–9.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **78.6% / 63.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **167.5 words** | 121.8–234.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **65.0 / 38.1% / 63.6%** | 55.0–77.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
