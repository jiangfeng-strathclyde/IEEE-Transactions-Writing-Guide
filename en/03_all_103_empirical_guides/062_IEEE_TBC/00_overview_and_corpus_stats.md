# IEEE Transactions on Broadcasting (TBC): Journal Profile & 53-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TBC (**343 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **53** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 30, 'oa_hal': 23}`; years: `{'2017': 4, '2018': 7, '2019': 3, '2020': 2, '2021': 4, '2022': 6, '2023': 6, '2024': 13, '2025': 4, '2026': 4}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#62` IEEE Transactions on Broadcasting (TBC)
- **Positioning & Sponsoring Society**: The sole core flagship of the IEEE Broadcast Technology Society (BTS), active and consistently ranked in the top tier of telecommunications and broadcast engineering.
- **Reviewer Taste in One Sentence**: Tightly aligned with **"efficient broadcasting, multicasting, and high-quality audiovisual content delivery to massive numbers of terminals"**—spanning physical-layer broadcast standards (ATSC 3.0, DVB-I, 5G Broadcast/MBS), ultra-reliable channel coding and modulation, immersive A/V coding/streaming, and subjective Quality of Experience (QoE).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Next-generation broadcast & 5G/6G converged multicast physical layers**: Layered Division Multiplexing (LDM), space-air-ground integrated satellite broadcasting, Single Frequency Network (SFN) synchronization, and multipath-resilient reception.
  2. **UHD / immersive audiovisual delivery & QoE assessment**: Adaptive bitrate streaming, packet-loss concealment, and no-reference video quality assessment (VQA) for 8K/HDR, panoramic video, and point-cloud media.
  3. **Intelligent broadcast infrastructure & emerging services**: Broadcast-based passive sensing/positioning, emergency alerting, and AI-assisted broadcast operations.
- **Typical Structure & Empirical Evidence Currency**: 10–14 pages; strongly favors **parameter configurations aligned with international broadcast standards (ATSC / DVB / 3GPP MBS)**. Physical-layer papers must present BER/FER/coverage curves and complexity analysis; video/QoE papers must evaluate standard benchmarks (LIVE / KoNViD / VVC sequences) with subjective-objective correlation (PLCC / SROCC) and bitrate-saving tables.
- **High-Frequency Rejection Red Lines**: ① Pure point-to-point wireless communication papers with no relevance to broadcasting, multicasting, or audiovisual distribution (belongs in TWC/TVT); ② Simulation parameters detached from standard broadcast bandwidths and frame structures.
- **Sibling Routing**: Pure point-to-point wireless communications → **TWC / TCOM**; pure video/visual understanding → **TCSVT**; cross-modal media understanding → **TMM**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 53-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=53`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **27.0%** | 17.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **45.0 refs** | 38.5 refs | Target the unbiased population median (`45.0` references) |
| **Recent CC-OA Share** | 10.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`video` (40), `quality` (29), `image` (29), `broadcasting` (25), `compression` (25), `assessment` (23), `coding` (21), `information` (21), `broadcast` (17), `networks` (16), `point` (13), `optimization` (13), `joint` (12), `deep` (12), `network` (12)

---

## 3. Full-Text Quantitative Benchmarks (`n = 53`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 11.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9045.0 words** | 7199.0–10712.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 17.0%** | 9.0–12.0 | Align with unbiased baseline (11.0w, 27.0%) |
| **Abstract Words / Sentences** | **178.5w / 8.0s** | 144.2–223.8 | Code URL in abstract: **7.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **40.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **7.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1061.0 words** | 799.0–1359.0 | Longer when Related Work is merged |
| **Numbered Equations** | **18.0 eqs** | 11.8–32.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **9.4% / 5.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **17.0% / 69.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 4.0 tabs** | Figs 7.0–13.0 · Tabs 2.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **22.6% / 15.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **224.0 words** | 158.5–343.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **38.5 / 31.1% / 49.5%** | 30.5–49.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
