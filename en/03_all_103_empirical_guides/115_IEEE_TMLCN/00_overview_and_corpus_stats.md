# IEEE Transactions on Machine Learning in Communications and Networking (TMLCN): Journal Profile & 115-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TMLCN (**291 total**, auditing the latest **291** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **115** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 94, 'oa_hal': 8, 'oa_repo': 13}`; years: `{'2023': 9, '2024': 35, '2025': 32, '2026': 39}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#115` IEEE Transactions on Machine Learning in Communications and Networking (TMLCN) [New Journal]
- **Positioning & Sponsoring Societies**: A flagship journal dedicated to **AI/ML in communications and networking**, co-launched in recent years by IEEE ComSoc together with SPS, CIS, ITS, and other major societies, active (high early-mover advantage and high academic rigor).
- **One-Sentence Reviewer Taste**: Specifically resolves the long-standing dilemma where "applying deep learning to communications gets rejected at TWC/TCOM for lacking analytical proofs, and rejected at TPAMI/TNNLS for overly narrow communication scenarios"! Yet it is never a "dumping ground for shallow models"—TMLCN reviewers rigorously ask: **"Why must this problem use ML (instead of conventional optimization)? How does your ML model hold up under channel distribution shift, unseen topologies, sample scarcity, online inference latency, and interpretability?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Domain-Native Architectures & Foundation Models (Wireless Foundation Models / LLM for Telecom)**: PHY/network-layer foundation models capable of zero-shot/few-shot generalization across frequency bands, antenna counts, user counts, and scenarios.
  2. **Physics-Informed & Model-Driven ML**: Integrating EM/channel physical constraints, GNN permutation equivariance, deep unfolding, and constraint-preserving feasibility projections (guaranteeing strict power/QoS constraint satisfaction).
  3. **Distributed / Semantic Learning Under Communication Constraints**: Communication-efficient wireless federated learning, end-to-end semantic communications (JSCC), low-complexity quantization/pruning deployment, and trustworthy/adversarially robust wireless AI.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–15 pages; universally includes a standalone `Related Work`; experimental hard currency includes **head-to-head benchmarks against the strongest traditional model-driven optimization baselines (e.g., WMMSE/SCA) + out-of-distribution (OOD) generalization tests (changing antenna counts / user counts / channel models without retraining!) + training sample cost, millisecond-level online inference latency, ablation studies, and open-source code**.
- **Frequent Rejection Red Lines**: ① Slapping a generic MLP/CNN/Transformer onto a small static channel scenario with neither domain-specific inductive bias nor OOD generalization tests; ② Claiming "efficiency" when inference latency is slower than conventional optimization; ③ Omitting comparisons against strong classical analytical/optimization baselines.
- **Sibling Routing**: For pure traditional non-convex optimization and closed-form analysis, go to **TWC / TCOM**; for spectrum cognition and dynamic access, go to **TCCN**; for pure general ML theory, go to **TNNLS**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 115-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=291`) | Legal OA Full-Text Corpus (`n=115`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **26.1%** | 28.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **46.0 refs** | 44.0 refs | Target the unbiased population median (`46.0` references) |
| **Recent CC-OA Share** | 96.9% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (121), `networks` (58), `deep` (47), `reinforcement` (44), `federated` (40), `wireless` (29), `detection` (23), `network` (22), `communication` (19), `channel` (19), `prediction` (18), `communications` (18), `resource` (17), `neural` (16), `learning-based` (16)

---

## 3. Full-Text Quantitative Benchmarks (`n = 115`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **16.0 pages** | 13.0–19.5 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11425.0 words** | 9400.5–13234.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 28.7%** | 8.0–12.0 | Align with unbiased baseline (11.0w, 26.1%) |
| **Abstract Words / Sentences** | **206.0w / 8.0s** | 178.0–242.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **38.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **13.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1545.0 words** | 1136.0–1838.0 | Longer when Related Work is merged |
| **Numbered Equations** | **21.5 eqs** | 14.2–34.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **22.6% / 17.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **63.5% / 82.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 4.0 tabs** | Figs 5.0–11.0 · Tabs 2.2–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **16.5% / 32.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **237.0 words** | 174.2–330.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **44.0 / 37.3% / 57.3%** | 37.0–51.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
