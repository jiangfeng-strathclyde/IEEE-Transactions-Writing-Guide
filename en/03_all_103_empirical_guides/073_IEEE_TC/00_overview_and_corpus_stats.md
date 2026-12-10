# IEEE Transactions on Computers (TC): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TC (**1,632 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 116, 'oa_hal': 32, 'oa_repo': 2}`; years: `{'2018': 5, '2019': 10, '2020': 13, '2021': 22, '2022': 18, '2023': 11, '2024': 31, '2025': 20, '2026': 20}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#73` IEEE Transactions on Computers (TC)
- **Positioning & Sponsoring Society**: The IEEE Computer Society's oldest (since 1952) **crown flagship for computer architecture and hardware systems (CCF-A)**, standing alongside ISCA, MICRO, HPCA, and ASPLOS.
- **Reviewer Taste in One Sentence**: Deeply prizes **"hardcore quantitative gains in low-level hardware architecture, microarchitecture, memory systems, computer arithmetic, domain-specific accelerators, and hardware fault tolerance"**—every byte of bandwidth, clock cycle, milliwatt of power, and square millimeter of silicon area must be accounted for with precision!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Processor Microarchitecture & Novel Memory Hierarchies**: Security hardening for out-of-order execution / branch prediction, CXL memory pooling, Processing-in-Memory (PIM/CIM), non-volatile memory, and heterogeneous cache coherence.
  2. **Domain-Specific Accelerators & Computer Arithmetic**: Custom hardware architectures for LLMs, sparse matrices, graph analytics, Fully Homomorphic Encryption (FHE), and Post-Quantum Cryptography (PQC), as well as low-power approximate arithmetic and floating-point/Posit units.
  3. **Hardware Fault Tolerance, Testing & Reliable Architectures**: Soft-error-resilient processor designs, chip aging mitigation, and high-reliability real-time embedded architectures.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; hard currency includes **authoritative cycle-accurate architectural simulators (gem5, GPGPU-Sim, Accel-Sim, DRAMSim3) + RTL hardware synthesis / place-and-route metrics (ASIC technology-node area, frequency, power PPA, or FPGA LUT/DSP/BRAM utilization and TOPS/W efficiency)**.
- **High-Frequency Rejection Red Lines**: (1) Pure software algorithmic rewrites lacking any hardware microarchitectural or circuit-level quantitative analysis; (2) Estimating speedups via high-level analytical formulas alone without RTL synthesis or cycle-accurate simulation; (3) Ignoring on-chip/off-chip memory bandwidth bottlenecks.
- **Sibling Routing**: Low-level VLSI circuits / SRAM physical implementation → **TVLSI**; EDA place-and-route tooling → **TCAD**; new AI circuits flagship → **TCASAI**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.5 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.5` words) |
| **Colon-Style Title Rate** | **57.5%** | 40.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **41.0 refs** | 40.0 refs | Target the unbiased population median (`41.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`heterogeneous` (16), `learning` (15), `computing` (12), `scalable` (11), `inference` (10), `scheduling` (10), `memory` (10), `training` (10), `cloud` (10), `network` (10), `networks` (9), `architecture` (9), `distributed` (9), `gpu` (8), `fault` (8)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10634.0 words** | 7877.0–12014.2 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 40.0%** | 8.0–11.0 | Align with unbiased baseline (10.5w, 57.5%) |
| **Abstract Words / Sentences** | **187.0w / 8.0s** | 154.0–214.5 | Code URL in abstract: **1.4%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **63.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **19.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1745.5 words** | 1163.5–1824.5 | Longer when Related Work is merged |
| **Numbered Equations** | **9.0 eqs** | 4.0–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **29.3% / 23.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **45.3% / 83.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 4.0 tabs** | Figs 6.0–13.0 · Tabs 2.0–5.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **8.0% / 41.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **159.0 words** | 112.5–236.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.0 / 31.6% / 52.1%** | 29.0–44.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
