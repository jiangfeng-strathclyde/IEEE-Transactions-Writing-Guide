# Volume 05: Control Theory, Robotics, Automation, Intelligent Transportation, and Cyber-Physical Systems (14 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered Entries**: `#2` TIV, `#9` TCYB, `#10` T-RO, `#20` TITS, `#27` TMECH, `#31` TAC, `#38` T-ASE, `#55` TCNS, `#71` TCST, `#74` TMRB, `#82` ToH, `#113` T-FR (New Journal), `#114` TICPS (New Journal), `#116` TSMC: Systems (**14 journals** total).

---

## 1. Cross-Journal DNA Comparison Table for the 14 Journals in This Volume

| # | Abbr. | Society / Status | Core Positioning | Standalone Related Work | Theoretical / Math Depth | Make-or-Break Currency (What Matters Most) | Typical Length & Genre |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#2** | **TIV** | ITSS / Active | Dedicated flagship for intelligent vehicles & autonomous driving | Common | Medium-High | Perception–prediction–planning–control closed loop + extreme safety boundaries in real-vehicle/high-fidelity sim | 11–14 pp., heavy on closed-loop scenario testing |
| **#9** | **TCYB** | SMCS / Active | Flagship for cybernetics, intelligent control & swarm coordination | Common (~55%) | Very High (theorem-dense) | Rigorous theoretical closed loop for neural/fuzzy adaptive control, multi-agent coordination & learning control | 12–14 pp., heavy on theorems & sim comparisons |
| **#10** | **T-RO** | RAS / Active | Undisputed #1 global crown journal in robotics | Common (~65%) | High (geometry/dynamics) | Deep robotics principles (SLAM/manipulation/motion planning/control) + **hardcore physical robot experiments** | 14–18 pp., must attach real-robot videos/comparisons |
| **#20** | **TITS** | ITSS / Active | #1 comprehensive flagship for intelligent transportation systems | Common (~70%) | Medium-High | Macro/micro traffic flow, signal control, network dispatch, AVs & multimodal traffic empirics | 12–15 pp., heavy on real road networks/trajectories |
| **#27** | **TMECH** | IES/RAS/ASME | Crown journal for mechatronics (mechanical–electrical–control–sensing) | Less Common (~40%) | Medium-High (mechatronic modeling) | **Deep mechanism/actuator/sensor/control integration + mandatory physical mechatronic hardware prototype tests** | 10–12 pp., pure-simulation fluff strictly barred |
| **#31** | **TAC** | CSS / Active | Absolute sanctum for pure mathematical automatic control theory | Rare (<15%) | Highest (~95% theorems) | **Rigorous mathematical control theorems** (Lyapunov/robust/stochastic/optimal/nonlinear) & complete proofs | 12–16 pp. (incl. short Tech Notes) |
| **#38** | **T-ASE** | RAS / Active | #1 flagship for automation science and engineering | Common (~65%) | Medium-High | **Quantifiable efficiency/throughput/quality/robustness gains** (manufacturing/logistics/assembly/agri-automation) | 12–14 pp., heavy on industrial/automation measurements |
| **#55** | **TCNS** | CSS / Active | Theoretical flagship for networked control systems | Rare (<20%) | Very High (theorem-dense) | **Strict theorems for control/games/estimation/distributed optimization over multi-node network topologies** | 11–14 pp., heavy on graph theory + control theory |
| **#71** | **TCST** | CSS / Active | Flagship for control systems engineering technology & hardware validation | Less Common (~30%) | High (theory + engineering) | Advanced control laws (MPC/adaptive/safety control) + **hardcore physical testbeds/industrial equipment tests** | 10–14 pp., strict audit of engineering realizability |
| **#74** | **TMRB** | RAS/EMBS et al. | Flagship for medical/surgical robotics & bionic devices | Common | Medium-High | Surgical/interventional/rehab/bionic robot design & control + **phantom/ex-vivo/animal validation** | 10–13 pp., heavy on medical safety & precision |
| **#82** | **ToH** | CS/RAS/CES | Haptic hardware, force feedback & tactile psychophysics | Common | Medium (mechanics + human factors) | Haptic rendering/actuators/cutaneous tactile sensing + **human psychophysical subject experiments** | 10–14 pp., heavy on human perception thresholds |
| **#113** | **T-FR** | RAS / New Journal | Robotics in field & extreme unstructured environments | Common | Medium (strong systems engineering) | **Mandatory long-duration real-world field validation** (mines/forests/oceans/polar/space/disaster sites) | 14–22 pp., heavy on long-range field datasets |
| **#114** | **TICPS** | IES / New Journal | Dedicated new flagship for industrial cyber-physical systems | Common | Medium-High | Industrial digital twins, cyber-physical closed-loop control, ICPS security/resilience & industrial testbeds | 11–14 pp., heavy on cyber-physical closed loops |
| **#116** | **TSMC:S** | SMCS / Active | Systems engineering, complex systems & multi-agent coordination | Common (~55%) | High | Large-scale systems theory, discrete-event systems (Petri nets), multi-agent coordination & complex industrial systems | 11–14 pp., heavy on system-level modeling & theorems |

