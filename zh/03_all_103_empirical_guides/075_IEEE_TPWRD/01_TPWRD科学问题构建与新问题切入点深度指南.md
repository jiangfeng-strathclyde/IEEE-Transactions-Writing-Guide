# IEEE Transactions on Power Delivery（TPWRD）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **45 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TPWRD** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TPWRD 专属领域问题基因与避坑红线

### `#75` IEEE Transactions on Power Delivery（TPWRD）
- **基本定位与主办学会**：IEEE PES 输配电装备、继电保护与高压暂态领域老牌绝对旗舰，在刊正常，是电网硬件与保护工程师的最高圣殿。
- **一句话看懂审稿人口味**：紧扣**“电能从发电厂安全可靠输送到用户的每一米物理链路”**——核心关注**高压输电线路、HVDC 换流站、电力变压器、开关设备、电缆的电磁暂态（EMT）、雷电过电压、高频行波故障定位、继电保护速动性与绝缘故障诊断**！
- **科学问题基因与高命中切入范式**：
  1. **新型电力系统继电保护与行波故障测距**：破解高比例逆变器电源（弱馈、非工频故障电流）导致传统距离/差动保护拒动或误动的难题，实现毫秒级故障隔离与精准测距。
  2. **柔性直流输电（MMC-HVDC）与直流电网保护**：直流故障限流器、高压直流断路器配合、电磁暂态精准建模与雷击/操作过电压抑制。
  3. **输变电核心装备在线监测与电能质量**：变压器绕组变形/局部放电诊断、海缆/地下电缆热-电耦合评估与高频谐波溯源。
- **典型写作骨架与证据硬通货**：9–12 页；硬通货为**电磁暂态级仿真（PSCAD/EMTDC、EMTP-RV）或实时数字硬件在环测试（RTDS + 真实保护继电器）+ 高压实验室/变电站真实录波（COMTRADE 故障录波）验证**，高度看重**保护动作毫秒时间、抗过渡电阻能力、抗噪声/CT 饱和鲁棒性**。
- **高频拒稿红线**：① 用稳态工频相量模型去研究本应做微秒/毫秒级电磁暂态（EMT）分析的保护/行波/过电压问题；② 保护方案在极端工况（高阻接地、区外故障 CT 饱和、逆变器限流）下未验证防误动安全性。
- **近亲分流**：稳态大电网优化调度与功角稳定去 **TPWRS**；纯绝缘材料微观击穿机理去 **TDEI**；微网需求侧去 **TSG**。

---

---

## 二、从全量无偏热点看 TPWRD 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`power`(84), `fault`(55), `transmission`(38), `voltage`(36), `transformer`(32), `detection`(32), `protection`(30), `lines`(30), `distribution`(30), `line`(25), `control`(25), `considering`(23), `energy`(22), `transient`(22), `frequency`(22)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Effects of Lightning Current Peak, Rise Time, and Lightning Electromagnetic Pulse on Overvoltages Incoming to a Substation
  - Blank Page
  - Multi-Port Converter Based on a Delta-Type Cascaded H-Bridge for Soft Normally Open Points
  - Adaptability and Improvement of Distance Protection for Hybrid Cable–Overhead Line Systems in High-Density Grids
  - Dual-Branch Differential Fusion Encoding and Recurrent Vision Transformer for PD Pattern Recognition in Vehicle Cable Terminals
  - Admittance-Based Modeling and Validation of Three-Phase Transformers in Converter-Dominated Power Systems
  - Distributionally Robust Damping Optimization for Wind-Integrated VSC-MTDC Systems Considering Stochastic Power Fluctuations
  - Analysis of the Heavy Gas Action Mechanism of OLTC Oil Flow Relays With Different Flow Velocity Setting Values and a Novel Acceleration-Based Alarm Method
  - IEEE Transactions on Power Delivery Information for Authors
  - A Novel Ice-Melting Method for Overhead Ground Wires of Transmission Lines Based on Scott Transformer
  - Accurate Self-Synchronization Strategy for Pilot Differential Protection
  - A Four-Arm Modular Energy Storage Converter With High Power Density and Battery-Friendly Integration

---

## 三、TPWRD “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **23.0 个**、定理覆盖率 **4.4%**、伪代码 **6.7%**、复杂度 **20.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **12.0 张**、表数中位 **4.0 张**、消融覆盖率 **2.2%**、开源代码 **0.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TPWRD**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
