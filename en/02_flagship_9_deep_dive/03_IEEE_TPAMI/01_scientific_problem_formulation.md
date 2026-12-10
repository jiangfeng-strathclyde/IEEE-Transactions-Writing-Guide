# In-Depth Guide to Scientific Problem Formulation and New Problem Entry Points for IEEE TPAMI

> **Why Is This the Longest and Highest-Value Core Document in the Entire Suite?**
> After closely reading 219 IEEE TPAMI papers published in 2024–2026, one crystal-clear fact emerges: **When submitting to an ordinary journal, "bumping accuracy by two points + stitching together two new modules" might get you through; at IEEE TPAMI, however, reviewers and Associate Editors (AEs) have already decided 80% of your acceptance probability by the time they finish reading the first 1.5 pages (Abstract + Introduction).**
> A TPAMI reviewer always keeps one measuring stick suspended in mind: **"Does this paper introduce a 'deep scientific problem and generalizable principle' that can endure as community consensus, or is it merely a 'narrow-scenario engineering patch' fit only for a workshop and forgotten six months later?"**
> Using plain, accessible language paired with real benchmark exemplars from the 219-paper corpus, this guide walks beginners step by step through avoiding TPAMI-specific rejection traps, building journal-grade scientific problems via a five-step logic chain, and finding your own entry angle from 7 high-acceptance paradigms.

---

## 1. First Dismantle 4 Fatal "Pseudo-Problem / Pseudo-Extension" Traps Specific to IEEE TPAMI

Many authors (even veterans with several CVPR/ICCV papers) suffer *Reject* or *Desk Reject* at TPAMI—not because they lack experiments, but because they step into one of the four "pseudo-problem traps" that TPAMI abhors most:

| Pseudo-Problem / Pseudo-Extension Framing (Instantly Killed by TPAMI Reviewers) | Why It Inevitably Fails at TPAMI | How to Upgrade It into a TPAMI-Grade Real Scientific Problem |
| :--- | :--- | :--- |
| **Trap 1: "Quantity Over Substance" Conference Pseudo-Extension**<br>*"We took our previous CVPR paper, ran 2 extra datasets, drew 4 more figures, added 1 standard loss term, and submitted it to TPAMI."* | **Directly violates TPAMI's famous "30%+ Substantive Journal Extension" red line!** TPAMI explicitly stipulates that extending a conference paper is never about padding the word count by 30%; it demands a qualitative leap in **core principles, architectural generality, theoretical depth, or genuinely new problem dimensions**. | Follow corpus exemplars like `UniDepthV2` (`TPAMI_013`), `UniMatch V2` (`TPAMI_019`), and `HAC++` (`TPAMI_034`): **dare to overturn and simplify your own prior conference design**, introducing a new core mechanism (e.g., simplifying complex coupling into a faster, generalizable architecture, upgrading to a foundation-model paradigm, adding a genuinely new task like "depth → joint depth + surface normal", or supplying rigorous mathematical proofs). |
| **Trap 2: "Narrow-Task Leaderboard Patch" Pseudo-Problem**<br>*"On niche dataset XX, existing methods reach only 81.2% accuracy; we designed three dedicated modules and pushed it to 82.9%."* | Lacks **conceptual generality and underlying mechanistic insight**. TPAMI's readership spans the entire CV/PR/ML community; if a design only gains 1 point on one small dataset via hyperparameter tuning and becomes useless on another task, reviewers will immediately issue *"narrow scope, ad-hoc design, limited archival value"*. | You must **abstract the problem one level higher**: instead of asking "how to squeeze 1 more point on this dataset," ask "**what is the shared failure mechanism underlying this entire class of tasks (e.g., all dense prediction, all monocular 3D geometry, all non-convex deep optimization, all streaming continual learning)?**" For example, `FreqFusion` (`TPAMI_217`) unifies semantic segmentation, object detection, instance segmentation, and panoptic segmentation from a single frequency-domain perspective! |
| **Trap 3: "Buzzword Stitching Without Pain Points" Pseudo-Problem**<br>*"Nobody has applied Diffusion / Mamba / LLM / 3DGS to task XX yet, so we combine them for the first time."* | Mistakes "chasing the latest architectural buzzword" for a scientific problem. TPAMI reviewers strongly dislike "Lego-style concatenation" lacking causal derivation; they will ask: *"Why couldn't the original architecture be applied directly? What new mechanism does your modification reveal?"* | You must first conduct **deep mechanistic diagnosis (Diagnostic Exposure)**: precisely expose the underlying breakdown encountered when directly transferring the trending tool (e.g., `ViewCrafter` pinpoints that video diffusion models lack precise camera pose control and frame-by-frame inpainting causes occlusion inconsistency; `Octree-GS` shows that 3DGS renders all Gaussians at zoomed-out large-scale views, causing capacity waste and aliasing). |
| **Trap 4: "Black-Box Tricks While Evading Theory or Evaluation Fairness"**<br>*"We invented an empirical formula / heuristic sampler that works better in experiments, though we don't know why, nor did we compare against strong recent baselines under a unified protocol."* | TPAMI prizes **archival scientific understanding**. Whether through theoretical proofs (19.6% of our corpus contain formal theorems) or systematic mechanistic diagnostics / fair-protocol audits (e.g., `CIL_Survey` exposes memory-budget unfairness), TPAMI demands to see **"Why it works"** and **"When it breaks."** | Use controlled diagnostic experiments (spectral visualization, gradient variance decomposition, controlled synthetic tests), mathematical convergence / error-bound analysis, or unified fair evaluation protocols to turn "alchemical gains" into **reproducible, transferable scientific laws**. |

