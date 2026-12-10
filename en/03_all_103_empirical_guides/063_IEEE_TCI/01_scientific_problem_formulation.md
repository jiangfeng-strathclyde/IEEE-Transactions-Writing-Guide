# IEEE Transactions on Computational Imaging (TCI): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TCI's empirical review DNA below.

---

## 1. TCI Editorial Taste & High-Hit Problem Paradigms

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

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `imaging` (69), `reconstruction` (46), `image` (24), `network` (21), `tomography` (20), `learning` (18), `deep` (18), `diffusion` (13), `neural` (13), `isar` (10), `mri` (10), `super-resolution` (10), `radar` (9), `spectral` (9), `sparse` (9)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Snapshot Compressive Hyperspectral Image Reconstruction via Complementary Priors
  - Wide Color Gamut Imaging System Using a Multispectral Image Sensor for a Mobile Device
  - Ozone Cues Mitigate Reflected Downwelling Radiance in LWIR Absorption-Based Ranging
  - M <sup>3</sup> Depth: Wavelet-Enhanced Depth Estimation on Mars via Mutual Boosting of Dual-Modal Data
  - Multi-Contextual State Space Models for Compressive Light Field Reconstruction Over Coded Aperture
  - A Low-complexity Nonlinear Pre-weighted Beamformer for High-resolution Ultrasound Image Reconstruction
  - Moving Targets Imaging by SVD of a Space-Velocity MIMO Radar Data Driven Matrix
  - DANG: Data Augmentation Based on NIR-II Guided Diffusion Model for Fluorescence Molecular Tomography
  - RNSplat: Radar Neural Splatting for 3D Reconstruction and Novel View Synthesis From ISAR Image Sequences
  - HEDU-Net: Improving Spectral Snapshot Compressive Imaging With Explicable Degradation Compensation
  - Hyperspectral Unmixing Under Endmember Variability: A Variational Inference Framework
  - Scan-Adaptive MRI Undersampling Using Neighbor-Based Optimization (SUNO)

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TCI

1. **Formalization Fit**: Median equations = **23.0**, Theorem/Lemma prevalence = **31.5%**, Algorithm pseudocode = **45.2%**, Complexity analysis = **52.1%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **10.0 figures** and **3.0 tables**, Ablation = **19.9%**, Open-source code = **36.3%**. Have you prepared the make-or-break evidence required by TCI reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TCI** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
