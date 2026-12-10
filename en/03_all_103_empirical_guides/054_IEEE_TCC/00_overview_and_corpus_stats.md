# IEEE Transactions on Cloud Computing (TCC): Journal Profile & 18-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCC (**467 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **18** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 18}`; years: `{'2016': 1, '2017': 2, '2018': 1, '2020': 1, '2021': 5, '2022': 2, '2023': 1, '2024': 3, '2025': 1, '2026': 1}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#54` IEEE Transactions on Cloud Computing (TCC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for cloud computing (active), covering public/hybrid clouds, serverless, cloud-native infrastructure, and cloud-edge collaboration.
- **Reviewer Taste in One Sentence**: Anchored on **"elasticity, isolation, cost, and performance guarantees in hyperscale multi-tenant cloud infrastructure"**—reviewers strongly dislike abstract mathematical bin-packing papers wrapped in a "Cloud" shell, favoring **system designs and platform measurements grounded in real cloud provider workload traits (burstiness, heterogeneity, cold starts, spot instances, energy billing)**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Serverless / FaaS & Cloud-Native Container Optimization**: Eliminating function cold starts, fine-grained memory/GPU virtualization sharing, stateful workflow orchestration, and autoscaling.
  2. **Cloud-Edge Collaboration & Cloud LLM Inference Scheduling**: Prefill/Decode disaggregated LLM inference scheduling, cross-node KV-cache management, and multi-region Sky Computing cost–latency placement.
  3. **Multi-Tenant Cloud Security & Verifiable Outsourced Computing**: Cloud encrypted search, cross-tenant side-channel isolation, data integrity auditing, and disaster-recovery migration.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; hard currency comprises **real cloud platform or container prototype evaluation (AWS/Azure/Kubernetes/OpenWhisk/Docker clusters) + authoritative production cloud workload traces (Alibaba Cluster Trace, Azure Functions Trace, Google Borg Trace) + comparisons of P95/P99 tail latency, resource utilization, and monetary cost**.
- **High-Frequency Rejection Red Lines**: (1) Running swarm-intelligence heuristics on dozens of fabricated tasks solely in CloudSim (nearly automatic rejection!); (2) Ignoring real cloud scheduling overhead, cold starts, and multi-tenant interference.
- **Sibling Routing**: HPC / multi-GPU parallel kernels → **TPDS**; API / microservice business-logic orchestration → **TSC**; data center carbon emissions & green power → **TSUSC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 18-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=18`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **48.0%** | 27.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **42.0 refs** | 42.5 refs | Target the unbiased population median (`42.0` references) |
| **Recent CC-OA Share** | 3.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`cloud` (42), `learning` (33), `computing` (31), `edge` (23), `resource` (20), `federated` (19), `scheduling` (18), `allocation` (18), `networks` (17), `offloading` (14), `privacy-preserving` (14), `reinforcement` (14), `task` (13), `secure` (13), `optimization` (13)

---

## 3. Full-Text Quantitative Benchmarks (`n = 18`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 15.0–17.5 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11504.5 words** | 10741.2–13440.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 27.8%** | 9.0–11.8 | Align with unbiased baseline (11.0w, 48.0%) |
| **Abstract Words / Sentences** | **198.0w / 8.0s** | 183.0–219.0 | Code URL in abstract: **0.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **75.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1761.5 words** | 1442.8–1829.5 | Longer when Related Work is merged |
| **Numbered Equations** | **11.0 eqs** | 9.0–27.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **38.9% / 22.2%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **55.6% / 83.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 4.0 tabs** | Figs 7.0–12.0 · Tabs 2.5–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 44.4%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **314.5 words** | 265.0–367.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **42.5 / 26.9% / 45.5%** | 35.5–51.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
