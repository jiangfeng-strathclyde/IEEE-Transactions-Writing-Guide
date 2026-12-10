# IEEE Transactions on Games (ToG): Journal Profile & 74-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in ToG (**0 total**, auditing the latest **0** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **74** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 60, 'oa_repo': 8, 'oa_hal': 6}`; years: `{'2018': 7, '2019': 5, '2020': 5, '2021': 10, '2022': 10, '2023': 5, '2024': 12, '2025': 5, '2026': 15}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#80` IEEE Transactions on Games (ToG)
- **Positioning & Sponsoring Society**: Sponsored by the IEEE Computational Intelligence Society (CIS) (formerly *IEEE Trans. on Computational Intelligence and AI in Games*); active. It is the **sole premier IEEE journal dedicated to video game AI, game design, and player modeling**.
- **Reviewer Mindset in One Sentence**: Games are not just testbeds for reinforcement learning—they are an independent discipline blending **algorithmic intelligence, interactive aesthetics, level design, and player immersion**! Reviewers value tackling game-specific challenges such as complex imperfect-information play, level/narrative generation balancing playability and controllability, believable/human-like NPCs, and cross-game general intelligence.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Complex Game-Playing AI & Multi-Agent Cooperation**: Ultra-large action spaces, imperfect-information games, autonomous LLM NPC storytelling in open worlds, and companion agents with human-like style or adjustable difficulty.
  2. **Procedural Content Generation (PCG) & AI-Assisted Game Design**: Combining Quality-Diversity (QD) evolutionary algorithms, diffusion models, and LLMs to generate playable, balanced, and creative game levels, storylines, and art assets.
  3. **Player Experience Modeling, Esports Analytics & Serious Games**: Churn prediction, dynamic difficulty adjustment (DDA), anti-cheat detection, and mechanism validation for medical/educational serious games.
- **Typical Writing Skeleton & Hard Currency**: 11–14 pages. Hard currency: **validation on real complex game engines or authoritative benchmarks (StarCraft II, Minecraft, NetHack, Atari/Procgen, real Unity/Unreal games) + mandatory quantitative plots of playability, expressive range, and diversity for PCG papers + real player or game-designer evaluations for UX/co-creation papers**.
- **High-Frequency Rejection Red Lines**: (1) Running standard RL on trivial board games or toy gridworlds with neither domain-deep game insight nor complex game-ecosystem validation; (2) Evaluating PCG levels solely by visual similarity without verifying playability or fun.
- **Near-Neighbor Routing**: For general evolutionary computation or RL theory, route to **TEVC / TNNLS**; for real-time rendering and computer graphics, route to **TVCG**; for pure classroom educational interventions, route to **TLT**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 74-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=0`) | Legal OA Full-Text Corpus (`n=74`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **None words** | 10.0 words | Anchor your title length to the unbiased baseline (`None` words) |
| **Colon-Style Title Rate** | **None%** | 41.9% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **None refs** | 40.5 refs | Target the unbiased population median (`None` references) |
| **Recent CC-OA Share** | None% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
*(See baseline JSON)*

---

## 3. Full-Text Quantitative Benchmarks (`n = 74`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 10.0–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9207.0 words** | 8261.0–10945.0 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 41.9%** | 8.0–12.0 | Align with unbiased baseline (Nonew, None%) |
| **Abstract Words / Sentences** | **168.0w / 7.0s** | 146.5–196.5 | Code URL in abstract: **8.5%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **55.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **49.3%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **816.0 words** | 632.0–1357.0 | Longer when Related Work is merged |
| **Numbered Equations** | **5.0 eqs** | 3.0–7.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **5.4% / 5.4%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **31.1% / 41.9%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **6.5 figs / 4.0 tabs** | Figs 4.0–10.0 · Tabs 2.0–6.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **14.9% / 60.8%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **270.0 words** | 179.0–421.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **40.5 / 33.3% / 52.7%** | 33.0–52.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
