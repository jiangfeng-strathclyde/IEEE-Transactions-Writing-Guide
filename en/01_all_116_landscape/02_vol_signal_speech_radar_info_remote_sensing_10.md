# Volume 02: Signal Processing, Speech, Radar, Information Theory, Remote Sensing, and Instrumentation (10 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered IDs**: `#23` TGRS ★, `#40` TSP ★, `#43` TIM ★, `#45` TAES, `#59` TSIPN ★, `#62` TBC, `#81` TIT, `#98` TASLP (renamed), `#100` T-CTV (discontinued), `#104` TRS (new journal) (**10 journals** total, of which **TSP, TGRS, TIM, and TSIPN** have full-text empirical deep-dive corpora in this workspace).

---

## 1. Cross-Journal DNA Comparison Table (Volume 02: 10 Journals)

| ID | Journal Abbr. | Society / Status | Core Positioning | Standalone Related Work | Math / Theorem Intensity | Make-or-Break Currency (What Matters Most) | Typical Length & Format |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#23** | **TGRS** ★ | GRSS / Active | Premier journal for remote sensing & geophysical imaging | Mandatory (75.6%) | Low (2.3% theorems) | Remote sensing / Earth-surface physical mechanisms + public/field dual-track validation + red-box zoom-ins & residual maps | Median 15 pp., 9 figs, 7 tables |
| **#40** | **TSP** ★ | SPS / Active | Crown jewel of statistical signal processing theory | Rare (9.0%) | Very High (85.9% theorems) | Exact observation model + CRB / convergence bounds + algorithms & Monte Carlo curves hugging theoretical bounds | Median 15 pp., 55 eqs, 2 tables |
| **#43** | **TIM** ★ | IMS / Active | Flagship for instrumentation, measurement & metrology | Split (40.9%) | Very Low (1.8% theorems) | **Explicit physical measurand + error / uncertainty / repeatability + real hardware testbed benchmark** | Median 12 pp., 9 figs, 5 tables |
| **#45** | **TAES** | AESS / Active | Aerospace, radar & navigation systems | Less common (~25%) | High | End-to-end radar/sonar/navigation/aerospace system models + tracking / anti-jamming simulation & field trials | 12–16 pp., heavy on trajectories / RMSE / ROC |
| **#59** | **TSIPN** ★ | SPS et al. / Active | Graph signal processing & networked information processing | Less common (25.7%) | Very High (82.5% theorems) | **Everything anchored to graph/network topology** (GSP / GSO / consensus optimization) + spectral convergence theorems | Median 15 pp., 41 eqs, 2 tables |
| **#62** | **TBC** | BTS / Active | Digital broadcasting & broadband A/V transmission | Less common | Medium-High | Broadcast standards (ATSC 3.0 / 5G-BC), modulation / FEC / coverage field tests & QoE | 10–14 pp., heavy on BER / throughput / field strength |
| **#81** | **TIT** | ITS / Active | Pure mathematical sanctum of information theory | Very Rare (<10%) | Highest (~98% theorems) | **Rigorous mathematical theorems & complete proofs** (capacity / coding / statistical limits / privacy bounds) | 14–28 pp., theorem-driven, almost no large tables |
| **#98** | **TASLP** | SPS / ACM dropped 2025 | Flagship for audio, speech & language processing | Common (~65%) | Medium-High | Acoustic / speech signal physics + speech LLM evaluation + subjective MOS / objective metrics | 12–15 pp., heavy on WER / PESQ / MOS |
| **#104** | **TRS** | AESS/GRSS et al. / New | Dedicated flagship for radar systems | Less common | Medium-High | Radar system architecture, waveform / anti-jamming / ISAC + **strong preference for measured radar echo validation** | 10–14 pp., heavy on range-Doppler maps / measured data |
| **#100** | **T-CTV** | BTS / **Discontinued** | Early cable television systems (1976–1980) | — | — | **Historical archive only — closed to submissions**; modern equivalents go to TBC / TCOM / TCE | Historical citation only |

---

## 2. Precision Journal-Routing Decision Tree for Close Siblings

