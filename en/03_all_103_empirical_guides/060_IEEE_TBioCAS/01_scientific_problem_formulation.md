# IEEE Transactions on Biomedical Circuits and Systems (TBioCAS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TBioCAS's empirical review DNA below.

---

## 1. TBioCAS Editorial Taste & High-Hit Problem Paradigms

### `#60` IEEE Transactions on Biomedical Circuits and Systems (TBioCAS)
- **Positioning & Sponsoring Society**: Co-sponsored by IEEE CASS and EMBS, the **undisputed #1 top journal for biomedical integrated circuits and microsystems**, active.
- **Reviewer Taste in One Sentence**: **"Extreme circuit power efficiency & microvolt-level noise performance × stringent biological safety and real biological interface validation"!** The chip must not only sip power (microwatt-level) with ultra-low noise (microvolt-level input-referred noise), but also withstand **electrode-tissue impedance drift, motion artifacts, biological tissue thermal rise limits (<1°C), and human electromagnetic safety standards (SAR)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Implantable Brain-Computer Interfaces & Closed-Loop Neuromodulation Chips**: High-channel-count (hundreds/thousands of channels) ultra-low-noise neural recording AFEs, on-chip spike compression/real-time seizure detection & decoding, and charge-balanced safe electrical stimulators.
  2. **Wearable/Unobtrusive Biosensing & Electrochemical Microsystems**: High-CMRR dry-electrode ECG/EEG/EMG front-ends, and CMOS sensing chips for impedance spectroscopy, bio-fluorescence, or microfluidics.
  3. **Implantable Wireless Power Transfer (WPT) & High-Speed Low-Power In-Body Communication**: Trans-tissue ultrasonic, inductive, or human-body-coupled (HBC) simultaneous power and data transfer circuits.
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–13 pages; hard currency consists of **an actual taped-out chip (Die Photo + full schematics + measured noise spectral density/CMRR/NEF/PEF) + saline/phantom/ex-vivo tissue or animal/human in-vivo validation (In-vitro / In-vivo Validation) + an FoM comparison table against recent JSSC/ISSCC/TBioCAS chips**.
- **High-Frequency Rejection Red Lines**: (1) Pure software AI classification of biomedical signals with zero circuit or hardware system design (belongs in JBHI/TBME); (2) Chip designs ignoring electrode offset voltage, charge-balancing safety, or tissue temperature rise constraints; (3) Ideal circuit simulations only, with neither tape-out nor board-level biological measurements.
- **Sibling Routing**: For pure biomedical signal software algorithms, route to **TBME / JBHI**; for pure BCI rehabilitation paradigm experiments, route to **TNSRE**; for general non-biomedical chips, route to **TCAS-I**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `neural` (35), `circuits` (30), `wireless` (24), `biomedical` (22), `information` (22), `wearable` (15), `monitoring` (14), `channel` (14), `power` (13), `publication` (11), `table` (11), `contents` (11), `society` (11), `stimulation` (11), `recording` (11)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - A VPG-Based Adaptive Windowing PPG Sensor IC for Low-Power Wearable Monitoring
  - Guest Editorial—Selected Papers From the 2026 IEEE International Solid-State Circuits Conference
  - An Edge On-Chip-Learning Convolutional Spiking Neural Network Processor Based on Error Backpropagation via Spatiotemporal Nodes of Spike Events
  - AutoFIR: Automated Framework for Resource-Efficient EEG FIR Filtering on FPGAs
  - IEEE Transactions on Biomedical Circuits and Systems Publication Information
  - An Ultrasound-Powering Transmitter IC With Standing-Wave Peak Tracking for Real-Time Power Regulation of Brain Implants
  - Table of Contents
  - Ingestible Sensing Capsule With Magnetic-Based Localization Using a Wearable Belt
  - A 128-Channel Level-Crossing-Based Neural Digitization and Spike Sorting SoC With Compact Spatiotemporal Feature Extraction
  - Digital-Based Potentiostat and Mesoporous Microelectrode Co-Design for Non-Enzymatic Glucose Detection at 0.3 V-$V_{\mathrm{DD}}$ and 1.65 nW-Power
  - A High-Pixel-Density, Wide-DR Subretinal Prosthesis SoC With Power-Aware Light Adaptation and Charge-Recycling Local Dynamic Supply
  - IEEE Circuits and Systems Society Information

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TBioCAS

1. **Formalization Fit**: Median equations = **9.0**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **6.7%**, Complexity analysis = **50.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **13.0 figures** and **3.0 tables**, Ablation = **3.3%**, Open-source code = **16.7%**. Have you prepared the make-or-break evidence required by TBioCAS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TBioCAS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