---

## 2. The TPAMI Scientist's "Five-Step Problem Formulation Logic Chain"

Deconstructing our 219 TPAMI articles (covering generalist foundation models, conference-to-journal magnum opus extensions, theoretical ML, and authoritative surveys) reveals that nearly every high-impact TPAMI paper strictly follows the same **"Five-Step Progressive Logic Chain"**:

```
[Step 1: Anchor on a Fundamental Intelligence / Vision Bottleneck]
   Frame the problem at the level of core CV / PR / ML capabilities (e.g., cross-camera zero-shot
   metric 3D recovery, universal feature fusion for dense prediction, efficient optimization of general
   deep models, open-world continual learning, high-order feature interaction),
   never confining yourself to a closed toy scenario.
        │
        ▼
[Step 2: Deep Diagnostic or Theoretical Dissection Exposing Root Causes of Mainstream Paradigms] ★ The TPAMI Watershed!
   Do not merely state "existing methods have low accuracy"; instead, from [mathematical / geometric /
   frequency-domain / information-theoretic / protocol] dimensions, precisely reveal why prior mainstream
   paradigms hit a wall at the root:
   • Geometric root cause: Different camera intrinsics induce scale ambiguity in monocular depth (Metric3D v2)
   • Frequency root cause: Standard upsampling + addition causes intra-class high-freq noise + boundary high-freq loss (FreqFusion)
   • Statistical root cause: Fixed preset FDR thresholds cannot adapt to data-driven post-hoc utility trade-offs (PH-CS)
   • Structural root cause: Unstructured 3D Gaussian point clouds lack spatial context, limiting compression ratio (HAC++)
        │
        ▼
[Step 3: Propose a "Unified Principle" or "Generalizable New Paradigm"]
   Rather than applying 5 scattered patches, strike at the root with one highly distilled,
   elegant, plug-and-play unified core principle
   (e.g., Canonical Camera Space Transformation CSTM, adaptive low-pass/high-pass frequency filtering,
   Nesterov Momentum Estimation NME, structured hash-grid anchor context, multimodal in-context instruction tuning).
        │
        ▼
[Step 4: Decompose Structurally into Concise, Orthogonal, Verifiable Mechanisms]
   Ensure each core mechanism maps strictly to one root cause from Step 2; if it is a conference
   extension, clearly demonstrate how "subtraction / unification" achieves something simpler, faster,
   and stronger than the conference original.
        │
        ▼
[Step 5: Ironclad Cross-Task / Cross-Benchmark / Cross-Scale / Zero-Shot Validation]
   Prove your principle does not "overfit a single benchmark":
   • Multi-task mastery (e.g., detection + segmentation + panoptic, or vision + language + RL);
   • Zero-shot in-the-wild generalization and downstream feedback (e.g., empowering SLAM / 3DGS);
   • Theoretical bound verification (e.g., matching non-convex optimization lower bound O(ε^{-3.5})) or full-dimensional ablations and efficiency trade-offs.
```

---

## 3. Deep Dissection: "7 High-Acceptance New Problem Entry Paradigms" at IEEE TPAMI (With Real Cases from the 219-Paper Corpus)

