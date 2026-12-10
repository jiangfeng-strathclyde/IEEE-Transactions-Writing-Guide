# IEEE Transactions on Energy Markets, Policy and Regulation (TEMPR): Journal Profile & 9-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TEMPR (**246 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **9** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 9}`; years: `{'2022': 1, '2023': 2, '2024': 4, '2025': 1, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#110` IEEE Transactions on Energy Markets, Policy and Regulation (TEMPR)
- **Positioning & Sponsoring Society**: [Recent New Journal] A major recent flagship launched by IEEE PES dedicated to **energy markets, policy, and regulation** (active, serving as the specialized home for electricity-market and carbon-policy studies previously scattered across TPWRS and TSG).
- **Reviewer Mindset in One Sentence**: **"Rigorous microeconomics / mechanism-design theory + realistic physical grid network constraints + actionable policy insights for real regulators and system operators."** Neither qualitative humanities-style policy commentary nor pure grid dispatch that ignores economic incentive compatibility will pass review.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Electricity Market Redesign Under High Renewable Penetration**: Scarcity pricing under zero-marginal-cost wind/solar, capacity markets, flexible ramping ancillary services, extensions of locational marginal pricing (LMP), and inter-provincial/cross-border market clearing.
  2. **Electricity–Carbon–Green-Certificate Multi-Market Coupling & Game Equilibrium**: Bilevel optimization / MPEC / EPEC analysis of strategic generator bidding, market-power monitoring, and quantitative impacts of carbon border adjustment mechanisms on grid decarbonization.
  3. **DER Aggregators, Storage Arbitrage & Regulatory Empirics**: Incentive-compatible (IC) and individually rational (IR) allocation mechanisms for VPPs participating in wholesale markets, distribution network tariff/wheeling-charge design, and empirical policy evaluation using historical market data.
- **Typical Structure & Make-or-Break Evidence**: 10–14 pages. Make-or-break currency includes **clean mathematical formulations of market clearing and strategic games + proofs of core economic properties (incentive compatibility, budget balance, social-welfare optimality) + quantitative policy-scenario simulations grounded in real historical electricity-market data (e.g., ERCOT, PJM, CAISO, Nord Pool, Australia's NEM, or Chinese spot-market pilots) alongside explicit regulatory recommendations**.
- **High-Frequency Rejection Red Lines**: (1) Hollow macro-policy commentary devoid of quantitative market modeling or real-data empirics; (2) Economic pricing models that completely disregard critical grid physics such as transmission congestion, ramping limits, or voltage constraints.
- **Sibling Routing**: Pure physical grid power flow and stability go to **TPWRS**; microgrid physical operation on the distribution side goes to **TSG**; corporate R&D and technology management go to **TEM**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 9-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=9`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **17.0%** | 11.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **40.0 refs** | 42.0 refs | Target the unbiased population median (`40.0` references) |
| **Recent CC-OA Share** | 7.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`energy` (71), `markets` (47), `electricity` (36), `market` (32), `power` (30), `information` (24), `policy` (17), `storage` (16), `bidding` (14), `regulation` (14), `flexibility` (13), `renewable` (13), `authors` (12), `amp` (12), `society` (12)

---

## 3. Full-Text Quantitative Benchmarks (`n = 9`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8710.0 words** | 8296.0–10128.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 11.1%** | 10.0–14.0 | Align with unbiased baseline (11.0w, 17.0%) |
| **Abstract Words / Sentences** | **162.0w / 6.0s** | 125.0–186.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.5 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **22.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **33.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **990.0 words** | 863.0–1338.0 | Longer when Related Work is merged |
| **Numbered Equations** | **26.0 eqs** | 19.8–43.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **22.2% / 22.2%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **33.3% / 22.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 4.0 tabs** | Figs 7.0–9.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 11.1%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **324.5 words** | 236.5–358.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **42.0 / 49.1% / 62.9%** | 40.0–46.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
