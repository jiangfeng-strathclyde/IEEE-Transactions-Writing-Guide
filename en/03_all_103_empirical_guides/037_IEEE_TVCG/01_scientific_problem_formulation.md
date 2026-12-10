# IEEE Transactions on Visualization and Computer Graphics (TVCG): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TVCG's empirical review DNA below.

---

## 1. TVCG Editorial Taste & High-Hit Problem Paradigms

### `#37` IEEE Transactions on Visualization and Computer Graphics (TVCG)
- **Positioning & Sponsoring Society**: The world's #1 journal in computer graphics, visualization, and VR/AR (CCF-A, deeply tied to IEEE VIS / IEEE VR / ISMAR), sponsored by the IEEE Computer Society (active and healthy).
- **Reviewer Taste in One Sentence**: **A trinity of "visual insight, real-time rendering aesthetics, and human interaction experience"!** Pure algorithmic metric gains fall far short at TVCG—you must prove your visualization, graphics, or VR technique demonstrably enhances human comprehension of complex data, rendering realism, or immersive interaction efficiency.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Visual Analytics Systems**: Novel visual encodings and interactive exploration systems for high-dimensional scientific data, LLM internals (XAI Viz), or urban/financial/biological multi-dimensional datasets.
  2. **Real-Time Rendering & Geometry Processing**: Real-time editing and physics simulation for NeRF / 3D Gaussian Splatting (3DGS), ray tracing, mesh parameterization, and photorealistic material modeling.
  3. **VR/AR/MR Perception & Spatial Interaction**: Cybersickness mitigation, redirected walking, multisensory spatial interaction, virtual-real photometric consistency, and collaborative XR.
- **Canonical Structure & Evidentiary Currency**: 12–16 pages; places extreme weight on **high-caliber visual presentation (a compelling Teaser figure + crisp renders/UI screenshots + companion demo video)**. Visualization and XR papers are almost **required to pair a "domain-expert Case Study + controlled quantitative User Study (with NASA-TLX/SUS scales and ANOVA/t-test significance)"**; graphics papers must report real-time frame rates (ms/FPS), VRAM footprint, and physical error maps.
- **High-Frequency Rejection Red Lines**: (1) Visualization papers that merely showcase a custom UI **without systematic visual-design rationale, expert interviews, and user evaluation**; (2) Cluttered figures or jarring color palettes inside the paper itself (a cardinal sin to TVCG reviewers); (3) Graphics papers missing quantitative real-time rendering comparisons.
- **Close-Sibling Routing**: Pure computer vision recognition/understanding → **TPAMI**; haptic hardware & force-feedback psychophysics → **ToH**; human-machine cognitive workload & ergonomics → **THMS**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for TVCG

1. **Formalization Fit**: Median equations = **7.0**, Theorem/Lemma prevalence = **2.8%**, Algorithm pseudocode = **14.3%**, Complexity analysis = **40.1%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **3.0 tables**, Ablation = **20.7%**, Open-source code = **34.6%**. Have you prepared the make-or-break evidence required by TVCG reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TVCG** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
