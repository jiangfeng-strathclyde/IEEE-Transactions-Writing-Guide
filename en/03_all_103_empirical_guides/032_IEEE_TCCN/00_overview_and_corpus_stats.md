# IEEE Transactions on Cognitive Communications and Networking (TCCN): Journal Profile & 122-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCCN (**1,430 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **122** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 103, 'oa_hal': 16, 'oa_repo': 3}`; years: `{'2016': 4, '2017': 7, '2018': 6, '2019': 13, '2020': 12, '2021': 11, '2022': 11, '2023': 11, '2024': 9, '2025': 23, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#32` IEEE Transactions on Cognitive Communications and Networking (TCCN)
- **Positioning & Sponsoring Societies**: Authoritative flagship on cognitive communications and intelligent spectrum networks founded by IEEE ComSoc and partner societies, active, recently a premier venue for **intelligent wireless sensing and spectrum decision-making**.
- **One-Sentence Reviewer Taste**: Its core soul is the **"cognitive cycle (Sense → Learn/Reason → Adapt)"**! A communication system cannot be statically preconfigured; it must perceive dynamic electromagnetic/spectrum/interference environments and autonomously decide and adapt via ML, RL, or game-theoretic inference.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dynamic Spectrum Sharing & Electromagnetic Spectrum Cognition**: Satellite-terrestrial spectrum coexistence, unlicensed band access, radio environment / spectrum cartography, automatic modulation classification (AMC), and RF fingerprinting identification (RFFI).
  2. **Anti-Jamming & Cognitive Secure Communications**: Multi-agent reinforcement learning (MARL) anti-jamming frequency hopping and power games against intelligent/reactive jammers.
  3. **Cognitive Semantic & Intent-Driven 6G Networks**: Task-aware context-adaptive semantic coding, cognitive radio resource allocation, and zero-touch self-organizing networks.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; closely couples mathematical comms models with RL/ML algorithms; experimental hard currency includes **fast convergence and adaptation curves in dynamic non-stationary environments (recovery speed after abrupt shifts), spectrum-sensing ROC/false-alarm rates, and—hugely rewarded for AMC/RFFI—validation on real USRP/SDR-captured RF datasets (e.g., RadioML / real-world I/Q captures)**.
- **Frequent Rejection Red Lines**: ① Conventional static-channel convex optimization with zero "cognition/sensing/environmental adaptation" closed loop (belongs in TWC); ② Naively applying off-the-shelf DQN/PPO to a discrete toy environment without mechanism design addressing continuous/constrained/partially observable wireless challenges.
- **Sibling Routing**: For general wireless AI / foundation models, go to **TMLCN**; for pure traditional PHY optimization, go to **TWC**; for network operations and slicing, go to **TNSM**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 122-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=122`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **34.5%** | 32.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **44.0 refs** | 44.0 refs | Target the unbiased population median (`44.0` references) |
| **Recent CC-OA Share** | 3.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (55), `learning` (40), `deep` (22), `joint` (18), `reinforcement` (17), `network` (16), `federated` (15), `channel` (15), `communication` (14), `optimization` (14), `spectrum` (14), `modulation` (14), `communications` (13), `low-altitude` (12), `wireless` (12)

---

## 3. Full-Text Quantitative Benchmarks (`n = 122`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10525.5 words** | 9403.0–11853.0 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 32.8%** | 9.0–13.0 | Align with unbiased baseline (11.0w, 34.5%) |
| **Abstract Words / Sentences** | **196.5w / 8.0s** | 176.0–212.0 | Code URL in abstract: **0.8%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **31.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **10.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1429.5 words** | 1178.2–1736.2 | Longer when Related Work is merged |
| **Numbered Equations** | **26.0 eqs** | 15.5–42.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **38.5% / 32.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **64.8% / 82.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 2.0 tabs** | Figs 8.0–12.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **8.2% / 16.4%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **202.0 words** | 149.0–254.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **44.0 / 44.8% / 66.0%** | 37.0–52.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
