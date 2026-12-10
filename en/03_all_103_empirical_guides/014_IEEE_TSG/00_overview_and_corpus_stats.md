# IEEE Transactions on Smart Grid (TSG): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSG (**1,697 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 178, 'oa_hal': 35, 'oa_repo': 7}`; years: `{'2016': 7, '2017': 16, '2018': 18, '2019': 20, '2020': 26, '2021': 17, '2022': 20, '2023': 25, '2024': 34, '2025': 17, '2026': 20}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#14` IEEE Transactions on Smart Grid (TSG)
- **Positioning & Sponsoring Society**: The world's #1 flagship in smart grids, spearheaded by IEEE PES alongside co-sponsoring societies. Active, sharply focused on distribution- and consumer-side networks, microgrids, and the digitalized interactive grid revolution.
- **Reviewer Mindset in One Sentence**: Highlight **"Smart" (bidirectional interaction, distributed coordination, and deep cyber-physical integration)**—unlike TPWRS's focus on bulk high-voltage transmission, TSG strongly favors **active distribution networks, AC/DC microgrids, virtual power plants (VPPs), peer-to-peer (P2P) prosumer trading, EV vehicle-to-grid (V2G), and smart-grid cyberattack defense**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Distributed Cooperative Control of Active Distribution Networks & Microgrids**: Voltage/var control in three-phase unbalanced distribution networks, seamless islanded/grid-connected transitions, distributed consensus secondary control, and black-start resilience restoration.
  2. **Demand Response, Virtual Power Plants & P2P Energy Trading**: Decentralized prosumer game theory and privacy-preserving bidding incorporating user behavioral uncertainty and distribution power-flow safety constraints (DistFlow).
  3. **Smart-Grid Cyber-Physical Security & Situational Awareness**: Advanced Metering Infrastructure (AMI) electricity-theft detection, defense against stealthy false data injection attacks (FDIA), and PMU/$\mu$PMU-based distribution topology identification.
- **Typical Structure & Make-or-Break Evidence**: 11–14 pages; literature review is typically integrated into the Introduction. Make-or-break currency includes **explicit physical distribution-network constraint modeling (nodal voltage limits and line thermal limits must be checked—never omit physical power flow!) + standard IEEE distribution benchmarks (IEEE 33/69/123-bus unbalanced feeders) or real-time digital simulation (RTDS / OPAL-RT) validation**.
- **High-Frequency Rejection Red Lines**: (1) Studying microgrids, P2P trading, or demand response while **completely omitting distribution power-flow equations and voltage constraints** (instant rejection); (2) Tackling grid cyberattack detection by running a black-box classifier without explaining the physical mechanism by which the attack bypasses conventional bad-data detection (BDD).
- **Sibling Routing**: High-voltage bulk transmission stability and dispatch go to **TPWRS**; pure macro energy-market policy and regulation go to **TEMPR**; utility-scale wind/solar/hydrogen grid integration goes to **TSTE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **16.2%** | 21.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **37.0 refs** | 37.0 refs | Target the unbiased population median (`37.0` references) |
| **Recent CC-OA Share** | 3.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`power` (76), `distribution` (72), `control` (62), `learning` (60), `energy` (57), `networks` (45), `microgrids` (43), `distributed` (39), `smart` (31), `detection` (30), `load` (30), `considering` (28), `grid` (26), `attacks` (25), `network` (25)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9162.0 words** | 8000.8–10528.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 21.8%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 16.2%) |
| **Abstract Words / Sentences** | **182.0w / 8.0s** | 159.2–199.0 | Code URL in abstract: **0.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **8.8%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **15.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1237.0 words** | 918.0–1582.0 | Longer when Related Work is merged |
| **Numbered Equations** | **24.0 eqs** | 16.0–33.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **41.4% / 35.5%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **45.9% / 45.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 3.0 tabs** | Figs 6.0–12.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **2.7% / 16.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **215.0 words** | 156.5–304.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **37.0 / 37.0% / 56.9%** | 31.0–45.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
