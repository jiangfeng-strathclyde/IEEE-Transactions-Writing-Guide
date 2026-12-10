# IEEE Transactions on Parallel and Distributed Systems (TPDS): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TPDS (**1,409 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 53, 'oa_arxiv': 95, 'oa_repo': 2}`; years: `{'2017': 14, '2018': 10, '2019': 18, '2020': 12, '2021': 26, '2022': 11, '2023': 14, '2024': 18, '2025': 13, '2026': 14}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#39` IEEE Transactions on Parallel and Distributed Systems (TPDS)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for parallel and distributed systems (CCF-A), serving as a premier venue for extended and original full-length papers alongside SC, PPoPP, HPDC, and ICDCS.
- **Reviewer Taste in One Sentence**: **"Speedup, Scalability, and Low-Level Hardware/Software Efficiency" are the sole hard currencies!** Whether optimizing 10,000-GPU LLM training, sparse GPU matrix kernels, distributed graph processing, or RDMA key-value stores, reviewers expect **strong/weak scaling curves on real multi-node/multi-GPU clusters plus microarchitectural bottleneck profiling (Roofline / Breakdown)**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Performance Parallelism for LLMs & Scientific Computing**: Custom GPU Tensor Core operator optimization, pipeline/tensor/expert-parallel (MoE) compute–communication overlap, heterogeneous memory offloading, and checkpoint fault tolerance.
  2. **Distributed Storage, Consensus & Graph/Stream Processing**: Low-latency distributed transactions and storage engines over RDMA/CXL/NVM, and large-scale dynamic graph partitioning and load balancing.
  3. **Parallel Algorithm Theory & Scheduling**: Communication-avoiding parallel algorithms, theoretically guaranteed heterogeneous cluster task scheduling, and energy–performance trade-offs.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; hard currency includes a **detailed hardware configuration table for real multi-node/multi-GPU platforms + strong-scaling and weak-scaling speedup curves + granular time-breakdown bar charts (compute/communication/synchronization/I/O) + comparisons against strong industrial baselines (e.g., DeepSpeed/Megatron/NCCL/cuSPARSE)**.
- **High-Frequency Rejection Red Lines**: (1) Parallel computing papers evaluated only on single-machine simulators or toy scripts (almost certain desk/round-1 rejection); (2) Comparing only against self-written naive baselines rather than mainstream high-performance libraries; (3) Missing bottleneck breakdown (profiling), leaving readers unable to tell where the speedup comes from.
- **Sibling Routing**: Pure single-node processor microarchitecture → **TC**; cloud multi-tenant elastic scheduling & billing → **TCC**; network protocol stack congestion control → **ToN**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **57.0%** | 38.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **49.0 refs** | 46.0 refs | Target the unbiased population median (`49.0` references) |
| **Recent CC-OA Share** | 10.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (23), `heterogeneous` (20), `training` (19), `federated` (18), `edge` (18), `gpu` (17), `inference` (14), `scheduling` (13), `computing` (13), `parallel` (13), `distributed` (13), `optimization` (11), `resource` (10), `graph` (10), `scalable` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 13.2–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11856.5 words** | 10395.5–13635.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 38.7%** | 8.0–11.0 | Align with unbiased baseline (10.0w, 57.0%) |
| **Abstract Words / Sentences** | **199.0w / 8.0s** | 166.0–227.0 | Code URL in abstract: **4.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **68.9%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **11.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1754.5 words** | 1420.0–1837.0 | Longer when Related Work is merged |
| **Numbered Equations** | **9.0 eqs** | 4.0–19.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **36.0% / 30.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **63.3% / 94.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 3.0 tabs** | Figs 7.0–14.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **5.3% / 45.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **240.5 words** | 144.5–324.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **46.0 / 27.0% / 45.5%** | 33.0–57.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
