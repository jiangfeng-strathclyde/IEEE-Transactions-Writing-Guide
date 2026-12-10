# IEEE Transactions on Haptics (ToH): Journal Profile & 37-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in ToH (**321 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **37** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 30, 'oa_repo': 6, 'oa_hal': 1}`; years: `{'2016': 1, '2019': 3, '2020': 4, '2021': 3, '2022': 3, '2023': 4, '2024': 8, '2025': 6, '2026': 5}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#82` IEEE Transactions on Haptics (ToH)
- **Positioning & Sponsoring Society**: The **sole global top dedicated journal for haptics and force feedback**, co-sponsored by the IEEE Computer Society, RAS, and CES; active.
- **Reviewer Taste in One Sentence**: Bridges **mechatronic hardware, mechanics-based rendering algorithms, and human tactile psychophysics**—always revolving around "how machines accurately synthesize, transmit, or sense force, texture, temperature, and vibrotactile cues for human skin and muscles."
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Novel Haptic Actuators & Wearable Haptic Interfaces**: Ultrasonic mid-air haptics, surface electrostatic friction modulation, flexible skin-patch actuators, high-transparency force-feedback teleoperation masters, and VR haptic gloves.
  2. **Physics-Driven Haptic Rendering & High-Frequency Control**: Kilohertz (1 kHz) passivity-guaranteed stable rendering of rigid/soft-tissue contact, and data-driven modeling of real surface textures.
  3. **Human Tactile Psychophysics & Robotic Tactile Sensing**: Empirical human Just Noticeable Difference (JND) thresholds, visuo-tactile cross-modal illusion mechanisms, and high-resolution electronic-skin sensing.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–14 pages; hardware papers must report force/displacement/frequency-bandwidth measurements; interaction/rendering papers almost **mandatorily require formal human-subject psychophysical experiments (IRB ethics approval, staircase / 2AFC discrimination protocols, ANOVA statistical significance and confidence intervals)**.
- **High-Frequency Rejection Red Lines**: (1) Claiming "realistic haptic feedback" without **human-subject controlled psychophysical experiments**; (2) Haptic hardware bandwidth or latency falling outside human cutaneous perceptual physiological ranges.
- **Sibling Routing**: Visual graphics & VR interaction → **TVCG**; pure robotic manipulation/grasping control → **T-RO**; precision mechatronic actuation without haptic human factors → **TMECH**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 37-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=37`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **34.5%** | 27.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **44.0 refs** | 40.0 refs | Target the unbiased population median (`44.0` references) |
| **Recent CC-OA Share** | 21.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`haptic` (57), `feedback` (29), `tactile` (28), `perception` (23), `vibrotactile` (17), `haptics` (17), `virtual` (17), `rendering` (13), `vibration` (13), `force` (13), `touch` (12), `device` (11), `human` (11), `stimulation` (10), `control` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 37`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9562.0 words** | 8020.0–11778.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 27.0%** | 9.0–15.0 | Align with unbiased baseline (11.0w, 34.5%) |
| **Abstract Words / Sentences** | **183.5w / 8.0s** | 153.5–200.0 | Code URL in abstract: **2.9%** |
| **Index Terms Count** | **5.0 terms** | 4.5–6.5 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **42.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **71.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1025.5 words** | 734.8–1644.2 | Longer when Related Work is merged |
| **Numbered Equations** | **7.0 eqs** | 3.0–15.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.7% / 2.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **8.1% / 10.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 2.0 tabs** | Figs 7.2–13.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 8.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **276.0 words** | 186.5–412.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.0 / 24.7% / 42.7%** | 29.0–50.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