This is the core **"TPAMI Problem-Cracking Toolbox"** of the entire manual. Whether you work on vision architectures, foundation models, 3D generation, remote-sensing/medical cross-domain tasks, or statistical machine learning theory, mapping your idea onto the **7 empirical paradigms** below will immediately elevate an ordinary idea to TPAMI caliber.

---

### Paradigm 1: Cross-Task Low-Level "Microscopic Mechanism Re-Diagnosis" (First-Principles Diagnostic Rethinking)
> **Core Idea**: Pick a ubiquitous "foundational old module" that the entire field uses every day without question (such as FPN feature fusion, Neck, optimizer, upsampling, or Dropout). Perform a thorough "microscopic autopsy" using **frequency analysis, high-order graph theory, gradient decomposition, or information theory** to expose an underlying pathology nobody had clearly seen, and then propose a **plug-and-play, unified general module** that sweeps multiple downstream tasks.

- **Corpus Exemplar 1A**: *Frequency-Aware Feature Fusion for Dense Image Prediction* (`FreqFusion`, IEEE TPAMI 2024, `TPAMI_217`, 18 pages, 15 figures, 15 tables, 101 refs)
  - **Conventional Habit**: Almost all dense prediction models (segmentation/detection/instance/panoptic) use "bilinear/nearest-neighbor upsampling + element-wise addition/concatenation" for deep-shallow feature fusion (FPN).
  - **Microscopic Root-Cause Diagnosis (Showstopper!)**: From a **frequency-domain perspective**, the authors diagnose two chronic ailments silently introduced by standard feature fusion: (1) fused features fluctuate sharply inside object interiors, where interfering high-frequency components trigger **intra-category inconsistency**; (2) downsampling loses precise high-frequency components along object edges, causing **boundary displacement** and blurriness.
  - **Unified General Solution**: Proposes three frequency-native components—Adaptive Low-Pass Filter generator (ALPF, suppressing intra-object high-frequency noise), Offset Resampler (correcting large-area inconsistencies and thin boundaries), and Adaptive High-Pass Filter generator (AHPF, restoring exact edge high frequencies).
  - **Why It Hits TPAMI Dead Center**: Clean principle, crystal-clear physical/signal-processing intuition, and plug-and-play gains across **semantic segmentation, object detection, instance segmentation, and panoptic segmentation**!
- **Corpus Exemplar 1B**: *Hyper-YOLO: When Visual Object Detection Meets Hypergraph Computation* (`Hyper-YOLO`, IEEE TPAMI 2024, `TPAMI_211`, 16 pages, 5 figures, 8 tables)
  - **Root Diagnosis**: Traditional YOLO Necks (e.g., PANet) are restricted to **pairwise fusion between adjacent scales**; even improved Gold-YOLO's cross-layer gather-and-distribute remains trapped in pairwise grid interactions, failing to capture **high-order correlations** across feature map levels and spatial locations.
  - **Unified Solution**: Projects visual feature maps into a semantic space to construct hypergraphs, proposing `HGCSCS` (Hypergraph Computation Semantic Collecting and Scattering) and 5-scale `HyperC2Net`, breaking grid topology limits to achieve a +9% to +12% APval leap on COCO for small models.
- **How You Can Apply It**: Stare at the foundational operator every model in your subfield calls by default (upsampling, attention aggregation, pooling, normalization, feature fusion, loss function) and ask: **From frequency, geometry, gradient-flow, or high-order topology perspectives, what information is it silently corrupting?**

---

### Paradigm 2: Domain / Geometric Generalist Foundation Model Breaking "Specialist Model Silos" (Generalist Foundation Model & Scaling)
> **Core Idea**: Vision and NLP have entered the foundation-model era, yet a crucial physical dimension or specialized modality (such as **true-scale 3D geometry, hyperspectral remote sensing, multimodal medicine, or graph structures**) remains stuck in "one model per dataset" or "only learning relative relations without recovering true physical quantities." You elevate the problem to **building the first/unified generalist foundation model for that dimension**, where the central scientific challenge lies in overcoming the **fundamental physical/modal bottleneck blocking data scaling**.

