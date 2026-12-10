# IEEE Transactions on Medical Imaging (TMI): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TMI's empirical review DNA below.

---

## 1. TMI Editorial Taste & High-Hit Problem Paradigms

### `#16` IEEE Transactions on Medical Imaging (TMI)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE EMBS, SPS, NPSS, UFFC, and others; the **undisputed global #1 crown jewel in medical imaging** (paired with *Medical Image Analysis* as the twin peaks of medical imaging); active and in good standing.
- **Reviewer Taste in One Sentence**: **"Never accept SOTA-chasing fluff that just renames a natural-image CV model and gains 0.5% Dice on a single public medical segmentation dataset!"** TMI reviewers (half algorithm scientists, half medical physicists and clinical experts) place the highest value on **imaging physics priors (k-space / projection domain / optical scattering), anatomical structure priors, domain generalization across hospitals/scanners/scanning protocols, and rigorous statistical significance plus clinical interpretation**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Medical Imaging Physics Reconstruction & Inverse Problems**: Low-dose CT denoising and reconstruction, fast undersampled MRI accelerated reconstruction (k-space physical consistency constraints), PET attenuation correction, and motion artifact removal.
  2. **Precision Medical Image Segmentation, Registration & Computational Pathology**: Gigapixel whole-slide image (WSI) multiple-instance learning, cross-modal deformable registration (topology-preserving / diffeomorphic constraints), weakly supervised / zero-shot medical foundation models.
  3. **Multi-Center Clinical Diagnosis, Prognosis & Uncertainty Quantification**: Addressing inter-hospital scanner domain shifts, inter-rater annotation disagreement, and well-calibrated uncertainty estimation for high-risk clinical decisions.
- **Typical Writing Skeleton & Evidence Hard Currency**: 11–14 pages; hard currency consists of **multiple public benchmarks + independent external validation cohort testing + strict patient-level splitting (Patient-Level Split, strictly preventing slice-level data leakage!) + statistical significance testing (paired Wilcoxon / DeLong test p-values) + crisp anatomical boundary overlay visualizations and clinician evaluation / error analysis**.
- **High-Frequency Rejection Red Lines**: ① **Random slice-level splitting that puts images from the same patient into both training and test sets** (instant death sentence!); ② Lack of imaging physics or anatomical medical priors, merely stitching together generic CV modules; ③ Testing only on a single small single-center dataset without statistical significance tests or failure case dissection.
- **Sibling Routing**: Non-imaging clinical health data / EHR / multimodal wearables go to **JBHI**; pure natural image restoration goes to **TIP**; pure optical computational imaging hardware goes to **TCI**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `image` (88), `segmentation` (83), `learning` (74), `medical` (62), `reconstruction` (37), `network` (36), `imaging` (33), `brain` (32), `mri` (30), `diffusion` (26), `prediction` (20), `multimodal` (19), `ultrasound` (19), `classification` (18), `fusion` (18)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Dual-Dynamic In-Context Learning for Medical Image Segmentation
  - Dementia Etiology Diagnosis via Collaborative Meta Knowledge Enhancement
  - Comprehensive Analysis of Relative Pressure Estimation in Type B Aortic Dissection Utilizing 4D-Flow MRI
  - Endo-TTAP: Robust Endoscopic Tissue Tracking via Multi-Facet-Guided Attention and Hybrid Flow-Point Supervision
  - <i>RankByGene</i> : Gene-Guided Histopathology Representation Learning Through Cross-Modal Ranking Consistency
  - Annotation-Efficient Semi-Supervised and Active Learning for Breast Cancer Segmentation in DCE-MRI
  - FreqPath-Net: Frequency-Aware Spectral--Orthogonal Network for Histopathological Nuclei Segmentation
  - Prototype-Guided Multimodal Retrieval for Knowledge-Assisted Interventional Radiology
  - <i>μ</i> NeuFMT: Background-Optical-Property-Adaptive Fluorescence Molecular Tomography via Implicit Neural Representation
  - Self-Adaptive Ring Artifact Reduction Method for Spectral Photon Counting CT
  - Motion Artifact-Aware Self-Supervised Representation Learning for 3-D Brain MRI Motion Artifact Reduction
  - Corrections to "EPT-Net: Edge Perception Transformer for 3-D Medical Image Segmentation"

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TMI

1. **Formalization Fit**: Median equations = **12.0**, Theorem/Lemma prevalence = **5.0%**, Algorithm pseudocode = **26.8%**, Complexity analysis = **43.6%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **5.0 tables**, Ablation = **57.3%**, Open-source code = **58.6%**. Have you prepared the make-or-break evidence required by TMI reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TMI** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
