# IEEE Transactions on Privacy (T-Priv): Journal Profile & 20-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in T-Priv (**34 total**, auditing the latest **34** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **20** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 19, 'oa_hal': 1}`; years: `{'2017': 2, '2019': 4, '2020': 1, '2021': 3, '2022': 3, '2023': 1, '2024': 3, '2025': 1, '2026': 2}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#103` IEEE Transactions on Privacy (T-Priv) [Recent New Journal]
- **Positioning & Sponsoring Society**: A major **full-stack dedicated privacy flagship newly launched** by the IEEE Computer Society and partner societies (active; squarely targeting the explosion of privacy challenges in the AI and big-data era).
- **Reviewer Taste in One Sentence**: Rather than treating privacy as a sidekick inside security journals, T-Priv demands **full-spectrum depth into the essence of privacy**—spanning rigorous mathematical privacy definitions (differential privacy, information-theoretic privacy, cryptographic privacy), privacy attack/defense auditing for LLMs/federated learning/IoT, and the practical usability and regulatory mapping of Privacy-Enhancing Technologies (PETs).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **LLM & Machine Learning Privacy Attack/Defense**: Training-data extraction and memorization risk auditing, membership/attribute inference attacks and defenses, verifiable machine unlearning, and differentially private LLM fine-tuning (DP-SGD optimization).
  2. **Engineering Breakthroughs in Modern PETs**: Hybrid architectures combining Secure Multi-Party Computation (MPC), Fully Homomorphic Encryption (FHE), and Trusted Execution Environments (TEE), plus high-utility Local Differential Privacy (LDP).
  3. **Interdisciplinary Usable Privacy & Compliance Governance**: Privacy budget visualization, de-identification and re-identification risk for trajectory/medical/biometric data, and automated privacy-by-design verification driven by GDPR/AI Acts.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–15 pages; must contain rigorous **adversary background-knowledge assumptions + formal privacy guarantee proofs (e.g., $(\epsilon, \delta)$-DP bounds, security reductions) or strict empirical privacy auditing (TPR at low FPR such as 0.1%) + clear "Privacy Budget $\epsilon$ vs. Task Utility" trade-off curves and computational overhead**.
- **High-Frequency Rejection Red Lines**: (1) Heuristic data perturbation or anonymization with neither mathematical privacy proofs nor strong empirical reconstruction attacks; (2) Prohibitive privacy overhead (utility collapse or million-fold slowdown) without analyzing usability boundaries.
- **Sibling Routing**: Multimedia forensics & broad cryptographic security → **TIFS**; OS kernel attack/defense & vulnerabilities → **TDSC**; macro socio-technical ethics & policy → **TTS**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 20-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=34`) | Legal OA Full-Text Corpus (`n=20`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **9.0 words** | 9.5 words | Anchor your title length to the unbiased baseline (`9.0` words) |
| **Colon-Style Title Rate** | **17.6%** | 35.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **41.0 refs** | 58.5 refs | Target the unbiased population median (`41.0` references) |
| **Recent CC-OA Share** | 85.3% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`privacy` (10), `privacy-preserving` (6), `learning` (5), `federated` (4), `secure` (3), `front` (3), `cover` (3), `differential` (3), `face` (2), `anomaly` (2), `collaborative` (2), `detection` (2), `mechanism` (2), `buildings` (2), `anonymization` (2)

---

## 3. Full-Text Quantitative Benchmarks (`n = 20`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **30.5 pages** | 20.0–34.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **15987.0 words** | 11641.5–18178.5 | Keep high information density |
| **Title Words / Colon %** | **9.5w / 35.0%** | 7.0–12.0 | Align with unbiased baseline (9.0w, 17.6%) |
| **Abstract Words / Sentences** | **226.0w / 9.0s** | 187.5–240.0 | Code URL in abstract: **14.3%** |
| **Index Terms Count** | **6.0 terms** | 6.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **75.0%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **25.0%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1764.0 words** | 1670.5–1843.5 | Longer when Related Work is merged |
| **Numbered Equations** | **4.5 eqs** | 2.8–10.2 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **30.0% / 30.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **30.0% / 50.0%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 6.0 tabs** | Figs 5.5–14.5 · Tabs 2.0–8.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 60.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **348.0 words** | 327.5–516.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **58.5 / 28.6% / 37.6%** | 37.0–72.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
