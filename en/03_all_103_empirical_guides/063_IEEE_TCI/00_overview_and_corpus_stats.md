# IEEE Transactions on Computational Imaging (TCI): Journal Profile & 146-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCI (**724 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **146** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 52, 'oa_arxiv': 94}`; years: `{'2016': 4, '2017': 16, '2018': 9, '2019': 9, '2020': 20, '2021': 14, '2022': 14, '2023': 18, '2024': 16, '2025': 12, '2026': 14}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#63` IEEE Transactions on Computational Imaging (TCI)
- **Positioning & Sponsoring Society**: Flagship computational imaging journal led by the IEEE Signal Processing Society in partnership with CASS/EDS/Photonics (active and healthy), combining **physical optics depth with hardcore inverse-problem reconstruction math**.
- **Reviewer Taste in One Sentence**: **"Computational Imaging = Physical Forward Imaging System + Computational Inverse Reconstruction (and ideally Hardware–Software Co-design)"!** Pure image post-processing detached from physical imaging mechanics does not belong at TCI.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **End-to-End Optical Co-design**: Jointly optimizing metasurfaces, diffractive optical elements (DOEs), or coded-aperture phase masks alongside backend reconstruction networks to surpass conventional camera limits in depth-of-field, spectrum, or resolution.
  2. **Physics-Prior-Driven Inverse Reconstruction**: Solving ill-posed inverse problems in CT/MRI/ultrasound, lensless imaging, non-line-of-sight (NLOS) imaging, holography/phase retrieval, and snapshot compressive hyperspectral imaging (CASSI) via Plug-and-Play, deep unrolling, or diffusion priors.
  3. **Novel Physical Sensing Modeling**: Exact noise statistics and reconstruction theory for single-photon avalanche diodes (SPADs), event cameras, and quantum imaging.
- **Canonical Structure & Evidentiary Currency**: 12–15 pages; Section II typically goes straight to the **exact physical forward model $y = \mathcal{A}(x) + n$** (including Point Spread Function PSF, system calibration, and noise statistics). Core evidence: **simulation validation + real optical benchtop prototype captures (Real Experimental Data / Prototype Measurements) + system calibration mismatch analysis**.
- **High-Frequency Rejection Red Lines**: (1) Taking off-the-shelf RGB photos for super-resolution/denoising/segmentation with zero physical imaging system or sensor forward model (instant reject—send to TIP); (2) Idealized simulations only, lacking real physical acquisitions or discussion of calibration model mismatch.
- **Close-Sibling Routing**: Pure clinical medical imaging diagnosis → **TMI**; general natural image restoration → **TIP**; spaceborne remote-sensing imaging → **TGRS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 146-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=146`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **30.0%** | 18.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **50.0 refs** | 54.0 refs | Target the unbiased population median (`50.0` references) |
| **Recent CC-OA Share** | 10.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`imaging` (69), `reconstruction` (46), `image` (24), `network` (21), `tomography` (20), `learning` (18), `deep` (18), `diffusion` (13), `neural` (13), `isar` (10), `mri` (10), `super-resolution` (10), `radar` (9), `spectral` (9), `sparse` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 146`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9766.5 words** | 8452.2–11191.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 18.5%** | 8.2–12.0 | Align with unbiased baseline (10.0w, 30.0%) |
| **Abstract Words / Sentences** | **180.5w / 8.0s** | 153.8–216.5 | Code URL in abstract: **13.2%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **28.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **33.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1161.0 words** | 959.2–1470.0 | Longer when Related Work is merged |
| **Numbered Equations** | **23.0 eqs** | 13.8–34.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **31.5% / 18.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **45.2% / 52.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 3.0 tabs** | Figs 7.2–12.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **19.9% / 36.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **241.5 words** | 164.0–425.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **54.0 / 28.1% / 42.0%** | 44.0–64.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
