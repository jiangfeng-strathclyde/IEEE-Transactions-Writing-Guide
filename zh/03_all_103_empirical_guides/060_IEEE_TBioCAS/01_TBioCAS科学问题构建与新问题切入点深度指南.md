# IEEE Transactions on Biomedical Circuits and Systems（TBioCAS）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **30 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TBioCAS** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TBioCAS 专属领域问题基因与避坑红线

### `#60` IEEE Transactions on Biomedical Circuits and Systems（TBioCAS）
- **基本定位与主办学会**：IEEE CASS 与 EMBS 联合主办的**生物医学集成电路与微系统绝对第一顶刊**，在刊正常。
- **一句话看懂审稿人口味**：**“电路极限功耗/微伏级噪声性能 × 严苛生物安全性与真实生物体接口验证”**！芯片不仅要省电（微瓦级）、低噪声（微伏级输入参考噪声），更要扛得住**电极-组织界面阻抗漂移、运动伪影、生物体散热温升限制（<1°C）与人体电磁安全标准（SAR）**！
- **科学问题基因与高命中切入范式**：
  1. **植入式脑机接口与闭环神经调控芯片**：高通道密度（百/千通道）超低噪声神经信号采集 AFE、片上尖峰压缩/癫痫实时检测解码、电荷平衡安全电刺激器。
  2. **可穿戴/无感生物传感与电化学微系统**：高共模抑制比（CMRR）干电极 ECG/EEG/EMG 前端、阻抗谱/生物荧光/微流控 CMOS 传感芯片。
  3. **植入式无线供能（WPT）与人体内高速低功耗通信**：跨组织超声/感应/人体耦合（HBC）能量与数据同步传输电路。
- **典型写作骨架与证据硬通货**：10–13 页；硬通货为**真实流片芯片（Die Photo + 完整电路图 + 噪声谱密度/CMRR/NEF/PEF 实测指标）+ 生理盐水/仿体/离体组织或动物/人体在体实测验证（In-vitro / In-vivo Validation）+ 与最新 JSSC/ISSCC/TBioCAS 的 FoM 对比表**。
- **高频拒稿红线**：① 纯软件生物信号 AI 分类算法，没有任何电路或硬件系统设计（应投 JBHI/TBME）；② 芯片设计忽略电极失调电压、生物安全电荷平衡或组织温升约束；③ 仅有理想电路仿真无流片或板级生物实测。
- **近亲分流**：纯生医信号软件算法去 **TBME / JBHI**；纯脑机康复范式实验去 **TNSRE**；通用非生医芯片去 **TCAS-I**。

---

---

## 二、从全量无偏热点看 TBioCAS 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`neural`(35), `circuits`(30), `wireless`(24), `biomedical`(22), `information`(22), `wearable`(15), `monitoring`(14), `channel`(14), `power`(13), `publication`(11), `table`(11), `contents`(11), `society`(11), `stimulation`(11), `recording`(11)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - A VPG-Based Adaptive Windowing PPG Sensor IC for Low-Power Wearable Monitoring
  - Guest Editorial—Selected Papers From the 2026 IEEE International Solid-State Circuits Conference
  - An Edge On-Chip-Learning Convolutional Spiking Neural Network Processor Based on Error Backpropagation via Spatiotemporal Nodes of Spike Events
  - AutoFIR: Automated Framework for Resource-Efficient EEG FIR Filtering on FPGAs
  - IEEE Transactions on Biomedical Circuits and Systems Publication Information
  - An Ultrasound-Powering Transmitter IC With Standing-Wave Peak Tracking for Real-Time Power Regulation of Brain Implants
  - Table of Contents
  - Ingestible Sensing Capsule With Magnetic-Based Localization Using a Wearable Belt
  - A 128-Channel Level-Crossing-Based Neural Digitization and Spike Sorting SoC With Compact Spatiotemporal Feature Extraction
  - Digital-Based Potentiostat and Mesoporous Microelectrode Co-Design for Non-Enzymatic Glucose Detection at 0.3 V-$V_{\mathrm{DD}}$ and 1.65 nW-Power
  - A High-Pixel-Density, Wide-DR Subretinal Prosthesis SoC With Power-Aware Light Adaptation and Charge-Recycling Local Dynamic Supply
  - IEEE Circuits and Systems Society Information

---

## 三、TBioCAS “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **9.0 个**、定理覆盖率 **0.0%**、伪代码 **6.7%**、复杂度 **50.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **13.0 张**、表数中位 **3.0 张**、消融覆盖率 **3.3%**、开源代码 **16.7%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TBioCAS**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
