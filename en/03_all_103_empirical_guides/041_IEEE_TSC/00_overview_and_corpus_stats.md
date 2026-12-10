# IEEE Transactions on Services Computing (TSC): Journal Profile & 83-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TSC (**1,732 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **83** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 67, 'oa_hal': 12, 'oa_repo': 4}`; years: `{'2016': 5, '2017': 2, '2018': 3, '2019': 2, '2020': 4, '2021': 11, '2022': 4, '2023': 16, '2024': 11, '2025': 15, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#41` IEEE Transactions on Services Computing (TSC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for services computing (CCF-A), targeting the modeling, composition, governance, and intelligent evolution of Internet, cloud-edge, and enterprise service ecosystems.
- **Reviewer Taste in One Sentence**: The core lens is **"Everything-as-a-Service"**—reviewers value **QoS prediction, SLA violation mitigation, multi-party incentive mechanisms, and high-concurrency robustness** across microservice architectures, Web API ecosystems, workflow/service composition, edge service caching, and Web3/blockchain services.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Microservice & Cloud-Native Service Governance**: Microservice call-trace anomaly detection and root-cause localization, elastic service-mesh autoscaling, and cross-cloud/cloud-edge hybrid service placement.
  2. **Intelligent Service Recommendation, Composition & Workflow Scheduling**: LLM-integrated API auto-orchestration and tool invocation, large-scale service composition optimization under dynamic QoS constraints, and privacy-preserving QoS prediction.
  3. **Decentralized & Trustworthy Service Economies**: Blockchain incentives, pricing games, and service-reputation auditing for AI Model-as-a-Service (MaaS) or IoT data services.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; requires `Related Work` and formal service problem definitions; hard currency includes **real large-scale service datasets (e.g., WS-DREAM, Alibaba/Google/ByteDance microservice traces, ProgrammableWeb API ecosystem) or real Kubernetes microservice benchmarks (DeathStarBench/TrainTicket)** measuring throughput, SLA compliance rate, cold-start/tail response latency, and algorithmic overhead.
- **High-Frequency Rejection Red Lines**: (1) Generic recommender algorithms or plain GNNs merely renaming "user–item" to "user–service" without real QoS/SLA/service-dependency constraints; (2) Experiments confined to synthetic, randomly generated toy service graphs.
- **Sibling Routing**: Underlying VM/container resources & cloud hardware → **TCC**; carrier network slicing & traffic operations → **TNSM**; general data mining → **TKDE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 83-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=83`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **54.0%** | 36.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **43.0 refs** | 45.0 refs | Target the unbiased population median (`43.0` references) |
| **Recent CC-OA Share** | 5.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`service` (46), `edge` (34), `learning` (32), `services` (29), `computing` (28), `collaborative` (15), `privacy-preserving` (14), `federated` (13), `scheduling` (13), `offloading` (12), `metaverse` (12), `inference` (11), `networks` (11), `optimization` (11), `microservices` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 83`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **15.0 pages** | 14.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11984.0 words** | 10957.0–13636.5 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 36.1%** | 8.5–12.0 | Align with unbiased baseline (11.0w, 54.0%) |
| **Abstract Words / Sentences** | **198.0w / 8.0s** | 172.5–214.5 | Code URL in abstract: **2.4%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **78.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **28.6%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1734.5 words** | 1349.0–1824.0 | Longer when Related Work is merged |
| **Numbered Equations** | **13.0 eqs** | 7.0–19.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **34.9% / 33.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **59.0% / 83.1%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.5 figs / 4.0 tabs** | Figs 6.0–10.8 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **12.0% / 38.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **171.0 words** | 126.0–216.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **45.0 / 39.5% / 60.0%** | 37.0–53.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
