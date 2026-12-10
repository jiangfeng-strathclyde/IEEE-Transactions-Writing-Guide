# IEEE Transactions on Computational Imaging（TCI）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **146 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TCI** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TCI 专属领域问题基因与避坑红线

### `#63` IEEE Transactions on Computational Imaging（TCI）
- **基本定位与主办学会**：IEEE Signal Processing Society 牵头、联合 CASS/EDS/Photonics 等多学会创办的计算成像旗舰，在刊正常，兼具**物理光学深度与信号重建数学硬核度**。
- **一句话看懂审稿人口味**：**“计算成像 = 物理前向成像系统 + 逆问题计算重建（甚至软硬件联合优化 Co-design）”**！脱离物理成像机理的纯图像后处理绝对不适合 TCI。
- **科学问题基因与高命中切入范式**：
  1. **光学-算法端到端联合设计（End-to-End Optical Co-design）**：联合优化超表面/衍射光学元件（DOE）/编码孔径相位掩模与后端重建网络，突破传统相机景深、光谱或分辨率极限。
  2. **物理先验驱动的逆问题重建**：面向 CT/MRI/超声、无透镜成像、非视距成像（NLOS）、全息/相位恢复、高光谱快照成像（CASSI），融合 Plug-and-Play、展开网络或扩散先验求解病态逆问题。
  3. **新物理传感机制建模**：单光子雪崩二极管（SPAD）、事件相机（Event Camera）、量子成像的精确噪声统计模型与重建理论。
- **典型写作骨架与证据硬通货**：12–15 页；第 II 节通常直奔**精确物理前向模型 $y = \mathcal{A}(x) + n$**（含点扩散函数 PSF、系统标定与噪声统计）；实验硬通货是**仿真验证 + 真实光学实验台实拍（Real Experimental Data / Prototype Measurements）+ 系统标定误差分析**。
- **高频拒稿红线**：① 拿现成普通 RGB 照片做超分/去噪/分割，完全没有物理成像系统或传感器前向模型（秒拒，应投 TIP）；② 仅有理想仿真，缺乏真实物理采集数据或未讨论系统标定失配（Model Mismatch）。
- **近亲分流**：纯医学临床影像诊断去 **TMI**；普通自然图像复原去 **TIP**；遥感星载成像去 **TGRS**。

---

---

## 二、从全量无偏热点看 TCI 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`imaging`(69), `reconstruction`(46), `image`(24), `network`(21), `tomography`(20), `learning`(18), `deep`(18), `diffusion`(13), `neural`(13), `isar`(10), `mri`(10), `super-resolution`(10), `radar`(9), `spectral`(9), `sparse`(9)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Snapshot Compressive Hyperspectral Image Reconstruction via Complementary Priors
  - Wide Color Gamut Imaging System Using a Multispectral Image Sensor for a Mobile Device
  - Ozone Cues Mitigate Reflected Downwelling Radiance in LWIR Absorption-Based Ranging
  - M <sup>3</sup> Depth: Wavelet-Enhanced Depth Estimation on Mars via Mutual Boosting of Dual-Modal Data
  - Multi-Contextual State Space Models for Compressive Light Field Reconstruction Over Coded Aperture
  - A Low-complexity Nonlinear Pre-weighted Beamformer for High-resolution Ultrasound Image Reconstruction
  - Moving Targets Imaging by SVD of a Space-Velocity MIMO Radar Data Driven Matrix
  - DANG: Data Augmentation Based on NIR-II Guided Diffusion Model for Fluorescence Molecular Tomography
  - RNSplat: Radar Neural Splatting for 3D Reconstruction and Novel View Synthesis From ISAR Image Sequences
  - HEDU-Net: Improving Spectral Snapshot Compressive Imaging With Explicable Degradation Compensation
  - Hyperspectral Unmixing Under Endmember Variability: A Variational Inference Framework
  - Scan-Adaptive MRI Undersampling Using Neighbor-Based Optimization (SUNO)

---

## 三、TCI “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **23.0 个**、定理覆盖率 **31.5%**、伪代码 **45.2%**、复杂度 **52.1%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **10.0 张**、表数中位 **3.0 张**、消融覆盖率 **19.9%**、开源代码 **36.3%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TCI**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
