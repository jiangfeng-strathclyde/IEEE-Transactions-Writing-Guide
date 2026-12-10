# IEEE TMC 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标均来自 ``05_IEEE_TMC/papers/`` *(公开版略)* 内 **220 篇已核验 IEEE TMC 全文（100% 为 2024–2026 年论文，其中 2025–2026 年占 93.6%）** 的逐篇解析统计，并结合两大子文化标杆论文的逐字精读提炼而成。

---

## 第一部分：题目（Title）——字数、双流派命名法则与避坑规范

题目是审稿人和副主编（AE）看到的第一行字。一篇 IEEE TMC 论文的题目必须在 **2 秒内** 传递三个信号：**移动/无线/边缘场景** + **核心系统/优化任务** + **你的破局机制或系统身份**。

### 1. 精确字数统计（n = 220）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 4 词 | 8 词 | **9 词** | **11.0 词** | 10.9 词 | **13 词** | 14.1 词 | 18 词 |

- **黄金铁律**：把英文实词数严格控制在 **9–13 词**（常规不超过 15 词；IEEE 双栏排版下刚好占 **1.5–2 行**，最干练利落）。
- **冒号使用率**：**45.0%（99/220 篇）** 带冒号 `:`——明显呈现“一半带冒号（系统原型/双段强调型），一半不带冒号（经典优化/资源分配型）”的鲜明双轨格局。

### 2. 220 篇总结出的“6 大命名范式”与双流派匹配表

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（来自本库 `verbatims.txt`） | 最佳适用流派 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **方法/机制 + `for / in` + 移动任务/网络** | **89 篇 (40.5%)** | `[Core Method/Optimization] for [Mobile/Edge Task] (via/in [System])` | • `Automated Federated Pipeline for Parameter-Efficient Fine-Tuning of Large Language Models` (10w)<br>• `Mobility-Aware Seamless Service Migration and Resource Allocation in Multi-Edge IoV Systems` (11w)<br>• `Distributionally Robust Optimization for Aerial Multi-Access Edge Computing via Cooperation of UAVs and HAPs` (14w) | **子文化 B 首选**（MEC 资源分配、联邦学习、UAV/卫星优化），专业稳重、信息密度极高 |
| **2** | **系统/框架缩写名 + 冒号 + 功能副标题** | **72 篇 (32.7%)** | `[SystemName]: [Core Capability/Framework] for/With/On [Mobile Platform]` | • `EdgeMoE: Empowering Sparse Large Language Models on Mobile Devices` (9w)<br>• `TypeFly: Low-Latency Drone Planning With Large Language Models` (8w)<br>• `HSplitLoRA: A Heterogeneous Split Parameter-Efficient Fine-Tuning Framework for Large Language Models` (11w)<br>• `X5G: An Open, Programmable, Multi-Vendor, End-to-End, Private 5G O-RAN Testbed With NVIDIA ARC and OpenAirInterface` (15w) | **子文化 A 首选**（移动系统、端侧 AI、无线感知、5G/O-RAN 原型、开源系统），极易形成品牌记忆 |
| **3** | **非缩写双段冒号结构** | **27 篇 (12.3%)** | `[Problem/Phenomenon]: [Theoretical Analysis / Mechanism / Empirical Study]` | • `Hierarchical Split Federated Learning: Convergence Analysis and System Optimization` (9w)<br>• `Federated Digital Twin Construction via Distributed Sensing: A Game-Theoretic Online Optimization With Overlapping Coalitions` (14w)<br>• `Understanding Large Language Models in Your Pockets: Performance Study on COTS Mobile Devices` (13w) | 适合**“架构 + 理论优化”双贡献**或 **Measurement Study（系统实测剖析）** |
| **4** | **直接复合名词短语（无冒号无长介词）** | **16 篇 (7.3%)** | `[Adjective/Domain] [Core Architecture/Problem] Over/Resilient to [Condition]` | • `Federated Learning Resilient to Byzantine Attacks and Data Heterogeneity` (9w)<br>• `Hierarchical Learning and Computing Over Space-Ground Integrated Networks` (8w)<br>• `Lightweight Federated Learning Over Wireless Edge Networks` (7w) | 简洁大气，适合新场景下的轻量/鲁棒框架 |
| **5** | **任务目标 + `With / via` + 关键机制** | **11 篇 (5.0%)** | `[Specific Mobile Task] With/via [Core Mechanism]` | • `Optimizing Split Federated Learning With Unstable Client Participation` (8w)<br>• `Scheduling Drone and Mobile Charger via Hybrid-Action Deep Reinforcement Learning` (10w)<br>• `3D Cooperative Positioning via RIS and Sidelink Communications With Zero Access Points` (12w) | 当你的**具体约束或场景条件**（如 `Unstable Client Participation`、`Zero Access Points`）最抓眼球时首选 |
| **6** | **方向宣言 / 设问式（Toward / Can We...?）** | **5 篇 (2.3%)** | `Toward [Goal] Through [Mechanism]` 或 `Can We [Question]?` | • `Toward Communication-Efficient Decentralized Federated Graph Learning Over Non-IID Data` (9w)<br>• `Can We Enhance the Quality of Mobile Crowdsensing Data Without Ground Truth?` (12w) | 适合探索性前沿问题或打破固有认知的机制研究 |

