# IEEE Transactions on Industrial Cyber-Physical Systems (TICPS): Journal Profile & 2-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TICPS (**313 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **2** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 1, 'oa_repo': 1}`; years: `{'2023': 1, '2025': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#114` IEEE Transactions on Industrial Cyber-Physical Systems (TICPS) [Recent New Journal]
- **Positioning & Sponsoring Society**: Landmark **dedicated new flagship for Industrial Cyber-Physical Systems (ICPS)** launched by the IEEE Industrial Electronics Society (IES); active (directly aligned with Industry 4.0/5.0 and industrial digital twins).
- **Reviewer Taste in One Sentence**: Focuses on the **"deep bidirectional closed-loop coupling between industrial physical processes (control/equipment/manufacturing/energy) and cyber space (computing/communications/AI/security)"**—neither a standalone industrial algorithm nor a standalone communication protocol suffices; you must prove **mutual interaction and co-optimization between the cyber layer and the physical layer**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Industrial Digital Twins & Cyber-Physical Closed-Loop Regulation**: High-fidelity physics–data-fused digital twin construction, real-time state synchronization, and predictive closed-loop process optimization.
  2. **ICPS Cyber-Physical Security & Resilience**: Stealthy False Data Injection (FDI) and replay-attack detection, physical watermarking, and resilient recovery control for industrial control networks (SCADA / PLC / Time-Sensitive Networking TSN).
  3. **Industrial Edge–Cloud Collaboration, TSN & Autonomous Manufacturing Cells**: Co-design of deterministic low-latency industrial networks and control, industrial foundation models, and multi-agent flexible manufacturing coordination.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency is a **clear "cyber-layer–physical-layer" coupling architecture and mathematical model + Hardware-in-the-Loop (HIL) / industrial testbed (e.g., PLC / industrial fieldbus / microgrid or production-line bench) closed-loop experimental validation**.
- **High-Frequency Rejection Red Lines**: (1) Pure low-level physical control or pure software data mining with no visible "cyber-physical bidirectional coupling mechanism"; (2) Lacking validation against real industrial protocols, real-time constraints, or physical testbeds.
- **Sibling Routing**: Broad industrial big data and IIoT applications → **TII**; traditional industrial power electronics hardware → **TIE**; production-line scheduling efficiency science → **T-ASE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 2-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=2`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **18.0%** | 0.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **33.0 refs** | 49.0 refs | Target the unbiased population median (`33.0` references) |
| **Recent CC-OA Share** | 2.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`cyber-physical` (84), `control` (50), `industrial` (39), `attacks` (33), `detection` (26), `distributed` (24), `learning` (22), `power` (21), `optimization` (16), `attack` (16), `digital` (16), `event-triggered` (15), `reinforcement` (14), `energy` (14), `microgrids` (13)

---

## 3. Full-Text Quantitative Benchmarks (`n = 2`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.5 pages** | 13.2–13.8 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8467.5 words** | 7844.2–9090.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 0.0%** | 9.5–10.5 | Align with unbiased baseline (12.0w, 18.0%) |
| **Abstract Words / Sentences** | **149.5w / 6.0s** | 143.8–155.2 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **4.5 terms** | 4.2–4.8 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **50.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **100.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1048.5 words** | 1046.2–1050.8 | Longer when Related Work is merged |
| **Numbered Equations** | **18.5 eqs** | 18.2–18.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **100.0% / 50.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **14.5 figs / 3.5 tabs** | Figs 10.8–18.2 · Tabs 3.2–3.8 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 0.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **155.0 words** | 141.5–168.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **49.0 / 57.4% / 74.8%** | 42.0–56.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