- **Corpus Exemplar 2A**: *Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation* (IEEE TPAMI 2024, `TPAMI_212`, 33 pages, 16 figures, 13 tables, 134 refs)
  - **Why Couldn't Monocular Metric 3D Foundation Models Be Trained Before?** The authors pinpoint two fundamental barriers: (1) **Metric depth is blocked by "camera ambiguity"**—when mixing data from thousands of cameras with different focal lengths and intrinsics, identical image sizes correspond to completely different metric depths, forcing prior work to settle for affine-invariant depth that cannot recover real scale; (2) **Surface normals suffer from "extreme annotation scarcity"**, lacking tens of millions of high-quality normal labels.
  - **Unified Breakthrough Principles**: ① Introduces the **Canonical Camera Space Transformation Module (CSTM)**, mapping arbitrary camera models into a unified canonical camera space to eliminate scale ambiguity, enabling stable joint training across **16 million images from thousands of cameras**; ② Proposes a **joint depth-normal optimization module** that distills geometric relations from massive depth data to nourish surface normal learning.
  - **TPAMI-Grade Definitive Validation**: Not only tops **16 zero-shot and non-zero-shot depth & normal benchmarks** (surpassing Marigold and DepthAnything), but directly plugs into downstream real-world problems such as eliminating scale drift in monocular SLAM!
- **Corpus Exemplar 2B**: *SpectralGPT: Spectral Remote Sensing Foundation Model* (IEEE TPAMI 2024, `TPAMI_208`, 16 pages, 10 figures, 7 tables)
  - **Core Bottleneck**: Existing foundation models are almost exclusively tailored to 3-channel RGB natural images; when confronting multi-/hyperspectral remote sensing data, they fail to handle **variable spatial sizes, variable resolutions, variable temporal phases, and 3D spatial-spectral tightly coupled sequences**.
  - **Unified Breakthrough**: Builds the first 3D generative pretrained Transformer for spectral remote sensing (600M+ parameters, progressively trained on million-scale spectral imagery), leveraging 3D tokenization and multi-target spectral sequence reconstruction to sweep four downstream tasks: single-label/multi-label classification, semantic segmentation, and change detection.
- **Corpus Exemplar 2C**: *Otter: A Multi-Modal Model With In-Context Instruction Tuning* (`TPAMI_002`, 2025) & *Mini-Gemini: Mining the Potential of Multi-Modality Vision Language Models* (`TPAMI_003`, 2025)
  - **Core Breakthrough**: `Otter` seizes on the blind spot where multimodal instruction tuning focused solely on single-image single-turn instructions while neglecting **image-text in-context examples**, jointly releasing the model and the 3M-scale `MIMIC-IT` dataset; `Mini-Gemini` tackles the ultimate academic challenge of approaching GPT-4/Gemini under manageable compute via a triad of "dual vision encoders boosting high-res detail without increasing token count + high-quality data + Any-to-Any generation."

---

### Paradigm 3: Conference Flagship's "Subtraction-Distillation + Dimensional Leap" Journal Magnum Opus (Conference-to-TPAMI Magnum Opus Extension)
> **Core Idea**: This is IEEE TPAMI's signature, high-success golden track (25 papers in our corpus explicitly carry `V2 / ++` in the title alone!). Never slap Band-Aids onto an old conference paper; instead, look back at your own top-conference flagship paper with **one year of hindsight from a higher vantage point**:
> 1. **Where was the old design overly convoluted?** — Perform "subtraction & simplification" via a cleaner principle (fewer parameters, faster inference, higher accuracy);
> 2. **Where was it bound by outdated assumptions?** — Upgrade it to next-generation backbones (e.g., comprehensively re-architecting from ResNet to DINOv2 / SAM vision foundation models);
> 3. **Where did unresolved hidden dimensions remain?** — Complete new mechanisms (e.g., intra-anchor + inter-anchor context compression breaking 100×) and exhaustive cross-benchmark, cross-backbone analyses.

- **Corpus Exemplar 3A**: *UniDepthV2: Universal Monocular Metric Depth Estimation Made Simpler* (IEEE TPAMI 2025, `TPAMI_013`, 14 pages, 12 tables, 90 refs)
  - **How to Elegantly Extend CVPR's `UniDepth`?** In the Introduction, the authors candidly and incisively note that although the conference version topped 10 zero-shot datasets and KITTI, the coupling between its camera and depth modules was overly complex with notable computational overhead. The TPAMI version `UniDepthV2` directly **restructures and simplifies the camera-depth connection architecture**, achieving **"Made Simpler, significantly faster and lighter, while outperforming V1 across the board"**—this "anti-bloat, subtract-yet-soar" upgrade is a favorite among TPAMI reviewers!
