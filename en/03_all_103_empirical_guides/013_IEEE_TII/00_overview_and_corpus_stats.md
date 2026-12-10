# IEEE Transactions on Industrial Informatics (TII): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TII (**6,707 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 114, 'oa_hal': 26, 'oa_repo': 10}`; years: `{'2016': 4, '2017': 13, '2018': 9, '2019': 9, '2020': 21, '2021': 13, '2022': 21, '2023': 10, '2024': 17, '2025': 16, '2026': 17}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#13` IEEE Transactions on Industrial Informatics (TII)
- **Positioning & Sponsoring Society**: The premier flagship of the IEEE Industrial Electronics Society (IES) for industrial informatics. Active, with very fast turnaround and high impact—the top venue of choice for **industrial AI, IIoT, and smart manufacturing**.
- **Reviewer Mindset in One Sentence**: **"Information & AI for Industry"**—manuscripts must be tightly written (typically kept within 10 pages due to steep overlength page charges), directly target real shop-floor pain points (few-shot regimes, heavy noise, cross-operating-condition shifts, data-privacy silos, real-time control latency, interpretability), and demonstrate practical engineering deployability.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Intelligent Fault Diagnosis & Predictive Maintenance for Industrial Equipment**: Cross-load/cross-machine transfer fault diagnosis, zero-shot/few-shot unseen fault recognition, federated industrial diagnostics, and interpretable root-cause localization.
  2. **Industrial Internet of Things (IIoT), Edge Computing & Deterministic Networking**: Low-latency industrial edge inference offloading, Time-Sensitive Networking (TSN) scheduling, and high-speed online visual inspection of surface defects.
  3. **Industrial Foundation Models, Digital Twins & ICS Security**: Industrial knowledge graphs and large models for production-line scheduling/process optimization, and anomaly/intrusion detection for industrial control systems (ICS).
- **Typical Structure & Make-or-Break Evidence**: 10–12 pages; commonly includes a concise `Related Work` section. Make-or-break currency includes **validation on real industrial field datasets or authoritative industrial testbeds (e.g., multi-condition bearings/gearboxes/production-line vision/ICS testbeds) + inference latency and resource footprint (proving edge-deployment feasibility) + strong-baseline ablations**.
- **High-Frequency Rejection Red Lines**: (1) Slapping "Industrial" onto a generic CV/NLP/ML algorithm without addressing any industrial constraints (real-time latency, few-shot scarcity, noise, safety/reliability); (2) Benchmarking solely on overly saturated toy datasets (such as raw CWRU bearing data at 99.9% accuracy).
- **Sibling Routing**: Pure electromechanical/power-electronics hardware with oscilloscope waveforms goes to **TIE**; cyber-physical closed-loop architectures go to **TICPS**; metrology precision and sensor error traceability go to **TIM**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **26.0%** | 25.3% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **34.0 refs** | 32.0 refs | Target the unbiased population median (`34.0` references) |
| **Recent CC-OA Share** | 2.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`industrial` (32), `control` (31), `learning` (29), `detection` (22), `network` (18), `prediction` (14), `reinforcement` (14), `fault` (14), `energy` (13), `neural` (12), `deep` (11), `power` (10), `optimization` (10), `fusion` (10), `nonlinear` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **11.0 pages** | 10.0–12.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **7943.0 words** | 7066.2–8945.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 25.3%** | 10.0–13.0 | Align with unbiased baseline (12.0w, 26.0%) |
| **Abstract Words / Sentences** | **162.0w / 7.0s** | 141.0–202.0 | Code URL in abstract: **5.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **48.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **20.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1009.0 words** | 828.0–1301.0 | Longer when Related Work is merged |
| **Numbered Equations** | **12.0 eqs** | 6.8–21.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **17.3% / 9.3%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **44.0% / 59.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 4.0 tabs** | Figs 6.0–11.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **20.7% / 20.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **207.0 words** | 146.5–265.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **32.0 / 44.4% / 65.4%** | 28.0–39.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
