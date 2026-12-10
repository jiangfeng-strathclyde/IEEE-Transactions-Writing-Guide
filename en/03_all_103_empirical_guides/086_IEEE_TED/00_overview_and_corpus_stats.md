# IEEE Transactions on Electron Devices (TED): Journal Profile & 80-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TED (**3,564 total**, auditing the latest **400** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **80** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 39, 'oa_arxiv': 41}`; years: `{'2022': 6, '2023': 16, '2024': 37, '2025': 14, '2026': 7}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#7` IEEE Transactions on Consumer Electronics (TCE)
- **Positioning & Sponsoring Society**: Core flagship of the IEEE Consumer Technology Society (CTSoc), active, recently focused on smart home, edge consumer AI, automotive cockpits, health wearables, and metaverse consumer hardware.
- **Reviewer Taste in One Sentence**: **"Can this actually be built into a mass-produced electronic product that ordinary consumers can afford?"** Reviewers prioritize solving real consumer electronics pain points under stringent **BOM cost, battery life, lightweight on-device compute, privacy compliance, and intuitive user experience** constraints.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **On-Device Intelligent Consumer Terminals & Ultra-Lightweight AI**: Edge model compression, real-time image/audio quality enhancement, and low-power wake-up for smart TVs/speakers/smartphones/XR glasses.
  2. **Smart Home IoT, Consumer-Grade Health & In-Vehicle Interaction**: Seamless multi-device authentication, unobtrusive home eldercare health monitoring, and multimodal voice/gesture cockpit interaction systems.
  3. **Low-Power Consumer Hardware & Privacy Protection**: Consumer-grade edge federated learning, side-channel-resistant payment/authentication hardware, and energy-efficient power/display drivers.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–12 pages; hard currency consists of **clearly bounded consumer product application scenarios + real embedded/consumer hardware deployment measurements (e.g., measured latency, memory footprint, and milliwatt power on Raspberry Pi, Jetson Nano, mobile SoCs, or commercial MCUs) + comparison tables against existing commercial or academic solutions**.
- **High-Frequency Rejection Red Lines**: (1) Slapping a "Consumer Electronics" label onto a generic cloud deep learning paper requiring billion-parameter models and multiple A100 GPUs (high-frequency Desk Reject!); (2) Disconnection from concrete consumer electronics terminals and cost constraints.
- **Sibling Routing**: For mobile system/network sensing, route to **TMC**; for underlying chip circuit design, route to **TCAS-I / TVLSI**; for industrial production lines, route to **TII**.

---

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

### `#57` IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II)
- **Positioning & Sponsoring Society**: IEEE CASS's renowned **high-speed short-brief flagship**, active, famous across the circuits community for its **strict 5-page limit, ultra-high information density, and rapid review cycle**.
- **Reviewer Taste in One Sentence**: **"A surgical, single-point ingenious circuit or system innovation!"** Zero fluff—half a page of Introduction hits the pain point directly, 2 pages nail the equations of a clever new circuit topology/compensation technique/hardware architecture, and 2 pages deliver solid simulation or tape-out measurements plus an FoM comparison table.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ingenious Improvements to Key Analog/Power/RF Sub-Blocks**: Ultra-low temperature-drift compensation for bandgap references, LDO transient response enhancement, charge pump efficiency boosting, and high-precision comparator offset cancellation.
  2. **Compact Hardware Acceleration for Digital/Signal/Control Algorithms**: Low-area hardware tricks for FIR/FFT/cryptography/coding and concise event-triggered nonlinear circuit control.
- **Typical Writing Skeleton & Hard Evidence Currency**: **Strictly ≤5 pages** (over-length manuscripts are almost immediately returned); no standalone Related Work; hard currency consists of **crystal-clear circuit schematics + core performance derivation equations + process-corner/Monte Carlo verification (or tape-out measurements) + a compact, prominent State-of-the-Art comparison table**.
- **High-Frequency Rejection Red Lines**: (1) Trying to cram a sprawling 12-page system into 5 pages, causing skipped derivations and irreproducible details; (2) Incremental novelty where metrics even lag behind existing baselines; (3) Violating the 5-page hard ceiling.
- **Sibling Routing**: When full-length derivations and large-system validation are needed, route to **TCAS-I**; for large digital chip architectures, route to **TVLSI**.

