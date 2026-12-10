# Volume 01: AI, Pattern Recognition, Vision, Multimedia, and Computational Intelligence (13 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered IDs**: `#1` TPAMI ★, `#3` TIP, `#4` TEVC, `#5` TCSVT, `#6` TFS, `#15` TAFFC, `#17` TMM, `#19` TNNLS ★, `#36` TETCI, `#37` TVCG, `#63` TCI, `#97` TAI, `#99` TBIOM (**13 journals** total; **TPAMI** and **TNNLS** have dedicated ~220-paper full-text empirical deep-dive corpora in this workspace).

---

## I. Cross-Journal DNA Comparison Table (13 Journals in This Volume)

| ID | Abbreviation | Sponsoring Society | Core Positioning | Standalone Related Work | Theory / Math Depth | Make-or-Break Currency (What Reviewers Value Most) | Typical Length & Genre |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#1** | **TPAMI** ★ | Computer Society | Premier flagship monolith in pattern recognition & vision | Mandatory (78.5%) | Medium-High (19.6% theorems) | Unified underlying principles + large-scale multi-task benchmarks + 80+ authoritative lineage citations | Median 18 pp., 8 tables, 10 figs |
| **#3** | **TIP** | Signal Processing | Crown jewel of image signal modeling & restoration | Standard (~60%) | High (strong physics/math) | Mathematical modeling of image degradation/formation + visual fidelity & theoretical rigor | 12–15 pp., zoomed visual comparisons |
| **#4** | **TEVC** | CIS | #1 top journal in evolutionary computation & metaheuristics | Standard | Medium-High (convergence/theory bonus) | Novel evolutionary/search mechanisms + CEC/DTLZ/WFG statistical tests (Wilcoxon) | 12–15 pp., stats tables & convergence curves |
| **#5** | **TCSVT** | CASS | Top journal in video coding & efficient vision | Standard | Medium (algorithm/efficiency focus) | Spatiotemporal video modeling, rate-distortion (BD-Rate) or edge efficiency trade-offs | 12–14 pp., efficiency/bitrate curves |
| **#6** | **TFS** | CIS | #1 top journal in fuzzy logic & uncertainty systems | Standard | Very High (stability/proofs) | Mathematical proofs for fuzzy inference/control (Lyapunov/approximation) + interpretability | 12–15 pp., theorems & control simulations |
| **#15** | **TAFFC** | CS / CIS et al. | Top journal in affective computing & psychological interaction | Mandatory | Medium (interdisciplinary stats) | Multimodal affective modeling + psychological theory grounding + cross-subject/cross-corpus generalization | 12–15 pp., ethics & confusion matrices |
| **#17** | **TMM** | SPS/CS/CASS/ComSoc | Top journal in multimodal content & media streaming | Mandatory | Medium | **Mandatory cross-modal/multimedia validation** (vision/audio/text/3D synergy) + ablations & visualizations | 12–14 pp., multimodal retrieval/generation |
| **#19** | **TNNLS** ★ | CIS | Flagship in neural networks & learning systems | Mandatory (67.6%) | Medium-High (27.3% theorems) | Neural learning mechanisms + generalization/convergence/stability analysis + `mean±std` robustness | Median 15 pp., 6 tables, 7 figs |
| **#36** | **TETCI** | CIS | Frontier interdisciplinary topics in computational intelligence | Mandatory | Medium | Emerging CI paradigms (federated/LLM/security/evolutionary hybrids) + complete experiments | 11–14 pp., closed-loop frontier scenarios |
| **#37** | **TVCG** | Computer Society | #1 top journal in visualization, graphics & VR/AR | Mandatory | Medium (strong geometry/rendering) | Visual design / rendering speed / novel interaction paradigms + **real case studies & user studies** | 12–16 pp., high-res renders & demo videos |
| **#63** | **TCI** | SPS / CASS / Photonics | Computational imaging & optics-algorithm co-design | Standard | Very High (inverse-problem math) | True physical forward imaging model + inverse reconstruction + **optical hardware / real captures** | 12–15 pp., real-capture reconstructions & residuals |
| **#97** | **TAI** | CIS | Broad-scope AI flagship new journal | Mandatory | Medium | General AI foundations & applied innovation + **mandatory Impact Statement (societal impact)** | 10–14 pp., real-world deployment & trustworthy AI |
| **#99** | **TBIOM** | Biometrics Council | Biometrics & identity science | Mandatory | Medium | Biometric recognition / anti-spoofing / privacy & fairness + **cross-dataset / demographic / unseen-attack tests** | 11–14 pp., ROC/DET/EER curves |

