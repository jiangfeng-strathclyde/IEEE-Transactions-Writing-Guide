# IEEE TWC 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标、句位功能分布与原文范例均来自 ``04_IEEE_TWC/papers/`` *(公开版略)* 内 **220 篇已核验 IEEE TWC 全文（98.2% 为 2024–2026 年超新文献）** 的自动化精准统计与标杆逐字精读，原始统计保存在 ``corpus_stats/corpus_summary.json``。

---

## 第一部分：题目（Title）——字数、起名公式与 IEEE TWC 避坑指南

在 IEEE TWC，审稿人看到题目第一眼不是看你的名字有多花哨，而是 **2 秒内锁定三要素**：**无线系统/物理架构是什么 + 核心技术机制/问题是什么 + 面向什么 6G 场景或约束**。

### 1. 220 篇精确字数统计（n = 220）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 4 词 | 7 词 | **8 词** | **10.0 词** | 10.3 词 | **12 词** | 14 词 | 18 词 |

- **黄金铁律**：题目严格控制在 **8–13 个英文实词**（IEEE 双栏排版刚好 1.5–2 行，克制干练；超过 16 词就显得臃肿，少于 6 词往往过泛像综述或书名）。
- **冒号使用率**：**34.5%（76/220 篇）** 带有冒号 `:`——明显低于遥感/CV 期刊（56%+）！**原因非常地道**：TWC 是工程物理与数学优化导向的顶刊，绝大多数作者更偏好**直截了当地写清技术与系统**，而不是强行造一个花哨的模型英文缩写名。

### 2. 220 篇总结出的“6 大起名结构范式”与真刊实测案例

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（全部来自本库 220 篇） | 适用流派与建议 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **核心方法/架构 + `for / in` + 系统/场景** | **103 篇 (46.8%)** | `[方法/架构] for/in [无线系统/物理场景] (Under/in the Face of [约束])` | • `Stacked Intelligent Metasurfaces for Multiuser Downlink Beamforming in the Wave Domain` (11词)<br>• `Holographic Metasurface-Based Beamforming for Multi-Altitude LEO Satellite Networks` (8词)<br>• `Hybrid Precoding for WideBand Millimeter Wave MIMO Systems in the Face of Beam Squint` (14词)<br>• `Hybrid Delay-Phase Precoding in Wideband UM-MIMO Systems Under True Time Delay and Phase Shifter Hardware Limitations` (16词) | **TWC 绝对首选！** 稳重、专业、无过度营销感，优化派与理论派通吃 |
| **2** | **双段冒号结构（主题/架构 : 视角/变量/方法）** | **58 篇 (26.4%)** | `[物理系统或核心问题]: [优化指标 / 联合变量 / 求解范式]` | • `Tri-Hybrid Beamforming for Radiation-Center Reconfigurable Antenna Array: Spectral Efficiency and Energy Efficiency` (12词)<br>• `Multiuser Communications With Movable-Antenna Base Station: Joint Antenna Positioning, Receive Combining, and Power Control` (14词)<br>• `Integrated Sensing and Communication With Massive MIMO: A Unified Tensor Approach for Channel and Target Parameter Estimation` (17词)<br>• `Integrated Sensing and Communications for Low-Altitude Economy: A Deep Reinforcement Learning Approach` (12词) | 当你的研究有**多个耦合优化变量**、**双指标（如 SE & EE）**或**特定算法/实测切入点**时极其好用 |
| **3** | **无介词直述复合名词短语** | **24 篇 (10.9%)** | `[使能技术]-Enabled/Aided/Assisted [无线核心系统/任务]` | • `Movable Antenna Enabled Integrated Sensing and Communication` (7词)<br>• `Movable Antenna-Aided Near-Field Integrated Sensing and Communication` (7词)<br>• `Energy-Efficient Probabilistic Semantic Communication Over Space-Air-Ground Integrated Networks` (8词)<br>• `Cooperative ISAC-Empowered Low-Altitude Economy` (4词) | 适合**开创性新物理组合**的早期卡位论文，简洁有力但要求正文极具开创度 |
| **4** | **缩写/概念名 + 冒号 + 完整说明** | **18 篇 (8.2%)** | `[Acronym / Crisp Concept]: [核心问题或机制说明]` | • `LinFormer: A Linear-Based Lightweight Transformer Architecture for Time-Aware MIMO Channel Prediction` (11词)<br>• `Sensing-Secure ISAC: Ambiguity Function Engineering for Impairing Unauthorized Sensing` (9词)<br>• `Movable Antenna-Enabled ISAC: Tackling Slow Antenna Movement, Dynamic RCS, and Imperfect CSI via Two-Timescale Optimization` (15词)<br>• `FAS Versus ARIS: Which Is More Important for FAS-ARIS Communication Systems?` (11词) | 仅在提出**独特神经网络架构（如 AI 派）**、**新安全/网络概念**或**对比思辨题**时使用，优化类论文切忌硬凑网络缩写名！ |
| **5** | **任务/系统 + `With / Using / via` + 使能机制** | **15 篇 (6.8%)** | `[任务或网络场景] With/Using/via [核心物理或算法机制]` | • `Near-Field Integrated Sensing and Communication With Extremely Large-Scale Antenna Array` (10词)<br>• `Generating High Dimensional User-Specific Wireless Channels Using Diffusion Models` (9词)<br>• `Near-Field Beam Tracking With Extremely Large Dynamic Metasurface Antennas` (9词) | 当你的**物理任务或 6G 场景**是第一抓手时优先采用 |
| **6** | **理论陈述/概念视角型** | **2 篇 (0.9%)** | `A [物理/数学特征] Representation/Modulation for [系统]` | • `A Physics-Compliant Diagonal Representation for Wireless Channels Parametrized by Beyond-Diagonal Reconfigurable Intelligent Surfaces` (13词)<br>• `Pre-Chirp-Domain Index Modulation for Full-Diversity Affine Frequency Division Multiplexing Toward 6G` (11词) | 极高理论纯度的电磁物理建模或新型调制波形论文 |

