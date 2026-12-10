# IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TCAD's empirical review DNA below.

---

## 1. TCAD Editorial Taste & High-Hit Problem Paradigms

### `#79` IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)
- **Positioning & Sponsoring Society**: Co-sponsored by the IEEE Council on Electronic Design Automation (CEDA) and CASS, the **world's undisputed #1 top journal in EDA (CCF-A)**, standing alongside DAC and ICCAD.
- **Reviewer Taste in One Sentence**: **"Push million- to billion-gate ultra-large-scale chip design automation to the limit through razor-sharp combinatorial optimization, formal methods, physical modeling, or AI!"** Reviewers evaluate algorithms on **quality improvements (PPA / wirelength / timing violations / verification completeness) and runtime speedups across industrial-scale ultra-large circuit netlist benchmarks**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Design Automation & Advanced Node Constraints**: Ultra-large-scale placement, routing, clock tree synthesis, 3D IC/Chiplet co-planning, and lithography manufacturability (OPC/DFM).
  2. **High-Level Synthesis (HLS), Logic Synthesis & AI for EDA**: Automated Design Space Exploration (DSE) for AI accelerators and FPGAs, GPU-accelerated parallel EDA engines, and LLM-assisted RTL generation and formal verification.
  3. **Formal Verification, Testing & Embedded/CPS System-Level Synthesis**: Model checking, equivalence checking, and real-time scheduling and verifiable synthesis for automotive/safety-critical embedded systems.
- **Typical Writing Skeleton & Hard Evidence Currency**: 12–14 pages; requires rigorous problem formulation, algorithmic pseudocode, and complexity analysis; hard currency consists of **authoritative EDA industrial contest benchmark suites (ISPD, ICCAD Contest, EPFL, IWLS, OpenROAD real circuit netlists) + head-to-head comparisons against state-of-the-art open-source/academic champions + runtime and final post-placement-and-routing PPA metrics**.
- **High-Frequency Rejection Red Lines**: (1) Validating algorithms only on toy circuits of a few dozen gates that cannot scale to 100k/1M-cell industrial netlists; (2) AI-for-EDA papers that only predict surrogate features without closing the loop back into real commercial/open-source EDA flows to verify final timing and DRC-clean routability.
- **Sibling Routing**: For hardware circuit implementation itself, route to **TVLSI / TCAS-I**; for device-physics TCAD carrier transport simulation, route to **TED**; for general computer architecture, route to **TC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `circuits` (32), `optimization` (32), `architecture` (26), `neural` (25), `integrated` (21), `memory` (21), `power` (21), `modeling` (20), `learning` (20), `algorithm` (20), `network` (19), `networks` (17), `hardware` (17), `computing` (17), `information` (17)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Importance-Aware Dynamic Compression for Efficient Diffusion Models Inference
  - WTP: Weighted Time Protocol in Fault-Tolerant Automotive Embedded Systems
  - DiffAttn: Sparse Attention Architecture for Video Generation With Spatial Information-Guided Differential Estimation
  - DrlGoFPGA 2.0: FPGA Global Placement Based on Multiagent Graph Transformers and Nonlinear Placement Co-Optimization
  - GHLeaker: A Side-Channel Attack Exploiting Global History Register Circumventing Kernel Address Isolation
  - A Novel Grid-Based, Reconfigurable Strong PUF Architecture Integrated With MRAM, Resilient to Learning-Based Inference
  - Table of Contents
  - In/Outbound Swap: A Backtracking-Based Deadlock Recovery Mechanism for Multi-Chiplet Networks
  - Propagation-Aware Bug Localization for Hardware Design Code With Temporal Back-Tracing
  - SimVidT: Video Transformer Acceleration via Exploiting Spatio-Temporal Similarity
  - Acore-CIM: Build Accurate and Robust Mixed-Signal CIM Cores With RISC-V Controlled Self-Calibration
  - FabGPT: An Efficient Large Multimodal Model for Complex Wafer Defect Knowledge Queries

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TCAD

1. **Formalization Fit**: Median equations = **8.0**, Theorem/Lemma prevalence = **12.0%**, Algorithm pseudocode = **48.0%**, Complexity analysis = **78.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **11.0 figures** and **4.0 tables**, Ablation = **14.7%**, Open-source code = **40.7%**. Have you prepared the make-or-break evidence required by TCAD reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TCAD** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