---

## 2. Precision Journal-Routing Decision Tree for Close Sibling Venues

```
Does your core contribution fall under Control, Robotics, Intelligent Transportation, or Complex Systems?
 ├─ Pure mathematical control theorem breakthroughs (stability, controllability/observability, stochastic/optimal/robust proofs) ─→ #31 TAC
 ├─ Multi-agent control, network games & distributed estimation theory tightly bound to "network topology" ──────────────────────────→ #55 TCNS
 ├─ Control algorithms deployed on real physical plants (MPC/safety control + real testbed/UAV/motor validation) ──────────────────→ #71 TCST
 ├─ Intelligent control (neural/fuzzy/RL adaptive control) & cybernetic coordination theory ────────────────────────────────────────→ #9 TCYB
 ├─ Complex large-scale systems, discrete-event systems (Petri nets), systems engineering & general multi-agent coordination ──────→ #116 TSMC:S
 ├─ General robotics theory & systems pinnacle (SLAM/manipulation/legged/planning + hardcore lab real-robot benchmarks) ───────────→ #10 T-RO
 ├─ Long-duration real-world field deployment in extreme unstructured environments (mines/deep sea/forests/space) ─────────────────→ #113 T-FR
 ├─ Surgical/interventional/minimally invasive/bio-inspired medical robots (with phantom/ex-vivo/clinical safety validation) ──────→ #74 TMRB
 ├─ Mechatronic hardware prototypes deeply integrating mechanical structure, precision actuators, sensors & control ───────────────→ #27 TMECH
 ├─ Automation science for efficiency/scheduling/yield in factory manufacturing, warehousing/logistics & precision assembly ────────→ #38 T-ASE
 ├─ Industrial digital twins, ICS security/resilience & industrial cyber-physical closed-loop systems ─────────────────────────────→ #114 TICPS
 ├─ Single-vehicle autonomous driving & V2X cooperation (perception–prediction–planning–control closed-loop safety validation) ─────→ #2 TIV
 ├─ Macro road-network traffic flow, signal control, mobility dispatch, multimodal transit & macro transportation systems ──────────→ #20 TITS
 └─ Force-feedback/surface-haptic actuators, haptic rendering & human tactile psychophysical experiments ───────────────────────────→ #82 ToH
```

---

## 3. In-Depth Panoramic Profiles of All 14 Journals in Volume 05

### `#2` IEEE Transactions on Intelligent Vehicles (TIV)
- **Positioning & Sponsoring Society**: Dedicated journal for intelligent vehicles and autonomous driving sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active and tightly aligned with the core L3–L5 autonomous driving technology stack.
- **Reviewer Taste in One Sentence**: Anchored on **"ego-vehicle intelligence and driving safety closed loops"**—whether the work tackles multimodal perception (BEV/Occupancy), interaction intent prediction, end-to-end autonomous driving, or extreme-condition chassis control and V2X cooperation, reviewers always ask: **"Under real long-tail hazardous scenarios (Corner Cases) and real-time compute constraints, how does the closed-loop safety performance hold up?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **End-to-End Autonomous Driving & Closed-Loop Planning/Control**: Overcoming compounding errors in open-loop imitation learning by combining world models, safety guardrails (CBF/MPC), and foundation-model reasoning to solve long-tail interactive games.
  2. **On-Board Multi-Sensor Robust Perception & Localization**: LiDAR–radar–camera fusion under extreme rain/fog/snow or sensor failure, 4D occupancy grid prediction, and HD mapping.
  3. **Human–Machine Co-Driving, Platooning & High-Dynamic Chassis Control**: Stability control on low-friction/extreme-adhesion roads, cooperative lane changing in mixed traffic flow, and smooth authority takeover.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency consists of **closed-loop simulation evaluation (CARLA / nuPlan / Waymax—reporting only open-loop L2 errors is strictly unacceptable!) + authoritative public autonomous driving datasets (nuScenes / Waymo / Argoverse) + collision rate / comfort / real-time millisecond inference latency**, with **Real-Vehicle Experiments** providing a massive boost.
