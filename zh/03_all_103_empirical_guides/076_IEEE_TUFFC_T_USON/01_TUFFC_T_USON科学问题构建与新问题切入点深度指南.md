# IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control（TUFFC/T-USON）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **74 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TUFFC/T-USON** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TUFFC/T-USON 专属领域问题基因与避坑红线

### `#76` IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control（TUFFC）& `#102` IEEE Transactions on Ultrasonics（T-USON）〔2026 正式更名联动〕
- **基本定位与官方更名核验**：IEEE UFFC Society 绝对旗舰。**特别核验注意**：自 **2026 年 1 月 1 日起**，原 **`#76` IEEE TUFFC** 正式更名为 **`#102` IEEE Transactions on Ultrasonics（T-USON）**（清单中同时收录了旧名 `#76` 与新名 `#102`），铁电与频控相关方向同期归口 UFFC 学会关联期刊/专刊生态；两编号实质为同一历史传承旗舰的**更名前后形态**。
- **一句话看懂审稿人口味**：全球**医学超声、工业无损检测、声学换能器与压电物理的最高殿堂**！审稿人看重**声波物理传播方程、换能器机电耦合建模，以及真实超声系统（如 Verasonics 开放超声平台）仿体/离体/在体实测或换能器声场实测**。
- **科学问题基因与高命中切入范式**：
  1. **先进医学超声成像与超分辨技术**：平面波超快成像、超声定位显微（ULM）超分辨微血管成像、剪切波弹性成像、光声成像与自适应波束形成。
  2. **新型超声换能器与压电/铁电声学器件**：CMUT/PMUT 微加工超声阵列、高频血管内超声探头、声学超构表面与高 Q 值体声波（BAW/SAW）滤波器。
  3. **聚焦超声治疗与工业无损检测（NDT）**：经颅聚焦超声（FUS）相位畸变校正、空化监测与复杂复合材料超声相控阵缺陷反演。
- **典型写作骨架与证据硬通货**：10–14 页；硬通货为**清晰声学物理模型 + 仿真（Field II / k-Wave）+ 真实物理仿体（Phantom）/水听器声场扫描/离体或在体超声 B-mode 与定量对比度/分辨率指标（CNR、gCNR、FWHM）**。
- **高频拒稿红线**：① 仅用公开 B-mode 超声图像做常规深度学习分类/分割而完全不涉及声学物理、射频通道回波或成像机理（应投 TMI/JBHI）；② 缺乏真实超声探头或仿体实测数据。
- **近亲分流**：纯临床多模态医学图像 AI 分析去 **TMI**；纯生物医学电子芯片前端去 **TBioCAS**。

---

---

## 二、从全量无偏热点看 TUFFC/T-USON 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`ultrasound`(73), `imaging`(48), `acoustic`(32), `localization`(18), `frequency`(17), `microscopy`(17), `wave`(15), `table`(13), `contents`(13), `control`(13), `ferroelectrics`(13), `publication`(13), `ultrasonics`(13), `information`(13), `front`(13)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Cross amplitude modulation imaging: theory and basic principles
  - Cascaded Plane Wave Ultrasound Velocity Vector Imaging: In Vivo Feasibility in Carotid Arteries
  - Optical Tracking for Freehand Swept Synthetic Aperture Imaging
  - Table of Contents
  - Practical Demonstrations of FR3-Band Thin-Film Lithium Niobate Acoustic Filter Design
  - Real-Time Heterogeneous Helical Wave Spectrum Method for Transabdominal Passive Acoustic Mapping
  - IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control Publication Information
  - Front Cover
  - Quantitative Acoustic Attenuation Scanning Using a Phase-Insensitive Ultrasound Computed Tomography System
  - Theoretical Foundations of the Echo Envelope Statistical Modeling: A Tutorial
  - FPGA-Accelerated CNN Reconstruction for Low-Power Sparse-Array Ultrasound Imaging
  - A Polymer-Based CMUT Probe for Imaging the Spinal Cord in Rats

---

## 三、TUFFC/T-USON “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **8.0 个**、定理覆盖率 **1.4%**、伪代码 **5.4%**、复杂度 **13.5%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **2.0 张**、消融覆盖率 **2.7%**、开源代码 **10.8%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TUFFC/T-USON**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
