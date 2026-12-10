# IEEE Transactions on Dependable and Secure Computing（TDSC）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **134 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TDSC** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TDSC 专属领域问题基因与避坑红线

### `#26` IEEE Transactions on Dependable and Secure Computing（TDSC）
- **基本定位与主办学会**：IEEE Computer Society 安全与可信计算第一旗舰（CCF-A），聚焦**真实计算系统的安全性（Security）与容错可信性（Dependability）**。
- **一句话看懂审稿人口味**：如果说 TIFS 偏“信息/信号/密码”，那么 TDSC 则是硬核的**“系统安全与容错工程（Systems Security & Fault Tolerance）”**——审稿人看重真实操作系统、硬件微架构、区块链/分布式共识、物联网固件、浏览器与云基础设施中的实战攻防与极低运行时开销。
- **科学问题基因与高命中切入范式**：
  1. **系统与硬件安全攻防**：侧信道攻击与防御（Cache/电磁/功耗）、可信执行环境（SGX/TDX/TrustZone）漏洞与加固、内核/固件模糊测试（Fuzzing）。
  2. **分布式与区块链可信共识**：拜占庭容错（BFT）高吞吐低延迟协议、智能合约漏洞检测、分布式系统容错恢复。
  3. **网络/AI 系统实战安全**：云原生容器逃逸防御、联邦/分布式 AI 系统的系统级投毒防御与端到端实测延迟开销优化。
- **典型写作骨架与证据硬通货**：12–16 页；必设 `Threat Model`、`System Design` 与 **`Security Analysis + Performance Overhead Evaluation`**；硬通货为**真实原型系统部署（Linux 内核补丁、真实芯片/TEE、真实区块链测试网、CVE 漏洞挖掘数）+ CPU/内存/吞吐量运行时额外开销对比**。
- **高频拒稿红线**：① 只有纸面架构图和简单 Python 模拟，缺乏真实系统原型实现与运行时开销剖析；② 安全分析流于口头定性描述；③ 忽视系统部署兼容性与误报率代价。
- **近亲分流**：偏多媒体取证/密码信号去 **TIFS**；偏软工静态测试去 **TSE**；偏纯隐私保护框架去 **T-Priv**。

---

---

## 二、从全量无偏热点看 TDSC 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`learning`(46), `secure`(45), `detection`(41), `attacks`(36), `privacy-preserving`(35), `privacy`(32), `federated`(28), `scheme`(26), `against`(23), `networks`(22), `attack`(22), `network`(21), `adversarial`(21), `encrypted`(20), `encryption`(20)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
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

## 三、TDSC “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **8.0 个**、定理覆盖率 **29.9%**、伪代码 **53.0%**、复杂度 **66.4%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **6.0 张**、消融覆盖率 **17.9%**、开源代码 **63.4%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TDSC**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
