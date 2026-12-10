# Word-by-Word Manual for IEEE TIM Title, Abstract, Index Terms, Introduction, and Related Work

> **Empirical Basis**: All quantitative benchmarks in this manual are derived directly from `corpus_stats/corpus_summary.json` (exact parsed statistics across **220 verified full-text IEEE TIM papers**, 100% published in 2024–2026). All published paper examples are drawn from `corpus_stats/exemplars_digest.txt` *(omitted in public release)* and `corpus_stats/verbatims.txt` *(omitted in public release)*.

---

## Part 1: Title — Precisely Anchoring "Measurand + Sensor + Core Method" in 12 Words

At IEEE TIM, the title bears a more urgent responsibility than at most other journals—**within the very first second an Associate Editor (AE) scans it, your title must dispel any "Out-of-Scope" suspicion using explicit sensing, measurement, calibration, or physical-quantity vocabulary!**

### 1. Exact Word-Count Statistics (`n = 220`)

| Statistic | Min | P10 | Q1 (25th) | **Median (Bullseye)** | Mean | Q3 (75th) | P90 | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **English Word Count** | 6 words | 8 words | **10 words** | **12.0 words** | 12.0 words | **14 words** | 15 words | 21 words |

- **Golden Rule**: The median TIM title is **12.0 words** (golden comfort zone: **10–14 words**)—slightly longer and more concrete than TPAMI/TSP (9–11 words). The reason is straightforward: a TIM title must usually name not only the method, but also the **sensor/measurement carrier** (e.g., `Imperfect Array`, `LiDAR–Camera`, `Robotic Line Scanner`, `Triaxial MEMS Gyroscopes`, `WiFi CSI`) and the **specific physical task** (e.g., `DOA Estimation`, `Surface Defect Inspection`, `Remaining Useful Life Prediction`, `Temperature Measurement`).
- **Colon Usage Rate**: **32.7% (72/220 papers)** use a colon `:`—markedly lower than TGRS (56.5%), showing that TIM is more pragmatic and restrained: **most papers state the method and measurand plainly rather than forcing flashy English acronyms**!

### 2. "Five Mainstream Naming Paradigms" Distilled From 220 TIM Papers (With Real Published Examples)

