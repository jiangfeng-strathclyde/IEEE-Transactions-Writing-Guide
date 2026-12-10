# IEEE Transactions on Robotics（T-RO）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **220 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **T-RO** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、T-RO 专属领域问题基因与避坑红线

### `#10` IEEE Transactions on Robotics（T-RO）
- **基本定位与主办学会**：IEEE Robotics and Automation Society（RAS）无可争议的**机器人学全球第一皇冠期刊**，在刊正常，审稿标准之严苛与论文含金量在机器人界独步天下。
- **一句话看懂审稿人口味**：**“深度机器人学原理（数学/几何/物理/控制/规划） + 无懈可击的真实物理机器人硬核实验（Real-Robot Hardware Experiments）”**！在 T-RO，纯仿真论文几乎零录用率（除非是里程碑级纯数学运动学/规划理论）。
- **科学问题基因与高命中切入范式**：
  1. **灵巧操作、具身智能与接触动力学**：非结构化环境下的视触觉融合灵巧手操作、柔顺力控、可变形物体操控与长程移动操作（Mobile Manipulation）。
  2. **高动态运动控制与仿生/软体机器人**：四足/人形机器人复杂地形鲁棒全身控制（WBC/RL+MPC）、高速敏捷无人机穿越、软体机器人连续体力学建模与闭环控制。
  3. **鲁棒 SLAM、运动规划与多机协同**：极端退化环境下的因子图/神经紧耦合 SLAM、高维构型空间实时无碰撞最优规划与分布式多机探索。
- **典型写作骨架与证据硬通货**：14–18 页长文标杆；必须配备**高质量完整真机实拍视频（Supplementary Video）**；实验硬通货是**真实物理机器人多场景、多次重复成功率统计 + 对比当代顶级 SOTA 真机基线 + 消融与真实失败案例剖析**，开源代码与硬件清单极受推崇。
- **高频拒稿红线**：① **只有 MuJoCo/Isaac Gym/Gazebo 仿真，无真实物理机器人硬件验证**（95% 直接拒稿）；② 真机实验只是摆拍 1 次成功的演示视频，缺乏重复统计与强基线真机对比；③ 缺底层力学/几何/算法原理创新，仅做系统拼装。
- **近亲分流**：专攻矿山/森林/极地/深海等极端野外长时部署去 **T-FR**；偏精密机电结构与驱动器硬件创新去 **TMECH**；偏工厂产线自动化调度去 **T-ASE**。

---

---

## 二、从全量无偏热点看 T-RO 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`control`(28), `learning`(25), `robotic`(22), `robot`(22), `robots`(21), `planning`(19), `motion`(16), `manipulation`(13), `estimation`(12), `navigation`(11), `soft`(11), `multirobot`(11), `environments`(9), `slam`(9), `target`(8)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - A Shared Control Framework for Mobile Robots With Planning-Level Intention Prediction
  - SCOPE: Surround-View Collision Prediction via Panoramic Oriented TTC Estimation
  - Multicopter Reinforcement Learning Control With Safety Guarantees
  - DeFM: Learning Foundation Representations From Depth for Robotics
  - RPT*: Global Planning With Probabilistic Terminals for Target Search in Complex Environments
  - HD-SLAM: Hash-Grid-Assisted Photometric-Geometric-Decoupled Continuous Gaussian Splatting SLAM
  - VLingNav: Embodied Navigation With Adaptive Reasoning and Visual-Assisted Linguistic Memory
  - Scalable Factor Graph-Based Heterogeneous Bayesian DDF for Dynamic Systems
  - QuadricsReg: Large-Scale Point Cloud Registration Using Semantic Quadric Primitives
  - Magnetization-Encoded Soft Millirobots: Parametric Decoupling and On-Demand Drug Delivery in Complex Environments
  - Curvature-Constrained Vector Field for Motion Planning of Nonholonomic Robots
  - Trajectory Prediction via Bayesian Intention Inference Under Unknown Goals and Kinematics

---

## 三、T-RO “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **25.0 个**、定理覆盖率 **27.3%**、伪代码 **53.2%**、复杂度 **65.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **14.0 张**、表数中位 **5.0 张**、消融覆盖率 **29.5%**、开源代码 **49.1%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **T-RO**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