- **Corpus Exemplar 3B**: *UniMatch V2: Pushing the Limit of Semi-Supervised Semantic Segmentation* (IEEE TPAMI 2025, `TPAMI_019`, 18 pages, 18 tables, 134 refs)
  - **How to Extend Highly-Cited CVPR'23 `UniMatch`?** The authors sharply puncture the collective inertia of the entire semi-supervised segmentation (SSS) community: **"Even though we have entered the era of strong vision foundation models, why do almost all SSS papers still cling to outdated ResNet + ImageNet-1K pretraining and over-saturated Pascal/Cityscapes benchmarks?"** On that basis, V2 delivers a triple qualitative extension: (1) re-examines and refreshes the entire SSS benchmark paradigm with DINOv2; (2) unifies V1's separated feature-level and input-level perturbations into a single learnable stream and proposes **Complementary Dropout** to strengthen dual-stream training; (3) conducts exhaustive analysis across 4 major datasets, 5 heterogeneous vision encoders (ResNet/DINOv2/SAM/MiT/BEiT), and frozen/fine-tuning protocols.
- **Corpus Exemplar 3C**: *HAC++: Towards 100X Compression of 3D Gaussian Splatting* (IEEE TPAMI 2025, `TPAMI_034`, 18 pages, 12 tables)
  - **How to Extend ECCV'24 `HAC`?** Targeting the goal of pushing unstructured 3D Gaussian compression to the **100×** frontier, atop the original cross-hash-grid anchor context, it introduces an **Intra-anchor Context model**, neural-predicted Adaptive Quantization step refinement (AQM), and adaptive offset mask pruning, ultimately achieving an **average >100× (up to 122.5×) compression ratio** across 5 datasets with equal or superior fidelity!

---

### Paradigm 4: Rigorous Mathematical Theory-Driven "Classic Assumption Breaking" (Rigorous Theory & Assumption Relaxation)
> **Core Idea**: In optimization algorithms, statistical inference, federated learning, graph neural networks, or uncertainty quantification, prior methods have long been constrained by an **overly restrictive theoretical assumption or suboptimal convergence bound**. You first mathematically prove the theoretical bottleneck or assumption breakdown of existing methods, then design a new algorithm combining **rigorous finite-sample / convergence guarantees (Theorem + Proof) with strong empirical performance**. In our corpus, **19.6% (43/219 papers)** include formal Theorems/Lemmas—an enduring hardcore ace track at TPAMI!

- **Corpus Exemplar 4A**: *Adan: Adaptive Nesterov Momentum Algorithm for Faster Optimizing Deep Models* (IEEE TPAMI 2024, `TPAMI_218`, 29 pages, **11 theorems**, 24 equations)
  - **Real Pain Point**: Deep learning has long suffered from the dilemma of "switching architectures forces costly trial-and-error optimizer selection" (CNNs favor SGD, Transformers favor AdamW, large batches require switching to LAMB), incurring huge compute waste.
  - **Core Mathematical Ingenuity**: Re-derives classical Nesterov acceleration to propose Nesterov Momentum Estimation (NME) **without computing an extra gradient at the extrapolated point**, seamlessly embedding it into adaptive first-/second-moment estimation.
  - **Theory + Empirical Double Knockout**: ① Rigorously proves that `Adan` finds an $\epsilon$-approximate first-order stationary point in non-convex stochastic optimization with **$O(\epsilon^{-3.5})$** stochastic gradient complexity, **matching the best-known theoretical lower bound**; ② Sweeps vision (ResNet/ConvNeXt/ViT/Swin/MAE/DETR), language (GPT-2/BERT/Transformer-XL), and RL, matching or surpassing domain-specific SOTA optimizers in **50% of the training epochs**, while scaling cleanly to 1k–32k ultra-large batches!
- **Corpus Exemplar 4B**: *Beyond Fixed False Discovery Rates: Post-Hoc Conformal Selection With E-Variables* (IEEE TPAMI 2026, `TPAMI_189`, 19 pages, **5 theorems**, 78 equations)
  - **Broken Classic Statistical Assumption**: Traditional Conformal Selection (CS) requires users to **rigidly fix the target False Discovery Rate (FDR) threshold before seeing the data**; in real drug discovery, genomics, and neuroimaging, however, researchers need to inspect test statistic distributions and downstream budgets first and flexibly trade off selection size vs. error rate post-hoc.
  - **Theoretical Breakthrough**: Proposes Post-Hoc Conformal Selection (`PH-CS`) built on conformal e-variables and the e-BH procedure, generating full candidate paths and data-driven FDP estimates, rigorously establishing **finite-sample distribution-free post-hoc reliability upper-bound theorems**, and generalizing to broader risk control.