| Rank | Title Structure Paradigm | Count & Share | Structural Formula | Verbatim Published Examples (From Our 220-Paper Corpus) | Best-Fit Sub-Genre |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Method/System + `for` + Measurement Task/Object** | **110 papers (50.0%)** | `[Core Method/Hardware System] for [Specific Measurement/Inspection Task] [Condition/Sensor]` | • `Evidential Domain Adaptation for Remaining Useful Life Prediction With Incomplete Degradation` (11 words, `TIM_006`)<br>• `PSO-Based Optimal Coverage Path Planning for Surface Defect Inspection of 3C Components With a Robotic Line Scanner` (17 words, `TIM_007`)<br>• `A Conditional Diffusion Model for Electrical Impedance Tomography Image Reconstruction` (10 words, `TIM_015`)<br>• `A Real-Time, Robust, and Versatile Visual-SLAM Framework Based on Deep Learning Networks` (12 words, `TIM_014`) | **#1 Universal Trump Card for Both Sub-Genres A & B!** Steady, authoritative, unmistakably TIM |
| **2** | **Acronym + Colon + Full Description** | **55 papers (25.0%)** | `[Acronym]: [Core Mechanism/Architecture] for [Sensor/Measurement Task]` | • `SDOA-Net: An Efficient Deep-Learning-Based DOA Estimation Network for Imperfect Array` (10 words, `TIM_199`)<br>• `CalibRefine: Deep Learning-Based Online Automatic Targetless LiDAR–Camera Calibration With Iterative and Attention-Driven Post-Refinement` (14 words, `TIM_010`)<br>• `YOLO-LLTS: Real-Time Low-Light Traffic Sign Detection via Prior-Guided Enhancement and Multibranch Feature Interaction` (13 words, `TIM_002`)<br>• `FedLED: Label-Free Equipment Fault Diagnosis With Vertical Federated Transfer Learning` (10 words, `TIM_207`) | **Preferred for Sub-Genre A** (when introducing a systematic new calibration/inspection/diagnosis/reconstruction framework, aiding dissemination and open-source citations) |
| **3** | **Measurement Task/Instrument + `via / with / using / by` + Mechanism** | **27 papers (12.3%)** | `[Physical Measurement Task/Hardware] via/with/using [Core Sensing or Algorithmic Mechanism]` | • `Wireless Silent Speech Interface Using Multichannel Textile EMG Sensors Integrated Into Headphones` (12 words)<br>• `GNSS Spoofing Detection by Crowdsourcing Double Differential Pseudorange Spatial Distribution` (10 words)<br>• `Event-Based Stereo Depth Estimation With Motion Guidance and Left–Right Consistency` (11 words)<br>• `A Time-to-Digital Converter With Steady Calibration Through Single-Photon Detection` (9 words, `TIM_049`) | Ideal when the **measurand or instrument itself is the main selling point**, followed closely by the enabling mechanism |
| **4** | **Two-Part Colon Structure (Non-Model Acronym)** | **17 papers (7.7%)** | `[Measurement Theme/Scenario]: [Core Solution/Review Positioning]` | • `Precision Agriculture: Ultra-Compact Sensor and Reconfigurable Antenna for Joint Sensing and Communication` (12 words, `TIM_200`)<br>• `Interference Factors and Compensation Methods When Using Infrared Thermography for Temperature Measurement: A Review` (14 words, `TIM_003`)<br>• `Underwater Acoustic Signal Denoising Algorithms: A Survey of the State of the Art` (13 words, `TIM_001`) | Suited for **Surveys/Reviews, scenario-driven system designs, and benchmark evaluations** |
| **5** | **Preposition-Free Direct Compound Noun Phrase** | **7 papers (3.2%)** | `[Determiner + Instrument/Measurement Noun Phrase]` | • `A Modulo Sampling Hardware Prototype and Reconstruction Algorithms Evaluation` (9 words, `TIM_022`)<br>• `A Continuous Dual-Axis Atomic Interferometric Inertial Sensor` (7 words, `TIM_052`)<br>• `High-Resolution Atomic Magnetometer-Based Imaging of Integrated Circuits and Batteries` (9 words) | **Exclusive to Sub-Genre B hard-core precision instrument prototypes!** Crisp and commanding |

*(Note: Another 3 papers [1.4%] use declarative/perspective titles such as `You Can Monitor Your Hydration Level Using Your Smartphone Camera`, and 1 paper [0.5%] uses a dedicated service-quality review form `A Review of the Quality of Positioning Service of VLP...`.)*

### 3. Word-Level Iron Rules for Avoiding TIM Title Traps
1. **Must Carry a "Measurement / Sensing Anchor Word"**: Even for purely visual or signal-processing algorithms, explicitly include the sensing modality or engineering scenario in the title (e.g., `LiDAR–Camera Calibration`, `Infrared Image Destriping`, `Imperfect Array`, `OCT`, `sEMG`, `Low-Light`, `WiFi CSI`, `Surface Defect Inspection`). Never write a generic title like *"An Improved Attention Network for Object Detection"* (instant rejection!).
2. **Use "Empty Boast Words" Sparingly—Back Every Claim With Hard Proof**: If the title says `Real-Time`, the body must report measured ms/FPS; if it says `High-Precision` / `Accurate`, report exact errors against a reference instrument; if it says `Lightweight`, report Params/FLOPs and edge-deployment measurements.
3. **Eliminate Chinglish & Punctuation Errors**: Strictly avoid `Study on...`, `Research on...`, `Discussion on...`; strictly follow IEEE Title Case (capitalize content words and prepositions of ≥4 letters, and always capitalize the first word after a colon); **never end a title with a period `.`**.

---

## Part 2: Abstract — A Precision 193.5-Word, 8-Sentence "Measurement Persuasion Machine"

### 1. Core Quantitative Profile Across 216 TIM Abstracts

