# IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I): Journal Profile & 127-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCAS-I (**2,202 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **127** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 80, 'oa_hal': 39, 'oa_repo': 8}`; years: `{'2016': 6, '2017': 7, '2018': 7, '2019': 10, '2020': 10, '2021': 11, '2022': 12, '2023': 6, '2024': 23, '2025': 16, '2026': 19}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#52` IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I)
- **Positioning & Sponsoring Society**: Core flagship full-length regular journal of the IEEE Circuits and Systems Society (CASS) (alongside JSSC and TCAS-II as top-tier circuit venues), active, covering analog, RF, mixed-signal, power management, digital circuits, nonlinear dynamics, and circuit theory.
- **Reviewer Taste in One Sentence**: **"Circuit- and system-level original depth + rigorous analytical derivations of small-signal/noise/stability + an overwhelming Figure-of-Merit (FoM) quantitative comparison!"** Whether backed by Silicon Measurement or theoretically breakthrough Post-Layout Simulation / nonlinear circuit mathematics, you must thoroughly explain the underlying circuit physics and trade-offs.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Precision Analog/Mixed-Signal & RF ICs**: Ultra-low-power ADCs/DACs, sub-picosecond-jitter PLLs, high-efficiency PMICs/DC-DC converters, wideband LNAs/PAs, and sense-store-compute mixed circuits.
  2. **High-Speed Digital/Communication Baseband & Signal Processing Circuits**: Low-latency, high-throughput hardware architectures for Polar/LDPC/post-quantum cryptography, approximate computing, and energy-efficient DSP cores.
  3. **Nonlinear Circuits, Memristors & Chaotic System Theory**: Memristive neural network hardware circuits, complex synchronization dynamics, and physical-attack-resistant hardware security circuits (PUFs/TRNGs).
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–14 pages; very rare standalone Related Work (usually handled in the Introduction and a large end-of-paper `Comparison Table` going head-to-head item by item against JSSC/ISSCC/TCAS-I papers from the last 5 years); hard currency consists of **complete transistor-level schematics + analytical equations for noise/gain/bandwidth/stability + Die Photo (tape-out silicon measurements are a massive plus!) or PVT-corner/Monte Carlo post-layout simulation results + standardized FoM comparison master table**.
- **High-Frequency Rejection Red Lines**: (1) Analog/RF circuits simulated only at the ideal schematic pre-layout stage (no parasitic-extracted post-layout simulation, no PVT/Monte Carlo mismatch analysis, no tape-out measurements); (2) Intentionally omitting state-of-the-art JSSC/TCAS-I metrics from the past 3 years in the comparison table; (3) Pure software algorithms with zero circuit architecture or hardware synthesis realization.
- **Sibling Routing**: For 5-page single-point briefs, route to **TCAS-II**; for dedicated AI chip circuits, route to **TCASAI**; for pure digital VLSI systems, route to **TVLSI**; for pure device physics, route to **TED**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 127-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=127`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **19.0%** | 29.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **34.0 refs** | 37.0 refs | Target the unbiased population median (`34.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`accelerator` (20), `architecture` (18), `cmos` (17), `control` (13), `bit` (11), `adc` (11), `voltage` (10), `sensor` (9), `ghz` (9), `sup` (9), `achieving` (9), `error` (9), `circuits` (9), `energy-efficient` (9), `reconfigurable` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 127`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 11.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8993.0 words** | 7359.0–10308.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 29.1%** | 9.0–13.0 | Align with unbiased baseline (13.0w, 19.0%) |
| **Abstract Words / Sentences** | **178.0w / 8.0s** | 146.0–200.5 | Code URL in abstract: **1.6%** |
| **Index Terms Count** | **5.0 terms** | 5.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **13.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **13.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1082.0 words** | 806.5–1314.0 | Longer when Related Work is merged |
| **Numbered Equations** | **20.0 eqs** | 8.2–32.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **15.7% / 13.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **26.8% / 48.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **12.5 figs / 3.0 tabs** | Figs 9.0–15.0 · Tabs 2.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **7.9% / 15.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **225.0 words** | 153.5–302.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **37.0 / 26.3% / 42.4%** | 29.0–46.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
