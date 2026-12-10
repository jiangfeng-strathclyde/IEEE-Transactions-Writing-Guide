# IEEE Transactions on Energy Conversion（TEC）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **25 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TEC** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TEC 专属领域问题基因与避坑红线

### `#50` IEEE Transactions on Energy Conversion（TEC）
- **基本定位与主办学会**：IEEE PES 能源转换与电机领域老牌核心旗舰，在刊正常，以**旋转电机电磁物理与机电能量转换**为核心灵魂。
- **一句话看懂审稿人口味**：关注**“机械能/热能/化学能 ⇄ 电能”的物理换能装置本体**——尤其是新型永磁/磁通切换/游标/超导/无刷双馈电机的电磁解析建模、有限元多物理场（电磁-热-机械振动）优化、以及风/水/火发电机与物理储能换能器。
- **科学问题基因与高命中切入范式**：
  1. **新型高性能电机拓扑与磁场调制机理**：揭示气隙谐波磁场调制原理，突破高转矩密度、低转矩脉动、无稀土低成本或宽调速范围权衡。
  2. **多物理场精确解析与快速优化**：计及磁饱和、涡流损耗、退磁风险、电磁噪声（NVH）与温升的解析-有限元混合建模。
  3. **特种发电、储能与电磁能量捕获装置**：直驱海上风电大功率发电机、飞轮储能电机与新型高效换能系统。
- **典型写作骨架与证据硬通货**：9–12 页（极为精炼）；硬通货为**严密的磁场/等效磁路解析推导 + 2D/3D 有限元仿真（FEA）校核 + 真实加工电机样机对拖实验台实测（反电势波形、静态/动态转矩、温升与效率 Map）**。
- **高频拒稿红线**：① 纯电机外部控制算法却完全不涉及电机本体电磁设计或能量转换物理（应投 TIE）；② 仅做简单几何尺寸参数扫描，未揭示电磁场调制机理且无实物样机验证。
- **近亲分流**：纯变换器与控制律去 **TPEL / TIE**；纯磁材料微观物理去 **TMAG**；电动汽车综合电驱去 **TTE**。

---

---

## 二、从全量无偏热点看 TEC 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`control`(48), `magnet`(42), `permanent`(39), `motor`(35), `synchronous`(32), `current`(22), `machines`(19), `motors`(18), `optimization`(18), `pmsm`(18), `power`(17), `fault`(17), `energy`(17), `magnetic`(17), `rotor`(16)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Rotor Built-in Flux Barriers for Improving the Power Quality of Aircraft Wound Rotor Synchronous Generators
  - Open-Circuit Fault Diagnosis of Five-Phase Permanent Magnet Fault-Tolerant Motor System Based on Model-Data Hybrid Drive
  - Risk-Aware Time-Adaptive Conformal Quantile Regression for SoC Interval Estimation in Battery Energy Storage Systems
  - Modeling and Analysis of a Novel Cascaded Brushless Power-Fed PM Adjustable Speed Coupler
  - A Subdivision Analytical Model for Accurate Prediction, Rapid Positioning and Degree Evaluation of Irreversible Demagnetization of Permanent Magnets in Surface-Mounted Permanent Magnet Motors
  - Evaluation of Rotor Tolerances in Iron- and Air-Cored Halbach PM Machines
  - Constraint Control Strategy of Radial Active Magnetic Bearings for Maglev Flywheel Rotors: Modeling, Experiment and Prototype
  - Adaptive Phase Selection for Stator High-Impedance Grounding Fault Considering Winding Parameter Asymmetry and Nonlinear Potential Distribution
  - Enhanced Speed Control of SPMSMs via Physics-Informed Neural Network-Based Active Disturbance Rejection Control
  - A Virtual Flux Oscillator-Based Grid-Forming Control Strategy for DFIG
  - High Dynamic Cooperative Voltage Stabilization Control for the Generator and Energy Storage Based Aircraft Hybrid Electric Power System With Millisecond Class Transient Load Interference
  - Maximum Torque Enhancement Capability for Stator Modular Machines With Single-Tooth- and Multi-Tooth-Wound Modules

---

## 三、TEC “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **19.0 个**、定理覆盖率 **8.0%**、伪代码 **12.0%**、复杂度 **8.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **11.5 张**、表数中位 **3.0 张**、消融覆盖率 **0.0%**、开源代码 **0.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TEC**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
