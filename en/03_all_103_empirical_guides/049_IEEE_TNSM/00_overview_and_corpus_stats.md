# IEEE Transactions on Network and Service Management (TNSM): Journal Profile & 80-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNSM (**2,637 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **80** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 33, 'oa_arxiv': 47}`; years: `{'2022': 3, '2023': 24, '2024': 27, '2025': 7, '2026': 19}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#49` IEEE Transactions on Network and Service Management (TNSM)
- **Positioning & Sponsoring Society**: IEEE ComSoc flagship for network and service management, active, bridging communications networking engineering, software-defined networking (SDN/NFV), and enterprise/carrier operations.
- **One-Sentence Reviewer Taste**: Views problems from the **"Network Operator & Service Orchestrator"** perspective—how to enable ultra-large-scale heterogeneous networks (5G/6G core, cloud-network convergence, IoT) to achieve **low-cost automated configuration, SLA assurance, accurate fault root-cause localization, and anomalous traffic defense**?
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Network Slicing, VNF/SFC Orchestration, and Intent-Based Networking (IBN)**: Multi-tenant end-to-end slice resource isolation, dynamic service function chain placement, and LLM-assisted network intent translation.
  2. **AIOps & Network Traffic Analytics**: Encrypted traffic classification, zero-day intrusion/DDoS detection, in-band network telemetry (INT) overhead compression, and root-cause analysis.
  3. **Programmable Networks & Resilient Self-Healing Management**: P4/SDN data-plane state management, multi-domain coordinated routing policies, and sub-second self-healing.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–15 pages; commonly features a standalone `Related Work`; experimental hard currency is **real network traffic and operations datasets (e.g., CAIDA, CIC-IDS, UNSW-NB15, real operator topologies from Topology Zoo) + prototype simulation/container testbeds (Mininet, Kubernetes, OpenAirInterface, P4 bmv2) + control-plane overhead / inference latency and scalability evaluation**.
- **Frequent Rejection Red Lines**: ① Evaluating traffic anomaly detection accuracy only on obsolete KDD99/NSL-KDD (almost guaranteed rejection!); ② Pure PHY waveforms or pure theoretical graph theory lacking a "network management / orchestration / monitoring" perspective; ③ Failing to evaluate the extra network overhead introduced by the monitoring/orchestration algorithm itself.
- **Sibling Routing**: For underlying Internet protocol design and deep systems proofs, go to **ToN**; for cloud microservice/API service orchestration, go to **TSC**; for system vulnerabilities and low-level security, go to **TDSC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 80-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=80`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **42.5%** | 48.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **43.0 refs** | 44.0 refs | Target the unbiased population median (`43.0` references) |
| **Recent CC-OA Share** | 15.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (53), `network` (33), `learning` (31), `detection` (22), `routing` (15), `traffic` (14), `service` (14), `optimization` (14), `edge` (13), `reinforcement` (13), `federated` (12), `scheduling` (10), `intrusion` (10), `control` (10), `deep` (10)

---

## 3. Full-Text Quantitative Benchmarks (`n = 80`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **16.0 pages** | 14.0–17.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **11853.0 words** | 10417.5–13622.5 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 48.8%** | 9.0–12.2 | Align with unbiased baseline (11.0w, 42.5%) |
| **Abstract Words / Sentences** | **206.0w / 8.0s** | 179.0–246.0 | Code URL in abstract: **1.3%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **86.1%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **20.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1059.0 words** | 891.5–1374.5 | Longer when Related Work is merged |
| **Numbered Equations** | **14.0 eqs** | 6.5–25.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **23.8% / 23.8%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **56.2% / 91.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.5 figs / 4.0 tabs** | Figs 8.0–14.0 · Tabs 3.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **5.0% / 46.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **269.0 words** | 197.0–375.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **44.0 / 38.5% / 60.8%** | 35.0–51.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