```text
Does your core contribution fall under signal processing, information theory, sensing/measurement, or remote sensing?
 ├─ Pure mathematical proofs of channel capacity, error-correcting code constructions, information-theoretic limits, or minimax sample-complexity lower bounds ──→ #81 TIT
 ├─ General statistical signal processing, array/MIMO estimation, CRB, nonconvex optimization, or model-driven deep unfolding ────────────────────────────────→ #40 TSP
 ├─ Signals/learning strictly defined on "graph/network topology" (GSP, graph filtering, distributed network consensus) ────────────────────────────────────→ #59 TSIPN
 ├─ Dedicated to radar system hardware, waveform design, clutter suppression, SAR/ISAC & real measured radar echo validation ─────────────────────────────────→ #104 TRS
 ├─ Aerospace electronic systems as a whole (radar + multi-target tracking + INS/GNSS integrated navigation + spacecraft control) ─────────────────────────────→ #45 TAES
 ├─ Spaceborne/airborne Earth observation (hyperspectral/SAR/LiDAR/seismic/GNSS-R Earth-surface & geophysical mechanisms) ─────────────────────────────────────→ #23 TGRS
 ├─ Precision metrology of physical measurands, sensor calibration, industrial defect/condition monitoring hardware testbeds & uncertainty ──────────────────────→ #43 TIM
 ├─ Speech enhancement/recognition/synthesis, array acoustics, music audio & spoken large language models ─────────────────────────────────────────────────────→ #98 TASLP
 └─ Terrestrial/satellite digital broadcast standards, broadband media delivery, multicast/broadcast & physical-layer anti-jamming ───────────────────────────→ #62 TBC
```

---

## 3. Comprehensive Journal Profiles (All 10 Journals in Volume 02)

### `#23` IEEE Transactions on Geoscience and Remote Sensing (TGRS) ★ 260-Paper Deep Corpus
- **Positioning & Workspace Direct Link**: The undisputed premier flagship of the IEEE Geoscience and Remote Sensing Society (GRSS). A 260-paper full-text empirical study and 5 dedicated manuals are complete in this workspace—see directly: ``06_IEEE_TGRS/00_overview_and_corpus_stats.md``.
- **Reviewer Taste in One Sentence**: **"Physical remote-sensing imaging mechanisms + dual-track validation on public benchmarks and real airborne/spaceborne/field data + crisp zoomed-in visual comparisons and physical residual maps."** Papers that merely rename a natural-image computer vision model and apply it to remote sensing imagery are rejected outright.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Native modeling of remote-sensing physical imaging properties**: Strong inter-band coupling in hyperspectral imagery, SAR speckle and geometric layover/foreshortening, extreme scale variation and arbitrary object orientations in nadir views, cloud/haze occlusion, and multi-temporal change.
  2. **Geophysical forward/inverse modeling & physics-guided AI**: Seismic wave denoising/inversion, physical retrieval of atmospheric/oceanic/land-surface parameters, and multi-source fusion (optical + SAR + LiDAR + GNSS-R).
  3. **Extreme label scarcity & remote-sensing foundation models**: Cross-sensor and cross-region zero-shot generalization, and unsupervised physics-constrained self-supervised learning.
- **Typical Structure & Empirical Evidence Currency**: Empirical median of **15.0 pages, 9,838 words, 59 references, 9 figures, and 7 tables**; **75.6%** include a standalone Related Work section, only **2.3%** contain mathematical theorems, **78.8%** include thorough ablation studies, and **58.5%** release open-source code. Core evidence currency: **multiple public remote-sensing benchmarks + measured/field data + zoomed-in red-box visual comparisons and error residual maps**.
- **High-Frequency Rejection Red Lines**: ① Pain points unrelated to remote-sensing physics (pure natural-image CV framing); ② Missing qualitative zoomed-in visual comparisons, showing only dry numeric tables; ③ Violating geographic/temporal data splitting, causing spatial overlap leakage between training and test patches.
- **Sibling Routing**: Pure radar system hardware/waveform echo studies → **TRS**; industrial/general sensor precision metrology → **TIM**; general CV principles → **TPAMI**.

---

### `#40` IEEE Transactions on Signal Processing (TSP) ★ 220-Paper Deep Corpus
- **Positioning & Workspace Direct Link**: The premier flagship of the IEEE Signal Processing Society. A 220-paper full-text empirical study and 5 dedicated manuals are complete in this workspace—see directly: ``01_IEEE_TSP/00_overview_and_corpus_stats.md``.
- **Reviewer Taste in One Sentence**: Demands **"an exact mathematical observation model + fundamental performance limits (CRB / identifiability) + provably convergent, complexity-efficient algorithms + Monte Carlo simulations tightly hugging theoretical lower bounds."** Pure black-box heuristic tuning is rejected.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Rebuilding broken classical idealizations**: Near-field spherical-wave localization, ISAC sensing under random communication waveforms, and statistical estimation/detection under non-stationary or non-Gaussian interference.
  2. **Exploiting structure in nonconvex / distributed optimization**: Discovering low-dimensional subspace or closed-form structures to achieve order-of-magnitude complexity reductions, with proofs of global or stationary-point convergence rates.
  3. **Model-driven deep unfolding & theoretically interpretable learning**: Embedding neural modules inside Bayesian/Kalman/ADMM inference frameworks while deriving closed-form posteriors or generalization/variance bounds.
