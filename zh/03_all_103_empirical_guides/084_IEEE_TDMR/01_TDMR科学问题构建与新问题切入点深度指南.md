# IEEE Transactions on Device and Materials Reliability（TDMR）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **26 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TDMR** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TDMR 专属领域问题基因与避坑红线

### `#84` IEEE Transactions on Device and Materials Reliability（TDMR）
- **基本定位与主办学会**：IEEE EDS 与 Reliability Society 联合主办的**半导体器件与微电子材料可靠性专属权威期刊**，在刊正常。
- **一句话看懂审稿人口味**：不同于宏观系统维修（TR），TDMR 死死盯住**微米/纳米尺度的半导体器件与互连材料为什么会随时间、高温、高电场、高电流或空间辐射发生微观物理退化与失效**！
- **科学问题基因与高命中切入范式**：
  1. **先进逻辑与功率半导体退化机理**：GAA/FinFET 的偏置温度不稳定性（BTI）、热载流子注入（HCI）、时间相关介质击穿（TDDB）；SiC/GaN 功率器件动态导通电阻退化、短路耐受与栅氧可靠性。
  2. **新型存储、互连与封装微观失效**：RRAM/FeFET/MRAM 耐久度与保持力退化、电迁移（EM）、焊点热机械疲劳与静电放电（ESD）物理防护。
  3. **空间与地面辐射效应可靠性**：单粒子效应（SEE）、总电离剂量（TID）导致器件参数漂移的物理建模与抗辐射评估。
- **典型写作骨架与证据硬通货**：8–11 页；硬通货为**加速老化应力测试实测曲线（高温/高压/脉冲应力下 $V_{th}$、$I_{on}$、$R_{on}$ 随时间退化规律）+ 物理激活能/缺陷陷阱动力学建模 + 威布尔（Weibull）统计外推寿命验证**。
- **高频拒稿红线**：① 仅做纯数据拟合退化曲线却讲不清微观缺陷/载流子物理退化机制；② 无真实加速应力实验或物理失效分析支撑。
- **近亲分流**：器件全新结构设计与常规电学性能去 **TED**；宏观装备/软件可靠性统计去 **TR**；封装热机械工程去 **TCPMT**。

---

---

## 二、从全量无偏热点看 TDMR 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`reliability`(77), `sic`(40), `device`(37), `degradation`(36), `voltage`(29), `effects`(28), `gan`(27), `mosfets`(26), `power`(26), `modeling`(25), `materials`(25), `sub`(23), `mosfet`(22), `devices`(21), `stress`(21)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Electrical Behavior at Cryogenic Temperature of the Radiation-Tolerant Hourglass MOS Transistor
  - Influence of Gate Insulator Modulation on the Electrical and Material Properties of Dual-Gate InGaZnO Thin-Film Transistors
  - Investigation of AlSb Monolayer and Its Application in Single-Electron Transistor for Low-Power Switching and Toxic Gas Sensing
  - Field- and Temperature-Induced Drift in Multi-Level Al-Doped HfO <sub>2</sub> RRAM
  - Modeling and Evaluation of Single Event Effects on Hafnia-Based FeRAM
  - Reliability-Assisted Electro-Physical Modeling of Radiation-Induced Resistance Fluctuation in Nanosheet FET
  - 3D NAND Scaling Performance Enhancement Using 2D MoS <sub>2</sub> Channel
  - Influence of Epitaxial Layer Thickness on the Holding Voltage Scalability of Bi-Directional SCR Devices
  - Reliability-Aware Structural and Spacer Optimization of E-Shaped CombFET for Advanced CMOS Nodes
  - Effect of Transistor and Interconnect Scaling on Aging in Advanced SRAM
  - PVTVAD: PVT-Variation-Aware Fault Diagnosis in ReRAM-Based CAM Arrays
  - Influence of Short-Circuit Time on Short-Circuit Failure Modes of Planar Silicon Carbide MOSFETs

---

## 三、TDMR “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **4.0 个**、定理覆盖率 **3.8%**、伪代码 **3.8%**、复杂度 **19.2%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **11.0 张**、表数中位 **2.5 张**、消融覆盖率 **0.0%**、开源代码 **3.8%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TDMR**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
