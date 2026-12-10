# IEEE Transactions on Information Theory (TIT): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TIT's empirical review DNA below.

---

## 1. TIT Editorial Taste & High-Hit Problem Paradigms

### `#81` IEEE Transactions on Information Theory (TIT)
- **Positioning & Sponsoring Society**: Published by the IEEE Information Theory Society (ITS) and widely recognized as **the journal with the highest mathematical bar across all of electrical engineering, information sciences, and data science**; active.
- **Reviewer Taste in One Sentence**: **"Without original, airtight mathematical theorems and complete proofs, acceptance is impossible."** At TIT, simulation plots are purely optional window dressing; survival hinges entirely on exact characterization of information-theoretic limits (matching achievability and converse theorems, tight bounds, code constructions, or statistical minimax risk bounds).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Shannon theory & network information theory limits**: Multi-user channel capacity regions, finite-blocklength asymptotic expansions, quantum information theory, and semantic/task-oriented rate-distortion functions.
  2. **Error-correcting codes & information-theoretic security/privacy**: Polar/LDPC/algebraic-geometry code constructions and decoding bounds, distributed storage regenerating codes, private information retrieval (PIR), and differential privacy bounds.
  3. **High-dimensional statistics & theoretical ML limits**: Phase-transition thresholds and minimax lower bounds for high-dimensional estimation/recovery, information bottleneck, and information-theoretic generalization error bounds.
- **Typical Structure & Empirical Evidence Currency**: 14–28 pages (extremely long derivations organized into extensive `Section / Subsection / Lemma / Theorem / Corollary / Proof / Appendix` chains); virtually never includes a standalone Related Work section (merged into the Introduction as a precise comparison table against prior bounds); **minimal or zero large empirical tables**—the sole currency is **axiomatic problem setup + airtight achievability and converse proofs**.
- **High-Frequency Rejection Red Lines**: ① Logical gaps in proofs, unstated implicit assumptions, or loose bounds; ② Submitting a heuristic algorithm backed by a few simulation curves (immediate Desk Reject); ③ Trivial corollary extensions of existing theorems.
- **Sibling Routing**: Combining nonconvex algorithms with engineering estimation simulations → **TSP**; practical communication system optimization → **TCOM / TWC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `codes` (108), `information` (42), `quantum` (37), `bounds` (25), `theory` (22), `constructions` (20), `linear` (20), `coding` (16), `functions` (15), `learning` (15), `channels` (15), `binary` (14), `construction` (14), `distributed` (14), `communication` (13)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - IEEE Transactions on Information Theory Information for Authors
  - Short Minimal Codes, Their Simplex Complementary Codes, and Related Binary Self-Orthogonal Codes
  - Discrete Layered Entropy, Conditional Compression and a Tighter Strong Functional Representation Lemma
  - Hyper-Minrank: A Unified Hypergraph Characterization of Multi-Sender Index Coding
  - Capacity of the Treelike sign Perceptrons Neural Networks With One Hidden Layer---RDT-Based Upper Bounds
  - Secret Sharing for Secure and Private Information Retrieval: A Construction Using Algebraic Geometry Codes
  - Improving Quantum Communication Rates With Permutation-Invariant Codes
  - The Sample Complexity of Simple Binary Hypothesis Testing
  - Geometric Interpolation and Geometric Jensen--Shannon Divergence Between Gaussian Measures on Hilbert Space
  - New Constructions of Optimal ( <i>r</i> , <i>δ</i> )-LRCs via Algebraic Function Fields
  - Black Boxes and Looking Glasses: Multi-Level Symmetries, Reflection Planes, and Convex Optimization in Deep Networks
  - Near-Optimal Tensor PCA via Normalized Stochastic Gradient Ascent With Overparameterization

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TIT

1. **Formalization Fit**: Median equations = **63.5**, Theorem/Lemma prevalence = **98.2%**, Algorithm pseudocode = **26.4%**, Complexity analysis = **40.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **4.0 figures** and **2.0 tables**, Ablation = **0.5%**, Open-source code = **9.1%**. Have you prepared the make-or-break evidence required by TIT reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TIT** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