### 3. IEEE TWC 题目逐字避坑规范
1. **Title Case 大小写铁律**：所有实词及 ≥4 个字母的介词/连词（`With`、`Over`、`Under`、`Using`、`From`、`Toward`、`Versus`）首字母大写；冠词与短介词（`a, an, the, in, on, of, for, to, via, and`）小写；**冒号后的第一个词必须首字母大写**；末尾绝不加句号 `.`。
2. **缩写使用节制**：`MIMO`、`OFDM`、`UAV`、`LEO`、`RIS`、`ISAC`、`6G`、`mmWave` 在 TWC 界人尽皆知，可直接入题；但冷门自造缩写不要裸放进标题里（例如尽量写 `Movable Antenna` 而不是裸写 `MA`）。
3. **坚决剔除的廉价词**：不要写 `Study on...`、`Research on...`、`A Novel and Efficient Algorithm for...`（在 TWC 审稿人眼里，“Novel” 和 “Efficient” 不是嘴上吹的，而是用公式里的复杂度和仿真曲线证明的）。

---

## 第二部分：摘要（Abstract）——字数、句数与“逐句功能图谱”

IEEE TWC 对摘要有严格的篇幅与信息密度要求（官方投稿系统通常限 **≤250 词**，单一自然段、无文献引用编号 `[1]`、无独立编号公式、缩写首次出现必须给出全称）。

### 1. 220 篇 TWC 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | 实证解读与靶心建议 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 168.8 词 | **182.0 词** | **206.0 词** | 224.8 词 | **246.2 词** | 288.5 词 | **黄金靶心：190–245 词**（千万别超 IEEE 250 词红线！） |
| **总句数** | 6.0 句 | **7.0 句** | **8.0 句** | 8.7 句 | **10.0 句** | 12.0 句 | **黄金靶心：8–10 句**，平均每句 24–27 词 |
| **含具体量化百分比/倍数数字** | — | — | **8.2%** | — | — | — | 多数 TWC 论文在摘要中用定性优势结论收尾；但若有特别震撼的硬件/速率/时延跃升（如 `10× lower latency`、`59.8% gain`、`half pilot overhead`），写 1 个极加分！ |
| **末尾附开源代码 URL** | — | — | **1.8%** | — | — | — | 比例仍低（与 CV 50%+ 截然不同），但若你在 SIM/MA/AI 方向愿意开源 MATLAB/Python 仿真代码，放末句会赢得审稿人极大好感 |

### 2. 逐句级解密：220 篇 TWC 摘要“每一句话的逻辑任务”

