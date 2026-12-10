# IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCAD (**1,698 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 101, 'oa_hal': 37, 'oa_repo': 12}`; years: `{'2018': 3, '2019': 5, '2020': 17, '2021': 12, '2022': 24, '2023': 19, '2024': 20, '2025': 30, '2026': 20}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#79` IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)
- **Positioning & Sponsoring Society**: Co-sponsored by the IEEE Council on Electronic Design Automation (CEDA) and CASS, the **world's undisputed #1 top journal in EDA (CCF-A)**, standing alongside DAC and ICCAD.
- **Reviewer Taste in One Sentence**: **"Push million- to billion-gate ultra-large-scale chip design automation to the limit through razor-sharp combinatorial optimization, formal methods, physical modeling, or AI!"** Reviewers evaluate algorithms on **quality improvements (PPA / wirelength / timing violations / verification completeness) and runtime speedups across industrial-scale ultra-large circuit netlist benchmarks**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Design Automation & Advanced Node Constraints**: Ultra-large-scale placement, routing, clock tree synthesis, 3D IC/Chiplet co-planning, and lithography manufacturability (OPC/DFM).
  2. **High-Level Synthesis (HLS), Logic Synthesis & AI for EDA**: Automated Design Space Exploration (DSE) for AI accelerators and FPGAs, GPU-accelerated parallel EDA engines, and LLM-assisted RTL generation and formal verification.
  3. **Formal Verification, Testing & Embedded/CPS System-Level Synthesis**: Model checking, equivalence checking, and real-time scheduling and verifiable synthesis for automotive/safety-critical embedded systems.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; requires rigorous problem formulation, algorithmic pseudocode, and complexity analysis; hard currency consists of **authoritative EDA industrial contest benchmark suites (ISPD, ICCAD Contest, EPFL, IWLS, OpenROAD real circuit netlists) + head-to-head comparisons against state-of-the-art open-source/academic champions + runtime and final post-placement-and-routing PPA metrics**.
- **High-Frequency Rejection Red Lines**: (1) Validating algorithms only on toy circuits of a few dozen gates that cannot scale to 100k/1M-cell industrial netlists; (2) AI-for-EDA papers that only predict surrogate features without closing the loop back into real commercial/open-source EDA flows to verify final timing and DRC-clean routability.
- **Sibling Routing**: For hardware circuit implementation itself, route to **TVLSI / TCAS-I**; for device-physics TCAD carrier transport simulation, route to **TED**; for general computer architecture, route to **TC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **50.8%** | 47.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **39.0 refs** | 39.0 refs | Target the unbiased population median (`39.0` references) |
| **Recent CC-OA Share** | 4.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`circuits` (32), `optimization` (32), `architecture` (26), `neural` (25), `integrated` (21), `memory` (21), `power` (21), `modeling` (20), `learning` (20), `algorithm` (20), `network` (19), `networks` (17), `hardware` (17), `computing` (17), `information` (17)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 13.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10777.0 words** | 9375.5–11835.2 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 47.3%** | 9.0–12.0 | Align with unbiased baseline (11.0w, 50.8%) |
| **Abstract Words / Sentences** | **185.5w / 8.0s** | 151.8–226.0 | Code URL in abstract: **4.1%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **50.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **21.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1010.5 words** | 832.5–1309.5 | Longer when Related Work is merged |
| **Numbered Equations** | **8.0 eqs** | 4.8–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **12.0% / 11.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **48.0% / 78.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 4.0 tabs** | Figs 8.0–15.0 · Tabs 3.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **14.7% / 40.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **168.5 words** | 128.5–234.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **39.0 / 31.4% / 53.2%** | 28.0–50.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