---

## II. Precision Journal-Routing Decision Tree for Close Siblings

```
Does your core contribution fall in Vision / AI / Imaging / Multimedia?
 ├─ Pursuing "grand unified principles" & overwhelming multi-task benchmarks (with 16–20 pp. substance) ──→ #1 TPAMI
 ├─ Core is mathematical/signal modeling of image degradation, denoising, SR, reconstruction, or compression ─→ #3 TIP
 ├─ Core is "optical hardware + inverse reconstruction" co-design (microscopy/MRI/diffraction/light-field) ──→ #63 TCI
 ├─ Core is video coding (VVC/AV1/neural), temporal action/tracking, or high-accuracy/low-compute vision ───→ #5 TCSVT
 ├─ Core is audio/vision/text/3D multimodal alignment, retrieval, editing, generation, or streaming QoE ─────→ #17 TMM
 ├─ Core is biometrics (face/gait/palmprint/iris), Deepfake/liveness PAD, or identity fairness ───────────→ #99 TBIOM
 ├─ Core is human emotion, micro-expression, EEG affect, or cognitive psychology computing ──────────────→ #15 TAFFC
 ├─ Core is graphics rendering, 3D mesh/point-cloud geometry, InfoVis systems, or VR/AR HCI ─────────────→ #37 TVCG
 ├─ Core is neural learning mechanisms (generalization/forgetting/GNN/bounds/dynamical stability) ───────→ #19 TNNLS
 ├─ Core is evolutionary algorithms, many-objective, large-scale, or expensive surrogate optimization ────→ #4 TEVC
 ├─ Core is fuzzy logic, T-S fuzzy control, or interpretable reasoning under uncertainty ─────────────────→ #6 TFS
 └─ Core is frontier interdisciplinary CI or foundation-model applications (with societal impact assessment) → #97 TAI / #36 TETCI
```

---

## III. Deep Panoramic Profiles of All 13 Journals in Volume 01

### `#1` IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) ★ 219-Paper Deep Corpus
- **Positioning & Direct Workspace Access**: Flagship of the IEEE Computer Society, universally recognized as the "#1 monolith" in computer vision and pattern recognition. This workspace contains a full-text empirical analysis of 219 papers and 5 verbatim handbooks—see ``00_overview_and_corpus_stats.md`` and [`01_scientific_problem_formulation.md`](../02_flagship_9_deep_dive/03_IEEE_TPAMI/01_scientific_problem_formulation.md).
- **Reviewer Taste in One Sentence**: Reviewers will not buy single-dataset tuning for incremental gains; they demand **shared domain-level first principles, cross-task/cross-domain unified paradigms, forensic-grade diagnostic insights, and a ≥30% substantive conceptual leap when extending a conference paper**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Paradigm-Unifying Type**: Integrating previously fragmented vision or learning tasks (e.g., unifying segmentation, detection, generation, and 3D understanding) under one mathematical or representational framework.
  2. **Hidden-Bias Diagnosis & Cure Type**: Exposing deep failure mechanisms of existing foundation models or SOTA methods on long-tail distributions, OOD shifts, geometric consistency, or shortcut learning, then proposing a generalizable remedy.
  3. **Landmark Conference-Extension Type**: Elevating a flagship CVPR/ICCV/NeurIPS paper into a milestone via theoretical completeness, cross-modal/cross-task generality, and ultra-large-scale benchmarking.
- **Canonical Structure & Evidentiary Currency**: Empirical medians of **18.0 pages, 13,543 words, 88 references, 10 figures, and 8 tables**; **78.5%** include a standalone Related Work section, **68.0%** use `BrandName: Subtitle` colon titles, **73.1%** include deep ablations, and **68.5%** open-source their code. Conference extensions must include a dedicated `Differences from Conference Version` subsection/paragraph at the end of the Introduction.
- **High-Frequency Rejection Red Lines**: (1) Long page count achieved merely by "bolting together several modules + adding extra tables" (Frankenstein papers); (2) Conference extensions whose delta amounts to "adding one more dataset" without conceptual or theoretical advancement; (3) Missing failure-case diagnostics and computational complexity analyses.
- **Close-Sibling Routing**: Low-level mathematical image signal modeling → **TIP**; video compression/efficiency → **TCSVT**; learning system stability/theory → **TNNLS**.

