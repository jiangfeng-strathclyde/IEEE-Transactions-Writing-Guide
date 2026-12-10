# IEEE Transactions on Magnetics (TMAG): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMAG (**3,669 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 89, 'oa_arxiv': 61}`; years: `{'2021': 19, '2022': 27, '2023': 22, '2024': 50, '2025': 18, '2026': 14}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#92` IEEE Transactions on Magnetics (TMAG)
- **Positioning & Sponsoring Society**: Sole core flagship of the IEEE Magnetics Society, active and healthy, tightly tied to premier conferences INTERMAG, MMM, and CEFC.
- **Reviewer Taste in One Sentence**: Comprehensively covers **fundamental magnetics and spintronics (MRAM/skyrmions), high-performance permanent/soft magnetic materials, low-frequency finite-element CEM numerical methods, and magnetic sensors/recording/actuators**; demands clear magnetic physical insight backed by experimental or high-order numerical verification.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Spintronics & Magnetic Memory/Computing**: Low-power switching dynamics of STT/SOT-MRAM, micromagnetic simulation and measurement of antiferromagnetic/topological skyrmion neuromorphic and logic devices.
  2. **Advanced Magnetic Materials & High-Frequency Core Loss Physics**: Low-loss high-frequency soft magnetic composites, microscopic coercivity mechanisms in heavy-rare-earth-free permanent magnets, and amorphous/nanocrystalline magnetostrictive/magnetocaloric materials.
  3. **Low-Frequency CEM & Magnetic Sensing Systems**: High-accuracy EM finite element (FEM)/model order reduction (MOR)/topology optimization algorithms, ultra-sensitive magnetometers (TMR/GMR/fluxgate), and wireless power transfer magnetic couplers.
- **Typical Writing Skeleton & Hard Evidence Currency**: 7–10 pages (concise and efficient); hard currency includes **micromagnetic simulations (MuMax3/OOMMF) or high-precision FEM convergence verification + real magnetic measurements (VSM/SQUID hysteresis loops, core loss testing, spintronic resistance switching curves)**.
- **High-Frequency Rejection Red Lines**: ① Full rotating electric machine electromechanical energy conversion and back-to-back dynamometer tests (better suited for TEC); ② Simply running commercial FEM software to plot basic flux contours without numerical algorithm innovation or new magnetic material/device findings.
- **Sister-Journal Routing**: High-power electric machines and energy conversion go to **TEC**; high-frequency RF antennas/microwaves go to **TAP / TMTT**; superconducting high-field magnets go to **TAS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **7.0%** | 7.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **16.0 refs** | 18.0 refs | Target the unbiased population median (`16.0` references) |
| **Recent CC-OA Share** | 9.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`magnetic` (76), `magnet` (19), `motor` (17), `properties` (17), `modeling` (15), `sub` (15), `permanent` (14), `electromagnetic` (13), `motors` (13), `synchronous` (12), `field` (11), `analytical` (11), `considering` (10), `torque` (10), `magnetics` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **6.0 pages** | 5.0–7.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **3323.5 words** | 2939.8–4286.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 7.3%** | 10.0–14.0 | Align with unbiased baseline (13.0w, 7.0%) |
| **Abstract Words / Sentences** | **122.0w / 5.0s** | 95.5–172.5 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **0.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **24.2%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **449.0 words** | 340.0–622.0 | Longer when Related Work is merged |
| **Numbered Equations** | **10.0 eqs** | 5.5–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.7% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **2.7% / 7.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **6.0 figs / 2.0 tabs** | Figs 4.0–9.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 3.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **153.0 words** | 126.0–220.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **18.0 / 25.8% / 37.5%** | 12.0–25.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
