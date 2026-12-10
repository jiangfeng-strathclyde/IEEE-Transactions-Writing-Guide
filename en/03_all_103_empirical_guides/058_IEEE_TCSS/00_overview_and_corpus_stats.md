# IEEE Transactions on Computational Social Systems (TCSS): Journal Profile & 92-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCSS (**1,870 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **92** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 81, 'oa_hal': 5, 'oa_repo': 6}`; years: `{'2016': 1, '2017': 1, '2018': 4, '2019': 5, '2020': 7, '2021': 6, '2022': 9, '2023': 15, '2024': 20, '2025': 7, '2026': 17}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#58` IEEE Transactions on Computational Social Systems (TCSS)
- **Positioning & Sponsoring Society**: Jointly sponsored by IEEE SMCS and Computer Society; active. It is the **premier flagship for computational social science, swarm/crowd intelligence, and cyber-physical-social systems (CPSS)**, with surging visibility in LLM social simulation and social network governance.
- **Reviewer Mindset in One Sentence**: Anchored on **"using computation, network science, game theory, and AI to uncover and regulate the evolutionary dynamics of large-scale human and human-AI hybrid societies"**—papers must combine **authentic social-science problems (group polarization, rumor diffusion, cooperation emergence, public sentiment, social equity)** with **solid real-world social media data or large-scale multi-agent simulation validation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Social Network Evolution, Public Opinion Governance & Disinformation Tracing**: Early detection of multimodal fake news/deepfake narratives, modeling information cocoons and group polarization dynamics, and identifying coordinated astroturfing/social bot manipulation.
  2. **LLM Multi-Agent Social Simulation & Human-AI Societies**: Sandbox simulations of macroeconomic, policy, or public-opinion evolution powered by LLM agents, and trust/cooperation mechanisms in hybrid human-AI agent games.
  3. **Crowd Intelligence, Urban Social Computing & Digital Public Health**: Crowdsourcing quality incentives, collective intelligence in crisis response, and quantifying urban vitality and social inequality via mobile big data.
- **Typical Writing Skeleton & Hard Currency**: 11–14 pages; standalone `Related Work` required. Hard currency: **large-scale real social network/platform datasets (Weibo/X/Reddit/GitHub/crowdsourcing logs) or agent-based modeling (ABM) simulations + quantitative mechanism findings echoing sociological phenomena + privacy and ethics compliance statements**.
- **High-Frequency Rejection Red Lines**: (1) Running plain text classification or a generic GNN on a small sentiment dataset with zero social-system interaction, group evolution, or sociological insight; (2) Purely qualitative social-science commentary lacking computational models and empirical data.
- **Near-Neighbor Routing**: For pure mathematical/physical topology of complex networks, route to **TNSE**; for human factors and ergonomics experiments, route to **THMS**; for individual emotion recognition, route to **TAFFC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 92-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=92`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **43.2%** | 31.5% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **48.0 refs** | 45.0 refs | Target the unbiased population median (`48.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (71), `social` (65), `detection` (57), `graph` (37), `recommendation` (36), `multimodal` (36), `network` (36), `networks` (29), `information` (27), `prediction` (23), `modeling` (22), `recognition` (21), `fusion` (20), `contrastive` (17), `federated` (16)

---

## 3. Full-Text Quantitative Benchmarks (`n = 92`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 12.0–15.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9540.0 words** | 7956.0–10966.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 31.5%** | 8.8–12.0 | Align with unbiased baseline (11.0w, 43.2%) |
| **Abstract Words / Sentences** | **198.0w / 8.0s** | 168.5–240.0 | Code URL in abstract: **1.1%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **70.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **32.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1090.5 words** | 915.8–1587.5 | Longer when Related Work is merged |
| **Numbered Equations** | **12.0 eqs** | 5.0–18.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **21.7% / 15.2%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **33.7% / 39.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 4.0 tabs** | Figs 5.0–9.2 · Tabs 3.0–7.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **21.7% / 37.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **240.0 words** | 159.0–438.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.0 / 31.2% / 47.3%** | 36.2–56.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
