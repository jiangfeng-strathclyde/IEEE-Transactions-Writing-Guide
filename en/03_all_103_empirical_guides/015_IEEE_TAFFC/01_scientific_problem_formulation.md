# IEEE Transactions on Affective Computing (TAFFC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TAFFC's empirical review DNA below.

---

## 1. TAFFC Editorial Taste & High-Hit Problem Paradigms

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

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `recognition` (73), `emotion` (68), `multimodal` (42), `learning` (24), `detection` (24), `depression` (21), `facial` (20), `affective` (19), `sentiment` (18), `network` (18), `expression` (14), `models` (12), `mental` (12), `language` (11), `graph` (11)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - LLM-Based Multimodal Personality Recognition via Facial Action Unit-Text Semantic Fusion
  - MM-LLM for Depression: Toward an Augmented Intelligent Diagnosis and Intervention by Fusing Multimodal Data and Large Language Models
  - Personalized Diabetes Care: Discovering Diabetes Mindset Disparities From Metaphorical Cognition
  - A Psychometrically Optimized Imagery Approach for the Chinese Multifaceted Empathy Test
  - Golden-Style Graph Alignment for Cross-Dataset EEG Emotion Recognition
  - A Design Framework for Context-Aware Digital Micro-Interventions: Integrating Emotion Recognition and Just-in-Time Adaptive Intervention for Workplace Stress Management
  - Facial Action Unit Recognition Guided by Labeling Rules
  - IMPERIAL: An Implicit Personality Enhanced Hierarchical LLM Framework for Emotion Recognition in Conversation
  - TeenEmpath: Towards Adolescent Psychological Counseling With Multiple Personas and Strategies
  - Bidirectional Learning of Facial Action Units and Expressions via Structured Semantic Mapping Across Heterogeneous Datasets
  - InterARM: Interpretable Affective Reasoning Model for Multimodal Sarcasm Detection
  - Affective-ROPTester: Capability and Bias Analysis of LLMs in Predicting Retinopathy of Prematurity

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TAFFC

1. **Formalization Fit**: Median equations = **12.0**, Theorem/Lemma prevalence = **2.0%**, Algorithm pseudocode = **14.7%**, Complexity analysis = **25.3%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **7.0 figures** and **6.0 tables**, Ablation = **36.7%**, Open-source code = **42.7%**. Have you prepared the make-or-break evidence required by TAFFC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TAFFC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
