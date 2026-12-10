# IEEE Transactions on Signal and Power Integrity (TSIPI): Journal Profile & 0-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSIPI (**80 total**, auditing the latest **80** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **0** lawfully accessible OA full-text PDFs (sources: `{}`; years: `{}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#106` IEEE Transactions on Signal and Power Integrity (TSIPI) [Recent New Journal]
- **Positioning & Sponsoring Society**: Dedicated new flagship for **high-speed Signal Integrity (SI) and Power Integrity (PI)**, co-founded by IEEE EPS, EMC-S, and MTT-S, active (rapidly becoming essential alongside surging demand for 112G/224G PAM4 interconnects in AI clusters and kilowatt-class GPU power delivery).
- **Reviewer Taste in One Sentence**: Anchored on **"ensuring ultra-high-speed digital bitstreams and massive power currents traverse packages, interposers, PCBs, and connectors without distortion, crosstalk, or voltage droop!"** Reviewers value high-accuracy EM/circuit modeling, fast channel simulation algorithms, and **validation against real VNA S-parameters and oscilloscope eye diagrams**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultra-High-Speed Interconnect Channel Modeling & Equalization (SI)**: Modeling of insertion loss, return loss, crosstalk, and fiber-weave effects for 112/224 Gbps PAM4 SerDes and high-density short-reach UCIe Chiplet interconnects, plus ML-assisted fast statistical eye-diagram analysis.
  2. **High-Current Low-Voltage Power Delivery Networks (PI)**: Vertical Power Delivery (VPD) for AI chips, chip–package–board co-optimized PDN impedance, Simultaneous Switching Noise (SSN), and intelligent decoupling-capacitor placement optimization.
  3. **Electromagnetic Compatibility (EMC) & Multiphysics High-Speed Interconnects**: High-speed package radiation suppression, electro-thermal coupled signal degradation, and efficient full-wave EM reduced-order modeling.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–13 pages; hard currency consists of **full-wave EM simulation (HFSS/CST) verification + measured data on real test boards/package substrates (S-parameter magnitude/phase curves, Time-Domain Reflectometry TDR, measured eye opening/BER, or PDN impedance curves)**.
- **High-Frequency Rejection Red Lines**: (1) Low-speed circuit analysis only or generic EM antenna design (lacking high-speed digital SI/PI pain points); (2) Absence of full-wave EM benchmarks or measured board-level validation.
- **Sibling Routing**: For thermomechanical packaging processes, route to **TCPMT**; for RF/microwave power amplifiers and filters, route to **TMTT**; for on-chip circuits, route to **TCAS-I**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 0-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=80`) | Legal OA Full-Text Corpus (`n=0`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | — words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **7.5%** | —% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **22.0 refs** | — refs | Target the unbiased population median (`22.0` references) |
| **Recent CC-OA Share** | 1.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (15), `modeling` (11), `high-speed` (9), `noise` (8), `optimization` (8), `jitter` (8), `crosstalk` (7), `integrity` (7), `channels` (6), `capacitor` (6), `signal` (6), `interconnects` (5), `decoupling` (5), `learning` (5), `reinforcement` (5)

---

## 3. Full-Text Quantitative Benchmarks (`n = 0`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **— pages** | — | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **— words** | — | Keep high information density |
| **Title Words / Colon %** | **—w / —%** | — | Align with unbiased baseline (11.0w, 7.5%) |
| **Abstract Words / Sentences** | **—w / —s** | — | Code URL in abstract: **—%** |
| **Index Terms Count** | **— terms** | — | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **—%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **—%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **— words** | — | Longer when Related Work is merged |
| **Numbered Equations** | **— eqs** | — | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **—% / —%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **—% / —%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **— figs / — tabs** | Figs — · Tabs — | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **—% / —%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **— words** | — | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **— / —% / —%** | — | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
