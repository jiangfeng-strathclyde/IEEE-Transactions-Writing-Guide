# IEEE Transactions on Dependable and Secure Computing (TDSC): Journal Profile & 134-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TDSC (**2,065 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **134** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 112, 'oa_hal': 12, 'oa_repo': 10}`; years: `{'2016': 1, '2017': 3, '2018': 2, '2019': 7, '2020': 7, '2021': 7, '2022': 20, '2023': 20, '2024': 20, '2025': 22, '2026': 25}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#26` IEEE Transactions on Dependable and Secure Computing (TDSC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for security and dependable computing (CCF-A), focusing on the **security and fault-tolerant dependability of real-world computing systems**.
- **Reviewer Taste in One Sentence**: If TIFS leans toward "information/signal/cryptography," TDSC is hardcore **"Systems Security & Fault Tolerance"**—reviewers demand real-world attack/defense and ultra-low runtime overhead in actual operating systems, hardware microarchitectures, blockchain/distributed consensus, IoT firmware, browsers, and cloud infrastructure.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **System & Hardware Security Attack/Defense**: Side-channel attacks and defenses (cache/EM/power), Trusted Execution Environment (SGX/TDX/TrustZone) vulnerabilities and hardening, and kernel/firmware fuzzing.
  2. **Distributed & Blockchain Dependable Consensus**: High-throughput, low-latency Byzantine Fault Tolerance (BFT) protocols, smart-contract vulnerability detection, and distributed fault-recovery mechanisms.
  3. **Practical Network & AI Systems Security**: Cloud-native container escape defense, system-level poisoning defense for federated/distributed AI systems, and end-to-end measured latency-overhead optimization.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–16 pages; must feature `Threat Model`, `System Design`, and **`Security Analysis + Performance Overhead Evaluation`**; hard currency includes **real prototype system deployment (Linux kernel patches, real chips/TEEs, live blockchain testnets, number of CVEs discovered) + runtime CPU/memory/throughput overhead comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Paper-only architecture diagrams and toy Python simulations without a real system prototype or runtime overhead profiling; (2) Security analysis reduced to qualitative verbal claims; (3) Ignoring deployment compatibility and false-positive costs.
- **Sibling Routing**: Multimedia forensics/cryptographic signals → **TIFS**; static software testing & SE → **TSE**; pure privacy-preserving frameworks → **T-Priv**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 134-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=134`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **54.5%** | 53.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **47.0 refs** | 52.5 refs | Target the unbiased population median (`47.0` references) |
| **Recent CC-OA Share** | 2.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (46), `secure` (45), `detection` (41), `attacks` (36), `privacy-preserving` (35), `privacy` (32), `federated` (28), `scheme` (26), `against` (23), `networks` (22), `attack` (22), `network` (21), `adversarial` (21), `encrypted` (20), `encryption` (20)

---

## 3. Full-Text Quantitative Benchmarks (`n = 134`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **16.0 pages** | 14.0–18.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **12722.5 words** | 10879.0–14944.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 53.0%** | 9.0–11.8 | Align with unbiased baseline (10.0w, 54.5%) |
| **Abstract Words / Sentences** | **199.0w / 9.0s** | 176.0–218.5 | Code URL in abstract: **2.3%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **67.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **52.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1737.0 words** | 1288.0–1825.0 | Longer when Related Work is merged |
| **Numbered Equations** | **8.0 eqs** | 3.0–15.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **29.9% / 24.6%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **53.0% / 66.4%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 6.0 tabs** | Figs 6.0–12.0 · Tabs 3.0–8.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **17.9% / 63.4%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **187.0 words** | 124.2–296.8 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **52.5 / 30.2% / 52.2%** | 41.2–67.8 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