基于对 **220 篇 TWC 摘要的逐句功能自动标注（`S1` → `S_last`）**，我们提炼出最正宗的 **IEEE TWC “8 句黄金结构”**（与 CV/遥感期刊最大的区别在于：**TWC 摘要中段用足足 3–5 句来写清系统建模、优化问题 `(P1)` 定义与非凸算法拆解步骤**！）：

| 句位 | 这一句的核心目的 | 220 篇实证分布特征 | 语料最高频地道句首（直接套用！） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定 6G/无线技术背景与价值**（或直接开局亮明系统架构） | **68.6% (151/220)** 为领域背景与重要性；16.4% 直接交代现有范式 | • `Integrated sensing and communication (ISAC) / Movable antenna (MA) is an emerging technology that...`<br>• `Unmanned aerial vehicles (UAVs) / Low Earth Orbit (LEO) satellite networks...`<br>• （快节奏开局，8.2%）：`In this paper, we propose/investigate a [System] based on...` |
| **S2** | **切入现有范式局限 / 核心物理或硬件痛点**（或交代研究对象） | 46.4% 交代系统/范式语境，**27.3% 立刻转折给核心痛点**（S2–S4 是痛点与立题交汇区） | • `However, [beam squint effect / existing hybrid precoding / prior studies / limited radio resources]...`<br>• `Despite their potential, [joint design / practical deployment] remains a formidable challenge due to...` |
| **S3** | **正式提出本文系统方案 / 明确研究目标**（核心转折句！） | **29.1%** 正式亮出 Proposal，**59.1%** 直接进入技术机制与问题建模 | • **`In this paper, we`** `study/investigate/propose...`（全库第一超级高频句首，高达 **51 次**！）<br>• `To address this issue / these challenges, we propose...` |
| **S4** | **明确写出数学建模与核心优化问题 `(P1)`**（目标 + 变量 + 约束！） | **64.1%** 展开技术建模与问题形式化 | • `Specifically, we first model [the channel / system] and formulate an optimization problem to maximize/minimize [Objective] by jointly optimizing [Variables], subject to [Constraints].`<br>• `We aim to maximize [Metric] by jointly optimizing...` |
| **S5** | **揭示非凸/耦合难点，亮出总体求解算法框架** | 63.6%+ 展开核心求解算法框架 | • `To solve/tackle this challenging non-convex optimization problem with coupled variables, we propose a [two-loop / alternating / penalty-based / Lyapunov] iterative algorithm.` |
| **S6** | **拆解核心子问题求解技巧与闭式解 / 理论结果 1** | 59.5%+ 深化关键数学技巧（FP/SCA/MM/PDD/KKT/Theorem） | • `Specifically, in the inner/outer loop, [Variable A] is updated via [closed-form KKT / BCD / PDD], while [Variable B] is optimized via [MM / PGA / SCA].` |
| **S7（倒数第 2 句）** | **补充低复杂度变体 / 理论边界证明 / 或开启仿真验证** | 60.0% 为技术机制收尾（如复杂度/收敛/扩展），21.8% 提前开启数值验证 | • `To further reduce computational complexity, we develop a [low-complexity / closed-form] scheme...`<br>• `Furthermore, we analyze the [convergence / uniqueness condition / effective Rayleigh distance / upper bound]...` |
| **S8（末句）** | **数值仿真验证与核心性能结论**（呼应痛点！） | **43.6% (96/220)** 为仿真验证与结果；41.4% 融合机制+结论；9.1% 宏观意义 | • **`Simulation results show/validate/demonstrate that`** `...`（全库末句最经典起手式！）<br>• **`Numerical results demonstrate/show that`** `the proposed scheme significantly outperforms [benchmarks] and approaches [upper bound].` |

### 3. 两篇真刊摘要逐句精读示范（对照看最透彻！）

