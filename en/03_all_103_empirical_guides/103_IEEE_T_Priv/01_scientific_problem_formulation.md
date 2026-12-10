# IEEE Transactions on Privacy (T-Priv): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with T-Priv's empirical review DNA below.

---

## 1. T-Priv Editorial Taste & High-Hit Problem Paradigms

### `#103` IEEE Transactions on Privacy (T-Priv) [Recent New Journal]
- **Positioning & Sponsoring Society**: A major **full-stack dedicated privacy flagship newly launched** by the IEEE Computer Society and partner societies (active; squarely targeting the explosion of privacy challenges in the AI and big-data era).
- **Reviewer Taste in One Sentence**: Rather than treating privacy as a sidekick inside security journals, T-Priv demands **full-spectrum depth into the essence of privacy**—spanning rigorous mathematical privacy definitions (differential privacy, information-theoretic privacy, cryptographic privacy), privacy attack/defense auditing for LLMs/federated learning/IoT, and the practical usability and regulatory mapping of Privacy-Enhancing Technologies (PETs).
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **LLM & Machine Learning Privacy Attack/Defense**: Training-data extraction and memorization risk auditing, membership/attribute inference attacks and defenses, verifiable machine unlearning, and differentially private LLM fine-tuning (DP-SGD optimization).
  2. **Engineering Breakthroughs in Modern PETs**: Hybrid architectures combining Secure Multi-Party Computation (MPC), Fully Homomorphic Encryption (FHE), and Trusted Execution Environments (TEE), plus high-utility Local Differential Privacy (LDP).
  3. **Interdisciplinary Usable Privacy & Compliance Governance**: Privacy budget visualization, de-identification and re-identification risk for trajectory/medical/biometric data, and automated privacy-by-design verification driven by GDPR/AI Acts.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–15 pages; must contain rigorous **adversary background-knowledge assumptions + formal privacy guarantee proofs (e.g., $(\epsilon, \delta)$-DP bounds, security reductions) or strict empirical privacy auditing (TPR at low FPR such as 0.1%) + clear "Privacy Budget $\epsilon$ vs. Task Utility" trade-off curves and computational overhead**.
- **High-Frequency Rejection Red Lines**: (1) Heuristic data perturbation or anonymization with neither mathematical privacy proofs nor strong empirical reconstruction attacks; (2) Prohibitive privacy overhead (utility collapse or million-fold slowdown) without analyzing usability boundaries.
- **Sibling Routing**: Multimedia forensics & broad cryptographic security → **TIFS**; OS kernel attack/defense & vulnerabilities → **TDSC**; macro socio-technical ethics & policy → **TTS**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `privacy` (10), `privacy-preserving` (6), `learning` (5), `federated` (4), `secure` (3), `front` (3), `cover` (3), `differential` (3), `face` (2), `anomaly` (2), `collaborative` (2), `detection` (2), `mechanism` (2), `buildings` (2), `anonymization` (2)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - Privacy-Preserving Vertical Split Federated Learning for Face Recognition
  - Collaborative Log Anomaly Detection Using LLM With Privacy-Constrained Retrieval
  - Enhanced Segment Tree Approach for Multi-Attribute Numerical Data in K-Anonymization for Data Privacy
  - Central Piecewise Mechanism for Numeric Queries
  - Preserving Location Privacy for Buildings in Street View Images
  - Utility and Privacy-Preserving ECG Anonymization via Stochastic Linear Mixing
  - SmartData Interlock: An Access Control Architecture and Data Exchange Model for Secure Data Ecosystem in Smart Buildings
  - Front Cover
  - Assessing Integrated Differential Privacy and Fairness Mechanisms in Supervised Learning
  - Privacy-Preserving Verification of ML Preprocessing via Model Behavior Indicators
  - Web3-Based Privacy-Preserving and Incentive Threat Intelligence Sharing Mechanism With Non-False-Positive-Based Double Filter
  - Understanding Topics API in the Wild: Dubious Usage and Stale Adoption

---

## 3. Four Mandatory Pre-Writing Alignment Checks for T-Priv

1. **Formalization Fit**: Median equations = **4.5**, Theorem/Lemma prevalence = **30.0%**, Algorithm pseudocode = **30.0%**, Complexity analysis = **50.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **6.0 tables**, Ablation = **0.0%**, Open-source code = **60.0%**. Have you prepared the make-or-break evidence required by T-Priv reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **T-Priv** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
