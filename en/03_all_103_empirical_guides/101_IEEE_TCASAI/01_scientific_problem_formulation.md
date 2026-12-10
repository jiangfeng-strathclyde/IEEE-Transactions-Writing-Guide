# IEEE Transactions on Circuits and Systems for Artificial Intelligence (TCASAI): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TCASAI's empirical review DNA below.

---

## 1. TCASAI Editorial Taste & High-Hit Problem Paradigms

### `#101` IEEE Transactions on Circuits and Systems for Artificial Intelligence (TCASAI) [Recent New Journal]
- **Positioning & Sponsoring Society**: Heavyweight new flagship for **AI-dedicated circuits and hardware systems**, spearheaded by IEEE CASS in partnership with CEDA, SSCS, CIS, and others, active (exceptionally high momentum, riding the wave of edge and cloud foundation-model chips).
- **Reviewer Taste in One Sentence**: Purpose-built for **"cross-layer algorithm–architecture–circuit–device co-design breakthroughs in AI hardware"**! Reviewers are fluent in both silicon circuits (SRAM/RRAM CIM, low-bit quantized arithmetic units, optical/neuromorphic circuits) and modern AI workloads (LLM Transformers, Diffusion, GNNs, SNNs, embodied AI), scrutinizing the **joint leap in real foundation-model/vision accuracy alongside chip energy efficiency (TOPS/W), throughput, and area efficiency**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dedicated Circuits & Architectures for LLMs and Generative AI**: Compute-in-memory (CIM/PIM) macros overcoming the memory wall, hardware circuits for dynamic sparsity and KV-cache compression, and INT4/FP4/binary mixed-precision tensor cores.
  2. **Neuromorphic & Ultra-Low-Power Edge AI Chips**: Mixed-signal circuits for event-driven Spiking Neural Networks (SNNs), on-chip online learning/fine-tuning hardware circuits, and In-Sensor Computing chips.
  3. **AI Chip Reliability, Security & Automated Co-Design**: Hardware-algorithm joint training and verification resilient to non-ideal device drift (resistive conductance drift / ADC quantization noise).
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–14 pages; hard currency consists of **a clear HW-SW co-design methodology + real tape-out measurements or advanced-node post-layout / FPGA prototype data (clock frequency, area, power, TOPS/W, TOPS/mm²) + accuracy degradation evaluation on real mainstream AI benchmarks + comprehensive comparison table against latest ISSCC/JSSC/TCAS-I AI chips**.
- **High-Frequency Rejection Red Lines**: (1) Pure software pruning/quantization algorithms completely devoid of circuit/hardware microarchitecture implementation and real PPA evaluation; (2) Testing only a toy MLP accelerator on MNIST/CIFAR-10, severely disconnected from modern AI workloads.
- **Sibling Routing**: For traditional non-AI analog/RF circuits, route to **TCAS-I**; for general digital VLSI and memory, route to **TVLSI**; for pure EDA algorithms, route to **TCAD**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `intelligence` (28), `circuits` (27), `artificial` (27), `neural` (22), `accelerator` (18), `edge` (16), `learning` (15), `computing` (14), `network` (13), `table` (12), `contents` (12), `publication` (12), `information` (12), `issue` (12), `analog` (11)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Table of Contents
  - VitaLLM: A Versatile, Ultra-Compact Ternary LLM Accelerator With Dependency-Aware Scheduling
  - PoTAcc: A Pipeline for End-to-End Acceleration of Power-of-Two Quantized DNNs
  - IEEE Transactions on Circuits and Systems for Artificial Intelligence Publication Information
  - DRISTI: Enabling Hierarchical Buffering and Flexible Dataflows for Reconfigurable In-DRAM Neural Network Accelerators
  - RLPlanner-MF: Reinforcement Learning Based Floorplanning for Chiplets With Multi-Modal Fusion and Fast Thermal Analysis
  - Weight Mapping Properties of a Dual Tree Single Clock Adiabatic Capacitive Neuron
  - 2026 Index IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - 2026 Issue 6 of the IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - Compact Memristor Emulator With SDDP for Integrated Neuromorphic Temporal Learning
  - October 2026 Issue of the IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - CL-PLAC: A Generalized Design Framework for Nonlinear Functions Using Comparator-Less Piecewise Linear Approximate Computation

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TCASAI

1. **Formalization Fit**: Median equations = **7.0**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **31.2%**, Complexity analysis = **81.2%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **12.0 figures** and **5.0 tables**, Ablation = **18.8%**, Open-source code = **50.0%**. Have you prepared the make-or-break evidence required by TCASAI reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TCASAI** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
