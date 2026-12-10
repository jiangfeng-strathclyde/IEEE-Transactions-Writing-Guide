# IEEE Transactions on Emerging Topics in Computing (TETC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TETC's empirical review DNA below.

---

## 1. TETC Editorial Taste & High-Hit Problem Paradigms

### `#48` IEEE Transactions on Emerging Topics in Computing (TETC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's flagship for frontier computing crossovers (active), designed to capture **emerging computing architectures and cross-disciplinary paradigms that are not yet rigidified but will define the next decade**.
- **Reviewer Taste in One Sentence**: Enthusiastically welcomes **"cross-layer hardware–software co-designed emerging computing paradigms"**—such as Computing-in-Memory (CIM), neuromorphic spiking computing, approximate computing, DNA/biocomputing, edge LLM inference architectures, and secure emerging computing.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Non-von Neumann & Novel Hardware Computing Paradigms**: Accuracy–energy–robustness co-design for RRAM/ferroelectric CIM, photonic computing, and stochastic computing.
  2. **Edge / Ubiquitous Emerging Intelligence**: Ultra-low-bit inference on severely resource-constrained IoT devices, event-driven neuromorphic perception, and embodied edge computing.
  3. **Frontier Crossover Computing Systems**: Quantum–classical hybrid computing systems, sustainable/reversible computing, and emerging hardware security primitives.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; the Introduction must clearly articulate the paradigm's "emerging" frontier and cross-layer bottlenecks; hard currency is **cross-layer quantitative evaluation (algorithmic accuracy + architectural cycle-level simulation / energy / area / throughput trade-offs using e.g. NeuroSim, gem5, or FPGA prototypes)**.
- **High-Frequency Rejection Red Lines**: (1) Submitting conventional CPU algorithms or standard deep learning models lacking forward-looking "Emerging Computing" novelty; (2) Discussing only software algorithms or only device physics without end-to-end computing-system-level benefit evaluation.
- **Sibling Routing**: Conventional processor microarchitecture → **TC**; pure AI chip circuit design → **TCASAI / TVLSI**; pure quantum engineering → **TQE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `learning` (28), `computing` (20), `detection` (16), `networks` (15), `federated` (14), `edge` (12), `neural` (12), `network` (11), `quantum` (10), `graph` (9), `training` (8), `architecture` (8), `scheduling` (7), `privacy-preserving` (7), `through` (7)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - A RISC-V Based Load Value Approximator Accelerator for Efficient Multimedia Processing
  - High-Speed Karatsuba-Based Polynomial Multiplier With Novel Scheduling for Lattice-Based Cryptography
  - Harnessing Dual-Role Context: A Noise-Suppressed Framework for Hybrid Human-AI Text Detection
  - Front Cover
  - Lattice-Based Certificateless Signcryption Scheme Using Blockchain for Smart Healthcare Systems
  - Secure Multi-Party Multi-Data Deduplication Sorting With Root-Polynomial Encoding
  - Table of Contents
  - A ReRAM-Based Accelerator With Unified Sparse Graph Representation
  - Single-Cycle Multi-Output Logic Primitives on Memristive Crossbars: Toward Fast and Low-Energy Computing
  - IEEE Transactions on Emerging Topics in Computing Publication Information
  - A Novel Topological Data Analysis-Enhanced Reputation System for UAV Networks
  - A Personalized Federated Learning Method Based on Iterative Partitioning and Parameter Hierarchy

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TETC

1. **Formalization Fit**: Median equations = **6.0**, Theorem/Lemma prevalence = **15.5%**, Algorithm pseudocode = **43.7%**, Complexity analysis = **54.9%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **4.0 tables**, Ablation = **7.0%**, Open-source code = **39.4%**. Have you prepared the make-or-break evidence required by TETC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TETC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