| Statistic | P10 | Q1 | **Median (Bullseye)** | Mean | Q3 | P90 | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **English Word Count** | 146 words | **166 words** | **193.5 words** | 200.6 words | **228 words** | 252.5 words | **Bullseye target: 180–230 words** (single paragraph, no citations `[1]`, no heavy equations, strictly under 250 words) |
| **Sentence Count** | 6 sent. | **7 sent.** | **8.0 sent.** | 8.6 sent. | **10 sent.** | 11 sent. | **Bullseye target: 7–10 sentences**, each compact and punchy (~22–26 words) |
| **Contains Quantitative Error/Accuracy Numbers** | — | — | **13.4%** | — | — | — | Although only 13.4% overall include concrete numbers, **top submissions are strongly advised to place 1–2 hardest metrics in the second-to-last sentence** (e.g., error reduced to `0.15 mm`, params cut from `105.7M` to `3.3M`, antenna gain `5.63 dBi`) |
| **Includes Code/Dataset URL at End** | — | — | **18.5%** | — | — | — | Sub-Genre A (vision/SLAM/PHM/calibration/medical segmentation) open-sources far more frequently than hardware papers; releasing code markedly boosts reviewer goodwill |

### 2. Sentence-by-Sentence Anatomy: The "8-Sentence Golden Functional Map" of a TIM Abstract (Based on 216 Empirical `role_by_position` Annotations)

| Position | Single Logical Purpose of This Sentence | Empirical Pattern Across 216 Papers | High-Frequency, High-Scoring Sentence Starters (Plug-and-Play) |
| :---: | :--- | :--- | :--- |
| **S1** | **Anchor the physical measurement task & significance** (state what is measured, with what sensor, and its engineering/clinical value) | **78.1% (168/215)** open with background & importance; 11.2% open directly with the pain point | • `The estimation/measurement of [Physical Quantity] is a crucial issue in [Domain].`<br>• `[Sensor/Modality] ([ACRONYM]) is widely used for [Task], which plays a vital role in [Applications].` |
| **S2** | **Introduce the prevailing paradigm and pivot sharply to the sensing/engineering pain point!** | **53.0%** set up existing paradigms; **34.0%** immediately drop the pain point (S2–S3 is the pain-point concentration zone!) | • `However, low-cost systems / existing methods often suffer from [Hardware Defect / Environmental Interference], which significantly degrades [Measurement Metric].`<br>• `However, it is challenging to achieve accurate [Measurement] due to [Root Cause 1] and [Root Cause 2].` |
| **S3** | **Deepen Pain Point #2 OR smoothly propose your overarching solution** | 54.0% enter mechanism/solution, 25.1% explicit Proposal, 19.5% deepen Pain Point #2 | • `To address this issue/challenge, in this article, we propose [MethodName], a [core positioning] framework/system for [Task].` (Highest-frequency starters in the corpus: `In this paper/article, we...` 34× + `To address this issue/challenge(s)...` 31×!) |
| **S4** | **Core Mechanism 1 / Hardware structure or physical model innovation (hits Pain Point 1 head-on)** | **63.3%** unfold core technical mechanisms; 20.0% follow up on the proposal | • `Unlike existing [X] methods, [MethodName] uses [Input/Physical Principle] instead of [Old Practice] to [solve Root Cause 1].`<br>• `Specifically, we first design a [Module/Sensor Structure 1] to [exact technical operation].` |
| **S5** | **Core Mechanism 2 / Calibration compensation or feature fusion mechanism (hits Pain Point 2 head-on)** | **75.1%** elaborate core technical mechanisms (peak technical density of the entire Abstract!) | • `Furthermore / Meanwhile, a [Module 2 / Calibration Strategy] is introduced to [handle Root Cause 2 / suppress interference].` |
| **S6** | **Core Mechanism 3 / Error suppression, lightweighting, or dataset advantage** | **69.7%** wrap up technical mechanisms; 12.9% transition early into experimental results | • `Consequently / Finally, [MethodName / Joint Optimization] achieves [structural/efficiency property, e.g., faster convergence, lower complexity, or insensitivity to interference].` |
| **S7 (2nd to last)** | **Testbed/benchmark validation & headline quantitative performance** | Peak of experimental validation (**28.8%** at the penultimate sentence); others pair results with technical wrap-up | • `Extensive experiments on [N] public datasets and [real-world testbed / self-collected data / edge hardware] demonstrate that [MethodName] outperforms state-of-the-art methods, achieving [Key Quant Metric, e.g., X% RMSE reduction / 0.15 mm accuracy / real-time Y FPS].` |
| **S8 (Final)** | **Code/dataset open-source statement OR engineering/practical significance takeaway** | **18.6% (40/215)** provide a code URL directly; **16.3%** give final results; **15.3%** state conclusion/implications | • `The source code (and dataset) is publicly available at https://github.com/xxx/xxx.`<br>• (Sub-Genre B / closed-source alternative): `The fabricated prototype and experimental results confirm the accuracy, repeatability, and practicality of the proposed system for [industrial/clinical application].` |