### 3. IEEE TMC 题目逐字避坑规范
1. **Title Case 大小写铁律**：所有实词以及长度 ≥4 个字母的介词（`With`、`Over`、`From`、`Through`、`Without`）首字母大写；冠词与短介词（`a, an, the, in, on, of, for, to, via, and`）小写；**冒号后首词永远大写**。
2. **缩写节制**：全行业通用缩写（`UAV`, `5G`, `6G`, `LEO`, `MEC`, `O-RAN`, `RIS`, `IoV`, `COTS`）可直接入题；自己发明的系统名放在冒号前（如 `EdgeMoE:`、`PACP:`、`radarODE:`），绝不把冷门缩写塞进副标题让人猜。
3. **三大减分写法**：禁止中式直译 `Study on... / Research on...`；禁止堆叠空洞形容词（`A Novel, Efficient, and Robust Framework...`）；题目末尾不加句号 `.`。

---

## 第二部分：摘要（Abstract）——字数、句数与 S1→S_last 逐句目的地图

IEEE TMC 摘要要求为**单一自然段**，禁止出现文献引用编号 `[1]` 和复杂行间公式，所有专业缩写首次出现必须拼写全称（如 `mobile edge computing (MEC)`、`federated learning (FL)`）。

### 1. 219 篇 TMC 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | 实证解读 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 166 词 | **181.5 词** | **201.0 词** | 212.5 词 | **227.0 词** | 254.2 词 | **黄金靶心：185–230 词**（IEEE CS 偏好凝练、绝不注水） |
| **总句数** | 7 句 | **8 句** | **9.0 句** | 8.8 句 | **10 句** | 11 句 | **黄金靶心：8–10 句**，每句平均 22–25 词 |
| **摘要含精确量化数字比例** | — | — | **4.6%** | — | — | — | **极其关键的期刊差异！** 与 CV/TGRS 不同，大多数 TMC 优化类摘要用严谨定性结论（如 `significantly reduces training latency`、`asymptotic optimum within polynomial-time complexity`）；但**系统/实测类论文**（如 `TypeFly` 写 `reduce up to 62% response time`，`PACP` 写 `8.27% and 13.60%`）写 1–2 个最炸裂数字非常加分！ |
| **摘要末尾附代码 URL 比例** | — | — | **10.0%** | — | — | — | 全文开源率达 **27.7%**，其中 10.0%（如 `EdgeMoE`、`AGOD`）直接将 GitHub 链接写在摘要末句 |

### 2. 逐句功能地图：219 篇摘要“每一句话到底在干什么？”

根据 `corpus_summary.json` 中对 219 篇摘要每个句位（`S1` 至 `S_last`）的精准角色统计，TMC 最稳健的 **“8–9 句黄金节奏”** 如下：