- **High-Frequency Rejection Red Lines**: (1) Planning/control papers that only fit open-loop trajectories or run toy 2D point-mass simulations while ignoring vehicle dynamics constraints and interactive closed loops; (2) Generic image object detectors mechanically swapped onto KITTI without autonomous-driving-specific design.
- **Sibling Routing**: Macro road-network traffic flow and traffic signal dispatch → **TITS**; V2X wireless physical-layer communications → **TVT**; EV powertrain/battery/motor hardware → **TTE**.

---

### `#9` IEEE Transactions on Cybernetics (TCYB)
- **Positioning & Sponsoring Society**: One of the twin core flagships of the IEEE Systems, Man, and Cybernetics Society (SMCS) (formerly IEEE TSMC-Part B); active and renowned for high impact and the **deep fusion of "cybernetics/control theory + intelligent learning"**.
- **Reviewer Taste in One Sentence**: The premier **"crown venue intersecting control theory and computational intelligence"**—reviewers most reward papers that deeply integrate neural networks, fuzzy logic, reinforcement learning, or swarm evolution into a rigorous theoretical closed loop with dynamical-system stability, multi-agent consensus, and nonlinear control.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Intelligent Adaptive Control & Safe Reinforcement Learning Control**: Neural/fuzzy-approximator-based prescribed-performance control for nonlinear systems, event-triggered control, model-free optimal control (ADP), and Lyapunov stability proofs.
  2. **Multi-Agent Coordination & Attack-Resilient Consensus**: Formation control, containment control, and distributed game Nash-equilibrium convergence under switching topologies, communication constraints, and deception/DoS attacks.
  3. **Cybernetics-Inspired High-Dimensional Representation & Computational Intelligence**: Clustering/multi-view learning with theoretical analysis, evolutionary multi-objective optimization, and brain-inspired intelligent decision-making.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; control tracks demand high mathematical rigor (dense `Assumption / Lemma / Theorem / Proof`, airtight Lyapunov function constructions + numerical and manipulator/UAV simulation verification); ML/optimization tracks require solid theoretical bounds + multi-benchmark statistical comparisons and ablations.
- **High-Frequency Rejection Red Lines**: (1) Control papers that merely swap a minor function inside a stock Lyapunov framework ("template formula shuffling") without resolving a genuine control bottleneck (e.g., conservatism, singularity, actuator saturation); (2) Pure deep learning chasing leaderboard numbers with zero cybernetic or theoretical depth.
- **Sibling Routing**: Pure hardcore mathematical control theory → **TAC**; systems engineering and large-scale systems → **TSMC: Systems**; pure deep learning architectures → **TNNLS**.

---

### `#10` IEEE Transactions on Robotics (T-RO)
- **Positioning & Sponsoring Society**: The undisputed **#1 global crown journal in robotics** sponsored by the IEEE Robotics and Automation Society (RAS); active, with unmatched rigor in review standards and paper substance across the robotics community.
- **Reviewer Taste in One Sentence**: **"Deep robotics principles (mathematics/geometry/physics/control/planning) + airtight Real-Robot Hardware Experiments!"** At T-RO, pure-simulation papers have near-zero acceptance (save for milestone pure mathematical kinematics or planning theory).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dexterous Manipulation, Embodied Intelligence & Contact Dynamics**: Visuo-tactile dexterous hand manipulation in unstructured environments, compliant force control, deformable-object manipulation, and long-horizon mobile manipulation.
  2. **High-Dynamic Locomotion/Flight & Bio-Inspired/Soft Robots**: Robust whole-body control (WBC / RL+MPC) for quadrupeds/humanoids on complex terrain, agile high-speed drone flight through clutter, continuum mechanics modeling and closed-loop control of soft robots.
  3. **Robust SLAM, Motion Planning & Multi-Robot Coordination**: Tightly coupled factor-graph/neural SLAM in perceptually degraded environments, real-time collision-free optimal planning in high-dimensional configuration spaces, and distributed multi-robot exploration.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–18 page long-form benchmark; must include a **high-quality complete real-robot Supplementary Video**; experimental hard currency is **multi-scenario, multi-trial success-rate statistics on physical robots + real-robot comparisons against top contemporary SOTA baselines + ablations and honest failure-case analyses**, with open-source code and hardware BOMs strongly favored.
- **High-Frequency Rejection Red Lines**: (1) **Only MuJoCo/Isaac Gym/Gazebo simulation with no physical robot hardware validation** (95% direct rejection); (2) Real-robot experiments that show a cherry-picked 1-shot demo video lacking repeatability statistics and strong real-robot baselines; (3) Missing foundational mechanics/geometry/algorithmic novelty—just system integration.
- **Sibling Routing**: Long-duration deployment in mines/forests/polar/deep-sea extreme field environments → **T-FR**; precision mechatronic structures and actuator hardware innovation → **TMECH**; factory production-line automation scheduling → **T-ASE**.

