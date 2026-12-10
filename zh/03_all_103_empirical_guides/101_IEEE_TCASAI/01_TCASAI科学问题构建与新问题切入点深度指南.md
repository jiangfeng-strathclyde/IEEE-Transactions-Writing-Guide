# IEEE Transactions on Circuits and Systems for Artificial Intelligence（TCASAI）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **16 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TCASAI** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TCASAI 专属领域问题基因与避坑红线

### `#101` IEEE Transactions on Circuits and Systems for Artificial Intelligence（TCASAI）〔近年新刊〕
- **基本定位与主办学会**：IEEE CASS 牵头联合 CEDA、SSCS、CIS 等顶尖学会于近年重磅创办的**AI 专用电路与硬件系统新旗舰**，在刊（热度极高，直击大模型端云芯片浪潮）。
- **一句话看懂审稿人口味**：专门承接**“算法—架构—电路—器件跨层协同的 AI 硬件突破”**！审稿人既懂芯片电路（SRAM/RRAM CIM、低比特量化运算单元、光计算/神经形态电路），又懂现代 AI 工作负载（LLM Transformer、Diffusion、GNN、SNN、具身智能），看重**真实大模型/视觉精度与芯片能效（TOPS/W）、吞吐量、面积效率的协同跃升**。
- **科学问题基因与高命中切入范式**：
  1. **面向大模型与生成式 AI 的专用电路与架构**：克服内存墙的存内计算（CIM/PIM）宏观架构、动态稀疏/KV-Cache 压缩硬件电路、INT4/FP4/二值混合精度张量核。
  2. **神经形态与超低功耗边缘 AI 芯片**：事件驱动脉冲神经网络（SNN）混合信号电路、片上在线学习/微调硬件电路、传感-存算一体化芯片（In-Sensor Computing）。
  3. **AI 芯片可靠性、安全与自动化协同设计**：抗非理想器件漂移（阻变电导漂移/ADC 量化噪声）的电路-算法联合训练与验证。
- **典型写作骨架与证据硬通货**：10–14 页；硬通货为**清晰的软硬协同设计方法 + 真实流片实测或先进工艺版图后仿/FPGA 原型数据（主频、面积、功耗、TOPS/W、TOPS/mm²）+ 真实主流 AI 基准精度损失评估 + 与最新 ISSCC/JSSC/TCAS-I AI 芯片的综合对比表**。
- **高频拒稿红线**：① 纯软件剪枝量化算法，完全没有电路/硬件微架构实现与真实 PPA 评估；② 仅在 MNIST/CIFAR-10 上测个玩具 MLP 加速器，与现代 AI 工作负载严重脱节。
- **近亲分流**：传统非 AI 模拟/射频电路去 **TCAS-I**；通用数字 VLSI 与存储去 **TVLSI**；纯 EDA 算法去 **TCAD**。

---

---

## 二、从全量无偏热点看 TCASAI 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`intelligence`(28), `circuits`(27), `artificial`(27), `neural`(22), `accelerator`(18), `edge`(16), `learning`(15), `computing`(14), `network`(13), `table`(12), `contents`(12), `publication`(12), `information`(12), `issue`(12), `analog`(11)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Table of Contents
  - VitaLLM: A Versatile, Ultra-Compact Ternary LLM Accelerator With Dependency-Aware Scheduling
  - PoTAcc: A Pipeline for End-to-End Acceleration of Power-of-Two Quantized DNNs
  - IEEE Transactions on Circuits and Systems for Artificial Intelligence Publication Information
  - DRISTI: Enabling Hierarchical Buffering and Flexible Dataflows for Reconfigurable In-DRAM Neural Network Accelerators
  - RLPlanner-MF: Reinforcement Learning Based Floorplanning for Chiplets With Multi-Modal Fusion and Fast Thermal Analysis
  - Weight Mapping Properties of a Dual Tree Single Clock Adiabatic Capacitive Neuron
  - 2026 Index IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - 2026 Issue 6 of the IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - Compact Memristor Emulator With SDDP for Integrated Neuromorphic Temporal Learning
  - October 2026 Issue of the IEEE Transactions on Circuits and Systems for Artificial Intelligence
  - CL-PLAC: A Generalized Design Framework for Nonlinear Functions Using Comparator-Less Piecewise Linear Approximate Computation

---

## 三、TCASAI “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **7.0 个**、定理覆盖率 **0.0%**、伪代码 **31.2%**、复杂度 **81.2%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **12.0 张**、表数中位 **5.0 张**、消融覆盖率 **18.8%**、开源代码 **50.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TCASAI**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