| 句位 | 核心逻辑使命 | 219 篇实证分布数据 | TMC 真刊最高频句首模板（来自 `top_openers_by_role`） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定移动/边缘领域背景与任务价值** | **79.0% (173/219)** 为领域背景与重要性；9.1% 直接抛痛点开局 | • `Unmanned aerial vehicles (UAVs) / Mobile Edge Computing (MEC) / Federated learning (FL) / Large language models (LLMs) ...`<br>• `The rapid advancement of [Mobile Tech] has enabled [Application].` |
| **S2** | **交代现有范式并立刻刺出核心痛点/瓶颈** | **47.0% (103/219)** 交代现有范式，**39.3% (86/219)** 立刻转折给核心痛点 | • `However, due to the [limited battery / bulky weights / dynamic channel / heterogeneous resources], existing [methods] suffer from [Bottleneck].`<br>• `While [FL/MEC/LLM] offers ..., [Real-world Constraint] makes it challenging to ...` |
| **S3** | **深化第二痛点 或 顺势亮出本文总方案** | **28.8% (63/219)** 正式提出方案；**28.3% (62/219)** 补足第二痛点；**42.5%** 已开始勾勒核心机制 | • **`In this paper, we`**（全库第一高频，**51 篇**！）`propose/present [SystemName], a ...`<br>• **`To address these challenges / this issue / this challenge,`**（合计 **59 篇**！）`we propose ...`<br>• `In this work, we ...`（12 篇） |
| **S4** | **总览系统架构 或 建立形式化优化问题** | **52.1% (114/219)** 进入技术机制/建模；**32.9%** 承接提出方案 | • `Specifically, we first formulate a [joint optimization / two-timescale / MILP] problem to [Objective] subject to [Constraints].`<br>• `[SystemName] achieves [Goal] by [Core Architectural Idea].` |
| **S5** | **展开核心技术机制 1（或问题分解/理论推导）** | **59.8% (131/219)** 深度展开核心机制或理论结果 | • `To this end, we ...` / `To solve the problem, we decompose it into ...`<br>• `This design is motivated by a key observation that ...` |
| **S6** | **展开核心技术机制 2（子问题求解/流水线/预取/量化）** | **60.7% (133/219)** 持续推进核心算法或系统模块 | • `Furthermore / Moreover, we incorporate / develop [Technique 2] to ...`<br>• `In the first stage, ... In the second stage, ...` |
| **S7** | **展开理论性质（收敛/复杂度/均衡）或第三机制** | **62.1% (136/219)** 技术机制与理论结论；**12.8%** 提前进入实验结果 | • `Based on the theoretical analysis, we prove that [Algorithm] achieves [convergence bound / asymptotic optimality / polynomial-time complexity].`<br>• `Finally, [Mechanism 3] is designed to further reduce [Overhead].` |
| **S8（倒数第 2 句）** | **实验平台/仿真验证与核心对比结论** | 倒数第 2 句（`S_penultimate`）实验结果占比跃升至 **24.7% (54/219)**；若无代码句则本句为收官前最后机制句 | • **`Simulation results demonstrate/show that`**（13 篇）`the proposed [Method] significantly outperforms state-of-the-art benchmarks in [Latency/Energy/Accuracy].`<br>• **`Extensive/Experimental results demonstrate that`**（13 篇）`on [real-world testbed / COTS devices / datasets], [SystemName] achieves ...` |
| **S9（末句 `S_last`）** | **最终实验结果收束 / 鲁棒性 / 或开源代码链接** | **38.4% (84/219)** 实验结果收尾；**9.6% (21/219)** 代码开源句；**8.7% (19/219)** 鲁棒性或应用价值升华 | • `The code is available at https://github.com/xxx/xxx.`<br>• `Moreover, extensive evaluations under [varying network scales / unexpected conditions] verify the scalability and robustness of [Method].` |

### 3. 双流派真刊全文摘要逐句解剖示范

