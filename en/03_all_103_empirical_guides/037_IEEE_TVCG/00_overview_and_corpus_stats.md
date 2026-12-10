# IEEE Transactions on Visualization and Computer Graphics (TVCG): Journal Profile & 217-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TVCG (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **217** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 91, 'oa_arxiv': 126}`; years: `{'2024': 30, '2025': 101, '2026': 85, '2027': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#37` IEEE Transactions on Visualization and Computer Graphics (TVCG)
- **Positioning & Sponsoring Society**: The world's #1 journal in computer graphics, visualization, and VR/AR (CCF-A, deeply tied to IEEE VIS / IEEE VR / ISMAR), sponsored by the IEEE Computer Society (active and healthy).
- **Reviewer Taste in One Sentence**: **A trinity of "visual insight, real-time rendering aesthetics, and human interaction experience"!** Pure algorithmic metric gains fall far short at TVCG—you must prove your visualization, graphics, or VR technique demonstrably enhances human comprehension of complex data, rendering realism, or immersive interaction efficiency.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Visual Analytics Systems**: Novel visual encodings and interactive exploration systems for high-dimensional scientific data, LLM internals (XAI Viz), or urban/financial/biological multi-dimensional datasets.
  2. **Real-Time Rendering & Geometry Processing**: Real-time editing and physics simulation for NeRF / 3D Gaussian Splatting (3DGS), ray tracing, mesh parameterization, and photorealistic material modeling.
  3. **VR/AR/MR Perception & Spatial Interaction**: Cybersickness mitigation, redirected walking, multisensory spatial interaction, virtual-real photometric consistency, and collaborative XR.
- **Canonical Structure & Evidentiary Currency**: 12–16 pages; places extreme weight on **high-caliber visual presentation (a compelling Teaser figure + crisp renders/UI screenshots + companion demo video)**. Visualization and XR papers are almost **required to pair a "domain-expert Case Study + controlled quantitative User Study (with NASA-TLX/SUS scales and ANOVA/t-test significance)"**; graphics papers must report real-time frame rates (ms/FPS), VRAM footprint, and physical error maps.
- **High-Frequency Rejection Red Lines**: (1) Visualization papers that merely showcase a custom UI **without systematic visual-design rationale, expert interviews, and user evaluation**; (2) Cluttered figures or jarring color palettes inside the paper itself (a cardinal sin to TVCG reviewers); (3) Graphics papers missing quantitative real-time rendering comparisons.
- **Close-Sibling Routing**: Pure computer vision recognition/understanding → **TPAMI**; haptic hardware & force-feedback psychophysics → **ToH**; human-machine cognitive workload & ergonomics → **THMS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 217-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=217`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 11.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 57.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 67.0 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 217`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 11.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11821.0 words** | 10547.0–13699.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 57.1%** | 9.0–13.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **193.5w / 8.0s** | 172.0–229.0 | Code URL in abstract: **11.1%** |
| **Index Terms Count** | **4.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **73.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **55.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1688.0 words** | 1193.8–1750.2 | Longer when Related Work is merged |
| **Numbered Equations** | **7.0 eqs** | 3.0–12.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.8% / 1.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **14.3% / 40.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 3.0 tabs** | Figs 6.0–12.0 · Tabs 1.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **20.7% / 34.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **200.0 words** | 138.0–287.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **67.0 / 24.4% / 41.0%** | 53.0–79.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