---

### `#3` IEEE Transactions on Image Processing (TIP)
- **Positioning & Sponsoring Society**: Flagship image processing journal of the IEEE Signal Processing Society (active and healthy). Paired with TPAMI as the twin pillars of vision and imaging, but stamped with the **distinctive mathematical rigor of the Signal Processing Society (SPS)**.
- **Reviewer Taste in One Sentence**: TIP reviewers deeply care that **"an image is fundamentally a 2D/high-dimensional physical and statistical signal"**—your method must be rooted in an explicit mathematical model of image degradation, sampling, frequency/geometry, sparsity, diffusion, or compression, rather than an engineering backbone swap.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physical Degradation Modeling for Restoration & Enhancement**: Real non-uniform blur, low-light noise distributions, underwater/haze scattering, blind super-resolution, and joint degradation-kernel estimation.
  2. **Image/Point-Cloud/3D Compression & Image Quality Assessment (IQA)**: Rate-distortion (R-D) optimal coding, perceptual quality metrics, and Human Visual System (HVS) modeling.
  3. **Theory-Driven Visual Representation, Segmentation, Registration, & Generation**: Embedding variational models, optimal transport, implicit neural representations, diffusion priors, or deep unrolling into image-processing inverse problems.
- **Canonical Structure & Evidentiary Currency**: Typically 12–15 pages; ~60% include a standalone `II. Related Work` (pure mathematical signal-modeling papers often fold it into the Introduction); equation density is noticeably higher than general CV venues (frequently accompanied by optimization derivations or convergence/error bounds). Experiments must include **objective metrics (PSNR/SSIM/LPIPS/FID) + high-res zoomed-in visual comparisons (with error residual maps) + real-world degraded captures + runtime/parameter-count tables**.
- **High-Frequency Rejection Red Lines**: (1) Testing solely on synthetic Gaussian noise or bicubic downsampling without real-world degraded image validation; (2) Visual comparison crops showing no perceptible improvement or introducing obvious artifacts; (3) Lack of mathematical motivation, e.g., grafting generic CV attention blocks onto a restoration backbone.
- **Close-Sibling Routing**: Hardware-optics co-design → **TCI**; high-level semantic general recognition → **TPAMI**; video coding standards & implementation → **TCSVT**.

---

### `#4` IEEE Transactions on Evolutionary Computation (TEVC)
- **Positioning & Sponsoring Society**: The undisputed #1 journal in evolutionary computation and metaheuristic optimization, sponsored by the IEEE Computational Intelligence Society (CIS) (active and healthy), renowned across the optimization community for its review standards and mathematical/experimental rigor.
- **Reviewer Taste in One Sentence**: Flatly rejects "animal-name bio-inspired swarm papers" (e.g., yet another whale/penguin optimizer); reviewers only accept **genuinely new evolutionary mechanisms that reveal search-space geometry and break fundamental bottlenecks in high-dimensional, many-objective, expensive, dynamic, or constrained combinatorial optimization**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Large-Scale / Many-Objective / Complex-Constrained Pareto Front Breakthroughs**: Tackling high-dimensional variable coupling (LSGO), irregular Pareto fronts, and traversing large infeasible regions.
  2. **Data-Driven Surrogate-Assisted Evolutionary Optimization (SAEA)**: Low-sample-complexity surrogate models and acquisition criteria for expensive black-box simulations (aerodynamic design, circuits, HPO/NAS).
  3. **Learning/LLM + Evolutionary Synergy (LLM + EC / Meta-Black-Box Optimization)**: Leveraging learning models or LLMs to automatically evolve heuristic operators, hyper-heuristics, or transfer evolutionary knowledge.
  4. **Theoretical Analysis of Evolutionary Algorithms**: Expected running time bounds, convergence probability proofs, and population-diversity dynamics theorems.
