# IEEE Transactions on Dependable and Secure Computing (TDSC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TDSC's empirical review DNA below.

---

## 1. TDSC Editorial Taste & High-Hit Problem Paradigms

### `#26` IEEE Transactions on Dependable and Secure Computing (TDSC)
- **Positioning & Sponsoring Society**: IEEE Computer Society's #1 flagship for security and dependable computing (CCF-A), focusing on the **security and fault-tolerant dependability of real-world computing systems**.
- **Reviewer Taste in One Sentence**: If TIFS leans toward "information/signal/cryptography," TDSC is hardcore **"Systems Security & Fault Tolerance"**—reviewers demand real-world attack/defense and ultra-low runtime overhead in actual operating systems, hardware microarchitectures, blockchain/distributed consensus, IoT firmware, browsers, and cloud infrastructure.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **System & Hardware Security Attack/Defense**: Side-channel attacks and defenses (cache/EM/power), Trusted Execution Environment (SGX/TDX/TrustZone) vulnerabilities and hardening, and kernel/firmware fuzzing.
  2. **Distributed & Blockchain Dependable Consensus**: High-throughput, low-latency Byzantine Fault Tolerance (BFT) protocols, smart-contract vulnerability detection, and distributed fault-recovery mechanisms.
  3. **Practical Network & AI Systems Security**: Cloud-native container escape defense, system-level poisoning defense for federated/distributed AI systems, and end-to-end measured latency-overhead optimization.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 12–16 pages; must feature `Threat Model`, `System Design`, and **`Security Analysis + Performance Overhead Evaluation`**; hard currency includes **real prototype system deployment (Linux kernel patches, real chips/TEEs, live blockchain testnets, number of CVEs discovered) + runtime CPU/memory/throughput overhead comparisons**.
- **High-Frequency Rejection Red Lines**: (1) Paper-only architecture diagrams and toy Python simulations without a real system prototype or runtime overhead profiling; (2) Security analysis reduced to qualitative verbal claims; (3) Ignoring deployment compatibility and false-positive costs.
- **Sibling Routing**: Multimedia forensics/cryptographic signals → **TIFS**; static software testing & SE → **TSE**; pure privacy-preserving frameworks → **T-Priv**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: `learning` (46), `secure` (45), `detection` (41), `attacks` (36), `privacy-preserving` (35), `privacy` (32), `federated` (28), `scheme` (26), `against` (23), `networks` (22), `attack` (22), `network` (21), `adversarial` (21), `encrypted` (20), `encryption` (20)
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:
  - QuicReflo: Exploiting Multi-Flow Redundancy for Restoration-Free Covert Communication Over QUIC
  - Toward Secure Live Enclave Introspection
  - Toward Integrity-Verifiable and Privacy-Preserving Query Execution Over Encrypted Spatio-Temporal Data
  - Center-Guided Divergence Attention Network for Robust Steganalysis of Dynamic-Length Low-Bit-Rate Speech Streams
  - BDFirewall: Effective and Efficient Black-Box Backdoor Defense via Impact-Based Purification
  - WatermarkHub: A Robust and Automated Watermark Agent for Online Data Platform
  - KLAUS++: Facilitating Patch Correctness Assessment With Hybrid Feedback
  - Anonymous Authenticated Group Key Agreement With Context-Aware Identity Management for Offshore Heterogeneous Data Transmissions
  - Efficient Consensus-Time-Free Decentralized Multi-Verifiers Auditing Based on Blockchain and Secret Sharing for Vehicle Digital Twins
  - R2F: A Practical DRL Framework to Improve Fuzzing Scheduling Policy
  - Facial Privacy-Preserving Human Pose Estimation via Camera Sensor Side-Channel
  - A Novel Approach to Extensive Physically Unclonable Functions Characterisation Leading to Secure Challengeless Authentication

---

## 3. Four Mandatory Pre-Writing Alignment Checks for TDSC

1. **Formalization Fit**: Median equations = **8.0**, Theorem/Lemma prevalence = **29.9%**, Algorithm pseudocode = **53.0%**, Complexity analysis = **66.4%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **6.0 tables**, Ablation = **17.9%**, Open-source code = **63.4%**. Have you prepared the make-or-break evidence required by TDSC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TDSC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
