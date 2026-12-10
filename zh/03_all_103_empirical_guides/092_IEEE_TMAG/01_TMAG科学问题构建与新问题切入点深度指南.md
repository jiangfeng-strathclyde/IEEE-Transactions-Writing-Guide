# IEEE Transactions on Magnetics（TMAG）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **150 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TMAG** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TMAG 专属领域问题基因与避坑红线

### `#92` IEEE Transactions on Magnetics（TMAG）
- **基本定位与主办学会**：IEEE Magnetics Society 唯一核心旗舰，在刊正常，与 INTERMAG、MMM、CEFC 等全球磁学与计算电磁顶会紧密绑定。
- **一句话看懂审稿人口味**：全面覆盖**磁学基础物理与自旋电子学（MRAM/斯格明子）、高性能永磁/软磁材料、计算电磁学低频有限元数值方法，以及磁传感器/磁记录/特种电磁致动器**；要求清晰的磁学物理图像与实验或高阶数值验证。
- **科学问题基因与高命中切入范式**：
  1. **自旋电子学与磁存储计算**：STT/SOT-MRAM 低功耗翻转动力学、反铁磁/拓扑磁斯格明子（Skyrmion）类脑与逻辑器件微磁学模拟与实测。
  2. **先进磁性材料与高频磁损耗物理**：低损耗高频软磁复合粉芯、无重稀土永磁体微观矫顽力机理、非晶/纳米晶磁致伸缩与磁热材料。
  3. **低频计算电磁学（CEM）与磁感应系统**：高精度电磁有限元（FEM）/模型降阶（MOR）/拓扑优化算法、超高灵敏度磁力计（TMR/GMR/磁通门）与无线传能磁耦合结构。
- **典型写作骨架与证据硬通货**：7–10 页（精炼高效）；硬通货为**微磁学仿真（MuMax3/OOMMF）或有限元高精度数值收敛验证 + 真实磁学测量（VSM/SQUID 磁滞回线、铁损测试、自旋器件实测电阻翻转曲线）**。
- **高频拒稿红线**：① 偏旋转电机整机机电能量转换与对拖实测（更适合 TEC）；② 仅调用商业有限元软件画个简单磁场云图，既无数值算法创新又无磁学材料/器件新发现。
- **近亲分流**：偏大功率电机整机与换能去 **TEC**；偏高频射频天线/微波去 **TAP / TMTT**；偏超导强磁体去 **TAS**。

---

---

## 二、从全量无偏热点看 TMAG 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`magnetic`(76), `magnet`(19), `motor`(17), `properties`(17), `modeling`(15), `sub`(15), `permanent`(14), `electromagnetic`(13), `motors`(13), `synchronous`(12), `field`(11), `analytical`(11), `considering`(10), `torque`(10), `magnetics`(9)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Temperature-Dependent Enhanced Gyrator–Capacitor SPICE Model for Ferrite-Core Inductors With High Permeability
  - Efficient Magnetic Field Calculations With Second Order Accuracy Using Linear Finite Elements in the Presence of Ferromagnetic Media
  - Air-Gap Field Modulation-Based EMN Model Applied for LNG Pump Cryogenic PMSM
  - Table of Contents
  - IEEE Magnetics Society Information
  - Imagine a community hopeful for the future
  - IEEE Transactions on Magnetics Institutional Listings
  - A Target-Disk Active Magnetic Bearing With Concentric Multi-Ring Flux-Concentrating Teeth: Topology, Modeling, and Stationary Prototype Demonstration
  - IEEE Transactions on Magnetics Publication Information
  - Investigation of Structural Heterogeneity in Soft Magnetic Materials Formed by Hot Powder Compaction
  - Enhanced Magnetoelectric Coupling With Robust High-Temperature Performance in Gd-Doped BiFeO <sub>3</sub> Ceramics Near the Morphotropic Phase Boundary
  - A Study on Performance Improvement of Axial Flux Motor Through Halbach Array and Same-Direction Skew

---

## 三、TMAG “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **10.0 个**、定理覆盖率 **0.7%**、伪代码 **2.7%**、复杂度 **7.3%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **6.0 张**、表数中位 **2.0 张**、消融覆盖率 **0.0%**、开源代码 **3.3%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TMAG**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