---

### Paradigm 5: Taming Large-Scale Generative Priors With Explicit Geometry / Physics / Structure
> **Core Idea**: Web-scale pretrained generative models (image/video diffusion models, LLMs, VLMs) possess astonishing world priors, yet they remain "purely probabilistic black boxes" prone to hallucination and drift on **exact 3D geometry, camera pose control, physical consistency, large-scale real-time rendering, or fine-grained motion control**. TPAMI deeply appreciates paradigm designs that **"deeply couple explicit 3D/physical/hierarchical structures with large-scale generative priors."**

- **Corpus Exemplar 5A**: *ViewCrafter: Taming Video Diffusion Models for High-Fidelity Novel View Synthesis* (IEEE TPAMI 2025, `TPAMI_007`, 13 pages, 9 figures, 4 tables, 81 refs)
  - **Dual Limitation**: NeRF and 3D-GS rely heavily on dense multi-view captures; meanwhile, single-image/sparse-view diffusion models are either restricted to single objects without exact camera control, or rely on "depth unprojection + per-view inpainting" that induces severe cross-view inconsistency in occluded regions.
  - **Taming Strategy**: Tightly couples **coarse 3D geometric cues from explicit point-cloud reconstruction** with **world-level temporal generative priors native to video diffusion models**, enabling high-fidelity generalizable novel view synthesis with exact camera pose control; paired with iterative expansion + camera trajectory planning algorithms, it directly powers real-time 3D-GS reconstruction from single/sparse images and scene-level text-to-3D.
- **Corpus Exemplar 5B**: *Octree-GS: Towards Consistent Real-Time Rendering With LOD-Structured 3D Gaussians* (IEEE TPAMI 2025, `TPAMI_005`, 16 pages, 13 figures, **31 tables**)
  - **Underlying Geometric Contradiction**: When zooming out on large-scale urban scenes, vanilla 3D-GS blindly renders every Gaussian primitive regardless of projected pixel size, wasting compute and destroying multi-scale visual consistency.
  - **Structural Breakthrough**: Introduces classical graphics **Level-of-Detail Octree hierarchy (LOD-Structured Octree)** to dynamically select Gaussians at the appropriate hierarchy level per viewing distance, simultaneously achieving large-scale consistent real-time rendering and fine detail fidelity.
- **Corpus Exemplar 5C**: *MotionDiffuse: Text-Driven Human Motion Generation With Diffusion Model* (IEEE TPAMI 2024, `TPAMI_204`, 16 pages)
  - **Pain Point**: Prior text-to-motion methods largely learned deterministic mappings (lacking diversity) and supported only single short prompts, unable to exert fine-grained control over distinct body parts or time-varying composite instructions.
  - **Paradigm Breakthrough**: Pioneers diffusion models for text-driven human motion generation, simultaneously realizing **probabilistic diversity, high-fidelity synthesis, and multi-level controllability across body parts and arbitrary temporal intervals**.

---

### Paradigm 6: Continual, Open-World, and Multi-Modal Unification Breaking "Forgetting / Silos / Degradation" (Lifelong, Open-World & Multi-Modal Unification)
> **Core Idea**: The static closed-world IID assumption is collapsing. When models confront **streaming new classes, open vocabularies, missing modalities, unknown category discovery, or a single model accommodating multiple sensor modalities**, breaking catastrophic forgetting and modal silos between "preserving existing priors" and "absorbing new knowledge" remains a perennially high-citation TPAMI stronghold.

- **Corpus Exemplar 6A**: *Learning Without Forgetting for Vision-Language Models* (`PROOF`, IEEE TPAMI 2025, `TPAMI_022`, 15 pages, 114 refs)
  - **Pain Point**: Fine-tuning pretrained VLMs to adapt to streaming new categories easily triggers catastrophic forgetting, destroying the VLM's precious zero-shot cross-modal alignment.
  - **Unified Solution**: Proposes the general continual learning framework `PROOF`, designing projection-fusion mechanisms and cross-modal task-specific encoding modules that jointly preserve old classes and cross-modal matching objectives via aggregated inference—topping **9 benchmarks + non-overlapping datasets** while also handling **continual cross-modal retrieval**!
