# IEEE Transactions on Broadcasting (TBC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TBC's empirical review DNA below.

---

## 1. TBC Editorial Taste & High-Hit Problem Paradigms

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

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `video` (40), `quality` (29), `image` (29), `broadcasting` (25), `compression` (25), `assessment` (23), `coding` (21), `information` (21), `broadcast` (17), `networks` (16), `point` (13), `optimization` (13), `joint` (12), `deep` (12), `network` (12)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - GenRTC: Generative Real-Time Video Conferencing via Joint Adaptive Coding and Bandwidth Estimation
  - UPDA: Unsupervised Progressive Domain Adaptation for No-Reference Point Cloud Quality Assessment
  - IEEE Transactions on Broadcasting Publication Information
  - Accurate Temporal Prior Modeling for Learned Video Compression
  - Toward Multi-Dimensional Quality Assessment of AI-Generated Images via Prompt-Guided Relational Learning
  - Deep Dynamic Point Cloud Attribute Compression Using Dual-Modal Motion Estimation and Spatio-Temporal Conditional Residual Coding
  - Diffusion Bridge-Based Joint Estimation and Detection Design for Superimposed-Pilot OFDM Receiver
  - LLM-Enhanced Transformer Self-Learning Framework for Dynamic Power Allocation in High-Throughput Satellite Communications
  - Inter-Frame Reference Dependency Motivated Initial Quantization Parameter Selection for Screen Content Video Rate Control Using VVC
  - Relevancy-Guided Adaptive Decoupling for Multi-Module Joint Optimization in Perceptual Video Coding
  - Table of Contents
  - Adaptive Picture Mirroring for Video Coding Efficiency Enhancement

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TBC

1. **Formalization Fit**: Median equations = **18.0**, Theorem/Lemma prevalence = **9.4%**, Algorithm pseudocode = **17.0%**, Complexity analysis = **69.8%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **4.0 tables**, Ablation = **22.6%**, Open-source code = **15.1%**. Have you prepared the make-or-break evidence required by TBC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TBC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
