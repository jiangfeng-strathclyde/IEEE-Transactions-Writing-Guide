# IEEE Transactions on Nuclear Science (TNS): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNS (**1,582 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 133, 'oa_arxiv': 85, 'oa_repo': 2}`; years: `{'2019': 14, '2020': 26, '2021': 22, '2022': 19, '2023': 27, '2024': 71, '2025': 22, '2026': 19}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#91` IEEE Transactions on Nuclear Science (TNS)
- **Positioning & Sponsoring Society**: Founded in 1954 by the IEEE Nuclear and Plasma Sciences Society (NPSS) — the **absolute flagship in nuclear science, radiation detection, and radiation-hardened electronics**, active and healthy.
- **Reviewer Taste in One Sentence**: Hardcore stronghold of nuclear physics engineering and space radiation reliability! Reviewers strongly value **physics and front-end readout electronics of high-energy particle/gamma/neutron detectors, space-grade chip/system radiation hardening (RHBD/SEE/TID), PET/SPECT nuclear medicine hardware, and actual accelerator/reactor/isotope-source beamline irradiation test data**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Space & Extreme-Radiation Electronics Hardening**: Heavy-ion/proton SEU, SEB, and TID mechanisms and hardening designs for advanced FinFET/GAA/SiC/FPGA/AI accelerators.
  2. **Novel Radiation Detectors & Low-Noise Nuclear Electronics**: Scintillator/SiPM and wide-bandgap semiconductor (CZT/diamond/SiC) radiation detectors, ultra-high timing-resolution TOF-PET readout ASICs, and waveform digitization algorithms.
  3. **Nuclear Reactor I&C & Radiation Protection Simulation**: Accurate Monte Carlo particle transport modeling using Geant4/MCNP benchmarked against experiments.
- **Typical Writing Skeleton & Hard Evidence Currency**: 8–12 pages; hard currency includes **real radioactive source or particle accelerator beam irradiation experimental data (energy resolution FWHM, coincidence timing resolution CRT, SEE cross-section curves vs. LET) + strict benchmarking against Geant4/MCNP Monte Carlo physics simulations**.
- **High-Frequency Rejection Red Lines**: ① Rad-hardening papers lacking real beam/pulsed-laser/irradiation tests and lacking physical fault-injection/cross-section grounding; ② Pure generic medical image post-processing unrelated to nuclear detectors or physics-based reconstruction (submit to TMI).
- **Sister-Journal Routing**: General non-radiation semiconductor reliability goes to **TDMR**; pure medical imaging algorithms go to **TMI**; nuclear fusion plasma goes to **TPS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **9.0%** | 12.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **32.0 refs** | 27.0 refs | Target the unbiased population median (`32.0` references) |
| **Recent CC-OA Share** | 11.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`nuclear` (43), `effects` (38), `neutron` (32), `radiation` (29), `science` (25), `single-event` (25), `detector` (24), `information` (24), `detectors` (21), `imaging` (19), `detection` (19), `cmos` (17), `power` (17), `x-ray` (16), `characterization` (15)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **9.0 pages** | 8.0–11.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **6110.5 words** | 5111.2–7701.0 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 12.3%** | 9.0–14.2 | Align with unbiased baseline (12.0w, 9.0%) |
| **Abstract Words / Sentences** | **153.5w / 6.0s** | 115.2–202.0 | Code URL in abstract: **2.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–7.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **3.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **36.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **707.0 words** | 496.5–985.5 | Longer when Related Work is merged |
| **Numbered Equations** | **5.0 eqs** | 2.2–10.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **1.8% / 16.8%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 2.0 tabs** | Figs 8.0–14.0 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 8.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **259.0 words** | 170.5–360.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **27.0 / 25.0% / 38.5%** | 20.0–37.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
