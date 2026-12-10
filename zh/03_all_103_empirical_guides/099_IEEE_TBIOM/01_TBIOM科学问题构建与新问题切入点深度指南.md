# IEEE Transactions on Biometrics, Behavior, and Identity Science（TBIOM）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **51 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TBIOM** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TBIOM 专属领域问题基因与避坑红线

### `#99` IEEE Transactions on Biometrics, Behavior, and Identity Science（TBIOM）
- **基本定位与主办学会**：IEEE Biometrics Council 主办的生物特征识别与身份科学专属旗舰，在刊正常，由原生物识别顶会 IJCB/BTAS 社群核心支撑。
- **一句话看懂审稿人口味**：**以“身份认证安全性、鲁棒性、反欺骗与人口学公平性”为绝对核心**——一切视觉、语音、步态或行为建模都必须服务于**身份辨识、防伪攻击（PAD/Deepfake）或行为身份理解**。
- **科学问题基因与高命中切入范式**：
  1. **复杂无约束生物特征识别**：遮挡/跨年龄/低分辨率人脸、远距离步态、虹膜/掌纹/静脉/心电等新兴或跨模态生物特征识别。
  2. **呈现攻击检测（PAD）与 Deepfake/换脸防伪**：针对未知材质面具、跨生成模型伪造（Diffusion/GAN）的零样本泛化防御。
  3. **生物特征隐私保护与公平性（Bias & Fairness）**：可撤销生物模板（Cancelable Biometrics）、同态加密匹配，以及跨性别/种族/年龄组误差均衡化。
- **典型写作骨架与证据硬通货**：11–14 页；必设 `Related Work`；实验硬通货是**生物识别专属评测协议与指标（TAR@FAR=1e-4/1e-5、EER、HTER、ACER、ROC/DET 曲线）+ 严格跨库/跨攻击类型协议（Cross-dataset / Leave-one-attack-out）+ 公平性偏差分析**。
- **高频拒稿红线**：① 仅在同库同攻击协议下报 99.9% 准确率，缺乏跨库、跨传感器或未知攻击泛化测试；② 未遵循生物特征标准指标（只报分类 Accuracy 而无 FAR/FRR/EER）；③ 忽视伦理合规与敏感人脸数据使用许可。
- **近亲分流**：偏密码取证与广义信息安全去 **TIFS**；偏通用视觉表征去 **TPAMI**；偏情绪心理计算去 **TAFFC**。

---

## 二、从全量无偏热点看 TBIOM 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`recognition`(72), `face`(64), `biometrics`(45), `detection`(39), `learning`(37), `identity`(37), `behavior`(33), `science`(30), `information`(27), `network`(24), `fingerprint`(23), `attack`(19), `person`(18), `biometric`(17), `feature`(17)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - SCOUT-IPAD: Scene-Conditioned Counterfactual Online Uncertainty-Gated Hypergraph Transformer for Incremental Pedestrian Anomaly Detection Across Dynamic Urban Scenes
  - CLIP4VI-ReID: Learning Modality-Shared Representations via CLIP Semantic Bridge for Visible-Infrared Person Re-Identification
  - Is There Evidence of Gender Bias in Iris Presentation Attack Detection Approaches?
  - Hybrid Biometric System Using Eyewitness Testimonies and Face Profile Images
  - OU-MB: The OU Multimodal Biometric Database and Its Performance Evaluation
  - Cross-Model Deepfake Detection Through Contourlet-Based Inter-Channel Spectral Analysis
  - Do You See What I Say? Generalizable Deepfake Detection Based on Visual Speech Recognition
  - Dynamic Neural Architecture Search for Micro-Expression Recognition
  - Behavioral Biometrics for Deceptive Impression Management in Asynchronous Video Interviews via Segment-Aware Multimodal MIL
  - Table of Contents
  - A Generalized Open-World Referring Expression Segmentation Approach to Biometric Forensics With Generative Multi-Agent System
  - A Systematic Failure Analysis of Vision Foundation Models for Open Set Iris Presentation Attack Detection

---

## 三、TBIOM “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **7.0 个**、定理覆盖率 **2.0%**、伪代码 **21.6%**、复杂度 **35.3%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **8.0 张**、表数中位 **7.0 张**、消融覆盖率 **43.1%**、开源代码 **60.8%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TBIOM**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