#### 范例 A（子文化 A：移动系统/端侧 AI 派）—— `EdgeMoE`（`TMC_001`，2025，203 词，8 句）
> - **【S1 背景锚定】** *Large language models (LLMs) such as GPTs and Mixtral-8x7B have revolutionized machine intelligence due to their exceptional abilities in generic ML tasks.*
> - **【S2 移动痛点】** *Transiting LLMs from datacenters to edge devices brings benefits like better privacy and availability, but is challenged by their massive parameter size and thus unbearable runtime costs.*
> - **【S3 亮出系统方案】** *To this end, we present EdgeMoE, an on-device inference engine for mixture-of-expert (MoE) LLMs – a popular form of sparse LLM that scales its parameter size with almost constant computing complexity.*
> - **【S4 核心架构总览】** *EdgeMoE achieves both memory- and compute-efficiency by partitioning the model into the storage hierarchy: non-expert weights are held in device memory; while expert weights are held on external storage and fetched to memory only when activated.*
> - **【S5 实测动机锚定】** *This design is motivated by a key observation that expert weights are bulky but infrequently used due to sparse activation.*（**点睛之笔！** 一句话把 Pilot Measurement 的核心发现写进摘要！）
> - **【S6 两大关键系统机制】** *To further reduce the expert I/O swapping overhead, EdgeMoE incorporates two novel techniques: (1) expert-wise bitwidth adaptation that reduces the expert sizes with tolerable accuracy loss; (2) expert preloading that predicts the activated experts ahead of time and preloads it with the compute-I/O pipeline.*
> - **【S7 真机实验战绩】** *On popular MoE LLMs and edge devices, EdgeMoE showcase significant memory savings and speedup over competitive baselines.*
> - **【S8 开源代码】** *The code is available at https://github.com/UbiquitousLearning/mllm.*

#### 范例 B（子文化 B：移动边缘在线优化派）—— `TACO`（`TMC_209`，2024，200 词，7 句）
> - **【S1 背景锚定】** *Human digital twin (HDT) is an emerging paradigm that bridges physical twins (PTs) with powerful virtual twins (VTs) for assisting complex task executions in human-centric services.*
> - **【S2 提出研究主线】** *In this paper, we study a two-timescale online optimization for building HDT under an end-edge-cloud collaborative framework.*
> - **【S3 领域特异性系统特征】** *As a unique feature of HDT, we consider that PTs’ corresponding VTs are deployed on edge servers, consisting of not only generic models placed by downloading experiential knowledge from the cloud but also customized models updated by collecting personalized data from end devices.*
> - **【S4 约束与联合优化目标】** *To maximize task execution accuracy with stringent energy and delay constraints, and by taking into account HDT’s inherent mobility and status variation uncertainties, we jointly and dynamically optimize VTs’ construction and PTs’ task offloading, along with communication and computation resource allocations.*
> - **【S5 核心洞察 + 提出算法】** *Observing that decision variables are asynchronous with different triggers, we propose a novel two-timescale accuracy-aware online optimization approach (TACO).*
> - **【S6 数学求解路径】** *Specifically, TACO utilizes an improved Lyapunov method to decompose the problem into multiple instant ones, and then leverages piecewise McCormick envelopes and block coordinate descent based algorithms, addressing two timescales alternately.*
> - **【S7 理论界 + 仿真双收束】** *Theoretical analyses and simulations show that the proposed approach can reach asymptotic optimum within a polynomial-time complexity, and demonstrate its superiority over counterparts.*

> **称呼细节提醒**：在 219 篇 TMC 摘要中，`In this paper, we`（51 篇）与 `In this work, we`（12 篇）占据绝对主导（IEEE Computer Society 期刊不像 IEEE GRSS 那样强制要求改成 `this article`，写作中全文统一使用 `this paper` 即可，切忌混用）。

---

## 第三部分：关键词（Index Terms）——IEEE CS 规范与 4 层精准选词法

### 1. 精确统计与 IEEE Computer Society 排版特点（n = 201）
- **数量分布**：中位数 **5.0 个**，均值 **4.6 个**，黄金区间 **4–5 个**（常规 3–6 个）。
- **IEEE Computer Society 视觉特色**：TMC 使用 IEEE Computer Society 模板（`\documentclass[10pt,journal,compsoc]{IEEEtran}`），关键词以 **`Index Terms—`** 引导，正式出版排版时末尾常自动带有一个标志性实心菱形 **`✦`**（在 LaTeX 中由模板自动生成，手写无需自己敲特殊符号）。
- **排序习惯**：本库 arXiv 预印本中严格按字母排序的仅占 **5.5%**，TMC 作者普遍按 **“宏观领域 → 核心场景 → 主干方法 → 特色机制”** 的逻辑递进排序（若按 A–Z 字母顺序排列也完全合规，只要格式统一：首词首字母大写、逗号分隔、末尾句号）。

