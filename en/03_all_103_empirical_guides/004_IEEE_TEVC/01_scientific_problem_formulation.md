# IEEE Transactions on Evolutionary Computation (TEVC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TEVC's empirical review DNA below.

---

## 1. TEVC Editorial Taste & High-Hit Problem Paradigms

### `#4` IEEE Transactions on Evolutionary Computation (TEVC)
- **Positioning & Sponsoring Society**: The undisputed #1 journal in evolutionary computation and metaheuristic optimization, sponsored by the IEEE Computational Intelligence Society (CIS) (active and healthy), renowned across the optimization community for its review standards and mathematical/experimental rigor.
- **Reviewer Taste in One Sentence**: Flatly rejects "animal-name bio-inspired swarm papers" (e.g., yet another whale/penguin optimizer); reviewers only accept **genuinely new evolutionary mechanisms that reveal search-space geometry and break fundamental bottlenecks in high-dimensional, many-objective, expensive, dynamic, or constrained combinatorial optimization**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Large-Scale / Many-Objective / Complex-Constrained Pareto Front Breakthroughs**: Tackling high-dimensional variable coupling (LSGO), irregular Pareto fronts, and traversing large infeasible regions.
  2. **Data-Driven Surrogate-Assisted Evolutionary Optimization (SAEA)**: Low-sample-complexity surrogate models and acquisition criteria for expensive black-box simulations (aerodynamic design, circuits, HPO/NAS).
  3. **Learning/LLM + Evolutionary Synergy (LLM + EC / Meta-Black-Box Optimization)**: Leveraging learning models or LLMs to automatically evolve heuristic operators, hyper-heuristics, or transfer evolutionary knowledge.
  4. **Theoretical Analysis of Evolutionary Algorithms**: Expected running time bounds, convergence probability proofs, and population-diversity dynamics theorems.
- **Canonical Structure & Evidentiary Currency**: Typically 12–15 pages; standalone `Related Work` or `Background`; methods include clean pseudocode and complexity analysis. Experimental non-negotiables: **authoritative benchmark suites (CEC, DTLZ, WFG, MaF, BBOB) + mean and std over 30 independent runs + non-parametric statistical significance tests (Wilcoxon rank-sum / Friedman test, annotated with `+ / - / ≈`) + at least one real-world engineering optimization case**.
- **High-Frequency Rejection Red Lines**: (1) Inventing a "novel natural organism metaphor" that is mathematically equivalent to a PSO/DE variant (instant desk/fast reject); (2) Failing to run 20–30 independent trials with statistical tests; (3) Comparing only against outdated baselines (e.g., vanilla NSGA-II) while omitting recent 2-year TEVC/TCYB SOTA.
- **Close-Sibling Routing**: Neural learning systems → **TNNLS**; fuzzy logic → **TFS**; control-theoretic & multi-agent cooperative control → **TCYB**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for TEVC

1. **Formalization Fit**: Median equations = **10.0**, Theorem/Lemma prevalence = **27.4%**, Algorithm pseudocode = **62.3%**, Complexity analysis = **66.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **7.0 figures** and **4.0 tables**, Ablation = **12.3%**, Open-source code = **38.7%**. Have you prepared the make-or-break evidence required by TEVC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TEVC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
