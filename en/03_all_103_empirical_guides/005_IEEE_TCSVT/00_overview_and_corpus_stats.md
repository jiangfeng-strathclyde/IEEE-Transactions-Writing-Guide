# IEEE Transactions on Circuits and Systems for Video Technology (TCSVT): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCSVT (**3,781 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 27, 'oa_repo': 1, 'oa_arxiv': 192}`; years: `{'2020': 7, '2021': 27, '2022': 33, '2023': 37, '2024': 49, '2025': 29, '2026': 38}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#5` IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)
- **Positioning & Sponsoring Society**: Flagship video technology and vision systems journal of the IEEE Circuits and Systems Society (CASS) (active and healthy), known for fast review turnaround and high impact across both video coding and computer vision.
- **Reviewer Taste in One Sentence**: Equally prizes **hardcore video compression and coding standards (H.266/VVC, AV1, neural video coding, point-cloud compression)** and **strong spatiotemporal modeling or efficiency/real-time constrained video understanding, tracking, Re-ID, and lightweight vision systems**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Video, Point-Cloud, & Video Coding for Machines (VCM)**: Reducing BD-Rate while controlling encoding/decoding latency via inter-frame motion estimation, context entropy models, or hardware-friendly transforms.
  2. **Long-Video Spatiotemporal Consistency & Efficient Video Understanding**: Solving temporal flicker, long-range forgetting, and VRAM explosion in video segmentation, tracking, action recognition, and video generation/inpainting.
  3. **Algorithm–System / Compute–Accuracy Pareto Trade-offs**: Pruning, distillation, sparsification, or hardware-friendly vision architectures tailored for edge devices and high-framerate streaming.
- **Canonical Structure & Evidentiary Currency**: Typically 12–14 pages; standalone `II. Related Work`. Video coding papers must include **BD-Rate / BD-PSNR tables, rate-distortion (R-D) curves, and encoding/decoding runtime & complexity analysis**. General vision papers must include **multi-benchmark video SOTA tables, temporal ablations, FPS/FLOPs/Params efficiency comparisons, and cross-frame visualizations**.
- **High-Frequency Rejection Red Lines**: (1) Minor tweaks on static single images with neither a "video/spatiotemporal" dimension nor "circuit/system/compute-efficiency" considerations; (2) Coding experiments not following JVET/CTC Common Test Conditions; (3) Reporting accuracy without inference speed (FPS) or computational overhead.
- **Close-Sibling Routing**: Pure mathematical single-image restoration → **TIP**; audio/text/video cross-modal fusion → **TMM**; pure chip/AI hardware tape-out → **TCASAI / TVLSI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 9.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **54.5%** | 34.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **58.5 refs** | 63.0 refs | Target the unbiased population median (`58.5` references) |
| **Recent CC-OA Share** | 2.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`image` (33), `detection` (27), `video` (23), `learning` (22), `network` (21), `segmentation` (14), `fusion` (14), `object` (14), `semantic` (14), `enhancement` (11), `tracking` (11), `reconstruction` (10), `visual` (10), `hierarchical` (9), `temporal` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 13.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10260.0 words** | 8967.0–11623.5 | Keep high information density |
| **Title Words / Colon %** | **9.0w / 34.1%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 54.5%) |
| **Abstract Words / Sentences** | **201.0w / 9.0s** | 172.0–234.0 | Code URL in abstract: **35.7%** |
| **Index Terms Count** | **4.0 terms** | 3.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **87.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **18.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1094.0 words** | 936.0–1314.8 | Longer when Related Work is merged |
| **Numbered Equations** | **13.0 eqs** | 9.0–17.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **5.5% / 2.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **30.0% / 62.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 7.0 tabs** | Figs 7.0–12.0 · Tabs 5.0–9.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **70.5% / 49.5%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **157.0 words** | 119.0–220.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **63.0 / 45.8% / 67.9%** | 50.5–75.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