---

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

### `#77` IEEE Transactions on Very Large Scale Integration (VLSI) Systems (TVLSI)
- **Positioning & Sponsoring Society**: Joint flagship of three societies—IEEE CASS, CS, and SSCS—active, serving as the core stronghold for **large-scale digital integrated circuits, SoC architectures, memory circuits, and hardware security chips**.
- **Reviewer Taste in One Sentence**: Everything revolves around silicon's three iron laws—**PPA (Performance, Power, Area)**! Whether you build AI/crypto/vision accelerators, near-threshold SRAM, compute-in-memory macros, or hardware Trojan defenses, reviewers will scrutinize your **real post-synthesis and post-Place-and-Route (PnR) PPA and energy efficiency (TOPS/W)**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Domain-Specific Digital VLSI Architectures & Compute-in-Memory**: Sparse/quantized LLM and edge vision accelerators, SRAM/ReRAM/MRAM compute-in-memory macros, Networks-on-Chip (NoC), and Chiplet interconnect interfaces.
  2. **Ultra-Low-Power Digital Circuits & Memory Reliability**: Near-threshold/sub-threshold variation-tolerant circuits, high-density low-leakage SRAM bitcells, soft-error-resilient flip-flops, and approximate arithmetic circuits.
  3. **Silicon-Level Hardware Security & Testing**: Lightweight PUFs/TRNGs, power-side-channel-resistant cryptographic cores (Masked AES/PQC), logic locking, and hardware Trojan detection circuits.
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–14 pages (plus short Briefs); hard currency consists of **detailed microarchitecture/dataflow diagrams + post-synthesis and PnR post-layout PPA data using industrial standard-cell libraries (e.g., 28nm/22nm/7nm CMOS via Synopsys DC/ICC2 or Cadence Genus/Innovus)—tape-out silicon measurements confer a decisive advantage**—strictly accompanied by **Technology Scaling Normalization** when comparing across nodes.
- **High-Frequency Rejection Red Lines**: (1) Directly comparing power and area across different technology nodes (e.g., pitching your 7nm design against someone else's 65nm design) without technology-node normalization; (2) Stopping at Python/C++ behavioral estimation with no real RTL synthesis or circuit-level simulation.
- **Sibling Routing**: For pure EDA tool software algorithms, route to **TCAD**; for general-purpose computer microarchitecture, route to **TC**; for dedicated AI circuit co-design, route to **TCASAI**; for analog/RF circuits, route to **TCAS-I**.

---

### `#78` IEEE Transactions on Components, Packaging and Manufacturing Technology (TCPMT)
- **Positioning & Sponsoring Society**: The undisputed #1 flagship of the IEEE Electronics Packaging Society (EPS), active; with the slowdown of Moore's Law and the explosion of Chiplet/2.5D/3D advanced packaging, TCPMT's prominence has risen to unprecedented heights.
- **Reviewer Taste in One Sentence**: **"In the post-Moore era, how do we stack chips, connect them, cool them, and keep them from cracking!"** Reviewers prize **deep physical modeling of multiphysics coupling (thermal–mechanical stress/warpage–high-frequency electromagnetics–electromigration) backed by real packaging fabrication and reliability testing**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **2.5D/3D Heterogeneous Integration & Chiplet Advanced Packaging**: Silicon interposers, Through-Silicon Vias (TSVs), Hybrid Bonding, warpage control in Fan-Out Wafer-Level Packaging (FOWLP), and micro-bump electromigration reliability.
  2. **Advanced Thermal Management for High-Power AI Chips & Power Modules**: On-chip embedded microchannel liquid cooling, double-sided sintered cooling, low-thermal-resistance phase-change and Thermal Interface Materials (TIMs), and steady-state/transient thermal resistance modeling.
  3. **Packaging Materials, Solder Joint Fatigue & Microelectronic Manufacturing**: Thermal-cycling fatigue life models for lead-free solder and nano-silver sintering, and high-frequency Glass Core Substrate interconnect processes.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–12 pages; hard currency consists of **high-fidelity multiphysics FEM simulations (ANSYS/COMSOL thermal-mechanical-electrical coupling) + fabrication and characterization of real packaged test vehicles (SEM cross-sections, IR thermography temperature maps, Weibull statistics from thermal cycling/drop reliability tests, and VNA interconnect measurements)**.
- **High-Frequency Rejection Red Lines**: (1) Simple geometric heat-transfer or mechanical FEM simulations lacking both analytical physical insight and calibration against real fabricated samples or authoritative experimental data; (2) Process parameters disconnected from modern industrial packaging flows.
- **Sibling Routing**: For high-speed channel eye diagrams and PDN (SI/PI), route to **TSIPI**; for front-end fab manufacturing process control, route to **TSM**; for chip-level device reliability, route to **TDMR**.

---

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

### `#96` IEEE Transactions on AgriFood Electronics (TAFE) [Recent New Journal]
- **Positioning & Sponsoring Society**: Newly launched flagship dedicated to **electronics hardware across the entire agriculture and food value chain**, jointly founded by IEEE CASS, Sensors Council, RAS, and other societies, active, directly serving smart agriculture, food safety, and sustainable development.
- **Reviewer Taste in One Sentence**: Zero tolerance for pure-software fluff like "running a standard CNN on PlantVillage leaf images"! The soul of TAFE is **`Electronics` (circuits, low-power sensors, edge hardware, wirelessly powered nodes, spectroscopic/impedance/ultrasonic non-destructive testing instruments, and agricultural robotics electronic systems)**—and it must survive the real-world gauntlet of **high field humidity, temperature swings, soil/mud, and ultra-low-cost deployment**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Precision Agriculture Ultra-Low-Power Sensing & Battery-Free IoT**: In-situ electrochemical sensing front-ends for soil moisture/nutrients, flexible wearable leaf patches for plant electrophysiology, and solar/soil-microbial-fuel-cell energy-harvesting circuits.
  2. **Rapid Non-Destructive Quality Inspection Electronics for Agricultural & Food Products**: Portable NIR/THz/dielectric-spectroscopy/e-nose integrated hardware circuits, smart cold-chain freshness RFID tags, and real-time edge sorting hardware.
  3. **Smart Greenhouse, Livestock & Field Robotics Sensing Electronics**: Harsh-weather-resilient multi-sensor fusion hardware for agricultural machinery and wearable livestock health-monitoring collar electronics.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–13 pages; hard currency consists of **complete electronic circuit/sensor/embedded hardware system design + quantitative power/cost/accuracy/interference-immunity metrics + real field trials on farmland, greenhouses, or actual food samples**.
- **High-Frequency Rejection Red Lines**: (1) Pure computer-vision deep learning classifying public plant/fruit photos with zero circuit, sensor, or hardware system contribution (direct Desk Reject!); (2) Ideal laboratory simulations lacking real agricultural products, soil, or field measurements.
- **Sibling Routing**: For general precision metrology instrumentation, route to **TIM**; for pure field agriculture/forestry robot navigation and control, route to **T-FR**; for general consumer devices, route to **TCE**.

---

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

### `#106` IEEE Transactions on Signal and Power Integrity (TSIPI) [Recent New Journal]
- **Positioning & Sponsoring Society**: Dedicated new flagship for **high-speed Signal Integrity (SI) and Power Integrity (PI)**, co-founded by IEEE EPS, EMC-S, and MTT-S, active (rapidly becoming essential alongside surging demand for 112G/224G PAM4 interconnects in AI clusters and kilowatt-class GPU power delivery).
- **Reviewer Taste in One Sentence**: Anchored on **"ensuring ultra-high-speed digital bitstreams and massive power currents traverse packages, interposers, PCBs, and connectors without distortion, crosstalk, or voltage droop!"** Reviewers value high-accuracy EM/circuit modeling, fast channel simulation algorithms, and **validation against real VNA S-parameters and oscilloscope eye diagrams**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultra-High-Speed Interconnect Channel Modeling & Equalization (SI)**: Modeling of insertion loss, return loss, crosstalk, and fiber-weave effects for 112/224 Gbps PAM4 SerDes and high-density short-reach UCIe Chiplet interconnects, plus ML-assisted fast statistical eye-diagram analysis.
  2. **High-Current Low-Voltage Power Delivery Networks (PI)**: Vertical Power Delivery (VPD) for AI chips, chip–package–board co-optimized PDN impedance, Simultaneous Switching Noise (SSN), and intelligent decoupling-capacitor placement optimization.
  3. **Electromagnetic Compatibility (EMC) & Multiphysics High-Speed Interconnects**: High-speed package radiation suppression, electro-thermal coupled signal degradation, and efficient full-wave EM reduced-order modeling.
- **Typical Writing Skeleton & Hard Evidence Currency**: 9–13 pages; hard currency consists of **full-wave EM simulation (HFSS/CST) verification + measured data on real test boards/package substrates (S-parameter magnitude/phase curves, Time-Domain Reflectometry TDR, measured eye opening/BER, or PDN impedance curves)**.
- **High-Frequency Rejection Red Lines**: (1) Low-speed circuit analysis only or generic EM antenna design (lacking high-speed digital SI/PI pain points); (2) Absence of full-wave EM benchmarks or measured board-level validation.
- **Sibling Routing**: For thermomechanical packaging processes, route to **TCPMT**; for RF/microwave power amplifiers and filters, route to **TMTT**; for on-chip circuits, route to **TCAS-I**.

---

### `#112` Journal of Technology Computer Aided Design (JTCAD) [Historical Archive]
- **Positioning & Status Verification**: An early all-electronic online journal piloted in the late 1990s by IEEE Electron Devices Society / CEDA for semiconductor process and device simulation (Technology CAD); **no longer independently operating / archived in historical records, and closed to modern submissions**.
- **Modern Replacement Routing**: For semiconductor process and device-physics TCAD modeling/simulation, submit to **`#86` IEEE TED (Electron Devices)** or **`#90` IEEE TSM (Semiconductor Manufacturing)**; for IC design and EDA algorithms, submit to **`#79` IEEE TCAD**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 80-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=400`) | Legal OA Full-Text Corpus (`n=80`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 12.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **9.8%** | 15.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **31.0 refs** | 28.5 refs | Target the unbiased population median (`31.0` references) |
| **Recent CC-OA Share** | 4.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`sub` (83), `gan` (31), `mosfets` (28), `transistors` (26), `gate` (26), `modeling` (24), `devices` (23), `reliability` (18), `electron` (17), `degradation` (17), `hemts` (16), `effect` (16), `investigation` (16), `power` (15), `voltage` (15)

---

## 3. Full-Text Quantitative Benchmarks (`n = 80`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **8.0 pages** | 7.0–9.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **5332.0 words** | 4400.8–6104.2 | Keep high information density |
| **Title Words / Colon %** | **12.0w / 15.0%** | 10.0–15.0 | Align with unbiased baseline (13.0w, 9.8%) |
| **Abstract Words / Sentences** | **149.0w / 6.0s** | 109.0–191.0 | Code URL in abstract: **1.4%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **3.1%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **47.7%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **760.0 words** | 570.0–968.0 | Longer when Related Work is merged |
| **Numbered Equations** | **6.5 eqs** | 3.0–11.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **0.0% / 2.5%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **9.0 figs / 1.0 tabs** | Figs 6.0–11.0 · Tabs 1.0–2.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **0.0% / 1.2%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **198.5 words** | 138.5–291.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **28.5 / 27.4% / 42.4%** | 23.0–37.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
