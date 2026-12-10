# IEEE Transactions on Terahertz Science and Technology（T-TST）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **48 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **T-TST** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、T-TST 专属领域问题基因与避坑红线

### `#70` IEEE Transactions on Terahertz Science and Technology（T-TST）
- **基本定位与主办学会**：IEEE MTT-S 主办的**太赫兹（0.1–10 THz）交叉科学旗舰**，在刊正常，填补微波电子学与红外光子学之间的“太赫兹间隙（THz Gap）”。
- **一句话看懂审稿人口味**：高度聚焦 **0.1–10 THz 频段的物理与工程极限突破**——由于高频损耗极大、器件输出功率微弱、测量标定极其困难，审稿人极度推崇**扎实的太赫兹源/探测器/片上波导/成像光谱/通信实验表征与精确损耗/噪声校准**。
- **科学问题基因与高命中切入范式**：
  1. **固态与光子太赫兹源、倍频器与超灵敏探测器**：CMOS/InP/GaN 亚太赫兹收发机、量子级联激光器（QCL）、超导 HEB/SIS 混频器与二维材料室温太赫兹探测。
  2. **太赫兹超表面、波导与片上集成系统**：低损耗太赫兹硅基波导、高速电控/光控可重构太赫兹波束调控器件。
  3. **太赫兹时域光谱（THz-TDS）、无损成像与超高速通信**：生物大分子指纹谱识别、安全无损检测成像及 >100 Gbps 太赫兹无线链路实测。
- **典型写作骨架与证据硬通货**：9–12 页；硬通货为**真实太赫兹光学/电子测试台标定数据（输出功率、转换效率、NEP 噪声等效功率、频谱动态范围、实测眼图或成像分辨率）+ 完整损耗与校准误差剖析**。
- **高频拒稿红线**：① 工作频段明显低于 0.1 THz（如普通 28 GHz 毫米波，应投 TMTT/TAP）；② 仅做理想仿真超材料吸收器，未考虑真实金属趋肤损耗、工艺公差且无实测数据。
- **近亲分流**：低于 100 GHz 微波/毫米波去 **TMTT / TAP**；器件载流子底层物理去 **TED**。

---

---

## 二、从全量无偏热点看 T-TST 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`terahertz`(164), `thz`(59), `technology`(56), `information`(56), `ghz`(47), `science`(41), `antenna`(27), `power`(20), `authors`(18), `microwave`(18), `theory`(18), `society`(18), `table`(18), `contents`(18), `publication`(18)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - A Self-Calibrated Open Resonator Method for Effective Surface Resistance Measurement
  - All-Dielectric Frequency-Diverse Terahertz Antenna for Multisource Direction-of-Arrival Estimation
  - Terahertz Pulsed-Magnet Gyrotron Experiment With Millisecond-Level Duration and Hard-Excitation-Induced Hysteresis
  - Create Change
  - IEEE Transactions on Terahertz Science and Technology Information for Authors
  - A Lens-to-Lens System for Characterizing Silicon-Integrated Metasurfaces at Terahertz Frequencies
  - Polarization-Insensitive Hybrid Optical Fiber and THz Wireless Transmission at 300 GHz Enabled by Blockwise Alamouti Coding
  - Profiling THz Beams With Off-Label Use of Infrared Microbolometric Cameras
  - Phonon-Mediated Tailoring of Dielectric Properties in BaHgGeSe$_{4}$ for Collinear Narrowband THz Generation
  - THz Power Scaling Up To 1.6 mW in Fiber-Coupled ASOPS THz TDS With a 1 GHz Dual-Comb Laser
  - Sub-Terahertz Fully Metallic Sliding-Aperture Wide-Angle-Multibeam Antenna Based on Reduced-Spacing Mixed-Waveguide Phase Shifter Array
  - Expend Your Network, Get Rewarded

---

## 三、T-TST “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **7.5 个**、定理覆盖率 **0.0%**、伪代码 **0.0%**、复杂度 **6.2%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **10.0 张**、表数中位 **2.0 张**、消融覆盖率 **0.0%**、开源代码 **6.2%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **T-TST**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
