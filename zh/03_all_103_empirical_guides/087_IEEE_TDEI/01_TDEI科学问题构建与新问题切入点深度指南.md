# IEEE Transactions on Dielectrics and Electrical Insulation（TDEI）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **41 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TDEI** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TDEI 专属领域问题基因与避坑红线

### `#87` IEEE Transactions on Dielectrics and Electrical Insulation（TDEI）
- **基本定位与主办学会**：IEEE Dielectrics and Electrical Insulation Society（DEIS）唯一核心旗舰，在刊正常，是**高电压工程、绝缘材料物理与电介质击穿领域全球第一权威**。
- **一句话看懂审稿人口味**：锚定**“强电场下固/液/气电介质的极化、电荷输运、老化、局部放电与击穿物理机理”**——必须结合高压实验观测与微观电荷/陷阱/化学键机理，绝不收只测几个宏观指标却讲不清机理的材料流水账。
- **科学问题基因与高命中切入范式**：
  1. **高压电力装备绝缘与空间电荷物理**：HVDC 交联聚乙烯（XLPE）/聚丙烯环保海缆的空间电荷积聚（PEA 实测）、电树枝生长与沿面闪络抑制。
  2. **极端工况与宽禁带电力电子高频绝缘**：高频陡脉冲（SiC/GaN 驱动）与高空低气压下的电机绕组/封装局部放电（PD）老化机理与智能诊断。
  3. **先进纳米复合电介质与高储能薄膜**：高储能密度聚合物电容器薄膜、自修复绝缘材料与环保替代气体（替代 $\text{SF}_6$）击穿特性。
- **典型写作骨架与证据硬通货**：8–11 页；硬通货为**标准高压击穿测试（威布尔 Weibull 统计分布）、空间电荷 PEA 测试、介电谱（BDS）、局部放电 PRPD 谱图 + 微观物理/化学表征（陷阱能级 TSDC、分子动力学/量子化学 DFT 佐证）**。
- **高频拒稿红线**：① 纯化工合成配方流水账，缺乏电介质物理机制与高压绝缘性能实证；② 击穿电压样本量过少、不做 Weibull 统计分析。
- **近亲分流**：偏电网输变电系统级保护去 **TPWRD**；偏半导体芯片栅氧微观可靠性去 **TDMR**。

---

---

## 二、从全量无偏热点看 TDEI 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`insulation`(81), `characteristics`(59), `discharge`(52), `dielectric`(47), `oil`(42), `electrical`(41), `transformer`(39), `aging`(32), `properties`(31), `breakdown`(29), `thermal`(29), `insulating`(28), `partial`(28), `ester`(26), `electric`(26)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Impact of Moisture Content on the Bridging Characteristics of Cellulose Particles in Flowing Transformer Oil
  - A Practical Approach for Estimating Short Interturn Fault Severity in Turbogenerator Rotor Using RSO Measurement
  - Long-Term Aging Dynamics and Curing Mechanisms: Key Factors and Insights for ±525-kV HVdc XLPE Cable Durability
  - Evaluation of Oil-Paper Insulation Condition Based on Correlation Analysis of Isothermal Relaxation Current and Breakdown Characteristics
  - Self-Heating Induced Differential Resistance in Complementary FET: The Role of Dielectric Insulation in Thermal Dynamics
  - IEEE Transactions on Dielectrics and Electrical Insulation Information for Authors
  - Interfacial Charges Dynamics in Power Module Packaging Under DC and Square-Wave Voltages
  - Density Functional Theory Deciphering of Electric-Field Response in PTFE Linking Molecular Polarization to Dielectric Breakdown
  - Simulation of Space Charge Distribution in the Insulator Under Negative DC Voltage and Its Impact on Ice Flashover Voltage
  - Analysis of Droplet Motion Characteristics on the Surface of Silicone Rubber Sample Based on Ellipsoidal-Notch Droplet Model
  - Multispectral Detection and Diagnosis of Multisource Discharges on Epoxy Fiberglass Board
  - Effects of Moisture on Dissolved Gas Diffusion in Vegetable-Based Insulating Oil

---

## 三、TDEI “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **6.0 个**、定理覆盖率 **0.0%**、伪代码 **0.0%**、复杂度 **0.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **1.0 张**、消融覆盖率 **0.0%**、开源代码 **2.4%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TDEI**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