#### 示范 A（8 句标准中位体量）：`TWC_216`（2024，249 词，8 句——优化派教科书级结构！）
> - **【S1 领域背景】** *Movable antenna (MA) is an emerging technology which enables a local movement of the antenna in the transmitter/receiver region for improving the channel condition and communication performance.*
> - **【S2 本文研究对象】** *In this paper, we study the deployment of multiple MAs at the base station (BS) for enhancing the multiuser communication performance.*
> - **【S3 信道建模】** *First, we model the multiuser channel in the uplink to characterize the wireless channel variation due to MAs' movements at the BS.*
> - **【S4 核心优化问题 `(P1)`（目标+3组变量+3条物理约束，一气呵成！）】** *Then, an optimization problem is formulated to maximize the minimum achievable rate among multiple users for MA-aided uplink multiuser communications by jointly optimizing the MAs' positions, their receive combining at the BS, and the transmit power of users, under the constraints of finite moving region for MAs, minimum inter-MA distance, and maximum transmit power of each user.*
> - **【S5 总体算法框架】** *To solve this challenging non-convex optimization problem, a two-loop iterative algorithm is proposed by leveraging the particle swarm optimization (PSO) method.*
> - **【S6 外层机制】** *Specifically, the outer-loop updates the positions of a set of particles, where each particle's position represents one realization of the antenna position vector (APV) of all MAs.*
> - **【S7 内层机制】** *The inner-loop implements the fitness evaluation for each particle in terms of the max-min achievable rate of multiple users with its corresponding APV, where the receive combining matrix of the BS and the transmit power of each user are optimized by applying the block coordinate descent (BCD) technique.*
> - **【S8 仿真结论】** *Simulation results show that the antenna position optimization for MAs-aided BSs can significantly improve the rate performance as compared to conventional BSs with fixed-position antennas (FPAs).*

#### 示范 B（6 句极致精炼正刊）：`TWC_004`（IEEE TWC 2026 正式发表，181 词，6 句——双目标 SE+EE 干练典范！）
> - **【S1 开门见山提架构】** *In this paper, we propose a tri-hybrid beamforming (THBF) architecture based on the radiation-center (RC) reconfigurable antenna array (RCRAA), including the digital beamforming, analog beamforming, and electromagnetic (EM) beamforming, where the EM beamformer design is modeled as RC selection.*
> - **【S2 问题 1（SE）+ 算法 1】** *Aiming at spectral efficiency (SE) maximization subject to the hardware and power consumption constraints, we propose a tri-loop alternating optimization (TLAO) scheme for the THBF design, where the digital and analog beamformers are optimized based on the penalty dual decomposition in the inner and middle loops, and the RC selection is determined through the coordinate descent method in the outer loop.*
> - **【S3 问题 2（EE）+ 算法 2】** *Aiming at energy-efficiency (EE) maximization, we develop a dual quadratic transform-based fractional programming (DQTFP) scheme, where the TLAO scheme is readily used for the THBF design.*
> - **【S4 低复杂度闭式改进】** *To reduce the computational complexity, we propose the Lagrange dual transform-based fractional programming (LDTFP) scheme, where each iteration has a closed-form solution.*
> - **【S5 总体仿真结论】** *Simulation results demonstrate the great potential of the RCRAA in improving both SE and EE.*
> - **【S6 算法权衡洞察】** *Compared to the DQTFP scheme, the LDTFP scheme significantly reduces the computational complexity with only minor performance loss.*

> **纯外行必看提示**：在 TWC 里，**`In this paper`** 依然占据压倒性多数（51 次直接领跑），而 IEEE 出版编辑在最终排版阶段有时会统一改为 `In this article`。你在投稿初稿中**全文保持统一**（全用 `In this paper` 或全用 `In this article`，绝不混用）即可！

---

## 第三部分：关键词（Index Terms）——数量、排序规范与 4 层精准选词法

在 IEEE TWC 投稿系统（ScholarOne / Author Portal）里，关键词直接决定稿件被分配给哪位副主编（AE）和哪一拨审稿专家。

### 1. 203 篇精确统计与 IEEE 官方排版规则
- **数量统计（n = 203）**：中位数 **5.0 个**，均值 **4.8 个**，**黄金区间 4–5 个**（P10–P90：4–7 个；少于 3 个太窄，多于 7 个太散）。
- **字母顺序规则**：虽然预印本中随手乱序写很常见（arXiv 字母序仅 14.4%，本地 5 篇正刊为 20.0%），但 **IEEE 官方作者指南明确推荐 `Index Terms` 按英文字母 A→Z 顺序排列**，首词首字母大写，其余除专有名词和全大写缩写（如 `MIMO`、`ISAC`、`LEO`、`UAV`、`6G`）外小写，逗号分隔，**末尾加句号 `.`**。按字母序排好既专业又省去出版校样修改。
  - **规范写法示范**：`Index Terms—Beamforming, integrated sensing and communication (ISAC), movable antenna (MA), physical-layer security (PLS), reconfigurable intelligent surface (RIS).`

