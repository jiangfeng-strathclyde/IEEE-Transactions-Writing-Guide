# IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TCAS-I's empirical review DNA below.

---

## 1. TCAS-I Editorial Taste & High-Hit Problem Paradigms

### `#52` IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I)
- **Positioning & Sponsoring Society**: Core flagship full-length regular journal of the IEEE Circuits and Systems Society (CASS) (alongside JSSC and TCAS-II as top-tier circuit venues), active, covering analog, RF, mixed-signal, power management, digital circuits, nonlinear dynamics, and circuit theory.
- **Reviewer Taste in One Sentence**: **"Circuit- and system-level original depth + rigorous analytical derivations of small-signal/noise/stability + an overwhelming Figure-of-Merit (FoM) quantitative comparison!"** Whether backed by Silicon Measurement or theoretically breakthrough Post-Layout Simulation / nonlinear circuit mathematics, you must thoroughly explain the underlying circuit physics and trade-offs.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **High-Precision Analog/Mixed-Signal & RF ICs**: Ultra-low-power ADCs/DACs, sub-picosecond-jitter PLLs, high-efficiency PMICs/DC-DC converters, wideband LNAs/PAs, and sense-store-compute mixed circuits.
  2. **High-Speed Digital/Communication Baseband & Signal Processing Circuits**: Low-latency, high-throughput hardware architectures for Polar/LDPC/post-quantum cryptography, approximate computing, and energy-efficient DSP cores.
  3. **Nonlinear Circuits, Memristors & Chaotic System Theory**: Memristive neural network hardware circuits, complex synchronization dynamics, and physical-attack-resistant hardware security circuits (PUFs/TRNGs).
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–14 pages; very rare standalone Related Work (usually handled in the Introduction and a large end-of-paper `Comparison Table` going head-to-head item by item against JSSC/ISSCC/TCAS-I papers from the last 5 years); hard currency consists of **complete transistor-level schematics + analytical equations for noise/gain/bandwidth/stability + Die Photo (tape-out silicon measurements are a massive plus!) or PVT-corner/Monte Carlo post-layout simulation results + standardized FoM comparison master table**.
- **High-Frequency Rejection Red Lines**: (1) Analog/RF circuits simulated only at the ideal schematic pre-layout stage (no parasitic-extracted post-layout simulation, no PVT/Monte Carlo mismatch analysis, no tape-out measurements); (2) Intentionally omitting state-of-the-art JSSC/TCAS-I metrics from the past 3 years in the comparison table; (3) Pure software algorithms with zero circuit architecture or hardware synthesis realization.
- **Sibling Routing**: For 5-page single-point briefs, route to **TCAS-II**; for dedicated AI chip circuits, route to **TCASAI**; for pure digital VLSI systems, route to **TVLSI**; for pure device physics, route to **TED**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `accelerator` (20), `architecture` (18), `cmos` (17), `control` (13), `bit` (11), `adc` (11), `voltage` (10), `sensor` (9), `ghz` (9), `sup` (9), `achieving` (9), `error` (9), `circuits` (9), `energy-efficient` (9), `reconfigurable` (8)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - An RRAM-Based Compute-in-Memory Ising Machine With Application-Adaptive Reconfigurable Topology and Precision
  - Complex Frequency as Generalized Eigenvalue
  - A 2.82--4.76 mV/LSB Ultra-High-Resolution and Wide-Range All-Digital Voltage Sensor at 2 GHz for Fast Droop Detection and Mitigation
  - EVA: A 16-mm <sup>2</sup> 1.54 TFLOPS Tile-Based Accelerator for Evolvable Edge Computing
  - A Digitally Enhanced Capacitively Coupled VCO-Based CTDSM Featuring Mostly Digital Configurable RRL and PLL-Based Impedance Boosting for Biopotential Recording
  - A 2.4-GHz Fully Integrated CMOS Rectifier With a Self-Optimizing Inductive Matching Network Achieving 22-dB PDR for RF Energy Harvesting
  - A 23--33-GHz Variable-Gain Phase Shifter With X-Type Attenuator Array and Complementary Control Scheme
  - A Refresh-Free eDRAM-CIM Accelerator With UniPD Design-Space Exploration for Unified Prefill-Decoding LLM Inference
  - A 5-bit 30-GHz-Bandwidth Attenuation Adjustable Channel Emulator for 56Gbaud SerDes Testing System
  - An Energy-and Area-Efficient AdEx Neuron Design Based on a Novel Area-Efficient Fast-Convergence CORDIC
  - An ES <sup>2</sup> VPWM Technique for Current Reconstruction and Error Suppression in T-Type Three-Level Inverters With Neutral Current Sensor
  - MUSE: A Multi-User Multi-Stream Channel Estimator for Next-Generation CF-mMIMO Systems

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TCAS-I

1. **Formalization Fit**: Median equations = **20.0**, Theorem/Lemma prevalence = **15.7%**, Algorithm pseudocode = **26.8%**, Complexity analysis = **48.8%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **12.5 figures** and **3.0 tables**, Ablation = **7.9%**, Open-source code = **15.7%**. Have you prepared the make-or-break evidence required by TCAS-I reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TCAS-I** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
