# IEEE Transactions on Medical Imaging（TMI）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **220 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TMI** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TMI 专属领域问题基因与避坑红线

### `#16` IEEE Transactions on Medical Imaging（TMI）
- **基本定位与主办学会**：IEEE EMBS、SPS、NPSS、UFFC 等多学会合办的**全球医学影像领域无可争议第一皇冠**（与 *Medical Image Analysis* 并称医学影像双雄），在刊正常。
- **一句话看懂审稿人口味**：**“决不收把自然图像 CV 模型改个名、跑一个公开医学分割数据集涨 0.5% Dice 的纯刷榜水文！”** TMI 审稿人（一半是算法科学家、一半是医学物理与临床专家）最看重**成像物理先验（k-space/投影域/光学散射）、解剖结构先验、跨医院/跨设备/跨扫描协议的域泛化能力，以及严谨的统计显著性与临床意义解读**！
- **科学问题基因与高命中切入范式**：
  1. **医学成像物理重建与逆问题**：低剂量 CT 去噪重建、欠采样 MRI 快速加速重建（k-space 物理一致性约束）、PET 衰减校正与运动伪影消除。
  2. **精准医学图像分割、配准与计算病理**：超千兆像素全切片病理（WSI）多示例学习、跨模态形变配准（拓扑保持/微分同胚约束）、弱监督/零样本医学基础模型。
  3. **多中心临床诊断、预后与不确定性量化**：解决不同医院扫描仪域偏移、标注专家分歧与临床高风险决策的可靠校准不确定性估计。
- **典型写作骨架与证据硬通货**：11–14 页；硬通货为**多公开基准 + 独立外部中心（External Validation Cohort）测试 + 严格按患者级别划分（Patient-Level Split，严防切片级数据泄露！）+ 统计显著性检验（配对 Wilcoxon/DeLong 检验 p 值）+ 清晰解剖边界叠加可视化与临床医生评估/误差分析**。
- **高频拒稿红线**：① **切片级随机切分导致同一患者图像同时进入训练集和测试集**（直接判死刑！）；② 缺乏成像物理/解剖医学先验，仅做通用 CV 缝合；③ 仅测单个单中心小库，不做统计显著性检验与失败病例剖析。
- **近亲分流**：非影像类临床健康数据/EHR/多模态可穿戴去 **JBHI**；纯自然图像复原去 **TIP**；纯光学计算成像硬件去 **TCI**。

---

---

## 二、从全量无偏热点看 TMI 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`image`(88), `segmentation`(83), `learning`(74), `medical`(62), `reconstruction`(37), `network`(36), `imaging`(33), `brain`(32), `mri`(30), `diffusion`(26), `prediction`(20), `multimodal`(19), `ultrasound`(19), `classification`(18), `fusion`(18)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Dual-Dynamic In-Context Learning for Medical Image Segmentation
  - Dementia Etiology Diagnosis via Collaborative Meta Knowledge Enhancement
  - Comprehensive Analysis of Relative Pressure Estimation in Type B Aortic Dissection Utilizing 4D-Flow MRI
  - Endo-TTAP: Robust Endoscopic Tissue Tracking via Multi-Facet-Guided Attention and Hybrid Flow-Point Supervision
  - <i>RankByGene</i> : Gene-Guided Histopathology Representation Learning Through Cross-Modal Ranking Consistency
  - Annotation-Efficient Semi-Supervised and Active Learning for Breast Cancer Segmentation in DCE-MRI
  - FreqPath-Net: Frequency-Aware Spectral--Orthogonal Network for Histopathological Nuclei Segmentation
  - Prototype-Guided Multimodal Retrieval for Knowledge-Assisted Interventional Radiology
  - <i>μ</i> NeuFMT: Background-Optical-Property-Adaptive Fluorescence Molecular Tomography via Implicit Neural Representation
  - Self-Adaptive Ring Artifact Reduction Method for Spectral Photon Counting CT
  - Motion Artifact-Aware Self-Supervised Representation Learning for 3-D Brain MRI Motion Artifact Reduction
  - Corrections to "EPT-Net: Edge Perception Transformer for 3-D Medical Image Segmentation"

---

## 三、TMI “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **12.0 个**、定理覆盖率 **5.0%**、伪代码 **26.8%**、复杂度 **43.6%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **5.0 张**、消融覆盖率 **57.3%**、开源代码 **58.6%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TMI**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
