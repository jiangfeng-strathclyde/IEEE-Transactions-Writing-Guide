# IEEE Transactions on Molecular, Biological, and Multi-Scale Communications (TMBMC): Journal Profile & 40-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMBMC (**412 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **40** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 34, 'oa_repo': 6}`; years: `{'2016': 3, '2017': 1, '2018': 2, '2019': 4, '2020': 2, '2021': 1, '2023': 7, '2024': 8, '2025': 5, '2026': 7}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#83` IEEE Transactions on Molecular, Biological, and Multi-Scale Communications (TMBMC)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for frontier interdisciplinary molecular, biological, and multi-scale communications, active, the dedicated venue for **the Internet of Bio-Nano Things (IoBNT) and biophysical information transmission**.
- **One-Sentence Reviewer Taste**: Reconstructs Shannon's classical communication framework within **micro/nano physicochemical and living biological environments**—channels are no longer electromagnetic fading, but **Brownian diffusion, fluid advection, chemical reaction kinetics, ligand-receptor binding noise, neural synaptic transmission, and multi-scale biological coupling**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Modeling & Information-Theoretic Analysis of Molecular Channels**: Channel impulse response (CIR) and capacity bounds considering inter-symbol interference (ISI), finite molecule budgets, enzymatic degradation, 3D vascular flow, and reaction-diffusion boundary conditions.
  2. **Biocompatible Modulation, Detection, and Nanonetwork Protocols**: Concentration/type/release-time modulation, cooperative targeted drug delivery by nanomachines, and in-vivo biosensor anomaly detection (lesion localization).
  3. **Neural Communications & Multi-Scale Cross-Interface Bridging**: Synaptic/axonal spike transmission modeling and bio-cyber interfaces converting biomolecular signals into electronic/EM macro-scale signals.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages; derivation-heavy (reaction-diffusion PDEs, stochastic processes, Poisson/binomial counting statistics); experimental hard currency is **particle-based stochastic simulation (e.g., Smoldyn/AcCoRD) validating analytical derivations**, while including **real macro/microfluidic wet-lab platforms (e.g., acid-base, magnetic nanoparticles, or fluorescent fluidic pipe testbeds)** confers an overwhelming advantage.
- **Frequent Rejection Red Lines**: ① Directly imposing conventional RF additive white Gaussian noise (AWGN) on molecular channels while ignoring Poisson counting noise and heavy-tailed ISI physics; ② Bio/chemical parameters violating physical orders of magnitude (e.g., unrealistic diffusion coefficients or reaction rates).
- **Sibling Routing**: For pure nano-biosensing hardware chips, go to **TNB**; for pure conventional EM/optical communications, go to **TCOM**; for pure bioinformatics/genomic algorithms, go to **TCBB**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 40-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=40`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.5 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.5` words) |
| **Colon-Style Title Rate** | **26.5%** | 30.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **35.5 refs** | 38.0 refs | Target the unbiased population median (`35.5` references) |
| **Recent CC-OA Share** | 14.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`molecular` (97), `communication` (88), `communications` (26), `information` (17), `detection` (17), `biological` (16), `modeling` (15), `networks` (13), `channel` (11), `channels` (10), `diffusion-based` (9), `diffusion` (9), `network` (9), `dna` (9), `multi-scale` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 40`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.5 pages** | 9.8–17.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9149.0 words** | 6938.8–12785.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 30.0%** | 8.0–11.0 | Align with unbiased baseline (10.5w, 26.5%) |
| **Abstract Words / Sentences** | **173.0w / 7.0s** | 139.0–197.2 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **2.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1492.5 words** | 983.2–1741.8 | Longer when Related Work is merged |
| **Numbered Equations** | **32.5 eqs** | 14.0–49.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **40.0% / 32.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **20.0% / 27.5%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 2.0 tabs** | Figs 6.0–10.5 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 2.5%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **250.0 words** | 164.0–343.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **38.0 / 26.9% / 43.4%** | 28.2–49.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