---

### `#20` IEEE Transactions on Intelligent Transportation Systems (TITS)
- **Positioning & Sponsoring Society**: The oldest and broadest **overall flagship for intelligent transportation systems** sponsored by the IEEE Intelligent Transportation Systems Society (ITSS); active (note: listed as "System" in some raw tables, officially "Systems").
- **Reviewer Taste in One Sentence**: Operates at a higher system altitude than a single vehicle, spanning the **full "Human–Vehicle–Road–Cloud–Network–City" intelligent transportation ecosystem**—from macro urban road-network spatiotemporal forecasting, regional signal timing, and ride-hailing/freight multimodal dispatch to rail/aviation/maritime ITS and connected automated traffic interaction.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **City-Scale Spatiotemporal Traffic Forecasting & Causal Anomaly Diagnosis**: Accurate network speed/flow/OD-demand prediction under missing sensors, holidays/incident disruptions, and cross-city zero-shot transfer.
  2. **Large-Scale Mixed Traffic Control & Dispatch Optimization**: Multi-intersection RL signal timing, smoothing control of mixed CAV + human-driven traffic flows, urban air mobility (UAM), and intermodal dispatch.
  3. **All-Weather Traffic Vision & Infrastructure Perception**: Roadside holographic perception, automatic traffic incident detection, V2X digital twins, and traffic safety risk early warning.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–15 pages; standalone `Related Work` is standard; hard currency consists of **real large-scale urban traffic datasets (e.g., METR-LA, PEMS, NYC Taxi, NGSIM, HighD, or real road-network micro-simulation in SUMO/VISSIM) + multi-dimensional traffic engineering metrics (average delay, queue length, throughput, emissions/energy) + significance ablations and scalability analysis**.
- **High-Frequency Rejection Red Lines**: (1) Running a generic spatiotemporal GNN for a 0.3% nudge on stale PEMS04/08 without any traffic-physics insight (e.g., fundamental diagram, shockwave propagation, network causality); (2) Validating traffic control strategies only on a single intersection or 2 virtual lanes.
- **Sibling Routing**: Single-vehicle autonomous driving perception/planning/control details → **TIV**; vehicular wireless communications → **TVT**; generic spatiotemporal data mining → **TKDE**.

---

### `#27` IEEE/ASME Transactions on Mechatronics (TMECH)
- **Positioning & Sponsoring Society**: The **#1 global crown journal in mechatronics**, co-sponsored by IEEE IES, IEEE RAS, and ASME; active, emphasizing the four-way synergy of mechanics, electronics, sensing, and control.
- **Reviewer Taste in One Sentence**: **"Never accepts pure-software algorithm papers, and never accepts pure mechanical CAD drawing papers!"** TMECH's soul lies in the **deep co-design of Mechanism/Actuator – Power/Electronics – Sensor – Control, backed by real precision hardware prototype testing**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Precision Micro/Nano-Positioning & Novel Mechatronic Actuators**: Hysteresis modeling, nanometer-scale tracking control, and vibration suppression for piezoelectric / voice-coil / linear-motor / magnetic-levitation / flexure-hinge nanopositioning stages.
  2. **Human-Centered Mechatronic Equipment & Smart Mechanisms**: Wearable exoskeleton drive mechanisms, pneumatic/cable-driven soft manipulators, magnetically actuated micro/nano-robots, and integrated high-precision force/tactile sensing joints.
  3. **Online System Identification, Friction/Backlash Compensation & Smart Diagnostics**: Nonlinear dynamics compensation and high-precision real-time closed-loop control for harmonic drives, CNC machine tools, and precision servo systems.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Compact length (typically 10–12 pages, tight pacing); must include **clear mechatronic system dynamics/physics equations + detailed prototype mechanical design and hardware integration diagrams + real physical mechatronic testbench measurements (tracking error curves, step response, Bode frequency response, repeatability accuracy, and disturbance rejection tests)**.
- **High-Frequency Rejection Red Lines**: (1) **No physical hardware prototype testing—relying solely on MATLAB/Simulink simulation** (near-automatic Desk Reject); (2) Using an off-the-shelf commercial robot body verbatim where the control algorithm also lacks deep coupling to mechatronic physics.
- **Sibling Routing**: High-level general robotics planning/SLAM → **T-RO**; pure power electronics converters → **TPEL / TIE**; pure control theory → **TAC / TCST**.

---