### 2. 给外行的“4 层黄金选词法”（挑满 4–5 个最易精准匹配审稿人）
1. **第 1 层：宏观移动/边缘领域词（1 个）**——决定进哪位 AE 的池子（如 `Mobile edge computing`、`Federated learning`、`Low-altitude economy`、`LEO satellite network`、`Wireless sensing`）。
2. **第 2 层：核心任务/资源对象词（1 个）**——锚定任务（如 `task offloading`、`resource allocation`、`on-device inference`、`collaborative perception`、`vital sign monitoring`、`service migration`）。
3. **第 3 层：底层技术/优化范式词（1–2 个）**——匹配审稿人的方法专长（如 `large language models`、`split learning`、`deep reinforcement learning`、`diffusion models`、`Lyapunov optimization`、`game theory`、`submodular optimization`）。
4. **第 4 层：本文特色约束或机制词（1 个）**——凸显差异化（如 `convergence analysis`、`two-timescale online optimization`、`energy efficiency`、`channel state information`、`mixture of experts`、`heterogeneous devices`）。

- **220 篇 TMC 最高频关键词风向标（2024–2026）**：`federated learning` (16)、`large language model(s)` (13)、`unmanned aerial vehicle(s) / UAV` (13)、`resource allocation` (12)、`mobile edge computing` (11)、`edge computing` (11)、`deep reinforcement learning` (10+4)、`semantic communication` (8)、`diffusion model(s)` (8)、`split learning` (7)、`task offloading` (7)、`6G` (7)、`multi-agent reinforcement learning` (6)、`fine-tuning` (5)、`generative AI` (5)、`split federated learning` (4)、`digital twin` (4)、`convergence analysis` (4)、`Lyapunov optimization` (3)、`energy efficiency` (3)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）逐段蓝图

### 1. 硬核实证：Related Work 到底放在第 2 节、文末，还是合并进引言？

这是 IEEE TMC 最容易让新手困惑、也最体现“双子文化”特色的结构决策！根据 `corpus_summary.json` 对 **159 篇清晰章节树** 的精确解析，TMC 中位数一级节数为 **7.0 节**（Q1–Q3：**6–8 节**），存在 **3 种完全正统的章节流向**：

| 结构流向模式 | 实证占比与数据 | 完整一级章节流向 | 什么时候选这种结构？ |
| :--- | :---: | :--- | :--- |
| **模式 A：独立 `II. RELATED WORK` 放第 2 节**（总占比最高！） | 独立 RW 总占比 **64.2%**；其中仅第 II 节标题为 `RELATED WORK(S)` 就达 **72 篇**（54+18） | `I. Introduction → II. Related Work → III. System Model & Problem Formulation → IV. Algorithm Design / Theoretical Analysis → V. Performance Evaluation → VI. Conclusion`（全库第 1 高频单路径，17 篇） | **子文化 B（边缘计算/优化/FL/UAV）默认首选！** 方便在建立数学模型前，系统对比 2–3 条前人路线并用对比表（可选）划清本文边界。 |
| **模式 B：先 `II. PILOT / MOTIVATION`，把 `RELATED WORK` 放文末（结论前）！** | 独立 RW 的典型移动系统变体（见 `top_12_section_flows` #10 及 `EdgeMoE`、`FedPipe`） | `I. Introduction → II. Pilot Experiments and Analysis / Background & Motivation → III. System Design → IV. Implementation → V. Evaluation → VI. Related Work → VII. Conclusion` | **子文化 A（移动系统/端侧 AI/无线感知/O-RAN 测试床）强烈推荐！** 承袭 MobiCom / MobiSys / SenSys 顶级系统会议基因——读者读完引言最想立刻看到你的实测动机与系统设计，而非先读 2 页文献综述！把 Related Work 放 Evaluation 之后，还能直接结合你的具体系统机制做更精准对比。 |
| **模式 C：不设独立 Related Work，第 II 节直入 `SYSTEM MODEL`** | 第 II 节直入 System Model/Prelims 占 **25.2%**；合并 RW 直入方法占 **10.7%** | `I. Introduction → II. System Model & Problem Formulation → III. Theoretical Analysis / Algorithm Design → IV. Simulation Results → V. Conclusion`（全库第 2 高频单路径，16 篇） | 数学推导极其紧凑、前人文献路线单一的纯理论/物理层/路由算法论文（如 `TMC_217 Movable Antennas`、`TMC_220 KNBG-MHCE`），在 `I. Introduction` 第 2–3 段完成全部文献梳理。 |