- **Canonical Structure & Evidentiary Currency**: Typically 12–15 pages; standalone `Related Work` or `Background`; methods include clean pseudocode and complexity analysis. Experimental non-negotiables: **authoritative benchmark suites (CEC, DTLZ, WFG, MaF, BBOB) + mean and std over 30 independent runs + non-parametric statistical significance tests (Wilcoxon rank-sum / Friedman test, annotated with `+ / - / ≈`) + at least one real-world engineering optimization case**.
- **High-Frequency Rejection Red Lines**: (1) Inventing a "novel natural organism metaphor" that is mathematically equivalent to a PSO/DE variant (instant desk/fast reject); (2) Failing to run 20–30 independent trials with statistical tests; (3) Comparing only against outdated baselines (e.g., vanilla NSGA-II) while omitting recent 2-year TEVC/TCYB SOTA.
- **Close-Sibling Routing**: Neural learning systems → **TNNLS**; fuzzy logic → **TFS**; control-theoretic & multi-agent cooperative control → **TCYB**.

---

### `#5` IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)
- **Positioning & Sponsoring Society**: Flagship video technology and vision systems journal of the IEEE Circuits and Systems Society (CASS) (active and healthy), known for fast review turnaround and high impact across both video coding and computer vision.
- **Reviewer Taste in One Sentence**: Equally prizes **hardcore video compression and coding standards (H.266/VVC, AV1, neural video coding, point-cloud compression)** and **strong spatiotemporal modeling or efficiency/real-time constrained video understanding, tracking, Re-ID, and lightweight vision systems**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Video, Point-Cloud, & Video Coding for Machines (VCM)**: Reducing BD-Rate while controlling encoding/decoding latency via inter-frame motion estimation, context entropy models, or hardware-friendly transforms.
  2. **Long-Video Spatiotemporal Consistency & Efficient Video Understanding**: Solving temporal flicker, long-range forgetting, and VRAM explosion in video segmentation, tracking, action recognition, and video generation/inpainting.
  3. **Algorithm–System / Compute–Accuracy Pareto Trade-offs**: Pruning, distillation, sparsification, or hardware-friendly vision architectures tailored for edge devices and high-framerate streaming.
- **Canonical Structure & Evidentiary Currency**: Typically 12–14 pages; standalone `II. Related Work`. Video coding papers must include **BD-Rate / BD-PSNR tables, rate-distortion (R-D) curves, and encoding/decoding runtime & complexity analysis**. General vision papers must include **multi-benchmark video SOTA tables, temporal ablations, FPS/FLOPs/Params efficiency comparisons, and cross-frame visualizations**.
- **High-Frequency Rejection Red Lines**: (1) Minor tweaks on static single images with neither a "video/spatiotemporal" dimension nor "circuit/system/compute-efficiency" considerations; (2) Coding experiments not following JVET/CTC Common Test Conditions; (3) Reporting accuracy without inference speed (FPS) or computational overhead.
- **Close-Sibling Routing**: Pure mathematical single-image restoration → **TIP**; audio/text/video cross-modal fusion → **TMM**; pure chip/AI hardware tape-out → **TCASAI / TVLSI**.

---

### `#6` IEEE Transactions on Fuzzy Systems (TFS)
- **Positioning & Sponsoring Society**: The undisputed #1 journal in fuzzy systems and soft computing, sponsored by the IEEE Computational Intelligence Society (CIS) (active and healthy), blending **control-theoretic rigor with interpretable AI DNA**.
- **Reviewer Taste in One Sentence**: Rejects superficial papers that slap "Fuzzy" onto a title as decoration; reviewers demand **rigorous mathematical proofs for fuzzy rules, membership functions, Type-2 fuzzy sets, or T-S fuzzy models (Lyapunov stability, LMI conditions, approximation bounds), or genuine breakthroughs in interpretable decision-making under uncertainty**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **T-S Fuzzy Control & Filtering for Nonlinear Systems**: Deriving less conservative LMI stability/stabilization sufficient conditions under time delays, switching, event-triggering, cyber-attacks, or actuator saturation.
  2. **Interpretable Fuzzy Neural Networks & Deep Fuzzy Systems**: Mitigating the "rule explosion" on high-dimensional data to unify high accuracy with human-readable rules.
  3. **Higher-Order Uncertainty Modeling & Group Decision-Making**: Theoretical foundations of interval Type-2 fuzzy sets (IT2FS), granular computing, and rough fuzzy sets for multi-attribute decision-making and noise-robust learning.
