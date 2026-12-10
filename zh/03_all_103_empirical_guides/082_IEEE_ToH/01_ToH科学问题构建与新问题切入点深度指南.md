# IEEE Transactions on Haptics（ToH）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **37 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **ToH** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、ToH 专属领域问题基因与避坑红线

### `#82` IEEE Transactions on Haptics（ToH）
- **基本定位与主办学会**：IEEE Computer Society、RAS、CES 联合主办的**触觉技术与力反馈领域全球唯一顶级专刊**，在刊正常。
- **一句话看懂审稿人口味**：跨越**机电硬件、力学渲染算法与人类触觉感知心理学（Psychophysics）**——核心问题永远围绕“如何让机器精准合成、传递或感知人类皮肤与肌肉的力觉/纹理/温度/振触觉”。
- **科学问题基因与高命中切入范式**：
  1. **新型触觉致动器与可穿戴触觉接口**：超声波空中触觉、表面静电摩擦调变、柔性皮肤贴片致动器、高透明力反馈遥操作主手与 VR 触觉手套。
  2. **物理驱动触觉渲染与高频率控制**：千赫兹（1 kHz）级刚体/软组织碰撞无源性（Passivity）稳定渲染、真实材质表面纹理数据驱动建模。
  3. **人类触觉心理物理学与机器人触觉传感**：人类最小可觉差（JND）阈值实证、视触觉跨模态错觉机理、高分辨率电子皮肤感知。
- **典型写作骨架与证据硬通货**：10–14 页；硬件类必含力/位移/频响带宽实测；交互/渲染类几乎**必配规范的人类被试心理物理实验（IRB 伦理批准、阶梯法/2AFC 辨别实验、ANOVA 统计显著性与置信区间）**。
- **高频拒稿红线**：① 声称提升了“逼真触觉体验”却**没有做人类被试对照心理物理实验**；② 触觉硬件带宽/延迟脱离人类皮肤感知生理区间。
- **近亲分流**：偏视觉图形 VR 交互去 **TVCG**；偏纯机器人操作抓取控制去 **T-RO**；偏机电精密驱动无触觉人因去 **TMECH**。

---

---

## 二、从全量无偏热点看 ToH 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`haptic`(57), `feedback`(29), `tactile`(28), `perception`(23), `vibrotactile`(17), `haptics`(17), `virtual`(17), `rendering`(13), `vibration`(13), `force`(13), `touch`(12), `device`(11), `human`(11), `stimulation`(10), `control`(9)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - From Keystrokes to Auditory Textures: Structural Acoustic Analysis of an Emergent Haptic Soundscape
  - Haptic Tracing: A New Paradigm for Spatialized Vibrotactile Haptic Rendering
  - Spatio-Temporal Control of Vibrotactile Stimulation on OLED Displays With Inverse Filtering
  - A Wearable Shoulder Skin-Deformation Device Generating Illusory Forces for Posture Correction
  - Propeller-Based Handheld Force-Feedback Device for Navigation
  - VibGrasp: Spatiotemporal Vibration Based Multimodal Haptic Rendering With a Lightweight Exo-Glove for 3D Shape Perception
  - Investigating the Role of Vibrotactile Cue Sequencing in Inducing Intuitive Wrist Motion From a Stationary Pose
  - Evaluating Perceptual Performance With Pixel-Based Tactile Images
  - Guest Editorial: World Haptics Conference 2025
  - Reconciling Reduced the Sense of Ownership and Agency Toward a Virtual Keypad With Enhanced Haptic Experience Using Visually Adjusted Self-Haptics for Key-Input Interaction
  - Active Lubrication Brakes in Tabletop and Hand-Held Haptic Surgical Drilling Simulators
  - ThermalTexture: Temperature-Integrated Surface Rendering Using Thermal Referral Induced by Texture Slip-Feedback

---

## 三、ToH “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **7.0 个**、定理覆盖率 **2.7%**、伪代码 **8.1%**、复杂度 **10.8%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **10.0 张**、表数中位 **2.0 张**、消融覆盖率 **0.0%**、开源代码 **8.1%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **ToH**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