- **Corpus Exemplar 6B**: *Towards Universal Modal Tracking With Online Dense Temporal Token Learning* (`UM-ODTrack`, IEEE TPAMI 2025, `TPAMI_062`)
  - **Silo Pain Point**: Visual object tracking has long been fragmented by modality (training separate standalone models for RGB-T thermal, RGB-D depth, and RGB-E event cameras).
  - **Unified Breakthrough**: Introduces the first **train-once, single-architecture, single-parameter universal video tracker across RGB-T / RGB-D / RGB-E**, replacing cumbersome online updates with online dense temporal token propagation and adapting multimodal latent features via gated perceptrons.

---

### Paradigm 7: Field-Defining "Authoritative Survey + Fair Protocol Audit / All-Around Benchmark" (Field-Defining Survey & Fair Benchmarking)
> **Core Idea**: Never stitch 200 paper abstracts into a bloated laundry list! Surveys and benchmarks accepted at TPAMI derive their core contribution from **establishing a scientific coordinate system (Taxonomy) for a chaotic booming field**, **exposing hidden unfairness in existing comparison protocols and re-running fair reproductions**, or **building an automated evaluation ecosystem covering brand-new dimensions**.

- **Corpus Exemplar 7A**: *Class-Incremental Learning: A Survey* (IEEE TPAMI 2024, `TPAMI_206`, 38 pages, **30 figures, 29 tables, 289 refs**)
  - **Why Did It Become a Definitive Survey?** Beyond systematically organizing the CIL taxonomy, the authors built a unified open-source codebase to **rigorously and fairly reproduce 17 representative methods**, and keenly exposed a **fatal protocol loophole** long ignored by the community: existing comparisons fixed only exemplar buffer sizes while completely ignoring the **storage budget of extra model parameters/backbones** across methods, producing severely unfair leaderboard claims! They consequently proposed memory-aligned evaluation protocols and memory-agnostic metrics, directly rewriting community evaluation standards.
- **Corpus Exemplar 7B**: *End-to-End Autonomous Driving: Challenges and Frontiers* (`TPAMI_202`, 2024, 280 refs) & *Vision-Language Models for Vision Tasks: A Survey* (`TPAMI_203`, 2024, 205 refs) & *VBench++: Comprehensive and Versatile Benchmark Suite for Video Generative Models* (`TPAMI_006`, 2025, 173 refs)
  - **Shared Formula**: Precise timing during a paradigm shift + multi-level orthogonal taxonomies (e.g., `A Survey on DNN Pruning` proposes a 4-dimensional taxonomy + 8 pairs of pros/cons comparison axes) + actively maintained long-term GitHub ecosystems.

---

## 4. Hands-On TPAMI Workshop for Beginners: 5 Steps to Forge an "Ordinary Idea" into a TPAMI-Grade Scientific Problem

If you have an early-stage rough idea, or a published CVPR/ICCV/NeurIPS paper you plan to extend for TPAMI, walking through the **5-step workshop** below will lock your logical loop completely:

### Step 1: Complete the "TPAMI Dimensionality-Upgrade Self-Check" (Reject Narrow Patches)
Take out a sheet of paper and honestly answer these 3 questions:
1. **Cross-Task / Cross-Domain Potential**: If my core idea leaves this single dataset, can it transfer seamlessly to at least **2+ adjacent tasks, different backbones (CNN/ViT/Mamba), or zero-shot unseen domains**?
2. **If Extending a Conference Paper (`V2 / ++`)**: Setting aside "running extra datasets / drawing more figures," what **2–3 substantive architectural simplifications, unified principles, new task dimensions, or rigorous mathematical proofs** did I add? Can it achieve "**simpler, faster, and stronger than V1**"?
3. **Archival Scientific Knowledge**: Two years from now, even when today's mainstream backbones are obsolete, **which diagnostic finding, theoretical bound, or design principle** in my paper will still hold true?

### Step 2: Conduct a "Mechanistic Autopsy Diagnosis" (Turn Intuition into Hard Figures!)
Never merely claim "existing methods are not good enough"! Pick 2–3 strongest current SOTA baselines and run a **quantitative / visual diagnostic experiment** on key failure cases:
- Working on vision / low-level models? Plot **spectral energy distributions (like `FreqFusion`), feature cosine-similarity matrices, error degradation curves vs. distance/scale/resolution, or throughput–accuracy Pareto frontiers (like `Hyper-YOLO` Fig. 1)**;
- Working on LLMs / multimodal models? Run attribution statistics on **token redundancy / attention collapse / visual hallucination error categories**;
- Working on theory / machine learning? Construct a **counter-example or controlled synthetic test** showing the inevitable breakdown of the old assumption (e.g., fixed FDR, fixed memory budget, conventional first-moment estimation) under boundary conditions.
- **Deliverable**: This step directly yields your paper's most eye-catching **Fig. 1 (Motivation / Teaser Figure)**!

