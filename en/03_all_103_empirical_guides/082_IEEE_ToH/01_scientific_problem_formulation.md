# IEEE Transactions on Haptics (ToH): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with ToH's empirical review DNA below.

---

## 1. ToH Editorial Taste & High-Hit Problem Paradigms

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

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `haptic` (57), `feedback` (29), `tactile` (28), `perception` (23), `vibrotactile` (17), `haptics` (17), `virtual` (17), `rendering` (13), `vibration` (13), `force` (13), `touch` (12), `device` (11), `human` (11), `stimulation` (10), `control` (9)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - From Keystrokes to Auditory Textures: Structural Acoustic Analysis of an Emergent Haptic Soundscape
  - Haptic Tracing: A New Paradigm for Spatialized Vibrotactile Haptic Rendering
  - Spatio-Temporal Control of Vibrotactile Stimulation on OLED Displays With Inverse Filtering
  - A Wearable Shoulder Skin-Deformation Device Generating Illusory Forces for Posture Correction
  - Propeller-Based Handheld Force-Feedback Device for Navigation
  - VibGrasp: Spatiotemporal Vibration Based Multimodal Haptic Rendering With a Lightweight Exo-Glove for 3D Shape Perception
  - Investigating the Role of Vibrotactile Cue Sequencing in Inducing Intuitive Wrist Motion From a Stationary Pose
  - Evaluating Perceptual Performance With Pixel-Based Tactile Images
  - Guest Editorial: World Haptics Conference 2025
  - Reconciling Reduced the Sense of Ownership and Agency Toward a Virtual Keypad With Enhanced Haptic Experience Using Visually Adjusted Self-Haptics for Key-Input Interaction
  - Active Lubrication Brakes in Tabletop and Hand-Held Haptic Surgical Drilling Simulators
  - ThermalTexture: Temperature-Integrated Surface Rendering Using Thermal Referral Induced by Texture Slip-Feedback

---

## 3. Four Mandatory Pre-Writing Alignment Checks for ToH

1. **Formalization Fit**: Median equations = **7.0**, Theorem/Lemma prevalence = **2.7%**, Algorithm pseudocode = **8.1%**, Complexity analysis = **10.8%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **10.0 figures** and **2.0 tables**, Ablation = **0.0%**, Open-source code = **8.1%**. Have you prepared the make-or-break evidence required by ToH reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **ToH** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
