# IEEE Transactions on Networking (ToN): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in ToN (**840 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 144, 'oa_hal': 6}`; years: `{'2020': 13, '2021': 14, '2022': 14, '2023': 13, '2024': 58, '2025': 16, '2026': 22}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#111` IEEE Transactions on Networking (ToN)
- **Positioning & Sponsoring Societies**: Sponsored by IEEE ComSoc and CS (**officially transitioned from *IEEE/ACM ToN* to *IEEE ToN* starting in 2025**, remaining the world's #1 top journal in computer networks, CCF-A), directly hosting journal extensions and original full-length papers stemming from SIGCOMM, NSDI, MobiCom, and INFOCOM.
- **One-Sentence Reviewer Taste**: The "TPAMI" of computer networking—**demands both hardcore system design tackling real pain points in the Internet / datacenters / wireless core protocols, and top-tier mathematical theory (convergence, fairness, queueing/competitive-ratio/optimality proofs) OR large-scale real-network/hardware testbed validation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Transport Layer, Routing, and Datacenter Networks**: Lossless RDMA/RoCE congestion control for AI LLM training clusters, collective communication topology scheduling, BGP security, and WAN traffic engineering (TE).
  2. **Programmable Data Planes & In-Network Computing**: Line-rate high-precision network telemetry (Sketch), load balancing, and distributed acceleration on P4/SmartNICs.
  3. **Network Algorithm Theory & Queueing Optimization**: Online resource allocation, cache replacement competitive ratios, network games, and strict performance bounds for multi-hop wireless scheduling.
- **Typical Writing Skeleton & Hard Evidence Currency**: 14–16 pages; commonly features a standalone `Related Work`; conference extensions must clearly demonstrate ≥30% substantial new contributions (e.g., rigorous theorem proofs, brand-new real hardware testbeds, or cross-scenario extensions); hard currency includes **real clusters / programmable switches (Tofino) / large-scale packet-level ns-3 simulations + realistic traffic distributions (WebSearch/Hadoop/AI AllReduce) + tail latency (P99/P99.9) and throughput comparisons + complete theoretical proofs**.
- **Frequent Rejection Red Lines**: ① Relying only on simplified flow-level toy scripts without packet-level protocol stack interactions and tail-latency analysis; ② Theoretical assumptions detached from modern network protocol mechanics; ③ Thin conference-to-journal delta.
- **Sibling Routing**: For mobile terminal hardware sensing and edge devices, go to **TMC**; for carrier slice monitoring and O&M management, go to **TNSM**; for wireless PHY waveforms, go to **TWC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **43.0%** | 31.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **46.0 refs** | 41.0 refs | Target the unbiased population median (`46.0` references) |
| **Recent CC-OA Share** | 3.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (99), `learning` (68), `network` (54), `federated` (36), `routing` (30), `scheduling` (29), `traffic` (27), `edge` (25), `distributed` (24), `communication` (22), `control` (20), `quantum` (19), `wireless` (15), `computing` (15), `reinforcement` (15)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **16.0 pages** | 14.0–20.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **12438.0 words** | 10807.5–13907.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 31.3%** | 8.0–12.0 | Align with unbiased baseline (10.0w, 43.0%) |
| **Abstract Words / Sentences** | **209.0w / 8.0s** | 181.5–237.0 | Code URL in abstract: **1.4%** |
| **Index Terms Count** | **4.0 terms** | 4.0–5.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **55.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **16.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1313.0 words** | 1111.2–1753.5 | Longer when Related Work is merged |
| **Numbered Equations** | **32.0 eqs** | 15.0–56.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **78.7% / 72.7%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **56.0% / 76.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **10.0 figs / 2.0 tabs** | Figs 7.0–13.0 · Tabs 1.0–4.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **3.3% / 22.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **190.5 words** | 138.8–285.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **41.0 / 31.1% / 51.2%** | 33.0–50.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
