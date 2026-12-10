# IEEE Transactions on Quantum Engineering (TQE): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TQE (**463 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 207, 'oa_hal': 7, 'oa_repo': 6}`; years: `{'2021': 18, '2022': 19, '2023': 30, '2024': 37, '2025': 49, '2026': 66, '2027': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#64` IEEE Transactions on Quantum Engineering (TQE)
- **Positioning & Sponsoring Society**: **Gold Open Access (Gold OA) flagship for quantum engineering** jointly founded by the IEEE Quantum Initiative and partner societies (active), positioned to **"bring quantum physics out of the lab and into usable quantum engineering systems."**
- **Reviewer Taste in One Sentence**: Unlike pure theoretical physics journals, TQE relentlessly emphasizes **"Engineering (practical realizability)"**—in the current NISQ era and transition toward fault-tolerant quantum computing (FTQC), how do your quantum circuit compilation, QEC decoding, control/readout hardware, quantum networking protocols, or hybrid quantum algorithms run and demonstrate advantages under **realistic noise, limited connectivity topologies, decoherence times, and cryogenic control overhead**?
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Quantum Compilation, Error Correction & Fault-Tolerant Architecture**: Qubit mapping and gate-depth compression tailored to superconducting/trapped-ion/neutral-atom topologies; real-time low-latency hardware decoders for surface codes and qLDPC codes.
  2. **Quantum Networking, Communication & Sensing Engineering**: Quantum repeater entanglement-distribution protocols, QKD engineering integration, and quantum magnetic/inertial precision sensing systems.
  3. **Practical Quantum Algorithms & Quantum Software Engineering**: Barren-plateau mitigation in variational quantum algorithms (VQA), quantum error mitigation (QEM), and quantum program testing/verification toolchains.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–15 pages; hard currency includes **validation on real quantum cloud hardware (IBM Quantum / IonQ / QuEra, etc.) or simulations driven by real calibrated noise models + circuit depth, two-qubit gate counts (CNOT/CZ Count), fidelity, and resource estimates (logical qubits / T-gate overhead)**.
- **High-Frequency Rejection Red Lines**: (1) Assuming noiseless ideal qubits and all-to-all connectivity without realistic physical noise or hardware overhead analysis; (2) Wrapping a 4-qubit toy quantum layer onto classical ML and claiming "quantum advantage" without theoretical or physical speedup justification.
- **Sibling Routing**: Pure quantum information-theoretic capacity proofs → **TIT**; cryogenic materials & Josephson junction physics → **TAS**; classical high-performance computing → **TPDS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **19.0%** | 16.4% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **45.0 refs** | 45.0 refs | Target the unbiased population median (`45.0` references) |
| **Recent CC-OA Share** | 98.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`quantum` (144), `networks` (21), `circuit` (18), `optimization` (17), `distribution` (11), `network` (11), `algorithm` (11), `key` (10), `learning` (10), `communication` (9), `algorithms` (9), `qubit` (9), `entanglement` (9), `error` (9), `circuits` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 12.0–20.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9796.0 words** | 7329.0–12139.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 16.4%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 19.0%) |
| **Abstract Words / Sentences** | **194.0w / 8.0s** | 153.0–228.0 | Code URL in abstract: **0.6%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **17.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1107.0 words** | 795.0–1739.0 | Longer when Related Work is merged |
| **Numbered Equations** | **19.0 eqs** | 8.0–37.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **29.1% / 21.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **30.9% / 53.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **4.5 figs / 3.0 tabs** | Figs 2.0–8.8 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **2.3% / 26.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **338.0 words** | 189.8–508.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.0 / 33.9% / 50.2%** | 34.0–59.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
