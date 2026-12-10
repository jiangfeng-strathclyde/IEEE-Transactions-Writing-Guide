# IEEE/ASME Transactions on Mechatronics (TMECH): Journal Profile & 80-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMECH (**2,213 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **80** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 25, 'oa_arxiv': 52, 'oa_repo': 3}`; years: `{'2022': 14, '2023': 14, '2024': 15, '2025': 16, '2026': 21}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#27` IEEE/ASME Transactions on Mechatronics (TMECH)
- **Positioning & Sponsoring Society**: The **#1 global crown journal in mechatronics**, co-sponsored by IEEE IES, IEEE RAS, and ASME; active, emphasizing the four-way synergy of mechanics, electronics, sensing, and control.
- **Reviewer Taste in One Sentence**: **"Never accepts pure-software algorithm papers, and never accepts pure mechanical CAD drawing papers!"** TMECH's soul lies in the **deep co-design of Mechanism/Actuator – Power/Electronics – Sensor – Control, backed by real precision hardware prototype testing**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Precision Micro/Nano-Positioning & Novel Mechatronic Actuators**: Hysteresis modeling, nanometer-scale tracking control, and vibration suppression for piezoelectric / voice-coil / linear-motor / magnetic-levitation / flexure-hinge nanopositioning stages.
  2. **Human-Centered Mechatronic Equipment & Smart Mechanisms**: Wearable exoskeleton drive mechanisms, pneumatic/cable-driven soft manipulators, magnetically actuated micro/nano-robots, and integrated high-precision force/tactile sensing joints.
  3. **Online System Identification, Friction/Backlash Compensation & Smart Diagnostics**: Nonlinear dynamics compensation and high-precision real-time closed-loop control for harmonic drives, CNC machine tools, and precision servo systems.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Compact length (typically 10–12 pages, tight pacing); must include **clear mechatronic system dynamics/physics equations + detailed prototype mechanical design and hardware integration diagrams + real physical mechatronic testbench measurements (tracking error curves, step response, Bode frequency response, repeatability accuracy, and disturbance rejection tests)**.
- **High-Frequency Rejection Red Lines**: (1) **No physical hardware prototype testing—relying solely on MATLAB/Simulink simulation** (near-automatic Desk Reject); (2) Using an off-the-shelf commercial robot body verbatim where the control algorithm also lacks deep coupling to mechatronic physics.
- **Sibling Routing**: High-level general robotics planning/SLAM → **T-RO**; pure power electronics converters → **TPEL / TIE**; pure control theory → **TAC / TCST**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 80-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=80`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **22.2%** | 33.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **34.0 refs** | 36.0 refs | Target the unbiased population median (`34.0` references) |
| **Recent CC-OA Share** | 4.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (90), `robot` (41), `robots` (37), `robotic` (29), `learning` (27), `modeling` (26), `actuator` (23), `estimation` (21), `optimization` (21), `soft` (16), `force` (15), `planning` (15), `manipulation` (15), `exoskeleton` (15), `sensing` (14)

---

## 3. Full-Text Quantitative Benchmarks (`n = 80`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 11.0–12.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8344.0 words** | 7599.0–9149.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 33.8%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 22.2%) |
| **Abstract Words / Sentences** | **177.0w / 8.0s** | 152.5–196.0 | Code URL in abstract: **3.9%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **27.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **29.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1029.5 words** | 869.5–1271.5 | Longer when Related Work is merged |
| **Numbered Equations** | **20.0 eqs** | 13.0–32.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **21.2% / 17.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **31.2% / 25.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 3.0 tabs** | Figs 8.0–13.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **15.0% / 22.5%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **213.0 words** | 148.2–263.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **36.0 / 31.6% / 51.0%** | 31.0–43.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
