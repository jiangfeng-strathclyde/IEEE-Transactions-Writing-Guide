# IEEE Transactions on Field Robotics（T-FR）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **33 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **T-FR** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、T-FR 专属领域问题基因与避坑红线

### `#113` IEEE Transactions on Field Robotics（T-FR）〔近年新刊〕
- **基本定位与主办学会**：由机器人界传奇开放获取期刊 *Field Robotics* 正式并入 IEEE RAS 升级创办的**野外与极端环境机器人专属旗舰新刊**，在刊（2024–2025 迅速确立顶级口碑）。
- **一句话看懂审稿人口味**：**“走出空调实验室！直面风沙、泥泞、暗黑、GPS 拒止、高辐射、深海、矿井、农林与外星环境的真实长期自主作业！”** T-FR 极度反感只在实验室平整地板上跑 5 分钟的演示文，推崇真正能扛住真实野外残酷考验的系统级与算法级硬核工作。
- **科学问题基因与高命中切入范式**：
  1. **极端非结构化环境自主导航与 SLAM**：地下矿井/洞穴（DARPA SubT 风格）、浓雾/烟尘/雨雪、茂密森林、水下浑浊声光融合及月球/火星行星车长距离鲁棒建图定位。
  2. **野外物理交互与多机集群作业**：农林精准采摘/植保机器人、野外搜救与灾难应急、深海/极端风电巡检机器人系统集成与故障自愈。
  3. **长时野外部署经验与开源实测基准**：系统剖析野外长周期运行中的硬件磨损、感知退化、能源瓶颈与真实故障复盘（Lessons Learned）。
- **典型写作骨架与证据硬通货**：14–22 页（鼓励详实工程与实测记录）；硬通货为**真实户外/极端野外环境长距离/长时长实地试验数据 + 详尽硬件平台架构与环境挑战量化描述 + 真实失败案例复盘 + 野外实拍视频与开源数据集**。
- **高频拒稿红线**：① **仅在仿真或实验室平坦室内环境测试**（100% 不符 T-FR 核心定位，直接拒稿）；② 缺乏野外真实环境扰动（光照剧变、植被遮挡、打滑、通信中断）下的定量鲁棒性统计。
- **近亲分流**：实验室高精度通用机器人理论去 **T-RO**；工厂结构化产线自动化去 **T-ASE**；城市道路自动驾驶去 **TIV**。

---

---

## 二、从全量无偏热点看 T-FR 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`autonomous`(30), `field`(16), `planning`(15), `robotic`(13), `environments`(12), `robotics`(11), `navigation`(10), `localization`(10), `control`(8), `monitoring`(8), `inspection`(8), `learning`(8), `robot`(7), `vehicles`(7), `swarm`(6)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Digging for Data: Experiments in Rock Pile Characterization Using Only Proprioceptive Sensing in Excavation
  - Passivity-Based Tracking Control of a Planetary Rover With Robotic Arm
  - Swarm of Autonomous AAVs for Air Quality Estimation After an Industrial Fire
  - Dual-Modal Motion Planning and Control for Robotic Orchard Pruning Under Uncertainties
  - On the Characterization and Limits of 4-D Radar for Aided Inertial Navigation
  - Optimizing Indoor Farm Monitoring: Drone-Based Efficient Data Acquisition and 3-D Multiview Fusion for Instance-Level Strawberry Monitoring
  - WildOS: Open-Vocabulary Object Search in the Wild
  - MASH: MAstering Safe and High-Speed Quadruped Navigation With Adaptive Gait Transitions
  - An End-to-End Software Architecture Integrating Natural Language Mission Planning and Behavior Trees for Precision Agriculture
  - OmniPlanner: Universal Exploration and Inspection Path Planning Across Robot Morphologies
  - SKiD-SLAM: Resource-Aware Distributed Multirobot LiDAR SLAM for Planetary Missions With Field Deployments at Analog Sites
  - Open-Set 3-D Scene Graphs for Field Robotics: An Outdoor Case Study

---

## 三、T-FR “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **13.0 个**、定理覆盖率 **0.0%**、伪代码 **42.4%**、复杂度 **60.6%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **3.0 张**、表数中位 **5.0 张**、消融覆盖率 **42.4%**、开源代码 **57.6%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **T-FR**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
