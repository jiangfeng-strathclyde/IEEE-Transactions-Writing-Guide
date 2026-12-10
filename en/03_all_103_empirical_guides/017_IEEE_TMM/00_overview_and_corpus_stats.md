# IEEE Transactions on Multimedia (TMM): Journal Profile & 218-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMM (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **218** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 15, 'oa_arxiv': 203}`; years: `{'2023': 37, '2024': 47, '2025': 62, '2026': 72}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#17` IEEE Transactions on Multimedia (TMM)
- **Positioning & Sponsoring Society**: The #1 multimedia flagship jointly sponsored by four core IEEE societies (SPS, CS, CASS, ComSoc) (active and healthy), combining both content-understanding and media-systems lineages.
- **Reviewer Taste in One Sentence**: **"Multimedia / Multimodal" is the primary life-or-death threshold!** Reviewers prize synergistic semantic understanding, cross-modal generation/editing across vision, audio, text, 3D/point clouds, and immersive media (VR/holography), or transmission and Quality of Experience (QoE) optimization for real-world streaming media.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Fine-Grained Cross-Modal Alignment, Retrieval, & Generation**: Text-to-image/video generation, audio-visual synchronization/localization/separation, hallucination mitigation in MLLMs, and fine-grained cross-modal retrieval.
  2. **Multimedia Content Editing, Forensics, & Quality Assessment**: Digital human animation, immersive point-cloud/360° video quality assessment, and multimodal misinformation/deepfake detection.
  3. **Adaptive Multimedia Delivery & Immersive Systems**: Joint Adaptive Bitrate (ABR) and QoE optimization for low-latency live streaming, 360° panoramic video, and volumetric video.
- **Canonical Structure & Evidentiary Currency**: 12–14 pages; mandatory `II. Related Work`; table-dense (5–7 tables). Core evidence: **multimodal complementarity ablations (proving genuine synergy across modalities), cross-modal attention/retrieval visualizations, multi-benchmark SOTA comparisons, and open-source code**; streaming-systems papers require real network trace (e.g., 4G/5G/FCC trace) simulations or testbed measurements.
- **High-Frequency Rejection Red Lines**: (1) Submitting **unimodal pure-image classification/detection** to TMM (frequent desk reject: *"Not sufficiently multimedia-oriented"*); (2) Multimodal fusion limited to naive feature concatenation (`Concat`) without analyzing modality gaps or alignment root causes; (3) Omitting recent 2-year CVPR/ACM MM/TMM baselines.
- **Close-Sibling Routing**: Unimodal low-level image restoration → **TIP**; video coding & pure vision efficiency → **TCSVT**; unimodal unified vision principles → **TPAMI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 218-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=218`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 10.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 45.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 62.5 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 218`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 12.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9658.0 words** | 8732.5–10944.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 45.0%** | 8.0–11.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **199.0w / 9.0s** | 174.0–224.8 | Code URL in abstract: **35.4%** |
| **Index Terms Count** | **4.0 terms** | 3.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **94.5%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **20.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1081.0 words** | 933.0–1292.0 | Longer when Related Work is merged |
| **Numbered Equations** | **13.0 eqs** | 9.0–17.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **4.6% / 4.1%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **30.3% / 67.4%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 7.0 tabs** | Figs 6.0–10.0 · Tabs 5.0–10.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **86.2% / 55.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **155.5 words** | 122.8–215.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **62.5 / 43.1% / 66.7%** | 53.0–73.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
