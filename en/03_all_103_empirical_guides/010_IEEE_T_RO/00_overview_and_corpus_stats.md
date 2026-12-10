# IEEE Transactions on Robotics (T-RO): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in T-RO (**1,701 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 180, 'oa_hal': 40}`; years: `{'2023': 12, '2024': 75, '2025': 76, '2026': 57}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#10` IEEE Transactions on Robotics (T-RO)
- **Positioning & Sponsoring Society**: The undisputed **#1 global crown journal in robotics** sponsored by the IEEE Robotics and Automation Society (RAS); active, with unmatched rigor in review standards and paper substance across the robotics community.
- **Reviewer Taste in One Sentence**: **"Deep robotics principles (mathematics/geometry/physics/control/planning) + airtight Real-Robot Hardware Experiments!"** At T-RO, pure-simulation papers have near-zero acceptance (save for milestone pure mathematical kinematics or planning theory).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dexterous Manipulation, Embodied Intelligence & Contact Dynamics**: Visuo-tactile dexterous hand manipulation in unstructured environments, compliant force control, deformable-object manipulation, and long-horizon mobile manipulation.
  2. **High-Dynamic Locomotion/Flight & Bio-Inspired/Soft Robots**: Robust whole-body control (WBC / RL+MPC) for quadrupeds/humanoids on complex terrain, agile high-speed drone flight through clutter, continuum mechanics modeling and closed-loop control of soft robots.
  3. **Robust SLAM, Motion Planning & Multi-Robot Coordination**: Tightly coupled factor-graph/neural SLAM in perceptually degraded environments, real-time collision-free optimal planning in high-dimensional configuration spaces, and distributed multi-robot exploration.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–18 page long-form benchmark; must include a **high-quality complete real-robot Supplementary Video**; experimental hard currency is **multi-scenario, multi-trial success-rate statistics on physical robots + real-robot comparisons against top contemporary SOTA baselines + ablations and honest failure-case analyses**, with open-source code and hardware BOMs strongly favored.
- **High-Frequency Rejection Red Lines**: (1) **Only MuJoCo/Isaac Gym/Gazebo simulation with no physical robot hardware validation** (95% direct rejection); (2) Real-robot experiments that show a cherry-picked 1-shot demo video lacking repeatability statistics and strong real-robot baselines; (3) Missing foundational mechanics/geometry/algorithmic novelty—just system integration.
- **Sibling Routing**: Long-duration deployment in mines/forests/polar/deep-sea extreme field environments → **T-FR**; precision mechatronic structures and actuator hardware innovation → **TMECH**; factory production-line automation scheduling → **T-ASE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **44.0%** | 40.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **57.0 refs** | 58.5 refs | Target the unbiased population median (`57.0` references) |
| **Recent CC-OA Share** | 11.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (28), `learning` (25), `robotic` (22), `robot` (22), `robots` (21), `planning` (19), `motion` (16), `manipulation` (13), `estimation` (12), `navigation` (11), `soft` (11), `multirobot` (11), `environments` (9), `slam` (9), `target` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **20.0 pages** | 17.0–20.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **14101.5 words** | 12677.0–15525.2 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 40.9%** | 8.0–11.0 | Align with unbiased baseline (11.0w, 44.0%) |
| **Abstract Words / Sentences** | **187.0w / 8.0s** | 163.0–217.0 | Code URL in abstract: **12.4%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **62.5%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **39.8%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1139.0 words** | 879.2–1534.8 | Longer when Related Work is merged |
| **Numbered Equations** | **25.0 eqs** | 14.0–42.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **27.3% / 25.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **53.2% / 65.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **14.0 figs / 5.0 tabs** | Figs 10.0–18.0 · Tabs 2.0–7.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **29.5% / 49.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **260.0 words** | 193.0–401.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **58.5 / 26.3% / 46.7%** | 48.0–71.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
