# IEEE Transactions on Intelligent Vehicles（TIV）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **150 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TIV** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TIV 专属领域问题基因与避坑红线

### `#2` IEEE Transactions on Intelligent Vehicles（TIV）
- **基本定位与主办学会**：IEEE Intelligent Transportation Systems Society（ITSS）主办的智能汽车与自动驾驶专属期刊，在刊正常，紧扣高阶自动驾驶（L3–L5）核心技术栈。
- **一句话看懂审稿人口味**：锚定**“车辆本体智能与行车安全闭环”**——无论是多模态感知（BEV/Occupancy）、交互意图预测、端到端自动驾驶，还是极限工况底盘控制与车路协同，审稿人都要问：**“在真实长尾危险场景（Corner Cases）与实时算力约束下，闭环安全表现如何？”**
- **科学问题基因与高命中切入范式**：
  1. **自动驾驶端到端与闭环规控**：克服开环模仿学习误差累积，结合世界模型、安全护栏（CBF/MPC）与大模型推理解决长尾交互博弈。
  2. **车端多传感器鲁棒感知与定位**：极端雨雾雪/传感器失效下的激光雷达-毫米波-视觉融合、4D 占用栅格预测与高精建图。
  3. **人机共驾、车队协同与高动态底盘控制**：极限附着路面稳定性控制、混合交通流协同换道与驾驶权平滑接管。
- **典型写作骨架与证据硬通货**：11–14 页；硬通货为**闭环仿真评测（CARLA / nuPlan / Waymax，严禁只报开环 L2 误差！）+ 权威公开自动驾驶集（nuScenes/Waymo/Argoverse）+ 碰撞率/舒适度/实时毫秒级推理耗时**，附**实车测试（Real-Vehicle Experiments）**极大幅度加分。
- **高频拒稿红线**：① 规控类论文仅做开环轨迹拟合或玩具 2D 质点仿真，忽略车辆动力学约束与交互闭环；② 通用图像目标检测生硬换个 KITTI 集却无自动驾驶场景特异性设计。
- **近亲分流**：偏宏观路网流量与红绿灯调度去 **TITS**；偏车联网无线通信物理层去 **TVT**；偏电动车三电硬件去 **TTE**。

---

---

## 二、从全量无偏热点看 TIV 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`vehicles`(59), `intelligent`(42), `autonomous`(39), `vehicle`(32), `control`(28), `information`(24), `notice`(22), `retraction`(22), `driving`(18), `learning`(18), `detection`(14), `publication`(12), `table`(12), `contents`(12), `electric`(10)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Bounded Fault-Tolerant Formation Control of NMSVs for Capturing Non-Cooperative Target With Cyber and Actuator Failures
  - Enhancing State Estimator for Autonomous Racing: Leveraging Multi-Modal System and Managing Computing Resources
  - To New Beginnings: A Survey of Unified Perception in Autonomous Vehicle Software
  - An Efficient Wide-Range Pseudo-3D Vehicle Detection Using A Single Camera
  - Saliency Guided Siamese Attention Network for Infrared Ship Target Tracking
  - IEEE Transactions on Intelligent Vehicles Publication Information
  - Unreliable Pedestrian Detection and Driver Alerting in Intelligent Vehicles
  - Design of Vehicle Image Stabilization System and Imaging Quality Impact Test for Typical Grasslands
  - Table of Contents
  - The Transactions on Intelligent Vehicles Information
  - RL-$H_{\!\infty }$ Formation Containment for HITL-AUVs With Predefined-Time-Accuracy Observer
  - From Local to Global: A Vectorized HD Map Construction System for Intelligent Vehicles

---

## 三、TIV “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **15.0 个**、定理覆盖率 **16.0%**、伪代码 **32.7%**、复杂度 **58.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **4.0 张**、消融覆盖率 **32.7%**、开源代码 **33.3%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TIV**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
