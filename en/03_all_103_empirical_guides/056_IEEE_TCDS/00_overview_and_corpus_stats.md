# IEEE Transactions on Cognitive and Developmental Systems (TCDS): Journal Profile & 76-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCDS (**533 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **76** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 52, 'oa_hal': 22, 'oa_repo': 2}`; years: `{'2016': 3, '2017': 5, '2018': 8, '2019': 4, '2020': 9, '2021': 6, '2022': 12, '2023': 9, '2024': 6, '2025': 6, '2026': 8}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#56` IEEE Transactions on Cognitive and Developmental Systems (TCDS)
- **Positioning & Sponsoring Society**: Jointly sponsored by IEEE CIS, RAS, and CS (formerly *IEEE Trans. on Autonomous Mental Development*); active. It is the **dedicated authoritative venue for developmental robotics, embodied cognition, and brain-inspired learning**.
- **Reviewer Mindset in One Sentence**: Definitely not an ordinary deep reinforcement learning or computer vision journal! The central question TCDS reviewers ask is: **"How does your computational model or robotic system correspond to biological brains, infant/human cognitive development mechanisms, or neuropsychological theories to achieve open-ended autonomous skill acquisition and cognitive emergence?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Developmental Robotics & Open-Ended Autonomous Learning**: Intrinsic motivation (curiosity/empowerment), joint embodied language-vision-action acquisition, emergence of tool use, and zero-shot continual skill development.
  2. **Brain-Inspired Cognitive Architectures & Memory-Reasoning Mechanisms**: Modeling hippocampal episodic memory and replay, predictive coding, attention, and computational models of social cognition (Theory of Mind).
  3. **Cognitive Interaction for Developmental Disorders & Companion Robotics**: Assistive interactive robots for children with autism, imitation learning, and establishing human-robot joint attention.
- **Typical Writing Skeleton & Hard Currency**: 11–14 pages; Introduction and Discussion must **engage deeply with cognitive science, developmental psychology, and neuroscience literature**. Experimental hard currency: **open-ended long-term developmental learning curves on embodied simulations or physical interactive robots (e.g., iCub/NAO/robotic arms) + interpretability analysis of internal cognitive representations + qualitative or quantitative alignment with biological/human developmental phenomena**.
- **High-Frequency Rejection Red Lines**: (1) Purely engineering SOTA-chasing deep learning models with a superficial "Cognitive" label slapped on, having zero connection to cognitive science, neural mechanisms, or autonomous development; (2) Lack of analysis into how the model's internal cognitive structures evolve.
- **Near-Neighbor Routing**: For general neural network learning theory, route to **TNNLS**; for hardcore robot motion control, route to **T-RO**; for emotion recognition and affective psychology, route to **TAFFC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 76-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=76`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **10.0 words** | 11.0 words | Anchor your title length to the unbiased baseline (`10.0` words) |
| **Colon-Style Title Rate** | **30.2%** | 36.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **52.0 refs** | 56.5 refs | Target the unbiased population median (`52.0` references) |
| **Recent CC-OA Share** | 6.2% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`learning` (97), `information` (50), `cognitive` (46), `network` (41), `neural` (35), `developmental` (34), `reinforcement` (29), `spiking` (28), `brain` (26), `human` (26), `recognition` (26), `deep` (25), `networks` (22), `intelligence` (21), `eeg` (21)

---

## 3. Full-Text Quantitative Benchmarks (`n = 76`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–17.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10783.5 words** | 9157.2–12719.2 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 36.8%** | 9.0–13.0 | Align with unbiased baseline (10.0w, 30.2%) |
| **Abstract Words / Sentences** | **196.0w / 8.0s** | 156.5–221.8 | Code URL in abstract: **10.0%** |
| **Index Terms Count** | **5.0 terms** | 4.0–5.5 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **47.1%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **41.4%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **999.0 words** | 795.0–1246.0 | Longer when Related Work is merged |
| **Numbered Equations** | **8.5 eqs** | 4.0–13.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **2.6% / 3.9%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **25.0% / 31.6%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 4.0 tabs** | Figs 6.0–10.0 · Tabs 2.0–5.2 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **17.1% / 32.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **292.0 words** | 179.0–461.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **56.5 / 25.6% / 45.6%** | 44.8–89.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
