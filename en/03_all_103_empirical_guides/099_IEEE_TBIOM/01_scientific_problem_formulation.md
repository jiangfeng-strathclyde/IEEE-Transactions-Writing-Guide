# IEEE Transactions on Biometrics, Behavior, and Identity Science (TBIOM): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TBIOM's empirical review DNA below.

---

## 1. TBIOM Editorial Taste & High-Hit Problem Paradigms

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

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `recognition` (72), `face` (64), `biometrics` (45), `detection` (39), `learning` (37), `identity` (37), `behavior` (33), `science` (30), `information` (27), `network` (24), `fingerprint` (23), `attack` (19), `person` (18), `biometric` (17), `feature` (17)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - SCOUT-IPAD: Scene-Conditioned Counterfactual Online Uncertainty-Gated Hypergraph Transformer for Incremental Pedestrian Anomaly Detection Across Dynamic Urban Scenes
  - CLIP4VI-ReID: Learning Modality-Shared Representations via CLIP Semantic Bridge for Visible-Infrared Person Re-Identification
  - Is There Evidence of Gender Bias in Iris Presentation Attack Detection Approaches?
  - Hybrid Biometric System Using Eyewitness Testimonies and Face Profile Images
  - OU-MB: The OU Multimodal Biometric Database and Its Performance Evaluation
  - Cross-Model Deepfake Detection Through Contourlet-Based Inter-Channel Spectral Analysis
  - Do You See What I Say? Generalizable Deepfake Detection Based on Visual Speech Recognition
  - Dynamic Neural Architecture Search for Micro-Expression Recognition
  - Behavioral Biometrics for Deceptive Impression Management in Asynchronous Video Interviews via Segment-Aware Multimodal MIL
  - Table of Contents
  - A Generalized Open-World Referring Expression Segmentation Approach to Biometric Forensics With Generative Multi-Agent System
  - A Systematic Failure Analysis of Vision Foundation Models for Open Set Iris Presentation Attack Detection

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TBIOM

1. **Formalization Fit**: Median equations = **7.0**, Theorem/Lemma prevalence = **2.0%**, Algorithm pseudocode = **21.6%**, Complexity analysis = **35.3%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **8.0 figures** and **7.0 tables**, Ablation = **43.1%**, Open-source code = **60.8%**. Have you prepared the make-or-break evidence required by TBIOM reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TBIOM** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
