# IEEE Transactions on Automatic Control (TAC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TAC's empirical review DNA below.

---

## 1. TAC Editorial Taste & High-Hit Problem Paradigms

### `#31` IEEE Transactions on Automatic Control (TAC)
- **Positioning & Sponsoring Society**: Founded in 1956 by the IEEE Control Systems Society (CSS), the **absolute #1 global sanctum of automatic control theory** (paired with *Automatica* as the twin crowns of control); active.
- **Reviewer Taste in One Sentence**: The "TIT" of control—**uncompromising mathematical depth, rigor, and originality!** Reviewers recognize only novel, non-trivial mathematical control theorems, watertight proofs without gaps, weaker assumptions, or tighter necessary and sufficient conditions; engineering simulations serve merely as small illustrative examples verifying the theorem.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Nonlinear, Stochastic, Hybrid & Distributed-Parameter Systems Control**: Novel Lyapunov stability theories, Control Barrier Function (CBF) safety control theory, stochastic differential equation optimal control, and PDE boundary control.
  2. **Rigorous Theory for Data-Driven & Learning Control**: Data-driven control via Willems' fundamental lemma, finite-sample system identification bounds for linear/nonlinear systems, safe/robust RL, and regret bounds for online non-stochastic control.
  3. **Networked, Information-Constrained & Large-Scale Game Control**: Ultra-low-bitrate quantized feedback control, CPS privacy and attack-resilience theory, Mean-Field Games, and distributed optimal control.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Published as Full Papers (12–16 pages) and Technical Notes (6–8 pages for crisp theorems); almost never includes a standalone Related Work (folded into the Introduction to compare assumption strength against prior theorems); structured throughout as **`Notation → Problem Formulation → Main Results (Assumption / Lemma / Theorem / Proof / Remark) → Illustrative Numerical Example`**.
- **High-Frequency Rejection Red Lines**: (1) Theorems that mechanically stitch together existing results by swapping a routine matrix inequality or adding a trivial term; (2) Mathematical proofs with hidden assumptions, sloppy boundary cases, or skipped key steps; (3) Substituting stacks of engineering simulation plots for rigorous proofs (send those to TCST instead).
- **Sibling Routing**: Control laws validated on real engineering testbeds → **TCST**; networked multi-node control theory → **TCNS**; fuzzy/neural intelligent control → **TCYB / TFS**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `control` (69), `distributed` (33), `linear` (24), `nonlinear` (23), `stability` (16), `learning` (15), `functions` (13), `optimization` (13), `stochastic` (12), `data-driven` (12), `multiagent` (11), `games` (11), `networks` (11), `barrier` (10), `information` (9)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - On the Robustness of Derivative-Free Methods for Linear Quadratic Regulator
  - IEEE Control Systems Society Publication Information
  - Safe Learning Control With Optimality and Stability Guarantees
  - Unifying Complementarity Constraints and Control Barrier Functions for Safe Whole-Body Robot Control
  - A Distributed Off-Policy Reinforcement Learning Approach for Consensus Control of Unknown Nonlinear Multiagent Systems Subjected to Switching Topologies
  - On Certificates for Almost Sure Reachability in Stochastic Systems
  - Data-Driven Existence and Design of Target Output Controllers
  - Distributed Dynamic Switching Event-Triggered Dual-Power Integral Consensus for Nonlinear MASs Under Unknown Disturbances
  - Model-Free Safe Reinforcement Learning for Multiagent Systems by Distributed Data-Driven Robust MPC
  - Hierarchical Supervisory Control of Discrete Event Systems: Normality Under Masks
  - On Min–Max Robust Data-Driven Predictive Control Considering Nonunique Solutions to Behavioral Representation
  - Conditions for Asymptotic Stability of Negative Semidefinite Linear Time-Varying Systems

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TAC

1. **Formalization Fit**: Median equations = **40.0**, Theorem/Lemma prevalence = **97.7%**, Algorithm pseudocode = **33.2%**, Complexity analysis = **30.5%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **4.0 figures** and **1.0 tables**, Ablation = **0.9%**, Open-source code = **19.1%**. Have you prepared the make-or-break evidence required by TAC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TAC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