### `#31` IEEE Transactions on Automatic Control (TAC)
- **Positioning & Sponsoring Society**: Founded in 1956 by the IEEE Control Systems Society (CSS), the **absolute #1 global sanctum of automatic control theory** (paired with *Automatica* as the twin crowns of control); active.
- **Reviewer Taste in One Sentence**: The "TIT" of control—**uncompromising mathematical depth, rigor, and originality!** Reviewers recognize only novel, non-trivial mathematical control theorems, watertight proofs without gaps, weaker assumptions, or tighter necessary and sufficient conditions; engineering simulations serve merely as small illustrative examples verifying the theorem.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Nonlinear, Stochastic, Hybrid & Distributed-Parameter Systems Control**: Novel Lyapunov stability theories, Control Barrier Function (CBF) safety control theory, stochastic differential equation optimal control, and PDE boundary control.
  2. **Rigorous Theory for Data-Driven & Learning Control**: Data-driven control via Willems' fundamental lemma, finite-sample system identification bounds for linear/nonlinear systems, safe/robust RL, and regret bounds for online non-stochastic control.
  3. **Networked, Information-Constrained & Large-Scale Game Control**: Ultra-low-bitrate quantized feedback control, CPS privacy and attack-resilience theory, Mean-Field Games, and distributed optimal control.
- **Typical Writing Skeleton & Hard-Currency Evidence**: Published as Full Papers (12–16 pages) and Technical Notes (6–8 pages for crisp theorems); almost never includes a standalone Related Work (folded into the Introduction to compare assumption strength against prior theorems); structured throughout as **`Notation → Problem Formulation → Main Results (Assumption / Lemma / Theorem / Proof / Remark) → Illustrative Numerical Example`**.
- **High-Frequency Rejection Red Lines**: (1) Theorems that mechanically stitch together existing results by swapping a routine matrix inequality or adding a trivial term; (2) Mathematical proofs with hidden assumptions, sloppy boundary cases, or skipped key steps; (3) Substituting stacks of engineering simulation plots for rigorous proofs (send those to TCST instead).
- **Sibling Routing**: Control laws validated on real engineering testbeds → **TCST**; networked multi-node control theory → **TCNS**; fuzzy/neural intelligent control → **TCYB / TFS**.

---

### `#38` IEEE Transactions on Automation Science and Engineering (T-ASE)
- **Positioning & Sponsoring Society**: One of the twin flagships of the IEEE Robotics and Automation Society (RAS) (alongside T-RO); active, explicitly championing the distinct identity of **"Automation Science"**.
- **Reviewer Taste in One Sentence**: **"Automation ≠ Robotics"!** T-ASE prizes **quantifiable scientific gains in Efficiency, Productivity/Throughput, Quality, and Reliability for real large-scale production and service systems (smart manufacturing, semiconductor fabs, smart warehousing/logistics, precision agriculture, healthcare automation, building/energy automation)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Smart Manufacturing & Robotic Automated Assembly**: Compliant precision assembly, industrial visual defect inspection with closed-loop self-healing process control, dynamic scheduling of human–robot collaborative lines, and wafer fabrication scheduling.
  2. **Smart Logistics & System-Level Multi-Robot Scheduling**: Deadlock-free path planning for thousands of warehouse AGVs/AMRs, joint picking–packing–transport optimization, and large-scale combinatorial optimization algorithms.
  3. **Foundational Theory & Digital Twins for Industry Automation**: Manufacturing system throughput analysis, discrete-event supervisory control, theoretical bounds for automated task allocation, and real production-line deployment validation.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–14 pages; a signature official requirement is a prominent **`Note to Practitioners`** right after the Abstract/in the Introduction explaining practical deployment and limitations for practicing automation engineers! Experimental hard currency is **large-scale industrial benchmarks/production-line data or real automation cell tests + explicit quantitative gains in efficiency/cycle time/yield/cost**.
- **High-Frequency Rejection Red Lines**: (1) Omitting the `Note to Practitioners` or writing one that merely duplicates the Abstract; (2) Generic DL vision/RL algorithms disconnected from "automation system efficiency/quality/engineering practice"; (3) Testing only tiny 3–5 robot toy instances without scalable automation validation.
- **Sibling Routing**: Deep kinematics/manipulation theory of an individual robot → **T-RO**; industrial CPS architecture and ICS → **TICPS / TII**; low-level mechatronic actuation hardware → **TMECH**.

---

