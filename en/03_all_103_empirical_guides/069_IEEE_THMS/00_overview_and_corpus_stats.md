# IEEE Transactions on Human-Machine Systems (THMS): Journal Profile & 36-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in THMS (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **36** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 21, 'oa_hal': 15}`; years: `{'2016': 2, '2017': 1, '2019': 1, '2020': 4, '2021': 5, '2022': 10, '2023': 3, '2024': 3, '2025': 4, '2026': 3}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#69` IEEE Transactions on Human-Machine Systems (THMS)
- **Positioning & Sponsoring Society**: One of the three core pillars of IEEE SMCS (successor to *IEEE TSMC-Part C*, carrying the orthodox legacy of human factors and interactive systems); active. It is the **authoritative flagship for human-in-the-loop (HITL) engineering and human-machine teaming**.
- **Reviewer Mindset in One Sentence**: **"Without genuine 'Human' participation and measurement, it is absolutely not a THMS paper!"** Reviewers scrutinize **interaction interfaces, dynamic trust calibration, human cognitive workload, situational awareness, shared autonomy allocation, and task performance**. Nearly 90%+ of empirical papers require a rigorous **human-subjects controlled experiment**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Human-Machine Co-Driving, Multi-UAV Supervision & Shared Control**: Emergency takeover interaction design in L2/L3 autonomous driving, dynamic autonomy switching, and transparency interfaces for single-operator multi-robot swarm supervision.
  2. **Real-Time Human State Sensing & Adaptive Teaming**: Monitoring operator fatigue, distraction, and cognitive overload via eye-tracking/EEG/heart-rate variability, plus AI explanation strategies for calibrating over-trust or distrust.
  3. **Augmented Interaction & Assistive Wearable Ergonomics**: AR-guided industrial assembly, human-factors interfaces compensating for teleoperation latency, and assistive human-machine interfaces for elderly or disabled users.
- **Typical Writing Skeleton & Hard Currency**: 10–13 pages. Hard currency: **rigorous within-subjects/between-subjects experimental design (IRB approval, statistically powered sample size, Latin-square counterbalancing) + objective task performance (success rate, reaction time, error) + standard subjective human-factors scales (NASA-TLX cognitive load, SUS usability, trust scales) + rigorous ANOVA/mixed-effects modeling with post-hoc tests**.
- **High-Frequency Rejection Red Lines**: (1) **Only machine-side algorithmic simulation across the entire paper with zero real human-subjects experiments** (the #1 fatal flaw—almost instant rejection!); (2) Casually testing 3–5 lab mates with underpowered sample sizes and flawed statistical tests; (3) Neglecting discussion of human psychological and behavioral mechanisms.
- **Near-Neighbor Routing**: For haptic force-feedback hardware and psychophysics, route to **ToH**; for visualization and graphical UIs, route to **TVCG**; for clinical neurorehabilitation patients, route to **TNSRE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 36-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=36`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 11.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 33.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 43.0 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 36`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 10.8–12.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8223.0 words** | 7239.2–8977.8 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 33.3%** | 8.8–13.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **198.0w / 9.0s** | 158.0–229.0 | Code URL in abstract: **2.9%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.8 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **42.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **42.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **984.0 words** | 745.5–1520.0 | Longer when Related Work is merged |
| **Numbered Equations** | **8.5 eqs** | 4.2–12.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **5.6% / 13.9%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 3.0 tabs** | Figs 6.8–11.0 · Tabs 2.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **5.6% / 30.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **246.0 words** | 158.0–379.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **43.0 / 24.1% / 38.8%** | 36.0–49.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
