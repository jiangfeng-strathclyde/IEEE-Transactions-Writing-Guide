# IEEE Transactions on Software Engineering (TSE): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TSE's empirical review DNA below.

---

## 1. TSE Editorial Taste & High-Hit Problem Paradigms

### `#47` IEEE Transactions on Software Engineering (TSE)
- **Positioning & Sponsoring Society**: Founded by the IEEE Computer Society, **widely recognized as the global #1 top journal in software engineering (CCF-A)**, setting the gold standard for academic prestige and review rigor in SE.
- **Reviewer Taste in One Sentence**: **"Real large-scale software engineering pain points + uncompromising empirical rigor + thorough, candid Threats to Validity + a complete Replication Package."**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **AI4SE & Code LLM Engineering**: Repository-level code generation, automated program repair (APR), unit-test generation, code review, vulnerability detection, and LLM hallucination / data-leakage governance.
  2. **Program Analysis, Testing & Formal Verification**: Static/dynamic taint analysis, symbolic execution, fuzzing, concurrency-bug detection, and specialized testing for complex systems (e.g., autonomous driving / AI frameworks).
  3. **Software Evolution, Maintenance & Empirical SE**: Open-source community governance, technical debt, dependency supply-chain security, developer productivity, and large-scale industrial empirical studies (including developer interviews/surveys).
- **Typical Writing Skeleton & Hard-Currency Evidence**: 15–20 pages (typically dense and thorough); nearly 100% adopt an **`RQ1–RQ5` research-question-driven structure**, with a standalone `Related Work` and mandatory **`Threats to Validity` (4-dimensional analysis: Internal, External, Construct, Conclusion Validity)**; hard currency includes **real large-scale OSS benchmarks (Defects4J, SWE-bench, major real GitHub repositories) + rigorous statistical tests and effect sizes (Cliff's Delta / Wilcoxon) + publicly reproducible scripts and artifacts**.
- **High-Frequency Rejection Red Lines**: (1) Omitting or glossing over `Threats to Validity`; (2) Evaluating code LLMs without addressing training-set data contamination; (3) Validating only on synthetic toy programs without real industrial or large open-source projects.
- **Sibling Routing**: Binary/kernel system security attack & defense → **TDSC**; pure ML algorithm theory → **TNNLS / TPAMI**; cloud microservice operations → **TSC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `code` (78), `detection` (42), `language` (40), `generation` (38), `software` (37), `models` (36), `learning` (31), `testing` (30), `test` (28), `automated` (27), `vulnerability` (21), `empirical` (20), `smart` (18), `localization` (16), `llm-based` (13)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - ConfuScope: A Multi-Agent Framework via Hybrid Search and Content-Aware Analysis for Robust Package Confusion Detection
  - Semantic Consensus Decoding: Backdoor Defense for Verilog Code Generation
  - Generalization or Memorization: Data Contamination for Large Language Models in Code Generation
  - LLM-Based Directed Input Generation for Repositories
  - IEEF: Enhancing Commit Message Generation by Segmenting Key Information in High-Quality Data
  - <i>SAFTerm</i> : A Structure-Aware Framework for Termination Analysis via Neural Networks
  - RPHunter: Unveiling Rug Pull Schemes in Crypto Token via Code-and-Transaction Fusion Analysis
  - Less Noise, More Signal: The DRR Effect for Better Optimizations of a Range of SE Tasks
  - Experience-Driven Test Case Generation for Deterministic MPI Programs
  - An Empirical Study of Kotlin-Java Cross-Dependency Issues and Their Detection
  - Investigating Causality in Software Repositories Using Cohort-Based Methods
  - Understanding Prompt Quality and Its Relation to LLM-Based Code Generation

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TSE

1. **Formalization Fit**: Median equations = **5.0**, Theorem/Lemma prevalence = **2.7%**, Algorithm pseudocode = **28.2%**, Complexity analysis = **65.9%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **7.0 figures** and **8.0 tables**, Ablation = **27.7%**, Open-source code = **80.9%**. Have you prepared the make-or-break evidence required by TSE reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TSE** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