### `#55` IEEE Transactions on Control of Network Systems (TCNS)
- **Positioning & Sponsoring Society**: Core theoretical flagship for networked control led by IEEE CSS in partnership with ComSoc/SPS and other societies; active, with mathematical standards closely trailing TAC.
- **Reviewer Taste in One Sentence**: **A dual threshold of "Graph Theory / Network Topology + Rigorous Control and Game Dynamics Theorems"!** Problems must stem from **how local interactions over a networked interconnection give rise to global control, optimization, or game-theoretic behavior**—non-networked single-plant control problems are rejected.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Distributed Optimization & Multi-Agent Cooperative Control**: Distributed convex/non-convex optimization over directed/time-varying/stochastic communication networks, accelerated consensus, and exact convergence-rate proofs under event-triggered/quantized communication.
  2. **Network Games & Socio-Technical Infrastructure Control**: Network population games, networked feedback regulation of traffic routing / power microgrids / epidemic spreading, and distributed Generalized Nash Equilibrium (GNE) seeking.
  3. **Networked Estimation, Identification & Security Resilience**: Distributed state estimation over sensor networks, network structural identifiability, and resilient consensus theory against Byzantine nodes or topology attacks.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; style closely mirrors TAC (rare standalone Related Work, high theorem/equation density, exhaustive rigorous proofs + quantitative simulations clearly revealing how graph spectral eigenvalues / algebraic connectivity $\lambda_2$ govern convergence speed).
- **High-Frequency Rejection Red Lines**: (1) Adding node subscripts $i=1,\dots,N$ while the inter-node network topology is essentially superfluous; (2) Proofs relying on stale assumptions (e.g., static undirected connected graphs) without theoretical breakthroughs under realistic non-ideal network constraints (delays, directedness, asynchrony, packet drops).
- **Sibling Routing**: Single-system pure math control → **TAC**; graph signal processing & estimation → **TSIPN**; empirical spreading on complex networks → **TNSE**.

---

