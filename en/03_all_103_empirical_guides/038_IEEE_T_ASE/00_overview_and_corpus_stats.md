# IEEE Transactions on Automation Science and Engineering (T-ASE): Journal Profile & 150-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in T-ASE (**4,860 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **150** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 109, 'oa_hal': 28, 'oa_repo': 13}`; years: `{'2018': 1, '2019': 5, '2020': 9, '2021': 3, '2022': 11, '2023': 12, '2024': 26, '2025': 46, '2026': 37}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#38` IEEE Transactions on Automation Science and Engineering (T-ASE)
- **Positioning & Sponsoring Society**: One of the twin flagships of the IEEE Robotics and Automation Society (RAS) (alongside T-RO); active, explicitly championing the distinct identity of **"Automation Science"**.
- **Reviewer Taste in One Sentence**: **"Automation ≠ Robotics"!** T-ASE prizes **quantifiable scientific gains in Efficiency, Productivity/Throughput, Quality, and Reliability for real large-scale production and service systems (smart manufacturing, semiconductor fabs, smart warehousing/logistics, precision agriculture, healthcare automation, building/energy automation)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Smart Manufacturing & Robotic Automated Assembly**: Compliant precision assembly, industrial visual defect inspection with closed-loop self-healing process control, dynamic scheduling of human–robot collaborative lines, and wafer fabrication scheduling.
  2. **Smart Logistics & System-Level Multi-Robot Scheduling**: Deadlock-free path planning for thousands of warehouse AGVs/AMRs, joint picking–packing–transport optimization, and large-scale combinatorial optimization algorithms.
  3. **Foundational Theory & Digital Twins for Industry Automation**: Manufacturing system throughput analysis, discrete-event supervisory control, theoretical bounds for automated task allocation, and real production-line deployment validation.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; a signature official requirement is a prominent **`Note to Practitioners`** right after the Abstract/in the Introduction explaining practical deployment and limitations for practicing automation engineers! Experimental hard currency is **large-scale industrial benchmarks/production-line data or real automation cell tests + explicit quantitative gains in efficiency/cycle time/yield/cost**.
- **High-Frequency Rejection Red Lines**: (1) Omitting the `Note to Practitioners` or writing one that merely duplicates the Abstract; (2) Generic DL vision/RL algorithms disconnected from "automation system efficiency/quality/engineering practice"; (3) Testing only tiny 3–5 robot toy instances without scalable automation validation.
- **Sibling Routing**: Deep kinematics/manipulation theory of an individual robot → **T-RO**; industrial CPS architecture and ICS → **TICPS / TII**; low-level mechatronic actuation hardware → **TMECH**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 150-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=150`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **12.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`12.0` words) |
| **Colon-Style Title Rate** | **26.0%** | 36.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **41.0 refs** | 46.0 refs | Target the unbiased population median (`41.0` references) |
| **Recent CC-OA Share** | 2.5% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`control` (71), `learning` (22), `tracking` (15), `reinforcement` (14), `robotic` (14), `nonlinear` (12), `optimization` (12), `event-triggered` (12), `distributed` (11), `industrial` (10), `multi-agent` (10), `cooperative` (10), `attacks` (10), `detection` (9), `robot` (9)

---

## 3. Full-Text Quantitative Benchmarks (`n = 150`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.5 pages** | 13.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10707.0 words** | 9282.8–12485.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 36.0%** | 9.0–13.0 | Align with unbiased baseline (12.0w, 26.0%) |
| **Abstract Words / Sentences** | **353.5w / 16.0s** | 260.2–480.8 | Code URL in abstract: **14.8%** |
| **Index Terms Count** | **4.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **51.4%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **26.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **941.0 words** | 764.0–1426.8 | Longer when Related Work is merged |
| **Numbered Equations** | **17.5 eqs** | 9.0–28.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **28.7% / 22.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **50.0% / 50.7%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 4.0 tabs** | Figs 8.0–14.0 · Tabs 2.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **28.0% / 27.3%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **239.0 words** | 161.8–318.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **46.0 / 33.9% / 51.2%** | 38.0–58.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