- **Canonical Structure & Evidentiary Currency**: 12–15 pages; control-oriented papers resemble TAC/TCYB (high equation density, extensive `Theorem / Lemma / Proof` blocks, LMI solutions, numerical simulations + inverted pendulum/manipulator examples); learning/decision papers must provide rule counts, interpretability demonstrations, noise robustness, and public-dataset statistical comparisons.
- **High-Frequency Rejection Red Lines**: (1) Adding a casual fuzzy membership layer inside a neural network with neither mathematical proofs nor interpretable rule inspection; (2) Overly conservative LMI stability conditions offering no substantial theoretical improvement over existing lemmas; (3) Missing discussion of rule complexity and computational cost.
- **Close-Sibling Routing**: General neural network theory → **TNNLS**; pure non-fuzzy control theory → **TAC**; evolutionary multi-objective optimization → **TEVC**.

---

### `#15` IEEE Transactions on Affective Computing (TAFFC)
- **Positioning & Sponsoring Society**: The world's #1 flagship in affective computing, jointly sponsored by the IEEE Computer Society and sibling societies (active and healthy), exemplifying **deep convergence between computer science and cognitive psychology**.
- **Reviewer Taste in One Sentence**: Never just "+1% facial expression accuracy"! Reviewers require your problem to be **anchored in psychological theories of emotion (discrete emotions / Valence-Arousal dimensions / cognitive appraisal theory)** and hold up under **cross-subject, cross-cultural, in-the-wild, and ethical/privacy scrutiny**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Multimodal Physiological & Behavioral Affect Fusion**: Jointly modeling modality asynchrony, missingness, and conflict across micro-expressions, vocal prosody, text semantics, and EEG/ECG/GSR physiological signals.
  2. **Subjective Annotation Noise & Individual-Difference Generalization**: Addressing intrinsic inter-rater disagreement, cultural bias, and cross-subject domain shift in affective labels.
  3. **Empathetic Dialogue, Affective Generation, & Human–AI Psychological Intervention**: Empathetic LLM interaction, mental-health screening support, emotion-regulation agents, and real user studies.
- **Canonical Structure & Evidentiary Currency**: 12–15 pages; mandatory `Related Work`. Experimental non-negotiables: **strict subject-independent splitting (LOSO / Subject-Independent Split—never let the same subject appear in both train and test!)**, multimodal ablations, class-imbalanced metrics (UAR/UF1/CCC), confusion matrices, and **ethics/bias/IRB compliance statements**.
- **High-Frequency Rejection Red Lines**: (1) Random dataset splitting causing subject leakage (automatic fatal flaw); (2) Disconnecting from psychology/affective essence by applying generic image classifiers to static expression benchmarks; (3) Ignoring label subjectivity and ethical risks.
- **Close-Sibling Routing**: General multimodal retrieval/generation → **TMM**; clinical EEG neural rehabilitation → **TNSRE**; human–machine cognitive workload & ergonomics → **THMS**.

---

### `#17` IEEE Transactions on Multimedia (TMM)
- **Positioning & Sponsoring Society**: The #1 multimedia flagship jointly sponsored by four core IEEE societies (SPS, CS, CASS, ComSoc) (active and healthy), combining both content-understanding and media-systems lineages.
- **Reviewer Taste in One Sentence**: **"Multimedia / Multimodal" is the primary life-or-death threshold!** Reviewers prize synergistic semantic understanding, cross-modal generation/editing across vision, audio, text, 3D/point clouds, and immersive media (VR/holography), or transmission and Quality of Experience (QoE) optimization for real-world streaming media.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Fine-Grained Cross-Modal Alignment, Retrieval, & Generation**: Text-to-image/video generation, audio-visual synchronization/localization/separation, hallucination mitigation in MLLMs, and fine-grained cross-modal retrieval.
  2. **Multimedia Content Editing, Forensics, & Quality Assessment**: Digital human animation, immersive point-cloud/360° video quality assessment, and multimodal misinformation/deepfake detection.
  3. **Adaptive Multimedia Delivery & Immersive Systems**: Joint Adaptive Bitrate (ABR) and QoE optimization for low-latency live streaming, 360° panoramic video, and volumetric video.
- **Canonical Structure & Evidentiary Currency**: 12–14 pages; mandatory `II. Related Work`; table-dense (5–7 tables). Core evidence: **multimodal complementarity ablations (proving genuine synergy across modalities), cross-modal attention/retrieval visualizations, multi-benchmark SOTA comparisons, and open-source code**; streaming-systems papers require real network trace (e.g., 4G/5G/FCC trace) simulations or testbed measurements.
- **High-Frequency Rejection Red Lines**: (1) Submitting **unimodal pure-image classification/detection** to TMM (frequent desk reject: *"Not sufficiently multimedia-oriented"*); (2) Multimodal fusion limited to naive feature concatenation (`Concat`) without analyzing modality gaps or alignment root causes; (3) Omitting recent 2-year CVPR/ACM MM/TMM baselines.
- **Close-Sibling Routing**: Unimodal low-level image restoration → **TIP**; video coding & pure vision efficiency → **TCSVT**; unimodal unified vision principles → **TPAMI**.