### 2. 给外行的“TWC 4 层黄金选词法”（挑满 4–5 个）
1. **第 1 层：核心无线系统/架构词（1–2 个）**：标明你的 6G 赛道（如 `integrated sensing and communication (ISAC)`、`movable antenna (MA)`、`stacked intelligent metasurfaces (SIM)`、`cell-free massive MIMO`、`reconfigurable intelligent surface (RIS)`、`space-air-ground integrated network`）。
2. **第 2 层：核心物理任务/通信功能词（1 个）**：标明做什么（如 `beamforming`、`channel estimation`、`resource allocation`、`power allocation`、`physical layer security`、`semantic communication`、`antenna position optimization`）。
3. **第 3 层：关键物理现象/约束词（1 个）**：凸显问题深度（如 `beam squint`、`near-field`、`mutual coupling`、`wideband`、`imperfect CSI`、`Cramér-Rao bound`、`energy efficiency`）。
4. **第 4 层：核心数学/算法工具词（1 个）**：帮你匹配懂你算法的审稿人（如 `non-convex optimization`、`fractional programming`、`tensor decomposition`、`stochastic geometry`、`deep reinforcement learning`、`diffusion models`、`compressed sensing`）。

### 3. 2024–2026 IEEE TWC Top 高频关键词热力榜（来自 220 篇语料）
- **超热第一梯队**：`integrated sensing and communication (ISAC)`（各变体合计 28 次）、`movable antenna (MA)`（合计 20 次）、`beamforming`（12 次）、`semantic communication`（9 次）、`channel estimation`（8 次）、`reconfigurable intelligent surface (RIS)`（合计 8 次）、`deep learning`（7 次）、`antenna position optimization`（7 次）。
- **强势第二梯队**：`6G`（6）、`MIMO`（6）、`stacked intelligent metasurfaces (SIM)`（5）、`physical layer security`（5）、`performance analysis`（5）、`machine learning`（5）、`power allocation`（4）、`resource allocation`（4）、`cell-free massive MIMO`（4）、`fluid antenna system (FAS)`（4）、`mutual coupling`（4）。
- **高潜力细分前沿**：`beam squint`、`wideband`、`hybrid beamforming`、`stochastic geometry`、`diffusion models`、`wave-based beamforming`、`pinching antennas`、`affine frequency division multiplexing (AFDM)`、`digital twin`、`unmanned aerial vehicle (UAV)`、`energy efficiency`。

---

## 第四部分：Introduction 与 Related Work——TWC 最震撼的“合并铁律”与 1,600 词长引言逐段解剖

这是让无数跨领域新手最容易踩坑的地方：**“我的 TWC 论文要不要单设一个 `II. RELATED WORK`？”**

### 1. 219 篇全文的震撼实证答案：仅 7.8% 单设 Related Work！

| 一级章节结构模式 | 样本占比（n = 219） | 典型章节流向（来自 `corpus_summary.json`） | 对写作者的绝对建议 |
| :--- | :---: | :--- | :--- |
| **模式 A（绝对压倒性主流）：文献综述融入 `I. INTRODUCTION`，第 II 节直接进入 `SYSTEM MODEL`** | **64.8%**（核心）+ **27.4%**（直接进入方法/领域节）= **合计 92.2% 不设独立 Related Work！** | `I. INTRODUCTION → II. SYSTEM MODEL (AND PROBLEM FORMULATION) → III. PROPOSED ALGORITHM / METHODOLOGY → IV. SIMULATION RESULTS → V. CONCLUSION` | **投 IEEE TWC 的默认铁律！** 第 II 节最高频标题是 `II. SYSTEM MODEL`（81 篇）和 `II. SYSTEM MODEL AND PROBLEM FORMULATION`（34 篇）！ |
| **模式 B（极少数特例）：单设 `II. RELATED WORK(S)`** | **仅 7.8%**（约 17 篇，`RELATED WORKS` 7 篇 + `RELATED WORK` 6 篇 + 其他变体） | `I. Introduction → II. Related Work → III. System Model → IV. Proposed Method → V. Results → VI. Conclusion` | 仅当你的文章属于**跨领域 AI/联邦学习/语义通信**、且有 3 条完全独立的文献分支实在塞不进引言时才考虑单设。 |

