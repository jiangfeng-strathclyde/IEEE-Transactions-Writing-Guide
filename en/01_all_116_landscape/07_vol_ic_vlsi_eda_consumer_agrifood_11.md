# Volume 07: Integrated Circuits, Electronic Systems, VLSI, EDA, and Consumer/AgriFood Electronics (11 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered Entries**: `#7` TCE, `#52` TCAS-I, `#57` TCAS-II, `#60` TBioCAS, `#77` TVLSI, `#78` TCPMT, `#79` TCAD, `#96` TAFE (New Journal), `#101` TCASAI (New Journal), `#106` TSIPI (New Journal), `#112` JTCAD (Historical Archive) (**11 journals** in total).

---

## I. Horizontal Genetic Comparison Matrix of the 11 Journals in This Volume

| ID | Journal Abbr. | Society / Status | Core Positioning | Standalone Related Work | Silicon / Hardware Measurement Requirement | Make-or-Break Currency (Top Reviewer Priority) | Typical Length & Format |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#7** | **TCE** | CTSoc / Active | Consumer electronics terminals & smart home/automotive ecosystems | Common | Medium-High (Terminal prototype) | Low-cost, real-time deployable systems for real consumer products (appliances/phones/wearables/AR/in-vehicle infotainment) | 9–12 pages; emphasizes terminal demos & cost |
| **#52** | **TCAS-I** | CASS / Active | Flagship for in-depth original full-length papers in circuits and systems | Rare (~25%) | **High (Tape-out / Post-layout / PCB)** | Original full-length analog/RF/mixed-signal/nonlinear/digital circuit papers + complete circuit mechanisms & FoM | 10–14 pages; emphasizes schematics & FoM tables |
| **#57** | **TCAS-II** | CASS / Active | Flagship for ultra-concise 5-page express briefs in circuits and systems | Very rare | High (Tape-out / Post-layout) | **Strict 5-page hard limit**: single-point ingenious circuit/algorithm breakthrough, straight to core equations & comparison table | **Strictly ≤5 pages**; ultra-fast review |
| **#60** | **TBioCAS** | CASS/EMBS / Active | Biomedical circuits and implantable/wearable chips | Rare (~30%) | **Very High (Strong preference for tape-out)** | Ultra-low-power neural recording/electrical stimulation/biomedical sensing front-end chips + **tape-out and in-vitro/in-vivo measurements** | 10–13 pages; emphasizes die photos & noise |
| **#77** | **TVLSI** | CASS/CS/SSCS | Very-large-scale digital integrated circuits & chip architectures | Rare (~35%) | High (Synthesis / Tape-out / FPGA) | Digital chips/SRAM/compute-in-memory/hardware security/AI accelerators + **complete PPA quantitative tables** | 10–14 pages; emphasizes area/power/frequency |
| **#78** | **TCPMT** | EPS / Active | Advanced packaging, thermal management & microelectronic manufacturing | Rare (~30%) | High (Thermomechanical / Interconnect measurements) | 2.5D/3D/Chiplet advanced packaging, bonding interconnect reliability, liquid cooling thermal management & process measurements | 9–12 pages; emphasizes thermal resistance/warpage/fatigue |
| **#79** | **TCAD** | CEDA/CASS / Active | World's #1 top journal in Electronic Design Automation (EDA) | Common (~60%) | Medium (Industrial benchmark circuits) | Logic synthesis, placement & routing, timing/formal verification, HLS, AI4EDA + **industrial benchmark netlists** | 12–14 pages; emphasizes runtime & wirelength |
| **#96** | **TAFE** | CASS/Sensors et al. / New Journal | New flagship for full-chain agricultural & food electronics hardware | Rare | High (Field / Food measurements) | Precision agriculture sensing, low-power farmland IoT circuits, non-destructive food quality inspection hardware & field testing | 9–13 pages; emphasizes field environment & cost |
| **#101** | **TCASAI** | CASS/CEDA/SSCS / New Journal | New flagship for AI-dedicated circuits and systems | Common | **High (Tape-out / Post-layout / FPGA)** | AI chips/compute-in-memory/neuromorphic/low-bit circuit-algorithm co-design + **TOPS/W vs. accuracy trade-offs** | 10–14 pages; emphasizes HW-SW co-design metrics |
| **#106** | **TSIPI** | EPS/EMC et al. / New Journal | Signal integrity, power integrity & high-speed interconnects | Rare | High (Measured eye diagrams / S-parameters) | 112G/224G SerDes channels, PDN impedance, Chiplet/PCB crosstalk & measured eye diagrams/VNA | 9–13 pages; emphasizes eye diagrams/insertion loss/PDN |
| **#112** | **JTCAD** | IEEE / **Historical Archive** | Early all-electronic experimental journal on semiconductor TCAD | — | — | **Archived historical journal; closed to submissions**; modern alternatives are `#79` TCAD or `#86` TED | Historical literature reference only |

---

## II. Precision Routing Decision Tree for Sibling Journals in This Volume

```
Does your core contribution fall in ICs, EDA, packaging, or consumer/agrifood electronic systems?
 ├─ Complete, in-depth full-length paper on analog/RF/ADC/PLL/power management/nonlinear circuits (10–14 pages) ──→ #52 TCAS-I
 ├─ Single-point ingenious circuit/system innovation, seeking ultra-fast review in a crisp 5 pages ────────────────→ #57 TCAS-II
 ├─ Dedicated to AI accelerator circuits, compute-in-memory (CIM), spiking neuromorphic chips & algo-circuit co-design → #101 TCASAI
 ├─ Dedicated to implantable/wearable neural recording, biosensing front-ends, wireless power & biomedical ASICs ──→ #60 TBioCAS
 ├─ Large-scale digital VLSI architectures, SRAM/memory circuits, low-power logic & synthesis/tape-out PPA ────────→ #77 TVLSI
 ├─ EDA software algorithms (synthesis, placement & routing, static timing, formal verification, HLS, AI for EDA) ───→ #79 TCAD
 ├─ 2.5D/3D/Chiplet packaging processes, solder joint thermomechanical reliability, advanced cooling & manufacturing → #78 TCPMT
 ├─ High-speed interconnect channels (SerDes), eye-diagram equalization, PDN & package/board-level SI/PI ────────────→ #106 TSIPI
 ├─ Low-cost electronic systems for mass consumer products (smart home/phones/TVs/wearables/cockpit) ───────────────→ #7 TCE
 └─ Dedicated sensors, low-power circuits & inspection hardware for precision ag, livestock, greenhouses & food safety → #96 TAFE
```

---

## III. In-Depth Panoramic Profiles of All 11 Journals in Volume 07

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