- **Typical Structure & Empirical Evidence Currency**: Empirical median of **15.0 pages, 55.0 equations, 8 figures, and only 2 tables**; only **9.0%** include a standalone Related Work section (91% merge it into the Introduction paired with a Notation subsection); **85.9%** feature theorems/lemmas (median 6), **73.2%** include formal proofs and pseudocode, **65.5%** plot Monte Carlo vs. CRB curves, and long proofs are offloaded to the Appendix.
- **High-Frequency Rejection Red Lines**: ① Pure black-box deep learning without theoretical benchmarks; ② Routine minor constraint tweaks plugged into off-the-shelf CVX/SCA without mathematical structural insight; ③ Missing CRB or convergence benchmarks, comparing only against older heuristic baselines.
- **Sibling Routing**: Pure information-theoretic capacity/coding → **TIT**; strictly anchored to graph topology → **TSIPN**; 6G wireless communication systems → **TWC**.

---

### `#43` IEEE Transactions on Instrumentation and Measurement (TIM) ★ 220-Paper Deep Corpus
- **Positioning & Workspace Direct Link**: The premier flagship of the IEEE Instrumentation and Measurement Society (IMS). A 220-paper full-text empirical study and 5 dedicated manuals are complete in this workspace—see directly: ``08_IEEE_TIM/00_overview_and_corpus_stats.md``.
- **Reviewer Taste in One Sentence**: **One of the strictest Scope red lines across all of IEEE!** From title and introduction to experiments, the paper must be locked tightly onto **"a specific physical measurand + sensor error / calibration / uncertainty mechanisms + a real hardware testbed benchmarked against high-precision reference ground truth."**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Novel sensing & precision measurement systems**: Non-contact electrical/magnetic/optical/acoustic/vision precision ranging, 3D surface profilometry, electrical impedance / electromagnetic tomography, and online calibration/compensation.
  2. **Industrial equipment condition monitoring & fault diagnosis (PHM)**: Bearing/motor/battery state estimation and error traceability under strong noise, varying operating conditions, and small-sample regimes.
  3. **Measurement uncertainty quantification & anti-interference signal processing**: Suppressing thermal drift, nonlinearity, and clock synchronization errors while evaluating measurement repeatability per GUM guidelines.
- **Typical Structure & Empirical Evidence Currency**: Most compact empirical footprint (median **12.0 pages, 8,496 words, 42 references, 9 figures, and 5 tables**); only **1.8%** contain pure mathematical theorems. Core evidence currency: **annotated photos of a real hardware testbed (56.8%) + comparison against high-precision reference instrumentation ground truth + multi-trial repeatability `mean±std` (38.2%) + real-time execution latency**.
- **High-Frequency Rejection Red Lines**: ① **Instant Out-of-Scope rejection**—submitting a generic computer vision or ML paper where neither the physical quantity being measured nor its error bounds are discernible; ② Simulation-only data without real hardware testbed measurements; ③ Omitting repeatability errors and uncertainty analysis.
- **Sibling Routing**: Pure Earth-observation remote sensing → **TGRS**; power electronics converter topologies → **TIE / TPEL**; statistical reliability/lifetime modeling → **TR**.

---

### `#45` IEEE Transactions on Aerospace and Electronic Systems (TAES)
- **Positioning & Sponsoring Society**: Long-standing core flagship of the IEEE Aerospace and Electronic Systems Society (AESS), active (note: often mistyped as singular "System", official title is *Systems*), covering aerospace electronics, radar, sonar, navigation, and guidance.
- **Reviewer Taste in One Sentence**: Carries a distinct **"hardcore aerospace and defense systems engineering"** ethos—demanding not only solid mathematical estimation and filtering derivations, but also problem formulations rooted in **realistic radar clutter, highly maneuvering multi-target tracking, inertial/GNSS/vision navigation in GPS-denied environments, satellite formations, and electronic countermeasures**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Complex multi-target tracking & data fusion**: Random finite sets (RFS / PMBM / GLMB), extended target tracking, and distributed multi-sensor fusion under heavy clutter, false alarms, and missed detections.
  2. **Radar/sonar target detection & electronic warfare anti-jamming**: Adaptive detection (GLRT / STAP), cognitive radar waveforms, deception-jamming suppression, and low-slow-small UAV detection.
  3. **Navigation, guidance & spacecraft attitude/orbit control in contested environments**: Multi-source fusion navigation under GNSS denial, nonlinear filtering (UKF / cubature Kalman / manifold filtering), and cooperative hypersonic/UAV guidance.
