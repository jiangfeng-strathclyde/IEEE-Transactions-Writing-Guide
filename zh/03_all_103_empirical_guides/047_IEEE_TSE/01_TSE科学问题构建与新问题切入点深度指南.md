# IEEE Transactions on Software Engineering（TSE）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **220 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TSE** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TSE 专属领域问题基因与避坑红线

### `#47` IEEE Transactions on Software Engineering（TSE）
- **基本定位与主办学会**：IEEE Computer Society 创办的**软件工程领域全球公认第一顶刊（CCF-A）**，学术声望与审稿严苛度堪称软工界天花板。
- **一句话看懂审稿人口味**：**“真实大规模软件工程痛点 + 极致严谨的实证研究设计（Empirical Rigor）+ 彻底坦诚的效度威胁分析（Threats to Validity）+ 完整可复现数据包（Replication Package）”**。
- **科学问题基因与高命中切入范式**：
  1. **AI4SE 与代码大模型工程化**：仓库级代码生成、自动化程序修复（APR）、单元测试生成、代码审查、漏洞检测与 LLM 幻觉/数据泄露治理。
  2. **程序分析、测试与形式验证**：静态/动态污点分析、符号执行、模糊测试、并发缺陷检测与复杂系统（如自动驾驶/AI 框架）专项测试。
  3. **软件演化、维护与实证软件工程**：开源社区治理、技术债、依赖供应链安全、开发者生产力与大规模工业实证研究（含开发者访谈/问卷）。
- **典型写作骨架与证据硬通货**：15–20 页（篇幅通常很扎实）；几乎 100% 采用 **`RQ1–RQ5` 研究问题驱动架构**，独立设 `Related Work` 与必写的 **`Threats to Validity`（内部效度、外部效度、构念效度、结论效度四维剖析）**；硬通货为**真实大规模开源项目基准（Defects4J、SWE-bench、GitHub 大型真实仓库）+ 严格统计检验与效应量（Cliff's Delta / Wilcoxon）+ 公开可复现脚本与数据**。
- **高频拒稿红线**：① 缺少 `Threats to Validity` 或敷衍写两句；② 代码大模型评测未处理训练集数据污染（Data Contamination）问题；③ 仅在合成玩具小程序上验证，缺乏真实工业或大型开源项目验证。
- **近亲分流**：偏系统二进制/内核攻防安全去 **TDSC**；偏纯 ML 算法理论去 **TNNLS / TPAMI**；偏微服务的云运维去 **TSC**。

---

---

## 二、从全量无偏热点看 TSE 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`code`(78), `detection`(42), `language`(40), `generation`(38), `software`(37), `models`(36), `learning`(31), `testing`(30), `test`(28), `automated`(27), `vulnerability`(21), `empirical`(20), `smart`(18), `localization`(16), `llm-based`(13)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - ConfuScope: A Multi-Agent Framework via Hybrid Search and Content-Aware Analysis for Robust Package Confusion Detection
  - Semantic Consensus Decoding: Backdoor Defense for Verilog Code Generation
  - Generalization or Memorization: Data Contamination for Large Language Models in Code Generation
  - LLM-Based Directed Input Generation for Repositories
  - IEEF: Enhancing Commit Message Generation by Segmenting Key Information in High-Quality Data
  - <i>SAFTerm</i> : A Structure-Aware Framework for Termination Analysis via Neural Networks
  - RPHunter: Unveiling Rug Pull Schemes in Crypto Token via Code-and-Transaction Fusion Analysis
  - Less Noise, More Signal: The DRR Effect for Better Optimizations of a Range of SE Tasks
  - Experience-Driven Test Case Generation for Deterministic MPI Programs
  - An Empirical Study of Kotlin-Java Cross-Dependency Issues and Their Detection
  - Investigating Causality in Software Repositories Using Cohort-Based Methods
  - Understanding Prompt Quality and Its Relation to LLM-Based Code Generation

---

## 三、TSE “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **5.0 个**、定理覆盖率 **2.7%**、伪代码 **28.2%**、复杂度 **65.9%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **7.0 张**、表数中位 **8.0 张**、消融覆盖率 **27.7%**、开源代码 **80.9%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TSE**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