> **一句话决策法则**：
> - 做**端侧系统原型 / 无线感知 / 实测驱动研究** → 毫不犹豫选 **模式 B（第 II 节做 Pilot Study/Motivation，Related Work 放文末）**；
> - 做**MEC / FL / UAV / 车联网优化算法** → 优先选 **模式 A（独立 `II. RELATED WORK`）**，如果引言已用 2 整段清晰讲透前人对比且后面数学章节极多，再考虑模式 C。

---

### 2. Introduction（引言）黄金体量与逐段蓝图（中位数 1,504 词！）

注意一个极其重要的量化事实：**IEEE TMC 的 Introduction 中位数高达 1,504 词（均值 1,507.8 词，黄金区间 1,147–1,747 词，P10–P90：937–1,868 词）**，明显长于普通视觉或短文期刊！原因在于 TMC 审稿人要求你在引言里把**真实应用场景、产业数据/硬件实证支撑、深层技术挑战、系统核心直觉与详实贡献**全部讲透，绝不能三言两语敷衍了事。

#### TMC 引言“六段黄金骨架”（约 1,250–1,650 词 + 强烈建议在首页或第 2 页放 Fig. 1）

1. **第 1 段：宏观趋势 + 具体量化数据锚定 + 场景刚需（200–280 词）**
   - **TMC 顶级写法秘诀**：别空喊“随着 5G/AI 发展越来越重要”，直接甩出 **1–2 个权威行业数字或真实端侧硬件例子**！
   - *真刊示范*：`EPSL`（`TMC_208`）开篇引用 2030 年全球 290 亿台 IoT 设备并直接指出 VGG16 含 138M 参数（528 MB FP32）；`EdgeMoE`（`TMC_001`）直接举高通在手机部署 1B+ 文生图、华为在手机端部署多模态 LLM，并算硬件经济账（105B GLaM 需 1 TB 外部存储不到 \$100，但运行需 5 张高端 GPU 耗资 \$65K）；`FedPipe`（`TMC_004`）直接点出医院私有数据不可出域、边缘服务器只有消费级 RTX 3090-Ti。
2. **第 2 段：主流方案演进脉络与“为什么现有路线走到头了”（250–320 词）**
   - 按技术演进或范式分类梳理前人方法（例如：集中式云训练 → 联邦学习 FL → 拆分联邦学习 SFL；或中心化快照路由 → 全局信息分布式路由）。
   - 如果采用**模式 C（无独立 Related Work）**，此处扩展为 2 段（约 500 词），覆盖所有核心基线流派。
3. **第 3 段：核心痛点与“真实移动物理/系统挑战”纵深解剖（300–400 词，全引言灵魂！）**
   - 用清晰序号 `First/Second/Third` 或 `Challenge 1 / Challenge 2` 拆解 **2–3 个互相咬合的硬瓶颈**，并说明现有修补做法为何治标不治本。
   - **系统流派必杀加分项**：把你的 **Fig. 1（系统总览图或先导实测瓶颈图——占全库 Fig. 1 的 51.8%+）** 锚定在第 3 或第 4 段，让审稿人一眼看到系统全貌与痛点所在！
4. **第 4 段：本文方案提出 + 核心直觉映射（220–300 词）**
   - 明确提出 `In this paper, we propose [SystemName/Approach]...`，用**非公式化的系统直觉**讲清楚你的核心设计如何像钥匙开锁一样一一化解第 3 段的 2–3 个瓶颈（如 `TypeFly` 直接用圆圈编号 `(1)–(6)` 沿着 Fig. 1 走完整个端到端数据流，外行也能一秒看懂！）。
5. **第 5 段：显式贡献列表 Contributions（220–300 词）**
   - **73.5%（161/219 篇）** 的 TMC 论文使用显式圆点 `•` 或数字 `1) 2) 3)` 列表；其中 **3 条（30.4%，49 篇）与 4 条（39.8%，64 篇）合计占 70.2%**，是最舒服的黄金条数！
6. **第 6 段：全文结构导读（50–80 词）**
   - **35.2%** 的 TMC 论文在引言末尾附带 `The remainder of this paper is organized as follows. Section II ...`（鉴于 TMC 平均有 **7 节**、篇幅 15 页，强烈建议保留这一段作为地图！）。

---

### 3. Contribution（核心贡献）高分写法与真刊逐字范本