- **Typical Structure & Empirical Evidence Currency**: 12–16 pages; typically integrates literature review into the Introduction (similar to TSP), diving straight into target kinematics, measurement, and radar echo models in Section II. Core evidence currency: **high-maneuver multi-scenario Monte Carlo simulations (OSPA/GOSPA distance, RMSE, detection probability $P_d$ vs. false-alarm rate $P_{fa}$ ROC curves) + real measured radar, flight, or vehicle-mounted navigation field data**.
- **High-Frequency Rejection Red Lines**: ① Overly simplistic or idealized motion/measurement assumptions (e.g., constant-velocity straight-line motion with zero clutter) detached from real aerospace conditions; ② Purely generic theoretical optimization lacking a concrete aerospace/radar/navigation system context; ③ Failing to report standard OSPA/GOSPA metrics in multi-target tracking.
- **Sibling Routing**: Dedicated radar hardware and echo-level studies → **TRS**; pure mathematical estimation without aerospace framing → **TSP**; pure control theory theorems → **TAC**.

---

### `#59` IEEE Transactions on Signal and Information Processing over Networks (TSIPN) ★ 80-Paper Deep Corpus
- **Positioning & Workspace Direct Link**: Jointly founded by IEEE SPS and partner societies as the flagship for network and graph signal processing. An 80-paper empirical study and 5 dedicated manuals are complete in this workspace—see directly: ``09_IEEE_TSIPN/00_overview_and_corpus_stats.md``.
- **Reviewer Taste in One Sentence**: **"Never submit to TSIPN without a graph or network topology structure!"** Reviewers evaluate theoretical breakthroughs that rigorously ground signals, optimization, or inference in graph shift operators (GSO), spectral graph theory, hypergraphs/simplicial complexes, or distributed communication topologies.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Graph signal processing (GSP) & higher-order topological signal processing**: Graph filtering, graph sampling and reconstruction, time-varying/directed graph topology inference, and spectral theory on simplicial complexes and hypergraphs.
  2. **Distributed / decentralized consensus & networked optimization**: Decentralized stochastic gradient optimization and convergence-rate bounds over communication-constrained, asynchronous, Byzantine-attacked, or directed time-varying networks.
  3. **Theoretically interpretable graph neural networks (GNNs)**: Stability analysis of graph convolutions, theorems on robustness to topology perturbations, and spectral explanations of oversmoothing.
- **Typical Structure & Empirical Evidence Currency**: Empirical median of **15.0 pages, 41.0 equations, 8 figures, and 2 tables**; **82.5%** contain formal mathematical theorems, and only **25.7%** include a standalone Related Work section. Standard experimental setup pairs **synthetic graphs (ER / SBM / random geometric graphs) matching theoretical curves + real sensor/brain/traffic network datasets**.
- **High-Frequency Rejection Red Lines**: ① Running standard black-box GNNs on social graphs for node classification accuracy without graph spectral/topological theory (belongs in TKDE/TNNLS); ② Forcing an "over Networks" framing onto a signal processing problem where the graph structure is incidental or dispensable.
- **Sibling Routing**: General signal processing without graph topology → **TSP**; networked control system dynamics → **TCNS**; complex network spreading/dynamics → **TNSE**.

---

### `#62` IEEE Transactions on Broadcasting (TBC)
- **Positioning & Sponsoring Society**: The sole core flagship of the IEEE Broadcast Technology Society (BTS), active and consistently ranked in the top tier of telecommunications and broadcast engineering.
- **Reviewer Taste in One Sentence**: Tightly aligned with **"efficient broadcasting, multicasting, and high-quality audiovisual content delivery to massive numbers of terminals"**—spanning physical-layer broadcast standards (ATSC 3.0, DVB-I, 5G Broadcast/MBS), ultra-reliable channel coding and modulation, immersive A/V coding/streaming, and subjective Quality of Experience (QoE).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Next-generation broadcast & 5G/6G converged multicast physical layers**: Layered Division Multiplexing (LDM), space-air-ground integrated satellite broadcasting, Single Frequency Network (SFN) synchronization, and multipath-resilient reception.
  2. **UHD / immersive audiovisual delivery & QoE assessment**: Adaptive bitrate streaming, packet-loss concealment, and no-reference video quality assessment (VQA) for 8K/HDR, panoramic video, and point-cloud media.
  3. **Intelligent broadcast infrastructure & emerging services**: Broadcast-based passive sensing/positioning, emergency alerting, and AI-assisted broadcast operations.
