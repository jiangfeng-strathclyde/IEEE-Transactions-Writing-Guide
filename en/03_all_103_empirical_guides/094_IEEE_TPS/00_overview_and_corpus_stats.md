# IEEE Transactions on Plasma Science (TPS): Journal Profile & 84-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TPS (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **84** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 54, 'oa_arxiv': 21, 'oa_repo': 9}`; years: `{'2016': 6, '2017': 7, '2018': 4, '2019': 10, '2020': 5, '2021': 3, '2022': 10, '2023': 7, '2024': 17, '2025': 6, '2026': 9}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#94` IEEE Transactions on Plasma Science (TPS)
- **Positioning & Sponsoring Society**: Core flagship of the IEEE Nuclear and Plasma Sciences Society (NPSS), active and healthy, covering the full global spectrum of plasma physics and engineering applications.
- **Reviewer Taste in One Sentence**: Spans five major pillars: **"Atmospheric-pressure low-temp plasma (biomed/materials/ag/env) — Semiconductor etching plasma — High-power pulsed power & HPM — Space electric propulsion — Magnetic/inertial confinement nuclear fusion"**; values **particle kinetic/fluid/PIC-MCC numerical simulations paired with optical emission spectroscopy (OES), Langmuir probe, and ICCD high-speed imaging diagnostics**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Low-Temp Plasma Generation, Diagnostics & Cross-Disciplinary Applications**: Discharge dynamics of atmospheric-pressure plasma jets (APPJ), spatiotemporal regulation of reactive oxygen/nitrogen species (RONS), and applications in sterilization/nitrogen fixation/atomic layer etching.
  2. **Nuclear Fusion Engineering & Space Electric Propulsion**: Tokamak Edge Localized Mode (ELM) control, divertor heat-load modeling, Hall thruster oscillation physics, and plume diagnostics.
  3. **Pulsed Power Technology & High-Power Microwaves (HPM)**: Nanosecond HV pulse switches, beam-wave interaction simulations, and measurements in relativistic magnetrons/BWOs.
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–12 pages; hard currency includes **discharge voltage-current waveforms, high-speed camera emission evolution, measured electron temperature $T_e$ and electron density $n_e$ inverted from OES/probes, and quantitative validation between PIC/fluid simulations and experimental diagnostics**.
- **High-Frequency Rejection Red Lines**: ① Discharge or plasma application papers reporting only macroscopic surface-treatment results while completely omitting core plasma parameter diagnostics ($T_e, n_e$, active species spectra) and discharge mechanisms; ② Numerical simulations lacking grid/time-step convergence checks or detached from physical parameter regimes.
- **Sister-Journal Routing**: Nuclear radiation detection and rad-hard chips go to **TNS**; HV dielectric breakdown goes to **TDEI**; fusion superconducting magnets themselves go to **TAS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 84-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=84`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 12.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 9.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 23.0 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 84`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **9.0 pages** | 7.8–11.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **5675.5 words** | 4246.8–6954.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 9.5%** | 9.0–14.2 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **155.0w / 7.0s** | 123.0–218.0 | Code URL in abstract: **1.4%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **2.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **23.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **799.5 words** | 543.0–1019.2 | Longer when Related Work is merged |
| **Numbered Equations** | **6.0 eqs** | 3.0–17.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **1.2% / 3.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 2.0 tabs** | Figs 6.0–12.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 4.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **268.0 words** | 190.5–372.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **23.0 / 19.3% / 30.6%** | 18.2–33.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