### Step 3: Compress Your Innovation into a "One-Sentence Unified Principle" (Prevent Frankenstein Stitching!)
Force yourself to write the paper's "Key Insight" in **no more than 35 English words**:
> *Template*: `Our key insight is that [surface failure A] and [surface failure B] share a common root cause—[underlying mathematical/geometric/frequency/statistical essence]—which can be unifiedly resolved by [single elegant principle].`

If you find that explaining your method requires 5 unrelated modules, your scientific problem has not yet been abstracted cleanly—**go back immediately to merge, prune, and distill!**

### Step 4: Fill the "TPAMI Problem–Principle–Evidence" 3D Locking Matrix (Anti-Gap Artifact!)

Before drafting the main text, fill every cell of the table below completely. **Every row must bind strictly one-to-one: delete any module lacking a root cause, and run experiments immediately for any missing evidence:**

| Underlying Scientific Root Cause (Deeply Diagnosed in Intro) | Corresponding Unified Principle / Core Mechanism (Formalized in Method) | TPAMI-Grade Evidence Proving the Root Cause Is Solved (Presented in Experiments) |
| :--- | :--- | :--- |
| **Root Cause 1**: [e.g., Mixing multiple camera intrinsics causes scale ambiguity in monocular metric depth, blocking 10M-scale training] | **Mechanism 1**: [Canonical Camera Space Transformation CSTM, decoupling intrinsics from 3D geometry] | **Evidence 1**: [16 zero-shot/non-zero-shot benchmarks + unseen focal-length generalization ablation + downstream monocular SLAM scale-drift elimination] |
| **Root Cause 2**: [e.g., Standard upsampling + addition injects intra-class high-freq noise and loses edge high frequencies] | **Mechanism 2**: [Frequency-aware fusion ALPF + Offset Resampling + AHPF] | **Evidence 2**: [Spectral visualizations + quantitative gains in boundary mIoU / intra-class variance drop + plug-and-play ablations across segmentation/detection/instance/panoptic] |
| **Root Cause 3**: [e.g., Conference dual-stream design is redundant and inefficient to train in the vision foundation-model era] | **Mechanism 3**: [Unified single learnable stream + Complementary Dropout] | **Evidence 3**: [Training speedup / VRAM reduction table vs. V1 + consistent gains across 5 heterogeneous backbones: DINOv2/SAM/ResNet/MiT/BEiT] |

### Step 5: Pass the "45-Second TPAMI AE Reviewer Test"
Fill your research content into the 4 sentences below and read them aloud to judge whether they sound like a "conference trick" or a "TPAMI enduring classic":
1. **Grand Anchoring**: `In [core CV/ML/PR problem], achieving [ultimate capability, e.g., zero-shot metric 3D perception / universal dense prediction / fast cross-architecture optimization] remains a critical bottleneck toward general visual intelligence.`
2. **Incisive Diagnosis**: `Despite rapid progress in existing paradigms, our [frequency/geometric/theoretical/protocol] diagnosis reveals that they are fundamentally constrained by [deep root cause], leading to structural ceilings under [cross-domain / large-scale / complex scenarios].`
3. **Unified Breakthrough**: `To address this, we propose [BrandName], centered on the unified principle of [one-sentence core insight], which eliminates the above contradiction at its root via [2–3 orthogonal, concise mechanisms] (if extension: while substantially simplifying and expanding the conference architecture and scope).`
4. **Monumental Validation**: `Extensive experiments across [N multi-task benchmarks / M backbones / rigorous theoretical bounds / zero-shot in-the-wild and downstream applications] demonstrate that [BrandName] not only establishes new state-of-the-art performance, but also uncovers [generalizable scientific insight for the community].`

---

> **Transition to Next Manual**: Once your TPAMI-grade scientific problem is rock solid, the next challenge is conquering the AE and reviewers within the first 2.5 pages using a "9-word surgical title + 208-word condensed abstract + 1,627-word heavyweight Introduction + 78.5% encyclopedic Related Work." Continue to [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md).