- **Typical Structure & Empirical Evidence Currency**: 10–14 pages; strongly favors **parameter configurations aligned with international broadcast standards (ATSC / DVB / 3GPP MBS)**. Physical-layer papers must present BER/FER/coverage curves and complexity analysis; video/QoE papers must evaluate standard benchmarks (LIVE / KoNViD / VVC sequences) with subjective-objective correlation (PLCC / SROCC) and bitrate-saving tables.
- **High-Frequency Rejection Red Lines**: ① Pure point-to-point wireless communication papers with no relevance to broadcasting, multicasting, or audiovisual distribution (belongs in TWC/TVT); ② Simulation parameters detached from standard broadcast bandwidths and frame structures.
- **Sibling Routing**: Pure point-to-point wireless communications → **TWC / TCOM**; pure video/visual understanding → **TCSVT**; cross-modal media understanding → **TMM**.

---

### `#81` IEEE Transactions on Information Theory (TIT)
- **Positioning & Sponsoring Society**: Published by the IEEE Information Theory Society (ITS) and widely recognized as **the journal with the highest mathematical bar across all of electrical engineering, information sciences, and data science**; active.
- **Reviewer Taste in One Sentence**: **"Without original, airtight mathematical theorems and complete proofs, acceptance is impossible."** At TIT, simulation plots are purely optional window dressing; survival hinges entirely on exact characterization of information-theoretic limits (matching achievability and converse theorems, tight bounds, code constructions, or statistical minimax risk bounds).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Shannon theory & network information theory limits**: Multi-user channel capacity regions, finite-blocklength asymptotic expansions, quantum information theory, and semantic/task-oriented rate-distortion functions.
  2. **Error-correcting codes & information-theoretic security/privacy**: Polar/LDPC/algebraic-geometry code constructions and decoding bounds, distributed storage regenerating codes, private information retrieval (PIR), and differential privacy bounds.
  3. **High-dimensional statistics & theoretical ML limits**: Phase-transition thresholds and minimax lower bounds for high-dimensional estimation/recovery, information bottleneck, and information-theoretic generalization error bounds.
- **Typical Structure & Empirical Evidence Currency**: 14–28 pages (extremely long derivations organized into extensive `Section / Subsection / Lemma / Theorem / Corollary / Proof / Appendix` chains); virtually never includes a standalone Related Work section (merged into the Introduction as a precise comparison table against prior bounds); **minimal or zero large empirical tables**—the sole currency is **axiomatic problem setup + airtight achievability and converse proofs**.
- **High-Frequency Rejection Red Lines**: ① Logical gaps in proofs, unstated implicit assumptions, or loose bounds; ② Submitting a heuristic algorithm backed by a few simulation curves (immediate Desk Reject); ③ Trivial corollary extensions of existing theorems.
- **Sibling Routing**: Combining nonconvex algorithms with engineering estimation simulations → **TSP**; practical communication system optimization → **TCOM / TWC**.

---

### `#98` IEEE Transactions on Audio, Speech and Language Processing (TASLP)
- **Positioning & Sponsoring Society**: Flagship of the IEEE Signal Processing Society (**formally renamed from *IEEE/ACM TASLP* to *IEEE TASLP* starting in 2025**, dropping ACM co-sponsorship with unchanged prestige); universally recognized as the #1 journal in speech, acoustics, and audio signal processing.
- **Reviewer Taste in One Sentence**: Demands both **"insight into acoustic/speech signal physics" and "rigorous evaluation of modern speech/language representation learning."** Compared with pure NLP conferences, TASLP places far greater emphasis on wave propagation, microphone arrays, speech production physics, cocktail-party multi-talker separation, and deep audio-language integration.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Front-end speech enhancement & separation in complex acoustic fields**: Reverberation, strong non-stationary noise, multi-channel microphone array beamforming, target speaker extraction, and low-latency real-time denoising.
  2. **ASR, TTS, speaker verification & spoken LLMs**: Low-resource/multilingual/accent-robust speech recognition, controllable expressive speech synthesis, discrete speech token modeling, and audio deepfake detection.
  3. **Computational auditory scene analysis & music/audio processing**: Sound source localization, anomalous sound detection, environmental audio generation, and cross-modal audio-visual speech processing.
