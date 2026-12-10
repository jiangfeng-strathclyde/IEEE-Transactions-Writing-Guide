# IEEE Transactions on Broadcasting（TBC）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **53 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TBC** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TBC 专属领域问题基因与避坑红线

### `#62` IEEE Transactions on Broadcasting（TBC）
- **基本定位与主办学会**：IEEE Broadcast Technology Society（BTS）唯一核心旗舰，在刊正常，长期稳居电信与广电工程高影响梯队。
- **一句话看懂审稿人口味**：紧扣**“面向海量终端的高效广播、多播与高质量视音频内容分发”**——从物理层新广播标准（ATSC 3.0、DVB-I、5G Broadcast/MBS）、高可靠信道编码调制，到沉浸式视音频编码传输与主观体验质量（QoE）。
- **科学问题基因与高命中切入范式**：
  1. **新一代广播与 5G/6G 融合组播物理层**：非正交分层复用（LDM）、空天地一体卫星广播、单频网（SFN）同步与强多径抗干扰接收。
  2. **超高清/沉浸式视音频传输与 QoE 评估**：8K/HDR、全景视频、点云流媒体的码率自适应、丢包掩盖与无参考视频质量评价（VQA）。
  3. **广播基础设施智能化与新业务**：基于广播信号的无源感知/定位（Broadcast-based Positioning）、应急广播与智能运维。
- **典型写作骨架与证据硬通货**：10–14 页；高度青睐**对接国际广播标准（ATSC/DVB/3GPP MBS）的参数设置**；物理层类必含 BER/FER/覆盖率曲线与复杂度；视频/QoE 类必含标准视频库（LIVE/KoNViD/VVC 序列）主客观相关性（PLCC/SROCC）与码率节约表。
- **高频拒稿红线**：① 与广播、多播或视音频分发完全无关的点对点纯无线通信论文（应投 TWC/TVT）；② 仿真参数脱离主流广播标准带宽与帧结构。
- **近亲分流**：纯点对点无线通信去 **TWC / TCOM**；纯视频视觉理解去 **TCSVT**；跨模态内容理解去 **TMM**。

---

---

## 二、从全量无偏热点看 TBC 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`video`(40), `quality`(29), `image`(29), `broadcasting`(25), `compression`(25), `assessment`(23), `coding`(21), `information`(21), `broadcast`(17), `networks`(16), `point`(13), `optimization`(13), `joint`(12), `deep`(12), `network`(12)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - GenRTC: Generative Real-Time Video Conferencing via Joint Adaptive Coding and Bandwidth Estimation
  - UPDA: Unsupervised Progressive Domain Adaptation for No-Reference Point Cloud Quality Assessment
  - IEEE Transactions on Broadcasting Publication Information
  - Accurate Temporal Prior Modeling for Learned Video Compression
  - Toward Multi-Dimensional Quality Assessment of AI-Generated Images via Prompt-Guided Relational Learning
  - Deep Dynamic Point Cloud Attribute Compression Using Dual-Modal Motion Estimation and Spatio-Temporal Conditional Residual Coding
  - Diffusion Bridge-Based Joint Estimation and Detection Design for Superimposed-Pilot OFDM Receiver
  - LLM-Enhanced Transformer Self-Learning Framework for Dynamic Power Allocation in High-Throughput Satellite Communications
  - Inter-Frame Reference Dependency Motivated Initial Quantization Parameter Selection for Screen Content Video Rate Control Using VVC
  - Relevancy-Guided Adaptive Decoupling for Multi-Module Joint Optimization in Perceptual Video Coding
  - Table of Contents
  - Adaptive Picture Mirroring for Video Coding Efficiency Enhancement

---

## 三、TBC “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **18.0 个**、定理覆盖率 **9.4%**、伪代码 **17.0%**、复杂度 **69.8%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **4.0 张**、消融覆盖率 **22.6%**、开源代码 **15.1%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TBC**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