---

### `#19` IEEE Transactions on Neural Networks and Learning Systems (TNNLS) ★ 220-Paper Deep Corpus
- **Positioning & Direct Workspace Access**: Flagship journal on neural networks and learning systems of the IEEE Computational Intelligence Society (CIS). This workspace contains a full-text empirical analysis of 220 papers and 5 handbooks—see ``00_overview_and_corpus_stats.md`` and [`01_scientific_problem_formulation.md`](../02_flagship_9_deep_dive/07_IEEE_TNNLS/01_scientific_problem_formulation.md).
- **Reviewer Taste in One Sentence**: Driven by the dual engines of **"intrinsic learning-system mechanisms + theoretical backing (generalization bounds / convergence / dynamical stability) + multi-benchmark statistical robustness (`mean±std`)"**; serves both as a stronghold for general ML/DL algorithms and as a favored home for spiking neural networks, neurodynamics, and continual/graph/federated learning.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Learning Mechanisms & Pathology Resolution**: Mechanistic analysis and solutions for over-smoothing, catastrophic forgetting, long-tail bias, noisy labels, federated Non-IID drift, and representation collapse.
  2. **Theoretical & Neurodynamical Analysis**: Rademacher complexity / generalization error bounds, optimization convergence rates, or global stability theorems for recurrent, spiking, or time-delay neural networks.
  3. **Novel Neural Architectures & Brain-Inspired Learning**: Graph neural networks, spiking neural networks (SNNs), physics-informed neural networks (PINNs), and parameter-efficient fine-tuning paradigms.
- **Canonical Structure & Evidentiary Currency**: Empirical medians of **15.0 pages, 10,206 words, 59 references, 7 figures, and 6 tables**; **67.6%** include a standalone Related Work section, **27.3%** contain formal theorems, **60.0%** include ablations, and **52.3%** release open-source code, with strong emphasis on multi-seed statistical robustness (31.4% explicitly report `mean±std`) and t-SNE/gradient feature visualizations.
- **High-Frequency Rejection Red Lines**: (1) Pure engineering-trick stacking devoid of mechanistic analysis; (2) Reporting best-of-1-seed results without statistical significance; (3) Validating solely on 1–2 toy datasets (e.g., only MNIST/Cora).
- **Close-Sibling Routing**: Massive unified vision monographs → **TPAMI**; evolutionary optimization → **TEVC**; broad emerging applications & societal impact → **TAI**.

---

### `#36` IEEE Transactions on Emerging Topics in Computational Intelligence (TETCI)
- **Positioning & Sponsoring Society**: Emerging-topics interdisciplinary flagship of the IEEE Computational Intelligence Society (CIS) (active and healthy), welcoming frontier topics and cross-disciplinary intelligent paradigms.
- **Reviewer Taste in One Sentence**: Prizes **"Emerging (frontier novelty)" combined with cross-pollination across the three pillars of computational intelligence (neural networks, evolutionary computation, fuzzy systems)**—such as trustworthy/interpretable/green CI in the LLM era, privacy-preserving federated intelligence, embodied intelligence, and AI for science.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Emerging Security & Trustworthy CI**: Backdoor attacks/defenses, machine unlearning, fairness, robustness, and uncertainty quantification.
  2. **Interdisciplinary Emerging Application Modeling**: Bringing computational intelligence into smart healthcare, renewable energy, industrial digital twins, or bioinformatics while distilling transferable methodology.
  3. **Multi-Paradigm Hybrid Intelligence**: Cross-pillar hybrids such as neuroevolution (evolution + neural), fuzzy + deep representations, and LLM + swarm intelligence.
- **Canonical Structure & Evidentiary Currency**: 11–14 pages; standard AI paper structure (standalone `Related Work`, complete ablations, hyperparameter sensitivity analysis, complexity evaluation, and open-source links). Reviewers expect the Introduction to clearly justify *"why this is a genuinely emerging frontier problem rather than an old problem in new clothes."*
- **High-Frequency Rejection Red Lines**: (1) Both topic and method belong to a decade-old classical problem without an "Emerging" angle; (2) Pure application case report lacking CI-level methodological innovation; (3) Outdated experimental baselines.
- **Close-Sibling Routing**: Deep neural theory → **TNNLS**; broad AI & societal impact → **TAI**; pure classical evolutionary benchmarking → **TEVC**.