> **立刻理解一个联动数字**：为什么 TGRS 的 Introduction 中位数是 1,172 词，而 **IEEE TWC 的 Introduction 中位数高达 1,606.0 词（均值 1,614.4 词，黄金区间 1,381–1,835 词，P10–P90：1,199–2,031 词）**？
> **答案瞬间清晰！** 正因为 TWC 把整块文献综述（大约 500–700 词）直接内嵌进了 `I. INTRODUCTION` 中（有时在引言内部用小标题 `A. Background` / `A. Prior Work` / `A. Related Work` / `B. Motivation and Contributions` 分节，如 `TWC_002`、`TWC_008`、`TWC_217`、`TWC_219`），所以 TWC 的引言天然更厚重、更有纵深！

### 2. TWC 引言的“杀手锏武器”：在 `I. Introduction` 里放一张 `TABLE I` 文献特性对比矩阵！

如果你翻看高分 TWC 论文（例如本库中的 `TWC_007` 和 `TWC_008`），会发现一个极其高级的写法：在引言梳理完前人文献后，直接放一张**小而精的 `TABLE I`**，把近 5–8 篇代表性顶刊文献按 4–6 个关键物理/技术维度打 `✓` 和 `✗`，**最底下一行 `Our Work` 全部打满 `✓`**！
- 例 1：`TWC_007` 的 `TABLE I: A COMPARISON BETWEEN WAVE-BASED BEAMFORMING AND OTHER BEAMFORMING SCHEMES`（从硬件实现、射频链、计算时延、波域处理等维度秒杀旧方案）；
- 例 2：`TWC_008` 的 `TABLE I: CONTRASTING THE NOVELTY OF OUR PAPER TO THE EXISTING LEO SATELLITE COMMUNICATIONS LITERATURE [7]–[11], [21], [22]`。
- **审稿人爽感**：不用读 1,000 字琐碎综述，3 秒扫一眼 `TABLE I`，你的边际创新点一清二楚！

### 3. 1,600 词 IEEE TWC 引言“七段式逐段精准蓝图”

无论是否加 `A./B.` 子标题，一篇顶刊级 TWC 的 `I. INTRODUCTION` 严格由以下 **7 个逻辑积木** 构成：

| 段落 | 建议词数 | 逻辑任务与写法要点 |
| :--- | :---: | :--- |
| **第 1 段：6G 宏观背景与核心技术崛起** | 180–250 词 | 锚定 6G 需求（超高吞吐、低空经济、天地一体、通感一体、能效可持续）→ 自然引出你的主技术载体（如 ISAC / MA / SIM / ELAA / LEO / FedFT），引 3–6 篇高引综述与奠基文献。 |
| **第 2–3 段：深度文献综述（按技术流派分组，非流水账！）** | 450–650 词 | **替代独立 Related Work！** 按 2 条清晰主线综述前人工作（例如：第 2 段写主线 1 如 RIS/ISAC 既有工作，第 3 段写主线 2 如波束赋形/参数估计/信道建模工作）；用 `[7]–[11]` 高度归类，每批文献点出其核心贡献与适用前提。 |
| **第 4 段：痛点爆发与物理/数学鸿沟诊断（Motivation）** | 250–350 词 | **全引言最值钱的一段！** 用 `However / Nevertheless / Despite these pioneering efforts` 强转折，精准点破前人共同遗漏的 **2–3 个物理/硬件/算法硬核痛点**（如宽带近场波束分裂、忽略 TTD 有限时延与量化、全 CSI 不可得、单层 RIS 无法消干扰、目标窃听泄露），如有可能顺势引出 `TABLE I` 文献对比矩阵。 |
| **第 5 段：本文总体方案与核心直觉（Overview of This Paper）** | 150–200 词 | 用 `Motivated by the aforementioned challenges, in this paper, we investigate/propose...` 正式亮出本文系统架构与核心破局思想，给读者建立直觉桥梁。 |
| **第 6 段：显式主要贡献列表（Main Contributions）** | 250–350 词 | **74.5%（164/220 篇）采用显式编号 `1), 2), 3)` 或圆点 `•` 列出！** 其中 **3 条（31.7%）和 4 条（38.4%）合计占 70.1%**（切忌只列 1–2 条显得单薄，或列 6–7 条显得注水）。建议每条带 **斜体/加粗短标题**，严格对应“系统架构与问题建模 → 核心算法/闭式求解 → 理论证明/复杂度或低开销变体 → 仿真与关键工程洞见”。 |
| **第 7 段：全文结构导读（Organization）+ 数学符号声明（Notations）** | 120–180 词 | **45.9% 的 TWC 论文必写全文组织段落**（`The remainder of this paper is organized as follows...`）；**并且绝大多数高分 TWC 论文紧接着（或作为最后一段）专门写 1 段 `Notations:`**，集中声明粗体大小写矩阵/向量、转置 $(\cdot)^T$、共轭转置 $(\cdot)^H$、迹 $\mathrm{Tr}(\cdot)$、范数 $\|\cdot\|_2$、复高斯分布 $\mathcal{CN}(\mu,\sigma^2)$、对角矩阵 $\mathrm{diag}(\cdot)$ 等——让第 II 节公式排版瞬间干净专业！ |