### `#71` IEEE Transactions on Control Systems Technology (TCST)
- **Positioning & Sponsoring Society**: The other core flagship of IEEE CSS (forming CSS's "Theory + Engineering" twin pillars alongside TAC); active.
- **Reviewer Taste in One Sentence**: **"Make advanced control theory actually run on hardcore physical plants!"** TCST is the highest-honor venue for translating control theory into high-end engineering (aerospace, autonomous driving, wind/power grids, semiconductor lithography, robotics, chemical reactors, biomedical devices)—**requiring both rigorous control-theoretic foundations and proof of real-time computational feasibility, robustness, and measured gains on real hardware or high-fidelity industrial-grade models**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Deployment of Advanced MPC & Safety-Critical Control**: Real-time millisecond embedded explicit/stochastic/learning-based MPC, and online collision-avoidance validation of Control Barrier Functions (CBF) on real UAVs, UGVs, or manipulators.
  2. **High-Precision Control of Complex Industrial & Energy Equipment**: Electrochemical-model-based online state estimation and fast-charging control for Li-ion batteries, wind-turbine load mitigation, magnetic levitation, and precision motion stages.
  3. **Engineering of Data-Driven Identification, Fault Tolerance & Active Disturbance Rejection**: Online system identification under model mismatch, actuator faults, and measurement noise with hardcore testbench benchmark comparisons.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–14 pages; core hard currency is **accurate physical plant modeling and parameter identification + rigorous control-law design (with stability/feasibility guarantees) + real physical testbed experimental results (or industrial-grade high-fidelity validation) + profiling of per-step millisecond computation time on embedded controllers**.
- **High-Frequency Rejection Red Lines**: (1) **Only abstract first/second-order toy numerical simulations $\dot{x}=Ax+Bu$** (direct rejection—violates TCST's "Technology" mandate!); (2) Proposing a complex optimal control law that takes seconds to solve while claiming applicability to millisecond real-time mechatronic systems.
- **Sibling Routing**: Pure math theorems with no physical plant → **TAC**; mechanical structure innovation → **TMECH**; power electronics converters → **TPEL / TIE**.

---

### `#74` IEEE Transactions on Medical Robotics and Bionics (TMRB)
- **Positioning & Sponsoring Society**: Dedicated flagship for **medical robotics and bionic devices** co-sponsored by IEEE RAS, EMBS, and allied societies; active, squarely serving surgical robots, interventional catheters, and bionic prosthetics.
- **Reviewer Taste in One Sentence**: The make-or-break line is **"authentic clinical need + medical-grade safety/precision + phantom / ex-vivo / animal validation"**—slapping a "surgical" label onto an industrial robotic arm will never pass.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Minimally Invasive / Endoscopic / Vascular Interventional & Continuum Surgical Robots**: Modeling and precision navigation of concentric-tube or magnetically steered catheters, sensorless contact-force estimation, real-time tissue deformation tracking, and autonomous suturing/needle insertion.
  2. **Bionic Prosthetics, Exoskeletons & Micro/Nano Medical Devices**: EMG/neural-interface-driven dexterous bionic hands, lightweight compliant rehabilitation exoskeletons, swallowable capsule endoscopes, and targeted magnetically actuated microrobots.
  3. **Image-Guided Surgical Navigation & Human–Robot Shared Control**: Real-time registration of intraoperative ultrasound/MRI/endoscopy, surgeon intent recognition, and virtual fixtures for tissue protection.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–13 pages; hard currency includes **explicit clinical pain-point quantitative metrics (sub-millimeter positioning accuracy, force-feedback error, sterilization/MRI compatibility) + silicone phantom / ex-vivo animal tissue / in-vivo experiments + formal ethics/IRB/IACUC approval statements**.
- **High-Frequency Rejection Red Lines**: (1) Pure computer simulations with zero physical prototype or phantom testing; (2) Ignoring real surgical constraints (such as respiratory/cardiac tissue motion, visual occlusion, or safety redundancy).
- **Sibling Routing**: General robot platforms → **T-RO**; EEG decoding and clinical rehab assessment → **TNSRE**; pure medical imaging algorithms → **TMI**.

---

### `#82` IEEE Transactions on Haptics (ToH)
- **Positioning & Sponsoring Society**: The **sole global top dedicated journal for haptics and force feedback**, co-sponsored by the IEEE Computer Society, RAS, and CES; active.
- **Reviewer Taste in One Sentence**: Bridges **mechatronic hardware, mechanics-based rendering algorithms, and human tactile psychophysics**—always revolving around "how machines accurately synthesize, transmit, or sense force, texture, temperature, and vibrotactile cues for human skin and muscles."
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Novel Haptic Actuators & Wearable Haptic Interfaces**: Ultrasonic mid-air haptics, surface electrostatic friction modulation, flexible skin-patch actuators, high-transparency force-feedback teleoperation masters, and VR haptic gloves.
  2. **Physics-Driven Haptic Rendering & High-Frequency Control**: Kilohertz (1 kHz) passivity-guaranteed stable rendering of rigid/soft-tissue contact, and data-driven modeling of real surface textures.
  3. **Human Tactile Psychophysics & Robotic Tactile Sensing**: Empirical human Just Noticeable Difference (JND) thresholds, visuo-tactile cross-modal illusion mechanisms, and high-resolution electronic-skin sensing.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 10–14 pages; hardware papers must report force/displacement/frequency-bandwidth measurements; interaction/rendering papers almost **mandatorily require formal human-subject psychophysical experiments (IRB ethics approval, staircase / 2AFC discrimination protocols, ANOVA statistical significance and confidence intervals)**.
- **High-Frequency Rejection Red Lines**: (1) Claiming "realistic haptic feedback" without **human-subject controlled psychophysical experiments**; (2) Haptic hardware bandwidth or latency falling outside human cutaneous perceptual physiological ranges.
- **Sibling Routing**: Visual graphics & VR interaction → **TVCG**; pure robotic manipulation/grasping control → **T-RO**; precision mechatronic actuation without haptic human factors → **TMECH**.

---

### `#113` IEEE Transactions on Field Robotics (T-FR) [Recent New Journal]
- **Positioning & Sponsoring Society**: Dedicated **flagship new journal for field and extreme-environment robotics**, launched by upgrading the legendary open-access journal *Field Robotics* into IEEE RAS; active (rapidly established top-tier reputation in 2024–2025).
- **Reviewer Taste in One Sentence**: **"Step out of the air-conditioned lab! Confront dust, mud, darkness, GPS denial, high radiation, deep seas, mines, forests, and extraterrestrial environments in real long-term autonomous operation!"** T-FR strongly rejects 5-minute demos on flat lab floors and champions hardcore system- and algorithm-level work proven against harsh real-world field conditions.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Autonomous Navigation & SLAM in Extreme Unstructured Environments**: Underground mines/caves (DARPA SubT style), dense fog/smoke/rain/snow, dense forests, turbid underwater acoustic-optical fusion, and long-range robust mapping/localization for lunar/Martian rovers.
  2. **Field Physical Interaction & Multi-Robot Swarm Operations**: Precision agricultural/forestry harvesting or spraying robots, wilderness search-and-rescue and disaster response, deep-sea/extreme-wind-farm inspection system integration and self-recovery.
  3. **Long-Term Field Deployment Experience & Open Field Benchmarks**: Systematic analysis of hardware wear, sensor degradation, energy bottlenecks, and authentic Lessons Learned from extended field campaigns.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 14–22 pages (thorough engineering and field logs encouraged); hard currency is **real outdoor/extreme-field long-distance/long-duration field-trial data + detailed hardware platform architecture and quantitative environmental challenge characterization + candid failure-case postmortems + real field videos and open-source datasets**.
- **High-Frequency Rejection Red Lines**: (1) **Testing only in simulation or flat indoor lab environments** (100% mismatch with T-FR's core identity—direct rejection); (2) Lacking quantitative robustness statistics under authentic field disturbances (drastic lighting shifts, foliage occlusion, wheel slip, communication dropouts).
- **Sibling Routing**: High-precision lab general robotics theory → **T-RO**; structured factory production-line automation → **T-ASE**; urban road autonomous driving → **TIV**.

---

### `#114` IEEE Transactions on Industrial Cyber-Physical Systems (TICPS) [Recent New Journal]
- **Positioning & Sponsoring Society**: Landmark **dedicated new flagship for Industrial Cyber-Physical Systems (ICPS)** launched by the IEEE Industrial Electronics Society (IES); active (directly aligned with Industry 4.0/5.0 and industrial digital twins).
- **Reviewer Taste in One Sentence**: Focuses on the **"deep bidirectional closed-loop coupling between industrial physical processes (control/equipment/manufacturing/energy) and cyber space (computing/communications/AI/security)"**—neither a standalone industrial algorithm nor a standalone communication protocol suffices; you must prove **mutual interaction and co-optimization between the cyber layer and the physical layer**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Industrial Digital Twins & Cyber-Physical Closed-Loop Regulation**: High-fidelity physics–data-fused digital twin construction, real-time state synchronization, and predictive closed-loop process optimization.
  2. **ICPS Cyber-Physical Security & Resilience**: Stealthy False Data Injection (FDI) and replay-attack detection, physical watermarking, and resilient recovery control for industrial control networks (SCADA / PLC / Time-Sensitive Networking TSN).
  3. **Industrial Edge–Cloud Collaboration, TSN & Autonomous Manufacturing Cells**: Co-design of deterministic low-latency industrial networks and control, industrial foundation models, and multi-agent flexible manufacturing coordination.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency is a **clear "cyber-layer–physical-layer" coupling architecture and mathematical model + Hardware-in-the-Loop (HIL) / industrial testbed (e.g., PLC / industrial fieldbus / microgrid or production-line bench) closed-loop experimental validation**.
- **High-Frequency Rejection Red Lines**: (1) Pure low-level physical control or pure software data mining with no visible "cyber-physical bidirectional coupling mechanism"; (2) Lacking validation against real industrial protocols, real-time constraints, or physical testbeds.
- **Sibling Routing**: Broad industrial big data and IIoT applications → **TII**; traditional industrial power electronics hardware → **TIE**; production-line scheduling efficiency science → **T-ASE**.

---

### `#116` IEEE Transactions on Systems, Man, and Cybernetics: Systems (TSMC: Systems)
- **Positioning & Sponsoring Society**: The orthodox core flagship of IEEE SMCS (formerly IEEE TSMC-Part A, forming the SMCS triumvirate alongside TCYB and THMS); active and consistently ranked among top systems engineering and control journals.
- **Reviewer Taste in One Sentence**: Spotlights **"Systems (Systems Engineering & Complex Large-Scale Systems)"**—valuing system modeling, supervisory control, scheduling optimization, fault diagnosis, and decision theory for large-scale complex engineering systems, discrete-event systems, cyber-physical-social systems, and multi-agent networks.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Discrete-Event Systems (DES) & Petri Net Supervisory Control**: Deadlock prevention in manufacturing systems, opacity security verification, diagnosability theory, and fault recovery.
  2. **Complex Large-Scale Systems & Multi-Agent Cooperative Optimization**: Distributed control, dynamic resource scheduling, game-theoretic decision-making, and resilience/robustness analysis for nonlinear/switched/stochastic complex networked systems.
  3. **Interdisciplinary Systems Engineering & Intelligent Decision-Making**: Modeling, evaluation, and multi-criteria group decision-making under uncertainty for complex industrial, energy, transportation, and supply-chain systems.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; balances theoretical theorems (stability / deadlock-freeness / convergence proofs) with system-level case simulations; emphasizes abstracting a **generally applicable system-theoretic framework** from concrete applications.
- **High-Frequency Rejection Red Lines**: (1) Remaining stuck at micro-level single-part/module tweaking without a "System-level" cooperative perspective or theoretical depth; (2) Stacking pure application case studies devoid of formal system models and mathematical proofs.
- **Sibling Routing**: Intelligent algorithms / neural-fuzzy cybernetics → **TCYB**; human-in-the-loop ergonomics/human factors → **THMS**; pure low-level control mathematics → **TAC**.