---

### `#37` IEEE Transactions on Visualization and Computer Graphics (TVCG)
- **Positioning & Sponsoring Society**: The world's #1 journal in computer graphics, visualization, and VR/AR (CCF-A, deeply tied to IEEE VIS / IEEE VR / ISMAR), sponsored by the IEEE Computer Society (active and healthy).
- **Reviewer Taste in One Sentence**: **A trinity of "visual insight, real-time rendering aesthetics, and human interaction experience"!** Pure algorithmic metric gains fall far short at TVCG—you must prove your visualization, graphics, or VR technique demonstrably enhances human comprehension of complex data, rendering realism, or immersive interaction efficiency.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Visual Analytics Systems**: Novel visual encodings and interactive exploration systems for high-dimensional scientific data, LLM internals (XAI Viz), or urban/financial/biological multi-dimensional datasets.
  2. **Real-Time Rendering & Geometry Processing**: Real-time editing and physics simulation for NeRF / 3D Gaussian Splatting (3DGS), ray tracing, mesh parameterization, and photorealistic material modeling.
  3. **VR/AR/MR Perception & Spatial Interaction**: Cybersickness mitigation, redirected walking, multisensory spatial interaction, virtual-real photometric consistency, and collaborative XR.
- **Canonical Structure & Evidentiary Currency**: 12–16 pages; places extreme weight on **high-caliber visual presentation (a compelling Teaser figure + crisp renders/UI screenshots + companion demo video)**. Visualization and XR papers are almost **required to pair a "domain-expert Case Study + controlled quantitative User Study (with NASA-TLX/SUS scales and ANOVA/t-test significance)"**; graphics papers must report real-time frame rates (ms/FPS), VRAM footprint, and physical error maps.
- **High-Frequency Rejection Red Lines**: (1) Visualization papers that merely showcase a custom UI **without systematic visual-design rationale, expert interviews, and user evaluation**; (2) Cluttered figures or jarring color palettes inside the paper itself (a cardinal sin to TVCG reviewers); (3) Graphics papers missing quantitative real-time rendering comparisons.
- **Close-Sibling Routing**: Pure computer vision recognition/understanding → **TPAMI**; haptic hardware & force-feedback psychophysics → **ToH**; human-machine cognitive workload & ergonomics → **THMS**.

---

### `#63` IEEE Transactions on Computational Imaging (TCI)
- **Positioning & Sponsoring Society**: Flagship computational imaging journal led by the IEEE Signal Processing Society in partnership with CASS/EDS/Photonics (active and healthy), combining **physical optics depth with hardcore inverse-problem reconstruction math**.
- **Reviewer Taste in One Sentence**: **"Computational Imaging = Physical Forward Imaging System + Computational Inverse Reconstruction (and ideally Hardware–Software Co-design)"!** Pure image post-processing detached from physical imaging mechanics does not belong at TCI.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **End-to-End Optical Co-design**: Jointly optimizing metasurfaces, diffractive optical elements (DOEs), or coded-aperture phase masks alongside backend reconstruction networks to surpass conventional camera limits in depth-of-field, spectrum, or resolution.
  2. **Physics-Prior-Driven Inverse Reconstruction**: Solving ill-posed inverse problems in CT/MRI/ultrasound, lensless imaging, non-line-of-sight (NLOS) imaging, holography/phase retrieval, and snapshot compressive hyperspectral imaging (CASSI) via Plug-and-Play, deep unrolling, or diffusion priors.
  3. **Novel Physical Sensing Modeling**: Exact noise statistics and reconstruction theory for single-photon avalanche diodes (SPADs), event cameras, and quantum imaging.
- **Canonical Structure & Evidentiary Currency**: 12–15 pages; Section II typically goes straight to the **exact physical forward model $y = \mathcal{A}(x) + n$** (including Point Spread Function PSF, system calibration, and noise statistics). Core evidence: **simulation validation + real optical benchtop prototype captures (Real Experimental Data / Prototype Measurements) + system calibration mismatch analysis**.
- **High-Frequency Rejection Red Lines**: (1) Taking off-the-shelf RGB photos for super-resolution/denoising/segmentation with zero physical imaging system or sensor forward model (instant reject—send to TIP); (2) Idealized simulations only, lacking real physical acquisitions or discussion of calibration model mismatch.
- **Close-Sibling Routing**: Pure clinical medical imaging diagnosis → **TMI**; general natural image restoration → **TIP**; spaceborne remote-sensing imaging → **TGRS**.

