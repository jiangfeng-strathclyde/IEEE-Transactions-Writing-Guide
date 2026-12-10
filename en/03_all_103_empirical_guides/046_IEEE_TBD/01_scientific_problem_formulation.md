# IEEE Transactions on Big Data (TBD): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TBD's empirical review DNA below.

---

## 1. TBD Editorial Taste & High-Hit Problem Paradigms

### `#46` IEEE Transactions on Big Data (TBD)
- **Positioning & Sponsoring Society**: Big data flagship jointly founded by the IEEE Computer Society and partner societies (active), dedicated to **methods, systems, and interdisciplinary large-scale empirics across the big data lifecycle**.
- **Reviewer Taste in One Sentence**: Reviewers ask one central question—**"Where exactly does 'Big Data' (massive Volume, high-speed Velocity, multi-source Variety, noisy Veracity) manifest in your problem?"** If your method works just as well on a small table with a few thousand rows, it does not belong in TBD.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultra-Large-Scale Data Management & Parallel Mining**: Distributed streaming sketches, approximate search over massive high-dimensional data, cross-modal/cross-institutional data fusion, and federated big data analytics.
  2. **Deep Empirics in Urban, Healthcare, Financial & Scientific Big Data**: Mining macroscopic patterns from real hundred-million-scale trajectories, EHRs, power grids, or social logs while distilling generalizable spatiotemporal, graph, or LLM data-processing frameworks.
  3. **Big Data Quality, Privacy & Fair Governance**: Deduplication and cleaning, synthetic big data generation, distributed privacy compliance, and data asset pricing.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; requires `Related Work`; experimental hard currency relies on **genuinely large real-world datasets + explicit data-scale/throughput/memory scaling curves + complete ablation and baseline comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Using only small toy public datasets of a few thousand rows that bear no relation to "Big Data"; (2) Pure domain data-analysis reports without distilling transferable data algorithms or systems methodology.
- **Sibling Routing**: Core database algorithms & deep complexity theory → **TKDE**; low-level multi-node parallel cluster systems → **TPDS**; computational social science & crowd behavior → **TCSS**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `learning` (49), `graph` (33), `network` (19), `detection` (16), `networks` (14), `neural` (13), `representation` (13), `recommendation` (13), `clustering` (13), `contrastive` (12), `multimodal` (11), `federated` (11), `temporal` (10), `information` (10), `knowledge` (10)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - On the Adversarial Robustness of Restricted Hopfield Networks
  - Cross-Modal Inconsistent Information-Based Network for Fake News Detection
  - TypeBandit: Type-Level Context Allocation and Reweighting for Effective Attribute Completion in Heterogeneous Graph Neural Networks
  - Center Contrastive Long-Tailed Hashing for Unsupervised Remote Sensing Image Retrieval
  - Progressive Optimization Network for Open Vocabulary Point-Supervised Temporal Action Localization
  - MixDPT: Robust Prompt Fine-Tuning via Multi-Group Prompting and Matrix Decomposition-Reconstruction
  - A Qubit-Inspired Artificial Flora Optimization Algorithm for Efficient Feature Selection
  - CHASE: A Causal Hypergraph Based Framework for Root Cause Analysis in Multimodal Microservice Systems
  - Disentangled Representation Learning for Multi-Modal Multi-Domain Fake News Detection
  - More is Better: A Theoretical Framework for the Efficacy of Multi-Omics Data Integration
  - A Dual-Preference Personalized Route Recommendation Method Inspired by Information Propagation Structures
  - Enhancing Contrastive Learning on Learnable Graph Augmentation

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TBD

1. **Formalization Fit**: Median equations = **12.0**, Theorem/Lemma prevalence = **21.1%**, Algorithm pseudocode = **49.3%**, Complexity analysis = **67.6%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **5.0 tables**, Ablation = **31.0%**, Open-source code = **38.0%**. Have you prepared the make-or-break evidence required by TBD reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TBD** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
