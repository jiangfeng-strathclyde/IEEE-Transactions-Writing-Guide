# IEEE Transactions on Games (ToG): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with ToG's empirical review DNA below.

---

## 1. ToG Editorial Taste & High-Hit Problem Paradigms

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

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for ToG

1. **Formalization Fit**: Median equations = **5.0**, Theorem/Lemma prevalence = **5.4%**, Algorithm pseudocode = **31.1%**, Complexity analysis = **41.9%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **6.5 figures** and **4.0 tables**, Ablation = **14.9%**, Open-source code = **60.8%**. Have you prepared the make-or-break evidence required by ToG reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **ToG** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
