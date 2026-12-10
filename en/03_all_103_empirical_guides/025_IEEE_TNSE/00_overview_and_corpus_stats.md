# IEEE Transactions on Network Science and Engineering (TNSE): Journal Profile & 136-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNSE (**2,617 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **136** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 112, 'oa_hal': 21, 'oa_repo': 3}`; years: `{'2016': 3, '2017': 7, '2018': 3, '2019': 14, '2020': 14, '2021': 12, '2022': 18, '2023': 12, '2024': 16, '2025': 18, '2026': 19}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#25` IEEE Transactions on Network Science and Engineering (TNSE)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE ComSoc, CS, SPS, and other societies; core interdisciplinary flagship in network science, active, with steadily rising impact in recent years.
- **One-Sentence Reviewer Taste**: Focuses on **"universal network-science laws and engineering control spanning communication, social, biological, transportation, power, and financial networks"**—reviewers value generalizable modeling of network topology, propagation dynamics, evolutionary games, cascading failures, and large-scale graph inference.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Network Propagation & Intervention Control**: Deriving propagation thresholds and optimal immunization/steering control for information, rumors, or epidemics on higher-order networks (hypergraphs, multi-layer coupled networks, temporal networks).
  2. **Network Resilience, Games, and Collective Coordination**: Modeling cascading failures in critical infrastructure, cyber attack-defense games, decentralized consensus, and phase transitions in complex systems.
  3. **Large-Scale Network Representation Learning & Community Mining**: Heterogeneous/dynamic graph structure inference, link prediction, and interpretable network anomaly detection.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages; commonly includes `Related Work` or `Preliminaries`; theoretical dynamics papers emphasize ODE/mean-field/Markov threshold theorems and phase-transition diagrams; graph-data papers emphasize cross-domain validation on real-world networks (social/citation/biological/transportation) and ablations.
- **Frequent Rejection Red Lines**: ① Writing an ordinary GNN for a single narrow application without extracting "network-science-level" structural laws or generalizable models; ② Dynamics derivations ignoring higher-order/heterogeneous structures and merely repeating classic SIS/SIR conclusions.
- **Sibling Routing**: For strong signal-processing graph spectral operators (GSP), go to **TSIPN**; for strong social-psychology and public-opinion perspectives, go to **TCSS**; for strong control-theoretic Lyapunov proofs, go to **TCNS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 136-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=136`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **42.5%** | 28.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **80.0 refs** | 45.0 refs | Target the unbiased population median (`80.0` references) |
| **Recent CC-OA Share** | 1.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (49), `learning` (41), `network` (31), `federated` (24), `edge` (20), `communication` (20), `graph` (15), `optimization` (15), `computing` (14), `distributed` (13), `detection` (12), `semantic` (11), `intelligent` (10), `secure` (10), `neural` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 136`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–18.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10820.5 words** | 8980.5–12551.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 28.7%** | 8.0–11.0 | Align with unbiased baseline (11.0w, 42.5%) |
| **Abstract Words / Sentences** | **186.5w / 7.0s** | 150.8–200.2 | Code URL in abstract: **0.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **48.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1729.0 words** | 1238.0–1854.0 | Longer when Related Work is merged |
| **Numbered Equations** | **21.5 eqs** | 14.0–37.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **58.8% / 56.6%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **58.1% / 63.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 3.0 tabs** | Figs 5.0–10.0 · Tabs 1.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **9.6% / 19.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **221.0 words** | 162.0–327.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.0 / 28.8% / 47.1%** | 36.0–58.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