### 4. 真刊 `Contributions` 原文典范（直接看顶级团队怎么写！）

从 ``corpus_stats/verbatims.txt`` *(公开版略)* 中精选 3 种风格各异的高分 TWC 贡献写法：

1. **带主题短标题的圆点式（`TWC_011`，2025，系统剖析派，信息分层极清晰！）**：
   > *The main contributions can be summarized as follows:*
   > - ***Sensing with Varying-Amplitude Data in OFDM ISAC (Time-Frequency Trade-Offs):*** *We introduce a novel MIMO-OFDM radar sensing algorithm based on an LMMSE estimate of the time-frequency domain radar channel, specifically tailored for detection with varying-amplitude random communication data...*
   > - ***ISAC Transmission Strategies (Spatial Trade-Offs):*** *To analyze the spatial domain trade-offs, we investigate two ISAC transmission strategies...*
2. **架构—问题—算法—仿真四连击圆点式（`TWC_012`，2025，联合优化派标准模版！）**：
   > *The main contributions of this paper are summarized as follows:*
   > - *We consider an MAs-aided RIS-ISAC system in the presence of an eavesdropping target, aiming at enhancing the PLS. Then, we formulate an optimization problem to maximize the sum-rate of all users by jointly optimizing... while ensuring...*
   > - *A two-layer iterative algorithm based on the penalty method is proposed to tackle the formulated non-convex optimization problem. In the inner-layer iterations...*
3. **编号推进式（`TWC_007` SIM 波域波束赋形 & `TWC_013` DRL 低空 ISAC，2025）**：
   > *The main contributions of this paper are summarized as follows:*
   > *1) An SIM-based transceiver is designed for the downlink of a multiuser MISO wireless system... As a result, conventional beamforming schemes based on digital signal processing and high-resolution DACs are completely eliminated from the BS.*
   > *2) We formulate an optimization problem aiming at maximizing the sum rate of all UEs via jointly optimizing the transmit power allocation at the BS and the wave-based beamforming...*

### 5. TWC 标配 `Notations` 段落可直接复用的地道模板

```text
Notations: Throughout this paper, scalars, vectors, and matrices are denoted by italic letters, boldface lowercase letters, and boldface uppercase letters, respectively. $(\cdot)^T$, $(\cdot)^*$, $(\cdot)^H$, and $(\cdot)^{-1}$ denote the transpose, conjugate, conjugate transpose (Hermitian), and inverse operations, respectively. $\mathbb{C}^{M \times N}$ and $\mathbb{R}^{M \times N}$ represent the spaces of $M \times N$ complex-valued and real-valued matrices, respectively. $|\cdot|$ and $\|\cdot\|_2$ denote the modulus of a complex scalar and the Euclidean norm of a vector, respectively, while $\|\cdot\|_F$ and $\mathrm{Tr}(\cdot)$ stand for the Frobenius norm and trace of a matrix. $\mathrm{diag}(\mathbf{a})$ denotes a diagonal matrix with the entries of $\mathbf{a}$ on its main diagonal. $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ represents the circularly symmetric complex Gaussian (CSCG) distribution with mean vector $\boldsymbol{\mu}$ and covariance matrix $\boldsymbol{\Sigma}$, and $\mathbb{E}[\cdot]$ denotes the statistical expectation.
```

搞定门面与 1,600 词长引言后，立刻进入最硬核的正文核心篇：[`03_TWC方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md`](./03_TWC方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md)！