### 3. Fine-Grained Sentence-by-Sentence Dissection of Published Abstracts (One Exemplar From Each Sub-Genre!)

#### Exemplar A (Sub-Genre A Classic Benchmark): `TIM_199` *SDOA-Net* (IEEE TIM 2024, **176 words, 9 sentences** — textbook TIM error-aware structure!)
> - **[S1 Measurement Background Anchor]** *The estimation of direction of arrival (DOA) is a crucial issue in conventional radar, wireless communication, and integrated sensing and communication (ISAC) systems.* (Pinpoints the physical measurand DOA and three core engineering domains)
> - **[S2 Hardware Non-Ideality Pain Point]** *However, low-cost systems often suffer from imperfect factors, such as antenna position perturbations, mutual coupling effect, inconsistent gains/phases, and non-linear amplifier effect, which can significantly degrade the performance of DOA estimation.* (**Quintessential TIM phrasing!** Lists 4 real hardware non-ideal error sources in one crisp breath!)
> - **[S3 Overarching Proposal]** *This paper proposes a DOA estimation method named superresolution DOA network (SDOA-Net) based on deep learning (DL) to characterize the realistic array more accurately.* (For formal IEEE TIM submission, standardize `This paper` to `This article`)
> - **[S4 Core Mechanism 1 (Input Innovation)]** *Unlike existing DL-based DOA methods, SDOA-Net uses sampled received signals instead of covariance matrices as input to extract data features.* (Contrasts sharply with the prevailing paradigm in one sentence)
> - **[S5 Core Mechanism 2 (Output Decoupling)]** *Furthermore, SDOA-Net produces a vector that is independent of the DOA of the targets but can be used to estimate their spatial spectrum.*
> - **[S6 Engineering Benefit of Mechanism]** *Consequently, the same training network can be applied to any number of targets, reducing the complexity of implementation.*
> - **[S7 Efficiency / Convergence Advantage]** *The proposed SDOA-Net with a low-dimension network structure also converges faster than existing DL-based methods.*
> - **[S8 Experimental Validation]** *The simulation results demonstrate that SDOA-Net outperforms existing DOA estimation methods for imperfect arrays.* (Adding the conclusion's `reducing RMSE by 39.13% at 10 dB SNR` makes S8 even more compelling!)
> - **[S9 Code Open-Source]** *The SDOA-Net code is available online at https://github.com/chenpengseu/SDOA-Net.git.*

#### Exemplar B (Sub-Genre B Hardware Sensing Benchmark Excerpt): `TIM_200` *Precision Agriculture: Ultra-Compact Sensor and Reconfigurable Antenna* (IEEE TIM 2024)
> - **Key Traits of Hardware Sensing Abstracts**: S1–S2 concisely introduce the integrated sensing-and-communication architecture (UCSMS + PRA) → S3–S7 **speak directly through measured physical metrics** (operating frequencies `180/102/86 MHz`, low-frequency resonance insensitive to soil volume under test VUT, measured peak antenna gain `5.63 dBi`, 4 varactor diodes enabling 6 reconfigurable radiation patterns, RF energy harvesting for standby power) → final two sentences deliver **core metrological specifications**: high sensitivity `2.05%`, measurable permittivity range `1–23`. **Outsiders take note: when writing a Sub-Genre B hardware abstract, never just say "achieves good performance"—put your operating band, dynamic range, resolution, sensitivity, and error accuracy right inside the Abstract!**

---

## Part 3: Index Terms — Pulling the AE Into TIM's Comfort Zone With 5 Words

### 1. Exact Quantitative Rules (`n = 200`)
- **Count Standard**: Median **5.0 terms**, mean **4.9 terms**, golden zone **4–5 terms** (normal range 3–7; never dump 12 terms like some surveys, and never give only 2).
- **Ordering & Punctuation Standard**: Although only 15.7% of arXiv preprints sort alphabetically, **official IEEE Transactions typesetting rules strictly require `Index Terms` to be sorted alphabetically (A→Z)**, with only the first word capitalized (aside from proper nouns/acronyms), comma-separated, and ending with a period `.`.
  - *Standard Example*: `Index Terms—Calibration, deep learning, imperfect array, inertial navigation, sensor fusion.`

### 2. TIM's "4-Layer Anti-Drift Term-Selection Method" (Your Scope-Positioning Radar for the AE!)
When choosing 4–5 Index Terms, **at least 2 terms must explicitly signal instrumentation, sensing, measurement, calibration, or diagnostics**. Never list 5 pure machine-learning terms (e.g., `Deep learning, Transformer, Attention mechanism, Contrastive learning, Feature fusion`—that screams *"Desk reject me!"* on page 1):

1. **Layer 1: Physical Measurand / Core Measurement Task (1–2 terms, mandatory!)**
   - e.g., `remaining useful life prediction`, `temperature measurement`, `3-D reconstruction`, `direction of arrival (DOA) estimation`, `power measurement`, `surface defect inspection`, `inertial navigation`.
2. **Layer 2: Front-End Sensor / Instrument Modality (1 term, mandatory!)**
   - e.g., `electrical impedance tomography (EIT)`, `fringe projection profilometry`, `infrared thermography`, `tactile sensors`, `wearable devices`, `channel state information (CSI)`, `kibble balance`, `microwave sensor`.
3. **Layer 3: Core Measurement Stage / Engineering Challenge (1 term, strong bonus!)**
   - e.g., `calibration`, `sensor fusion`, `uncertainty`, `temperature compensation`, `anomaly detection`, `non-invasive methods`, `edge device deployment`.
4. **Layer 4: Core Algorithm / Modeling Method (1 term)**
   - e.g., `deep learning`, `domain adaptation`, `extended Kalman filter`, `self-supervised learning`, `wavelet transform`, `compressed sensing`.

- **Top-Frequency Index Terms Bellwether Across 220 TIM Papers**: `deep learning` (17), `calibration` (5), `electrical impedance tomography` (5), `domain adaptation` (4), `machine learning` (4), `image fusion` (3), `self-supervised learning` (3), `sensor fusion` (3), `semantic segmentation` (3), `image reconstruction` (3), `multi-task learning` (3), `localization` (3), `kibble balance` (3), `3d reconstruction` (3), `extended kalman filter` (3), `inertial navigation` (3), `fringe projection profilometry` (3), `infrared thermography` (2), `wearable devices` (2), `power measurement` (2), `harmonic analysis` (2), `non-invasive methods` (2).

---

## Part 4: Introduction & Related Work — Complete Guide

### 1. Hard Empirical Answer: Should Related Work Be Standalone in TIM? (Clear Dual-Genre Decision Rule!)

Unlike IEEE TGRS (where 75.6% use a standalone Related Work), **IEEE TIM exhibits a highly pragmatic "40/60 split" in top-level organization** (based on 208 papers with parsed level-1 section trees):

| Structural Mode | Share in 208 Papers | Typical Top-Level Section Flow | **Explicit Decision Rule: Which Should Your Paper Use?** |
| :--- | :---: | :--- | :--- |
| **Mode A: Merge into `I. INTRODUCTION`; Section II goes straight to Method / Hardware Design** | **51.9%** (108 papers) | `I. Introduction → II. Methodology / Design → III. Experiments → (IV. Discussion) → V. Conclusion` | **First choice for Sub-Genre B (classical hardware sensing, precision metrology, single-line physical calibration/compensation)!** Also great for compact (10–12 page) algorithmic papers with a clean, single-line literature trajectory. Fold the literature review cleanly into Paragraphs 2–3 of the Introduction (~450–650 words) without bloat! |
| **Mode B: Standalone `II. RELATED WORK` (or `RELATED WORKS`)** | **40.9%** (85 papers) | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → V. Conclusion` (this exact 5-section skeleton alone accounts for 29 papers—#1 in the corpus!) | **Strongly recommended first choice for Sub-Genre A (intelligent visual inspection, SLAM, fault diagnosis/PHM, domain adaptation, multimodal fusion, medical segmentation, deep calibration)!** Whenever you must cross-compare 2–3 distinct technical threads (e.g., "classical calibration vs. deep calibration" + "uncertainty / federated learning"), a standalone section keeps the Introduction crisp and unbloated! |
| **Mode C: Open Section II with `II. SYSTEM MODEL / MEASUREMENT PRINCIPLE / PROBLEM FORMULATION`** | **7.2%** (15 papers) | `I. Introduction → II. System Model / Measurement Principle → III. Proposed Method → IV. Experiments → V. Conclusion` | Ideal for papers heavy on **physical mechanism / error-propagation modeling** (e.g., `TIM_199 SDOA-Net` opens with `II. THE SYSTEM MODEL FOR PRACTICAL DOA`; `TIM_003` opens with `II. TEMPERATURE MEASUREMENT PRINCIPLE OF IRT`; `TIM_204` opens with `II. SYSTEM ARCHITECTURE`). Pin down the sensing forward physics and error terms first, then present the solver in Section III—exceptionally authoritative! |

> **Anti-Error Reminder for Outsiders**: Whether you pick Mode A or Mode B, **NEVER repeat the same batch of citations in both `I. Introduction` and `II. Related Work`!** Under Mode B, keep the Introduction at a **high-level "paradigm-level bottleneck synthesis"** (~200 words), reserve grouped critiques of specific representative methods for Section II, and **end every subsection of Related Work by pivoting back to your paper** (*"Different from the above approaches, our method explicitly..."*).

### 2. Exact Introduction Volume & "Five-Paragraph High-Hit Blueprint"

- **Introduction Word-Count Statistics (`n = 217`)**: Median **1,081 words**, mean **1,135 words**, **golden comfort zone 866–1,332 words** (P10–P90: 733–1,664 words), roughly 12%–14% of the full text (~**1.2–1.6 pages** in two-column IEEE format; avoid exceeding 2.5 pages).
- **Paragraph-by-Paragraph Writing Blueprint**:
  1. **Paragraph 1 (Physical Measurement Background + Sensing Significance, 150–200 words)**: Name the physical measurand, sensor type, and core industrial/medical/navigation application directly (e.g., `TIM_197` opens immediately with IMUs composed of triaxial gyroscopes and accelerometers; `TIM_202` opens with dexterous-hand multimodal tactile perception and piezoelectric/capacitive principles).
  2. **Paragraph 2 (Evolution of Existing Measurement/Algorithmic Paradigms, 200–280 words; expand to 2 paragraphs / ~450–600 words if omitting standalone Related Work)**: Group literature along "classical physics/calibration methods → data-driven/deep-learning methods," giving fair credit to prior contributions.
  3. **Paragraph 3 (Deep Dissection of Practical Measurement Pain Points — The Core Paragraph of the Entire Introduction! 250–350 words + Strongly Recommend Fig. 1 on Page 1–2)**:
     - Avoid vague complaints! Strike 1), 2) (at most 3) directly at **sensor physical errors, environmental interference, operating-condition shifts, missing labels/degradation stages, or real-time bottlenecks**, and explain why prior work cannot patch the root cause (cf. `TIM_006 EviAdapt`, whose Fig. 1 visually contrasts "global alignment causing early-vs.-late misalignment vs. stage-wise alignment").
  4. **Paragraph 4 (Overview of Your Proposed Solution & 1-to-1 Intuition Mapping, 180–230 words)**: Open with `To address the aforementioned challenges, in this article, we propose...`, clearly explaining how each component/design maps **one-to-one** onto Paragraph 3's pain points.
  5. **Paragraph 5 (Explicit Contributions List, 160–220 words) + Optional Paragraph 6 (Paper Organization Roadmap, 50–60 words)**:
     - **Organization Roadmap Rate**: Only **21.7%** of the corpus includes `The rest of this article is organized as follows...` (omit it cleanly if space is tight; include a 50-word roadmap if your paper has >6 sections such as standalone System Model or Discussion).

### 3. How to Write Contributions Like a Top IEEE TIM Paper (With 217-Paper Stats + Real Verbatim Sentences!)

- **Empirical Distribution Across 217 Papers**:
  - **44.2% (96 papers)** use explicit numbered `1), 2), 3)` or bulleted `•` contribution lists (very common in Sub-Genre A);
  - **51.2% (111 papers)** weave contributions implicitly into prose paragraphs (common in Sub-Genre B hardware/metrology papers);
  - **4.6% (10 papers)** use inline narrative transitions (`First, ... Second, ...`).
- **Golden Item Count When Using Explicit Lists (`n = 96`)**:
  - **3 items: 43 papers (44.8%)**
  - **4 items: 37 papers (38.5%)**
  - **Combined 3–4 items = 83.3%!** (2 items feels thin at 3.1%; 5–6 items looks padded and fragmented.)
- **Dissecting High-Quality Published Contribution Sentences (From `verbatims.txt` *(omitted in public release)*)**:
  - **[Exemplar 1 · Problem–Mechanism–Empirical Triple Strike (`TIM_006`, 2025, 3 bullets)]**:
    > • *We propose a stage-wise alignment strategy that aligns sample within the same degradation stage across different domains, effectively addressing the misalignment of degradation stage of incomplete lifecycle data in the target domain.* (Contribution 1: hits Pain Point 1!)
    > • *We introduce a novel evidential uncertainty alignment technique that aligns uncertainty levels between corresponding degradation stages.* (Contribution 2: hits Pain Point 2!)
    > • *We conduct extensive experiments on the C-MAPSS, N-CMAPSS and PHM2010 datasets to demonstrate that our EviAdapt approach significantly outperforms existing state-of-the-art methods in cross-domain RUL prediction, validating the effectiveness of our strategies in practical scenarios.* (Contribution 3: multi-benchmark industrial proof!)
  - **[Exemplar 2 · Bold Lead-in Title + Sensing Physics / Dataset Hard Assets (`TIM_002`, 2025 & `TIM_016`, 2025, numbered list)]**:
    - `TIM_002` frames Contribution 1 as **`1) Chinese Nighttime Traffic Sign Sample Set:`** (highlighting a self-built dataset across 17 cities from dusk to midnight in clear and rainy weather), and Contribution 2 as **`2) High-Resolution Feature Map for Small Object Detection (HRFM-SOD):`** (targeting tiny low-light target blurring).
    - `TIM_016` puts hard metrics right into Contribution 1: **`1) To our best knowledge, this is the first lightweight model that simultaneously completes underwater image enhancement and object detection tasks, with a model size of 33.8M.`** Contribution 2 anchors directly in **underwater physical imaging priors**.
    - `TIM_028` states hard cross-sensor quantitative achievements right in Contribution 1 (`classification accuracies exceeding 98%, with R² values consistently above 0.96 for concentration estimation`).

> **Three Anti-Pitfall Rules for Newcomers Writing Contributions**:
> 1. Prefer **`1) Bold Short Title: Concrete mechanism + which measurement pain point it solves`** (**3 or 4 items** total);
> 2. Never inflate "using a standard MSE loss" or "collecting 50 ordinary photos" into a standalone contribution;
> 3. **Hardware prototypes, field measurements, and lightweight edge deployment are extraordinarily prized standalone contributions at TIM** (e.g., a newly fabricated compact sensor prototype, a targetless field calibration protocol, a multi-city/multi-condition real dataset, or real-time on-device verification on Jetson / Android / FPGA).