- **Typical Structure & Empirical Evidence Currency**: 12–15 pages; ~65% include a standalone `Related Work` section. Evidence currency: **canonical community benchmarks (LibriSpeech, DNS Challenge, CHiME, VoxCeleb, WSJ0-2mix, etc.) + multi-dimensional objective metrics (WER, SI-SDR, PESQ, STOI, EER) + nearly mandatory subjective listening tests (MOS / ABX with confidence intervals) for synthesis/enhancement + real-time factor (RTF) and a link to an audio demo webpage**.
- **High-Frequency Rejection Red Lines**: ① Reporting only objective metrics in speech synthesis/enhancement without human subjective listening tests (MOS) or playable audio demos; ② Pure text-only NLP leaderboard chasing with zero connection to speech or acoustics; ③ Validating only on clean synthetic mixtures without real reverberant recordings.
- **Sibling Routing**: Pure audio-visual cross-modal multimedia retrieval → **TMM**; pure affective/psychological emotion analysis → **TAFFC**; generic array processing without acoustic specificity → **TSP**.

---

### `#100` IEEE Transactions on Cable Television (T-CTV) [Discontinued · Historical Archive]
- **Positioning & Status Verification**: Formerly published by the IEEE Broadcast, Cable, and Consumer Electronics Society; ran only from **1976 to 1980 (Vol. 1–5)**. **Long discontinued and permanently closed to submissions.**
- **Historical Scope & Modern Routing Alternatives**: Originally focused on coaxial cable / hybrid fiber-coaxial (HFC) CATV network transmission and amplifier engineering. Modern work on broadband video access, DOCSIS, IPTV, and converged broadcasting should be routed directly to **`#62` IEEE TBC (Broadcasting)**, **`#21` IEEE TCOM (Communications)**, or **`#7` IEEE TCE (Consumer Electronics)**.

---

### `#104` IEEE Transactions on Radar Systems (TRS) [Recent Flagship Launch]
- **Positioning & Sponsoring Society**: A major new **dedicated radar systems flagship** recently launched by IEEE AESS jointly with GRSS, SPS, MTT-S, AP-S, and partner societies; active (rapidly growing into the central authoritative venue for radar engineering).
- **Reviewer Taste in One Sentence**: Created specifically to solve the fragmentation of radar papers across TAES, TSP, TGRS, and TMTT—TRS reviewers look for **"a complete radar-system perspective"**: RF front-end/array architecture, waveform and resource scheduling, clutter/jamming countermeasures, cognitive and ISAC radar, with an **overwhelming preference for real measured echoes from physical radar hardware**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Next-generation & cognitive radar systems**: MIMO radar, distributed coherent radar, millimeter-wave / automotive 4D imaging radar, passive bistatic radar, and quantum/photonic radar.
  2. **Anti-jamming & clutter suppression in complex EM environments**: Mainlobe/sidelobe smart-jamming recognition and suppression, non-Gaussian statistical modeling of sea/ground clutter, and detection of weak slow-moving targets (e.g., UAVs).
  3. **Radar-centric Integrated Sensing and Communications (ISAC)**: Joint waveform design and radar imaging validation accounting for real hardware nonlinearities, phase noise, and synchronization errors.
- **Typical Structure & Empirical Evidence Currency**: 10–14 pages; Section II jumps directly into the radar echo signal model and system architecture block diagram. Core evidence currency: **crisp Range-Doppler (RD) maps / range-azimuth heatmaps + detection probability / false-alarm rate / SINR improvement-factor curves + outdoor field or anechoic-chamber measured radar echoes (photos of the radar hardware and test site provide a major boost)**.
- **High-Frequency Rejection Red Lines**: ① Paper-only optimization detached from physical radar constraints (e.g., assuming infinite dynamic range, zero clutter, or ideal point targets); ② Generic image-processing methods disconnected from the radar system itself; ③ Omitting a system-level parameter table (carrier frequency, bandwidth, PRF, transmit power, array aperture).
- **Sibling Routing**: Pure mathematical CRB/estimation theorems without hardware system emphasis → **TSP**; spaceborne SAR Earth-surface interpretation → **TGRS**; integrated radar + aerospace navigation systems → **TAES**; pure RF/antenna front-end components → **TMTT / TAP**.