---

### `#97` IEEE Transactions on Artificial Intelligence (TAI)
- **Positioning & Sponsoring Society**: Broad-scope AI flagship launched in 2020 by the IEEE Computational Intelligence Society (CIS) (active and rapidly rising), spanning the full spectrum from foundational AI theory to vertical real-world deployment.
- **Reviewer Taste in One Sentence**: Emphasizes **"AI methodological rigor + real-world value + transparent societal and engineering impact assessment"**; a signature mandatory section in TAI's official template is the **`Impact Statement` (120–150 words)**, requiring authors to directly confront technical value and potential societal risks.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Foundation Models & Efficient/Trustworthy AI**: LLM alignment, retrieval augmentation, lightweight inference, causal reasoning, explainable AI (XAI), and AI safety governance.
  2. **Interdisciplinary AI for Science / Industry**: Deep deployment of modern AI into healthcare, energy, manufacturing, climate, and finance while solving domain-specific low-data, reliability, or interpretability pain points.
  3. **Multi-Agent & Autonomous Decision Systems**: Reinforcement learning, multi-agent coordination, embodied planning, and human–AI collaborative intelligence.
- **Canonical Structure & Evidentiary Currency**: 10–14 pages; mandatory standalone `Related Work` and **TAI's dedicated `Impact Statement` box**; experiments emphasize cross-dataset generalization, ablations, computational efficiency, and reproducibility (full code and hyperparameter disclosure).
- **High-Frequency Rejection Red Lines**: (1) Omitting the `Impact Statement` or writing empty hype slogans; (2) Thin wrapper scripts calling external APIs without generalizable AI algorithmic or systems methodology; (3) Missing modern SOTA comparisons and statistical ablations.
- **Close-Sibling Routing**: Neurodynamics & theoretical bounds → **TNNLS**; massive vision monographs → **TPAMI**; tech ethics, policy, & socio-technical studies → **TTS**.

---

### `#99` IEEE Transactions on Biometrics, Behavior, and Identity Science (TBIOM)
- **Positioning & Sponsoring Society**: Dedicated biometrics and identity science flagship sponsored by the IEEE Biometrics Council (active and healthy), anchored by the core IJCB/BTAS biometrics research community.
- **Reviewer Taste in One Sentence**: **"Identity authentication security, robustness, anti-spoofing, and demographic fairness" are the absolute core**—all vision, speech, gait, or behavioral modeling must directly serve **identity verification/recognition, Presentation Attack Detection (PAD/Deepfake), or behavioral identity understanding**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Unconstrained Biometric Recognition**: Occluded, cross-age, or low-resolution face recognition; long-range gait; and emerging or cross-modal biometrics (iris, palmprint, vein, ECG).
  2. **Presentation Attack Detection (PAD) & Deepfake Anti-Spoofing**: Zero-shot generalization against unseen mask materials and cross-generator synthetic forgeries (Diffusion/GAN).
  3. **Biometric Privacy Protection & Fairness (Bias & Fairness)**: Cancelable biometrics, homomorphic encrypted matching, and error equalization across gender, race, and age demographics.
- **Canonical Structure & Evidentiary Currency**: 11–14 pages; mandatory `Related Work`. Non-negotiable evidence: **biometric-specific evaluation protocols and metrics (TAR@FAR=1e-4/1e-5, EER, HTER, ACER, ROC/DET curves) + strict cross-dataset / leave-one-attack-out protocols + demographic fairness bias analysis**.
- **High-Frequency Rejection Red Lines**: (1) Reporting 99.9% accuracy solely under intra-dataset / known-attack protocols without cross-dataset, cross-sensor, or unseen-attack generalization tests; (2) Ignoring standard biometric metrics (reporting only classification Accuracy without FAR/FRR/EER); (3) Neglecting ethical compliance and licensing of sensitive facial/biometric datasets.
- **Close-Sibling Routing**: Cryptographic forensics & general information security → **TIFS**; generic visual representations → **TPAMI**; affective psychology computing → **TAFFC**.
