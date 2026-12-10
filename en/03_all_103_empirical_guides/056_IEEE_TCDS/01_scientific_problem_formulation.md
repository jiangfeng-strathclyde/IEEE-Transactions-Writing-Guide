# IEEE Transactions on Cognitive and Developmental Systems (TCDS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TCDS's empirical review DNA below.

---

## 1. TCDS Editorial Taste & High-Hit Problem Paradigms

### `#56` IEEE Transactions on Cognitive and Developmental Systems (TCDS)
- **Positioning & Sponsoring Society**: Jointly sponsored by IEEE CIS, RAS, and CS (formerly *IEEE Trans. on Autonomous Mental Development*); active. It is the **dedicated authoritative venue for developmental robotics, embodied cognition, and brain-inspired learning**.
- **Reviewer Mindset in One Sentence**: Definitely not an ordinary deep reinforcement learning or computer vision journal! The central question TCDS reviewers ask is: **"How does your computational model or robotic system correspond to biological brains, infant/human cognitive development mechanisms, or neuropsychological theories to achieve open-ended autonomous skill acquisition and cognitive emergence?"**
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Developmental Robotics & Open-Ended Autonomous Learning**: Intrinsic motivation (curiosity/empowerment), joint embodied language-vision-action acquisition, emergence of tool use, and zero-shot continual skill development.
  2. **Brain-Inspired Cognitive Architectures & Memory-Reasoning Mechanisms**: Modeling hippocampal episodic memory and replay, predictive coding, attention, and computational models of social cognition (Theory of Mind).
  3. **Cognitive Interaction for Developmental Disorders & Companion Robotics**: Assistive interactive robots for children with autism, imitation learning, and establishing human-robot joint attention.
- **Typical Writing Skeleton & Hard Currency**: 11–14 pages; Introduction and Discussion must **engage deeply with cognitive science, developmental psychology, and neuroscience literature**. Experimental hard currency: **open-ended long-term developmental learning curves on embodied simulations or physical interactive robots (e.g., iCub/NAO/robotic arms) + interpretability analysis of internal cognitive representations + qualitative or quantitative alignment with biological/human developmental phenomena**.
- **High-Frequency Rejection Red Lines**: (1) Purely engineering SOTA-chasing deep learning models with a superficial "Cognitive" label slapped on, having zero connection to cognitive science, neural mechanisms, or autonomous development; (2) Lack of analysis into how the model's internal cognitive structures evolve.
- **Near-Neighbor Routing**: For general neural network learning theory, route to **TNNLS**; for hardcore robot motion control, route to **T-RO**; for emotion recognition and affective psychology, route to **TAFFC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `learning` (97), `information` (50), `cognitive` (46), `network` (41), `neural` (35), `developmental` (34), `reinforcement` (29), `spiking` (28), `brain` (26), `human` (26), `recognition` (26), `deep` (25), `networks` (22), `intelligence` (21), `eeg` (21)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Cinematic Memories: EEG-Based Decoding of Recall Using Naturalistic Stimuli
  - Sp-GCN: A Spectral-Domain Framework for Long-Horizon Trajectory Prediction With Reduced Error Accumulation
  - Information Complementary Enhancement for Spiking Neural Networks in Image Classification Problems
  - Robust Motor Decoding Using Distribution Alignment Without Recalibrating Intracortical Brain–Computer Interfaces
  - Biologically Inspired Visual Sparse Coding and Retinal Foveal-Peripheral Antagonistic Learning for Image Semantic Segmentation
  - IEEE Transactions on Cognitive and Developmental Systems Publication Information
  - Hierarchical Graph Dynamic Attention Actor–Critic Multiagent Reinforcement Learning for Large-Scale Complex Environments
  - MTNP-NAS: Multi-Task Neural Predictors for Evolutionary Neural Architecture Search
  - A Survey of Large Language Models for Perception and Measurement of Human Psychology
  - Towards Intuitive and Safe Physical Human–Robot Collaboration: An Uninstrumented Touchpad Interface Powered by Intrinsic Robot Tactile Sensing
  - IEEE Computational Intelligence Society Information
  - A Cortico-Cerebellar Dynamical Model of Motor Learning With Variable Decision Boundaries and Temporal Error-Driven Adaptation

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TCDS

1. **Formalization Fit**: Median equations = **8.5**, Theorem/Lemma prevalence = **2.6%**, Algorithm pseudocode = **25.0%**, Complexity analysis = **31.6%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **8.0 figures** and **4.0 tables**, Ablation = **17.1%**, Open-source code = **32.9%**. Have you prepared the make-or-break evidence required by TCDS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TCDS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
