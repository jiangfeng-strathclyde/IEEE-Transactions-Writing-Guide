# IEEE Transactions on Field Robotics (T-FR): Journal Profile & 33-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in T-FR (**138 total**, auditing the latest **138** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **33** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 30, 'oa_hal': 2, 'oa_repo': 1}`; years: `{'2024': 7, '2025': 11, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#113` IEEE Transactions on Field Robotics (T-FR) [Recent New Journal]
- **Positioning & Sponsoring Society**: Dedicated **flagship new journal for field and extreme-environment robotics**, launched by upgrading the legendary open-access journal *Field Robotics* into IEEE RAS; active (rapidly established top-tier reputation in 2024–2025).
- **Reviewer Taste in One Sentence**: **"Step out of the air-conditioned lab! Confront dust, mud, darkness, GPS denial, high radiation, deep seas, mines, forests, and extraterrestrial environments in real long-term autonomous operation!"** T-FR strongly rejects 5-minute demos on flat lab floors and champions hardcore system- and algorithm-level work proven against harsh real-world field conditions.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Autonomous Navigation & SLAM in Extreme Unstructured Environments**: Underground mines/caves (DARPA SubT style), dense fog/smoke/rain/snow, dense forests, turbid underwater acoustic-optical fusion, and long-range robust mapping/localization for lunar/Martian rovers.
  2. **Field Physical Interaction & Multi-Robot Swarm Operations**: Precision agricultural/forestry harvesting or spraying robots, wilderness search-and-rescue and disaster response, deep-sea/extreme-wind-farm inspection system integration and self-recovery.
  3. **Long-Term Field Deployment Experience & Open Field Benchmarks**: Systematic analysis of hardware wear, sensor degradation, energy bottlenecks, and authentic Lessons Learned from extended field campaigns.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–22 pages (thorough engineering and field logs encouraged); hard currency is **real outdoor/extreme-field long-distance/long-duration field-trial data + detailed hardware platform architecture and quantitative environmental challenge characterization + candid failure-case postmortems + real field videos and open-source datasets**.
- **High-Frequency Rejection Red Lines**: (1) **Testing only in simulation or flat indoor lab environments** (100% mismatch with T-FR's core identity—direct rejection); (2) Lacking quantitative robustness statistics under authentic field disturbances (drastic lighting shifts, foliage occlusion, wheel slip, communication dropouts).
- **Sibling Routing**: High-precision lab general robotics theory → **T-RO**; structured factory production-line automation → **T-ASE**; urban road autonomous driving → **TIV**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 33-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=138`) | Legal OA Full-Text Corpus (`n=33`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **46.4%** | 69.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **54.0 refs** | 58.0 refs | Target the unbiased population median (`54.0` references) |
| **Recent CC-OA Share** | 8.7% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`autonomous` (30), `field` (16), `planning` (15), `robotic` (13), `environments` (12), `robotics` (11), `navigation` (10), `localization` (10), `control` (8), `monitoring` (8), `inspection` (8), `learning` (8), `robot` (7), `vehicles` (7), `swarm` (6)

---

## 3. Full-Text Quantitative Benchmarks (`n = 33`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **24.0 pages** | 20.0–28.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **15263.0 words** | 13039.0–17734.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 69.7%** | 9.0–12.0 | Align with unbiased baseline (11.0w, 46.4%) |
| **Abstract Words / Sentences** | **198.0w / 8.0s** | 173.0–220.0 | Code URL in abstract: **27.3%** |
| **Index Terms Count** | **— terms** | — | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **80.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **51.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **934.0 words** | 804.0–1185.0 | Longer when Related Work is merged |
| **Numbered Equations** | **13.0 eqs** | 7.0–29.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **42.4% / 60.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **3.0 figs / 5.0 tabs** | Figs 2.0–8.0 · Tabs 3.0–7.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **42.4% / 57.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **299.0 words** | 221.0–540.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **58.0 / 43.8% / 58.0%** | 46.5–69.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