根据本库 `verbatims.txt` 的真刊贡献块统计，TMC 最受好评的贡献写法是 **“加粗短标题（Bold Lead-in）+ 具体动词 + 技术机制 + 理论/实证价值”**，严禁把“我们做了仿真实验”单独凑一条空泛贡献！

#### 真刊范例 1（优化理论流派 `TMC_003 HSFL`——理论界 → 联合建模 → 分解求解 → 实证，4 条黄金闭环）
> *The key contributions of this paper are summarized as follows:*
> - *Given any number of network tiers, we theoretically derive the convergence bound of HSFL to quantify the impact of MS and MA on training performance under multi-tier systems. The theoretical analysis provides a foundation for system optimization of HSFL.*
> - *Based on the derived upper bound, we formulate a joint optimization problem for MA and MS, aiming to minimize training latency for achieving the target learning performance.*
> - *We decompose the joint optimization problem into two tractable sub-problems for MS and MA and develop efficient algorithms to solve them optimally, respectively. Then, we devise a block coordinate descent (BCD) based method to obtain efficient sub-optimal solutions to the joint optimization problem.*
> - *We implement and evaluate HSFL ... demonstrating significant reductions in training latency ...*

#### 真刊范例 2（系统建模流派 `TMC_005` / `TMC_023`——加粗短标题锚定模块，清晰度极高！）
> *The main contributions of this work can be detailed as follows:*
> - ***Framework / System Model:*** *We propose/model a representative [mobile/edge system] ... incorporating realistic [Gaussian-Markov mobility / heterogeneous edge servers] ...*
> - ***Algorithm / Core Mechanism:*** *We adopt/design [Core Mechanism] to [exact technical operation solving Challenge 2] ...*
> - ***Theoretical / System Guarantee & Evaluation:*** *We prove [complexity/convergence/equilibrium] and validate through [testbed/trace-driven evaluation] ...*

#### 真刊范例 3（实测剖析流派 `TMC_020`——测量 → 归因 → 指导方向，3 条极简锋利！）
> *We summarize our contributions as follows:*
> *1) We present a comprehensive measurement study of LLM inference on mobile platforms. We present not only metrics relevant to user experience, but also hardware and system characteristics that are critical to developers.*
> *2) We provide a thorough analysis of how hardware attributes and system dynamics impact on-device LLM performance and highlight potential bottlenecks in mobile LLM applications.*
> *3) Based on our measurement results, we propose several potential directions to accelerate on-device LLM inference.*

---

### 4. Related Work（相关工作）高分组织法则（64.2% 独立成节）

写 TMC 的 Related Work，最忌讳写成“A 做了 X [1]，B 做了 Y [2]，C 做了 Z [3]”的流水账！高分 Related Work 必须遵循 **“2–3 个主题小节 × 四步批判闭环”**（全节约 **700–1,100 词**）：

1. **按技术维度拆成 2–3 个清晰子节**（例如做边缘大模型联邦微调：`A. On-Device & Edge LLM Adaptation`、`B. Parameter-Efficient Federated Fine-Tuning`、`C. Resource Allocation in Heterogeneous Edge Networks`）；
2. **每小节严格走“四步闭环”**：
   - ① **分类总起**（1 句）：把该领域前人工作按核心设计思路分成 2–3 小类；
   - ② **代表作脉络**（3–5 句）：用动宾结构精准提炼代表作方法（重点覆盖近 3 年 TMC / MobiCom / MobiSys / INFOCOM / JSAC 文献）；
   - ③ **共性局限提炼**（1–2 句）：一针见血指出这一整类方法共同忽视了哪条移动现实约束（如静态同构、通信开销未控、无收敛保证、未在真实硬件解耦 I/O）；
   - ④ **转回本文划清边界**（最后 1 句必写！）：`In contrast to the above studies, our [SystemName] explicitly ...`
3. **高阶加分技巧**：在 Related Work 末尾加一张紧凑的 **定性对比矩阵表（Qualitative Comparison Table）**，列头放 5–6 个关键维度（如 `Heterogeneity`, `Mobility`, `Imperfect CSI`, `Convergence Proof`, `Real Testbed`, `Overhead-Aware`），前人画 `✓ / ✗`，最后一行本文全 `✓`——审稿人 3 秒看懂你的不可替代性！
