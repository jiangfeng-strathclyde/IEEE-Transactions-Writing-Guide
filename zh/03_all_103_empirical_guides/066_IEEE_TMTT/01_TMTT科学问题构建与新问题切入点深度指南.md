# IEEE Transactions on Microwave Theory and Techniques（TMTT）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **162 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TMTT** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TMTT 专属领域问题基因与避坑红线

### `#66` IEEE Transactions on Microwave Theory and Techniques（TMTT）
- **基本定位与主办学会**：IEEE Microwave Theory and Technology Society（MTT-S）**全球微波、毫米波与射频领域绝对第一旗舰**，在刊正常，与 IMS 齐名。
- **一句话看懂审稿人口味**：**“高频电路物理与设计理论 + 实测破纪录的射频指标（PAE 效率、线性度、带宽、插入损耗、相位噪声、集成度）”**！从 PCB 微带/SIW 滤波器、GaN 宽带高效率功放（Doherty/LMBA）到毫米波 CMOS/SiGe MMIC 芯片及微波生物/工业雷达感知，**加工实测几乎是绝对铁律**。
- **科学问题基因与高命中切入范式**：
  1. **高效率宽带射频功率放大器与毫米波收发芯片**：面向 5G/6G 高峰均比信号的回退高效率功放、数字预失真（DPD）线性化、D 波段/亚太赫兹收发 MMIC。
  2. **高性能无源微波电路与可重构滤波器**：小型化超宽带/多通带/非互易滤波器、超材料波导与高功率微波开关。
  3. **微波精密感知、雷达与无线输能**：非接触生命体征微波雷达、微流体介电传感芯片与高效率微波无线传能整流阵列。
- **典型写作骨架与证据硬通货**：10–13 页；硬通货为**严密传输线/耦合矩阵/负载牵引解析推导 + 加工制版或流片实物照片 + 实测高频数据（VNA S 参数、大信号功率附加效率 PAE/ACLR、噪声系数、相位噪声）+ 与近 3 年 TMTT/JSSC 的详尽指标对比表**。
- **高频拒稿红线**：① 只有 ADS/HFSS 仿真无加工测试数据；② 仅调参数凑指标，缺乏可复现的综合设计流程与理论公式；③ 辐射天线为主（应投 TAP）。
- **近亲分流**：辐射天线与超表面去 **TAP**；太赫兹频段去 **T-TST**；中低频模拟集成电路去 **TCAS-I**。

---

---

## 二、从全量无偏热点看 TMTT 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`power`(53), `ghz`(37), `microwave`(32), `amplifier`(30), `network`(29), `phase`(26), `filters`(25), `bandpass`(23), `broadband`(23), `wideband`(23), `frequency`(20), `radar`(20), `filter`(20), `waveguide`(20), `compact`(19)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Physics-Guided Surrogate Optimization of Waveguide-to-Chip Transitions for Sub-THz Power Amplifier Modules
  - Front Cover
  - In-Plane Anisotropy of Nonlinear Harmonic Generation in Thin-Film LiTaO <sub>3</sub> -Based Surface Acoustic Wave Devices
  - Wide-Range Bandwidth-Tunable and Frequency/Bandwidth-Tunable Filters Based on Nonelectrically Contacting Tunable Resonators
  - Structured Slow-Wave-Enhanced Microwave Plasmonic Skyrmion Metadevice for Neural Network-Assisted Conformal Glucose Monitoring
  - Self-Shielded Compact Dual-/Tri-Band Bandpass Filters With Independently Controllable Passbands and FTZs Based on Mixed-Mode SIW Cavities
  - A Spatially Scalable Microwave Plasma Array Manipulated via a Reconfigurable Corporate-Feed Network
  - Millimeter-Wave GB-ArcSAR System for Infrastructure Monitoring: Precise Deformation Detection via Dual-Band Differential Phase
  - A Multichannel Microwave Sensing System for Simultaneous Detection of Sodium Chloride and Glucose Levels in Ternary Aqueous Solutions
  - A Hybrid Mode-Matching and Finite-Element Method Based on a Generalized Impedance Matrix and an Irregular Boundary
  - Guest Editorial: Special Issue on the 2025 Asia-Pacific Microwave Conference (APMC 2025)
  - Microwave Photonic Radar Jamming and Target Detection Integration Based on Advanced Waveform Editing, Forwarding, and Self-Squaring Reception

---

## 三、TMTT “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **16.0 个**、定理覆盖率 **0.6%**、伪代码 **4.9%**、复杂度 **11.7%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **13.0 张**、表数中位 **2.0 张**、消融覆盖率 **0.0%**、开源代码 **0.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TMTT**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
