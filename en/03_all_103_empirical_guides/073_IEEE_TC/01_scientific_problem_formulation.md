# IEEE Transactions on Computers (TC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TC's empirical review DNA below.

---

## 1. TC Editorial Taste & High-Hit Problem Paradigms

### `#73` IEEE Transactions on Computers (TC)
- **Positioning & Sponsoring Society**: The IEEE Computer Society's oldest (since 1952) **crown flagship for computer architecture and hardware systems (CCF-A)**, standing alongside ISCA, MICRO, HPCA, and ASPLOS.
- **Reviewer Taste in One Sentence**: Deeply prizes **"hardcore quantitative gains in low-level hardware architecture, microarchitecture, memory systems, computer arithmetic, domain-specific accelerators, and hardware fault tolerance"**—every byte of bandwidth, clock cycle, milliwatt of power, and square millimeter of silicon area must be accounted for with precision!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Processor Microarchitecture & Novel Memory Hierarchies**: Security hardening for out-of-order execution / branch prediction, CXL memory pooling, Processing-in-Memory (PIM/CIM), non-volatile memory, and heterogeneous cache coherence.
  2. **Domain-Specific Accelerators & Computer Arithmetic**: Custom hardware architectures for LLMs, sparse matrices, graph analytics, Fully Homomorphic Encryption (FHE), and Post-Quantum Cryptography (PQC), as well as low-power approximate arithmetic and floating-point/Posit units.
  3. **Hardware Fault Tolerance, Testing & Reliable Architectures**: Soft-error-resilient processor designs, chip aging mitigation, and high-reliability real-time embedded architectures.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; hard currency includes **authoritative cycle-accurate architectural simulators (gem5, GPGPU-Sim, Accel-Sim, DRAMSim3) + RTL hardware synthesis / place-and-route metrics (ASIC technology-node area, frequency, power PPA, or FPGA LUT/DSP/BRAM utilization and TOPS/W efficiency)**.
- **High-Frequency Rejection Red Lines**: (1) Pure software algorithmic rewrites lacking any hardware microarchitectural or circuit-level quantitative analysis; (2) Estimating speedups via high-level analytical formulas alone without RTL synthesis or cycle-accurate simulation; (3) Ignoring on-chip/off-chip memory bandwidth bottlenecks.
- **Sibling Routing**: Low-level VLSI circuits / SRAM physical implementation → **TVLSI**; EDA place-and-route tooling → **TCAD**; new AI circuits flagship → **TCASAI**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `heterogeneous` (16), `learning` (15), `computing` (12), `scalable` (11), `inference` (10), `scheduling` (10), `memory` (10), `training` (10), `cloud` (10), `network` (10), `networks` (9), `architecture` (9), `distributed` (9), `gpu` (8), `fault` (8)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - MSSChain: Transaction Placement Maintaining System Stability for Scalable Blockchain Sharding
  - NeuronInfer: Fast Large Language Model Inference on a Smartphone
  - FlowMap: A Flow-Aware SNN Scheduling and Mapping Framework for Large-Scale Neuromorphic Systems
  - ocERM-RRT <sup>*</sup> : Octree-Based Explorer-Refiner Multithreading Path Planner for Heterogeneous Parallel Systems
  - Anatomy of DRAM, Part III: The Queueing-Theoretic Memory Wall and Queueing-Informed Power Modeling
  - Make the Parallel Truly Parallel: Interleaving Parallel ZeRO-DP for RLHF Training With <i>ZeroFuse</i>
  - On the Design of Searchable Encryption Scheme Using Proactive Secret Sharing
  - StarHelix: A Task-Level Framework for Efficiently Coupling HPC and AI Ensemble Workflows
  - Compute-Efficient Content-Defined Chunking for Deduplication on a Real Processing-in-Memory System
  - DySyn: Efficient Spiking Attention on Neuromorphic Processors via Dynamic Synapses
  - AgentServe: Algorithm-System Co-Design for Efficient Agentic AI Serving on a Consumer-Grade GPU
  - Accurate and Lightweight Performance Analysis of Interconnects for ML Accelerators

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TC

1. **Formalization Fit**: Median equations = **9.0**, Theorem/Lemma prevalence = **29.3%**, Algorithm pseudocode = **45.3%**, Complexity analysis = **83.3%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **4.0 tables**, Ablation = **8.0%**, Open-source code = **41.3%**. Have you prepared the make-or-break evidence required by TC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
