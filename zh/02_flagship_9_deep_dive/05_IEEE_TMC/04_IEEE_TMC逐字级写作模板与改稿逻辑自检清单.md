# IEEE TMC 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：从头到尾按 `[方括号]` 中的中文提示逐句替换填空，即可搭出一篇结构完整、语气地道、完全符合 **IEEE Transactions on Mobile Computing（IEEE TMC，CCF-A / IEEE Computer Society）** 标准的英文长文骨架（目标 13–17 页、10,300–13,000 词）。
> - **已有草稿定向改稿**：把你的草稿逐节贴在模板旁，对照每句的逻辑使命与文末 **30 条 TMC 投稿红线自检清单** 逐项排查。
> - **双子文化精准适配标注**：
>   - 凡标注 **`[子文化 A｜移动系统/端侧AI/无线感知]`** 适用于实测驱动、原型系统、智能手机/Jetson/无人机/雷达/O-RAN 测试床论文（推荐 **Related Work 放文末**，第 II 节放先导实测 `Pilot Experiments & Analysis`）；
>   - 凡标注 **`[子文化 B｜边缘计算/资源优化/联邦学习]`** 适用于 MEC 卸载、在线优化、UAV/LEO 卫星、拆分联邦学习论文（推荐 **`II. Related Work`** 或直入 **`II. System Model & Problem Formulation`**，配定理证明与算法复杂度）。

---

## 一、Title（题目模板｜严格控制 9–13 词，不超过 15 词，末尾无句号）

- **模板 A（子文化 A 首选，占 32.7%｜系统品牌名 + 冒号副标题）**：
  > `[SystemName]: [Core Capability/Mechanism] for [Specific Mobile/Edge Task] on/Over [Target Mobile Platform]`
  > *范例*：`EdgeMoE: Empowering Sparse Large Language Models on Mobile Devices`
- **模板 B1（子文化 B 首选，占 40.5%｜方法/优化 + for/in + 移动网络任务）**：
  > `[Core Optimization/Learning Approach] for [Specific Mobile/Edge/UAV Task] in/Over [Realistic Constraint/Network]`
  > *范例*：`Distributionally Robust Optimization for Aerial Multi-Access Edge Computing via Cooperation of UAVs and HAPs`
- **模板 B2（双贡献或实测研究，占 12.3%｜非缩写双段冒号）**：
  > `[Core Mobile Architecture/Phenomenon]: [Convergence Analysis / Online Optimization / Performance Study] on/With [Key Feature]`
  > *范例*：`Hierarchical Split Federated Learning: Convergence Analysis and System Optimization`

---

## 二、Abstract（摘要逐句填空模板｜严格控制 185–230 词，8–9 句，单一自然段，无引用无公式）

```text
[S1 领域背景与移动场景价值（约20-25词）]
[Mobile Edge Computing (MEC) / Federated Learning (FL) / Large Language Models (LLMs) / Millimeter-Wave Sensing] has emerged as a transformative paradigm for enabling [Target Mobile Application, e.g., real-time on-device intelligence / collaborative autonomous driving / post-disaster rescue] in [mobile/wireless/6G] networks.

[S2 现有主流范式与现实物理痛点1（约25-30词）]
However, deploying [Paradigm] in practical mobile environments faces severe challenges due to [Real-World Hard Constraint 1, e.g., stringent onboard memory and battery limits / heterogeneous edge GPU capacities / imperfect channel state information (CSI) and dynamic user mobility], which inevitably leads to [Concrete Failure: prohibitive I/O swapping latency / straggler bottlenecks / high outage probability].

[S3 深化痛点2或切入根因（约20-25词；若单痛点可直接跳S4）]
Moreover, existing solutions predominantly rely on [Idealized Assumption, e.g., homogeneous static nodes / full-connectivity fair transmission / centralized snapshot routing], overlooking the tight coupling between [Physical/System Factor A] and [Task/Learning Factor B].

[S4 亮出本文总方案（约20-25词；全库最高频句首 "In this paper, we"）]
To address these challenges, in this paper, we propose [SystemName / ApproachName], a [core characterization, e.g., storage-hierarchy inference engine / two-timescale online optimization framework / priority-aware collaborative framework] for [Specific Task].

[S5 核心洞察 + 宏观架构/问题形式化（约25-30词）]
[子文化 A] Motivated by our pilot observation that [Key Empirical Measurement Finding], [SystemName] [Core Architectural Principle, e.g., decouples X from Y across the storage/edge hierarchy].
[子文化 B] Specifically, we formulate a [joint MINLP / long-term stochastic / multi-objective] optimization problem to [maximize utility / minimize total latency and energy] subject to [realistic delay/energy/reliability constraints].

[S6 核心技术机制 1——直击痛点 1（约25-30词）]
[子文化 A] To mitigate [Bottleneck 1], we design a [Module 1 Name] that [exact low-overhead technical mechanism].
[子文化 B] Since the formulated problem is proved to be NP-hard and non-convex, we [derive its convergence bound / leverage Lyapunov optimization / decompose it into tractable subproblems] and develop [Algorithm 1] to solve [Subproblem 1].

[S7 核心技术机制 2 + 理论/开销保障（约25-30词）]
[子文化 A] Furthermore, we incorporate [Module 2 Name] to [pipeline compute and I/O / adaptively compress features] with negligible runtime overhead.
[子文化 B] We further devise [Algorithm 2 / Diffusion-enhanced DRL / BCD iterative solver] for [Subproblem 2], and theoretically prove its [convergence / asymptotic optimality / polynomial-time complexity].

[S8 实测测试床或轨迹仿真核心战绩（约25-30词）]
[子文化 A] Extensive evaluations on [COTS smartphones / Jetson edge devices / real-world radar testbed] demonstrate that [SystemName] reduces [end-to-end latency / memory footprint / energy] by up to [X%] while maintaining [comparable/superior accuracy] over state-of-the-art baselines.
[子文化 B] Extensive trace-driven simulations (and prototype experiments) demonstrate that [ApproachName] significantly outperforms state-of-the-art benchmarks in [latency, energy efficiency, and scalability], particularly under [high workloads / severe heterogeneity / CSI errors].

[S9 鲁棒性升华 或 开源代码链接（约12-20词，可选）]
The implementation/code is publicly available at https://github.com/[user]/[repo].
（若不开源，可合并或改写为：Additional sensitivity analyses under dynamic mobility and varying network scales further verify the robustness and practicality of [ApproachName].）
```

---

## 三、Index Terms（关键词模板｜4–5 个，IEEE Computer Society 风格）

```text
Index Terms—[Domain: e.g., Mobile edge computing], [Task: e.g., task offloading], [Core Tech: e.g., large language models / split federated learning], [Constraint/Mechanism 1: e.g., heterogeneous devices / Lyapunov optimization], [Mechanism 2: e.g., energy efficiency / convergence analysis].
```
> **LaTeX 模板提示**：IEEE TMC 使用 `\documentclass[10pt,journal,compsoc]{IEEEtran}`，在 `\begin{IEEEkeywords}...\end{IEEEkeywords}` 中填写上述 4–5 个短语，模板会自动排版 `Index Terms—` 前缀与末尾标志性菱形 `✦`。

---

## 四、Section I. INTRODUCTION（引言逐段填空模板｜目标 1,250–1,650 词，配 Fig. 1！）

### 第 1 段：宏观趋势 + 权威/硬件实证数据 + 场景刚需（200–280 词）
```text
With the rapid proliferation of [smart mobile devices / IoT sensors / unmanned aerial vehicles (UAVs) / low earth orbit (LEO) satellites] and the advent of [6G wireless networks / edge AI], [Target Mobile Application] has gained unprecedented momentum across [Domain 1, e.g., smart healthcare], [Domain 2, e.g., intelligent transportation], and [Domain 3, e.g., post-disaster emergency response] [1]–[4]. According to [Authoritative Forecast/Report], [cite 1 concrete scale or hardware number, e.g., global IoT devices will reach X billion / deploying a 7B-parameter LLM requires X GB memory, far exceeding typical smartphone RAM] [5]. Consequently, shifting [inference / training / sensing / digital twin construction] from centralized remote clouds to proximate [mobile devices / edge servers] is indispensable for guaranteeing low response latency, data privacy, and service availability [6]–[8].
```

### 第 2 段：主流路线演进脉络（250–320 词；若不设独立 Related Work 则扩写为两段 ~500 词）
```text
To support [Specific Task] in mobile networks, existing research has evolved along [two/three] primary directions. Early [centralized / static / fixed-position] approaches [9]–[12] gather raw data or global network states at a central coordinator, which incurs prohibitive uplink bandwidth overhead and fails to keep pace with dynamic topology variations. Recently, [federated learning / split learning / collaborative beamforming / on-device quantization / DRL-based offloading] paradigms [13]–[18] have been proposed to [core advantage]. For example, [Representative Work A] [15] introduces ..., while [Representative Work B] [17] explores ....
```

### 第 3 段：核心痛点与真实移动约束纵深解剖（300–400 词，全引言最关键段！）
```text
Despite these encouraging advances, deploying [Paradigm] in practical mobile computing environments still confronts [two/three] fundamental and tightly coupled challenges, as illustrated in Fig. 1:
1) [Challenge 1 物理/硬件硬约束短标题，如 Severe Resource Heterogeneity and Memory/I/O Wall / Imperfect CSI Under High Mobility]: In real-world mobile systems, [用硬件事实或物理规律说明旧假设为何崩塌，如 "edge nodes range from resource-scarce Jetson Nano to RTX GPUs, while wireless channels fluctuate rapidly with imperfect CSI"]. Existing approaches [14], [16] that assume [idealized assumption] inevitably suffer from [measurable collapse: e.g., severe straggler delays / excessive flash I/O swapping / high latency violation rates].
2) [Challenge 2 跨层耦合或决策开销短标题，如 Tight Cross-Layer Coupling and Multi-Timescale Dynamics / Token-Proportional Latency Bottleneck]: [清晰剖析为什么单层修补治标不治本——例如切分点、无线资源与收敛速率强耦合，或控制面信令/逐Token生成延迟抵消了优化收益] [19], [20].
3) [Challenge 3（可选）大规模扩展或在线不确定性]: Furthermore, as network scale grows to [hundreds of devices / mega constellations], solving the resulting [non-convex MINLP / multi-objective] problem in real time becomes computationally intractable.
```

### 第 4 段：本文方案提出与核心直觉映射（220–300 词，紧扣 Fig. 1！）
```text
To overcome the aforementioned challenges, in this paper, we propose [SystemName / FrameworkName], a [concise positioning] designed for [Specific Mobile Task]. Our key insight is that [一句话点破核心洞见——系统派写实测规律，优化派写数学解耦/理论桥接规律！]. As depicted in Fig. 1, [SystemName] operates through [two/three] synergistic mechanisms: First, to resolve [Challenge 1], we design [Module/Stage 1], which [非公式化直观解释工作原理]. Second, to tackle [Challenge 2], we introduce [Module/Stage 2] that [直观解释工作原理与开销控制]. Finally, [Theoretical Bound / Pipeline Optimization / Prototype Integration] ties these components together to ensure [provable optimality / real-time execution on COTS hardware].
```

### 第 5 段：显式贡献列表 Contributions（220–300 词｜严格 3 条或 4 条，采用加粗短标题！）
```text
The main contributions of this paper are summarized as follows:
• [Contribution 1 短标题：实测洞察/系统架构 或 理论建模]: [子文化 A] We conduct a comprehensive pilot measurement study on [COTS platforms], uncovering [key hardware/system bottleneck], and propose [SystemName], a [architecture] that [core breakthrough]. / [子文化 B] We establish a realistic [mobile/edge] system model incorporating [mobility/heterogeneity/imperfect CSI] and theoretically derive [convergence bound / NP-hardness / closed-form outage expression] to guide joint system optimization.
• [Contribution 2 短标题：核心机制/算法 1]: We design [Module 1 / Decomposition Algorithm 1] to [exact technical mechanism], effectively mitigating [Challenge 1] while [guaranteeing optimality / minimizing overhead].
• [Contribution 3 短标题：核心机制/算法 2 与复杂度/实现]: We further develop [Module 2 / Online Solver 2] to [handle Challenge 2], and prove its [polynomial-time complexity / asymptotic optimality / implement it with X lines of code on real hardware].
• [Contribution 4 短标题：全维度实证评估]: We evaluate [SystemName] through [real-world testbed experiments on X devices and large-scale trace-driven simulations], demonstrating [key improvements in latency, energy, accuracy, and scalability] over state-of-the-art baselines.
```

### 第 6 段：全文结构导读（50–80 词，35.2% 采用，强烈建议长文保留！）
```text
The remainder of this paper is organized as follows. [子文化 B: Section II reviews related work. Section III presents the system model and problem formulation. Section IV details the algorithm design and theoretical analysis. Section V evaluates the performance, and Section VI concludes this paper.] / [子文化 A: Section II presents our pilot measurements and motivation. Section III elaborates on the design of [SystemName]. Section IV describes the implementation, followed by comprehensive evaluations in Section V. Section VI discusses limitations and related work, and Section VII concludes this paper.]
```

---

## 五、双轨核心设计模板（二选一，或交叉融合！）

### 轨道 A 模板（子文化 A：移动系统 / 端侧 AI / 无线感知原型）

```text
II. PILOT EXPERIMENTS AND MOTIVATION
To understand the practical bottlenecks of [Task] on real mobile hardware, we profile [Baseline System] on [COTS Device 1 & 2, e.g., Xiaomi 14 / Jetson Orin NX / TI mmWave Radar].
• Observation 1 ([实测瓶颈1短标题]): As shown in Fig. 2(a), [具体占比数字，如 "I/O swapping accounts for 74.2% of end-to-end latency"], revealing that [底层硬件原因].
• Observation 2 ([实测规律2短标题]): Fig. 2(b) further shows that [反直觉可利用规律，如 "activation sparsity / sensitivity varies drastically across layers/experts"].
Design Implications: These observations motivate us to design [SystemName] around two principles: (1) ... and (2) ...

III. [SYSTEMNAME] DESIGN
A. System Overview
Fig. 3 illustrates the architecture of [SystemName], comprising an offline [profiler/configurator] and an online [runtime engine] with three core modules: [M1], [M2], and [M3]. [200词顺畅串联数据流与控制流].

B. [Core Module 1 Name] (对应 Observation 1)
[设计动机] → [紧凑数学定义与调度策略] → [如何把自身运行时开销压到最低] → [若流程复杂，附 Algorithm 1 伪代码].

C. [Core Module 2 Name] (对应 Observation 2)
[同 B 节，讲清与 M1 的流水线/异步协同机制].

D. System Overhead and Complexity Analysis (TMC 91.8% 必写！)
[显式分析内存开销、控制信令字节数与单步决策时间复杂度 O(·)].

IV. IMPLEMENTATION
We implement a full prototype of [SystemName] in approximately [X,XXX] lines of [C++/Python/CUDA/ROS] code atop [PyTorch/TensorRT/OpenAirInterface/Android NDK]. [详述关键工程优化：异步预取线程、零拷贝内存池、硬件同步/报文格式及功耗采集方式].
```

---

### 轨道 B 模板（子文化 B：移动边缘计算 / 在线优化 / 联邦学习 / UAV-卫星网络）

```text
III. SYSTEM MODEL AND PROBLEM FORMULATION
A. Network Architecture and Mobility Model
Consider a [multi-tier edge / multi-UAV / LEO satellite / CAV] network consisting of a set of mobile devices $\mathcal{N} = \{1, \dots, N\}$ and edge servers $\mathcal{M} = \{1, \dots, M\}$ operating over discrete time slots $t \in \{1, \dots, T\}$. [定义真实移动性模型如 Gaussian-Markov 或轨迹动力学方程 Eq. (1)–(3)]. Main notations are summarized in Table I.

B. Communication, Computation, and Energy Models
[无线信道与不完美 CSI / 干扰 / 速率方程 Eq. (4)–(7)]
[本地计算时延/能耗、边缘卸载与迁移开销、或模型拆分/聚合训练方程 Eq. (8)–(14)]

C. Problem Formulation and Hardness Analysis
Our objective is to jointly optimize [Decision Variables $\mathbf{x}, \mathbf{y}, \mathbf{f}, \mathbf{q}$] to [minimize time-average latency and energy / maximize system utility]:
    $\mathcal{P}1: \min_{\mathbf{x}, \mathbf{y}, \mathbf{f}} \lim_{T\to\infty} \frac{1}{T} \sum_{t=1}^{T} \mathbb{E}\left[ \dots \right]$   (Eq. 15)
    s.t. (C1) [Delay / QoS / Chance constraint], (C2) [Energy / Battery budget], (C3) [Resource capacity], (C4) [Binary/Integer association].
Theorem 1 (NP-Hardness): Problem $\mathcal{P}1$ is NP-hard (even in a single time slot).
Proof: By reducing the classical [Generalized Assignment / Knapsack / 3-SAT] problem to a special instance of $\mathcal{P}1$ in polynomial time... $\square$

IV. ALGORITHM DESIGN AND THEORETICAL ANALYSIS
A. [Problem Transformation: e.g., Lyapunov Drift-Plus-Penalty / Convergence Bound / CVaR-DRO Reformulation]
[推导核心理论桥梁 Eq. (16)–(24)，把长期随机或黑盒学习目标转化为可求解的逐时隙确定性问题 $\mathcal{P}2$].

B. [Decomposition and Subproblem Solvers: e.g., BCD / SCA / Matching Game / Diffusion-DRL]
[清晰拆分子问题 $\mathcal{P}2.1$ 与 $\mathcal{P}2.2$，分别给出闭式 KKT 解或迭代逼近步骤，并附上完整 `Algorithm 1` 伪代码块：Input / Output / Initialize / For loop / Update / Return].

C. Theoretical Performance Guarantees and Complexity Analysis (TMC 必杀加分节！)
Theorem 2 (Convergence / Optimality Gap / Stability): Under Assumptions 1–2, [Algorithm 1] achieves an $[O(1/V), O(V)]$ utility-queue trade-off / converges to a stationary point / Nash equilibrium within $K$ iterations. (Proof in Appendix A or concise proof below.)
Theorem 3 (Computational Complexity): The per-slot worst-case time complexity of [Algorithm 1] is $\mathcal{O}(\dots)$, and the signaling overhead per slot is $\mathcal{O}(\dots)$, making it scalable for real-time edge deployment.
```

---

## 六、EVALUATION（实验、核心表骨架、图注与四步讨论模板）

### 1. TMC 三张核心标准表骨架（中位数 3 张表，精炼实用！）

#### （1）Table I：硬件测试床规格表（子文化 A）或 仿真/系统参数表（子文化 B）
> **TABLE I**  
> HARDWARE TESTBED SPECIFICATIONS / KEY SIMULATION PARAMETERS

| Parameter / Device | Symbol / Spec | Default Value / Configuration |
| :--- | :---: | :--- |
| Edge Server (Tier-2) | GPU / RAM / OS | NVIDIA RTX 4090 (24 GB), Ubuntu 22.04 |
| Mobile Edge Nodes (Tier-1) | Heterogeneous Hardware | Jetson Orin NX (16 GB), Jetson Nano (4 GB), Pixel 8 |
| Wireless Bandwidth & Noise | $B$, $N_0$ | $20\text{ MHz}$, $-174\text{ dBm/Hz}$ |
| CSI Estimation Error Variance | $\sigma_e^2$ | $[0.01, 0.15]$ (default $0.05$) |
| Mobility / Trace Dataset | Real-World Trace | [5G Cellular Trace / Taxi GPS / Non-IID Dir($\alpha=0.3$)] |

#### （2）Table II：主对比与系统开销汇总表（精度/效用 + 延迟 + 能耗 + 复杂度一体呈现！）
> **TABLE II**  
> END-TO-END PERFORMANCE AND RUNTIME OVERHEAD COMPARISON ACROSS [SCENARIOS/MODELS]. BEST IN **BOLD**, SECOND-BEST <u>UNDERLINED</u>.

| Method | Category | Latency (ms) ↓ | P95 Tail (ms) ↓ | Energy (J) ↓ | Accuracy / Utility ↑ | Solver / Control Overhead |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline-A [xx] | Heuristic / Static | 142.5 ± 8.1 | 218.4 | 18.6 | 76.4% | 0.8 ms ($\mathcal{O}(N)$) |
| Baseline-B [xx] | SOTA TMC'24 | 96.3 ± 5.2 | 148.0 | 13.2 | 83.1% | 12.4 ms ($\mathcal{O}(N^2)$) |
| Baseline-C [xx] | SOTA MobiCom'25 | <u>78.4 ± 3.9</u> | <u>115.6</u> | <u>10.5</u> | <u>86.5%</u> | 9.1 ms ($\mathcal{O}(N \log N)$) |
| **[SystemName] (Ours)** | **Co-Designed** | **48.2 ± 2.1** | **69.5** | **6.8** | **89.7%** | **2.3 ms ($\mathcal{O}(N \log N)$)** |

#### （3）Table III：核心机制消融表（严格对应引言 2–3 个创新点！）
> **TABLE III**  
> ABLATION STUDY ISOLATING THE CONTRIBUTION OF EACH PROPOSED COMPONENT

| Variant | Mechanism 1 | Mechanism 2 | Latency (ms) ↓ | Memory / Comm ↓ | Accuracy / Utility ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base (No Co-Design) | ✗ | ✗ | 108.6 | 4.82 GB | 82.4% |
| Ours w/o Mechanism 2 | ✓ | ✗ | <u>71.5</u> | <u>2.35 GB</u> | 87.9% |
| Ours w/o Mechanism 1 | ✗ | ✓ | 84.2 | 4.82 GB | <u>88.3%</u> |
| **Full [SystemName]** | **✓** | **✓** | **48.2** | **2.35 GB** | **89.7%** |

### 2. TMC 自包含图注（Figure Caption）标准模板（中位数 30.3 词）
- **Fig. 1 系统架构/拓扑图**：
  > `Fig. 1. Overview of the proposed [SystemName] architecture in [mobile/edge scenario]. (1)–(3) illustrate the [offline/uplink/control] workflow, while (4)–(6) depict the [online execution/pipelined optimization] loop across heterogeneous mobile nodes.`
- **Fig. X CDF 尾延迟/感知误差对比图**：
  > `Fig. 5. Cumulative distribution function (CDF) of end-to-end [latency / localization error] across [N] real-world trials. Horizontal dotted lines highlight the median (P50) and 90th-percentile (P90) tail performance.`
- **Fig. Y 多参数鲁棒性/柱状拆解图**：
  > `Fig. 7. Impact of [number of mobile users / mobility speed / CSI error variance] on (a) average task completion latency, (b) total energy consumption, and (c) latency breakdown across computation, communication, and I/O stages.`

### 3. 实验结果“四步归因讨论段”填空模板（严禁流水账念数字！）
```text
[Step 1 核心论断] As shown in Fig. 5 and Table II, [SystemName] consistently outperforms all baselines in both average and tail latency while significantly lowering energy consumption.
[Step 2 关键数字锚定] Specifically, [SystemName] reduces median latency by [38.5%] and P95 tail latency by [39.9%] compared to the strongest baseline [Baseline-C], while cutting energy per task by [35.2%] with only [2.3 ms] runtime scheduling overhead.
[Step 3 系统/数学机制归因] This gain stems from two synergistic effects: first, [Module 1] eliminates [root bottleneck, e.g., redundant I/O swapping / straggler waiting] as confirmed by the breakdown in Fig. 7(c); second, [Module 2] dynamically adapts to [channel/load fluctuations] rather than relying on static worst-case provisioning.
[Step 4 边界压力与权衡剖析] Notably, when [stress condition: e.g., user density exceeds 80 or CSI error variance increases to 0.15], all methods experience moderate degradation due to [physical capacity limit]; nevertheless, [SystemName] exhibits the gentlest slope owing to its [CVaR-DRCC / adaptive preloading] safeguard.
```

---

## 七、RELATED WORK（相关工作模板｜64.2% 独立成节：子文化 B 放 Sec II，子文化 A 放评估后）

```text
RELATED WORK

A. [主线 1：移动/边缘目标任务，如 On-Device LLM Inference / Mobile Edge Task Offloading]
Existing studies on [Topic 1] can be broadly categorized into [Category 1] and [Category 2]. Early works [21]–[24] focus on ..., yet suffer from [limitation 1] under dynamic mobile conditions. Recent advances such as [Method A] [25] and [Method B] [26] improve ... by ..., but still assume [idealized constraint] or incur high [overhead]. In contrast, our [SystemName] explicitly [core differentiator].

B. [主线 2：核心算法/系统机制，如 Heterogeneous Split Federated Learning / Diffusion-Aided Network Optimization]
[严格执行四步闭环：总起分类 → 近3年 TMC/MobiCom/INFOCOM 代表作 → 共性短板 → 末句转回本文划清边界！]
```

---

## 八、DISCUSSION & CONCLUSION（讨论与结论模板｜Conclusion 严格 130–215 词，6–8 句）

### 可选小节：Discussion and Limitations（11.9% 独立设节，系统/实测类强推！）
```text
DISCUSSION AND LIMITATIONS
Deployment Scalability and Overhead: [讨论大规模扩展时的信令/能耗边界与实际部署协议兼容性].
Limitations Under Extreme Conditions: [诚实指出 1–2 个边界条件，如 severe NLOS blockage / extreme thermal throttling / adversarial clients，并说明合理的缓解思路].
```

### CONCLUSION（严禁照抄摘要！用过去时概括贡献 + 升华洞见 + 具体未来工作）
```text
In this paper, we proposed [SystemName / ApproachName] to address [Core Mobile Computing Problem] under realistic [heterogeneity / mobility / imperfect CSI / memory] constraints. Specifically, we first [summarize key modeling/pilot insight], and then developed [Core Mechanism 1] and [Core Mechanism 2] to jointly optimize [Key Objectives] while keeping runtime overhead minimal. [子文化 B 加一句理论总结：We further established theoretical guarantees on convergence, optimality gap, and polynomial-time complexity.] Extensive [real-world testbed evaluations and/or trace-driven simulations] verified that [SystemName] achieves substantial improvements in [latency, energy efficiency, accuracy, and robustness] over state-of-the-art baselines. Beyond immediate performance gains, our study highlights that [1句超越数字的系统级或理论级科学洞见]. While [SystemName] currently focuses on [1句诚实边界], in future work we plan to extend this framework to [具体方向 1，如 multi-device collaborative inference / non-stationary open-world mobility] and investigate [具体方向 2，如 hardware-in-the-loop 6G/O-RAN deployment].
```

---

## 九、IEEE TMC 投稿前“30 条审稿红线自检清单”（提交前逐项打勾！）

### A. 科学问题、真实性与逻辑闭环（1–8）
- [ ] **1. 扎根真实移动物理约束**：核心问题是否紧扣真实硬件/无线/移动约束（内存、电量、异构算力、动态移动性、不完美 CSI、Non-IID、尾延迟），绝无“玩具静态理想仿真”嫌疑？
- [ ] **2. 痛点与机制严丝合缝**：引言（或 Pilot Study）指出的 2–3 个硬瓶颈，是否与方法部分的 2–3 个核心模块/分解算法**严格一一对应**？
- [ ] **3. 明确双子文化定位**：已确定文章主打**子文化 A（移动系统/实测原型）**还是**子文化 B（边缘优化/理论算法）**（或双剑合璧），并匹配了最合理的章节流向？
- [ ] **4. 痛点有硬核证据撑腰**：系统类是否配有先导实测 Profiling 图与 Observation？优化类是否用理论/基线失效分析证明现有假设在真实环境下会崩塌？
- [ ] **5. 控制面/运行时开销诚实可控**：是否显式量化了本文算法或系统自身引入的计算耗时、显存或控制信令开销，证明“收益远大于代价”？
- [ ] **6. 全文口径 100% 一致**：摘要、引言贡献、方法核心机制、消融实验表、结论五处的核心主张和数字是否零矛盾？
- [ ] **7. 零过度吹嘘（No Overclaiming）**：已删去无根据的 `first ever`、`completely eliminates`、`always optimal` 等绝对化表述，主张边界与实验条件严格一致？
- [ ] **8. 诚实交代边界与局限**：在 Discussion 或 Conclusion 中客观指出了 1–2 个真实部署边界或未来延伸方向？

### B. 门面、骨架与 IEEE CS 格式规范（9–16）
- [ ] **9. 题目黄金长度与规范**：英文词数 **9–13 词**（不超 15 词），符合 Title Case（≥4 字母介词大写、冒号后首词大写），无 `Study on / Research on`，末尾无句号？
- [ ] **10. 摘要黄金体量**：单一自然段 **185–230 词（8–10 句）**，无文献引用 `[1]`，无复杂行间公式，所有缩写首次出现已拼写全称？
- [ ] **11. 摘要完整走完逻辑链**：依次覆盖 `背景 → 真实约束痛点 → 提出方案（In this paper, we）→ 核心机制/理论 → 实测/仿真结果（+可选代码链接）`？
- [ ] **12. Index Terms 合规**：**4–5 个**关键词覆盖“宏观领域 + 任务 + 核心技术 + 特色约束/机制”，采用 IEEE Computer Society `compsoc` 模板排版？
- [ ] **13. Introduction 体量与深度达标**：篇幅在 **1,150–1,750 词**（中位 1,504 词），开篇有权威数据或真实硬件例子锚定，配有高信息量 **Fig. 1** 钩子图？
- [ ] **14. Related Work 位置与写法最优**：独立 Related Work 放在第 2 节（子文化 B）或 Evaluation 后（子文化 A），每个小节末尾都有明确划清与本文边界的转折句（`In contrast, our ...`）？
- [ ] **15. 贡献列表清晰有力**：显式列出 **3 条或 4 条**贡献（推荐“圆点/编号 + 加粗短标题”），并附简洁的全文组织导读段（尤其当一级节 ≥6 节时）？
- [ ] **16. Conclusion 非摘要复读**：篇幅 **130–215 词（5–9 句）**，使用过去时回顾工作，提炼了系统/理论洞见并给出具体 Future Work？

### C. 方法论、实验、图表、配色与文献（17–30）
- [ ] **17. 符号体系零漏洞**：变量多时已附 `Table I: Summary of Notations`；正文矩阵/向量/标量/集合排版统一，每一个首次出现的符号均紧接定义？
- [ ] **18. 理论与算法骨架完备**：方法部分包含规范的 **`Algorithm` 伪代码块**（全库 78.2%）；优化类包含问题难度刻画（如 NP-hard）及关键收敛/最优性/均衡定理与证明（正文精简、冗长证明放 Appendix）？
- [ ] **19. 复杂度/开销分析必有（91.8% 红线！）**：已明确写出时间复杂度 $O(\cdot)$、信令复杂度或实机运行时开销（ms/MB/mJ）分析？
- [ ] **20. 真机测试床或真实轨迹兜底**：子文化 A 具备真实 COTS 硬件原型测试床与硬件规格表；子文化 B 至少使用真实移动/带宽/任务 Trace 驱动仿真（有小规模实物验证更佳）？
- [ ] **21. 对比基线够强够新**：对比了至少 4–8 个涵盖经典与近 1–2 年顶刊顶会（TMC / MobiCom / MobiSys / INFOCOM / JSAC）的强基线，且超参数公平调优？
- [ ] **22. 微基准、消融与压力测试齐备**：不仅给主对比，还做了时延/能耗拆解（Breakdown）、模块消融（Ablation）以及规模/移动速度/异构度/CSI 误差/距离/NLOS 鲁棒性扫描？
- [ ] **23. 关键统计图表到位**：图总数在 **8–13 张**（中位 10 张），恰当使用 **CDF 曲线（含 P50/P90 尾延迟标注）**、带误差棒/斜纹的分组柱状图与帕累托权衡图？
- [ ] **24. 表格精简高密度**：表总数在 **2–5 张**（中位 3 张），三线表规范、表题在表上方（`TABLE I`）、单位统一放列头、推荐加 `↑/↓` 箭头与最优加粗 + 次优下划线？
- [ ] **25. 结果讨论拒绝念数字**：每张核心图/表均按“总结论断 → 关键量化增益 → 底层系统/数学归因 → 边界压力剖析”四步写出？
- [ ] **26. 架构图采用 48 篇真刊低饱和配色**：盒体使用 `#FCE4D4`、`#FCF4CC`、`#DCECF4`、`#DCE4F4`、`#E4F4DC` 等高明度柔色配深色细边框，绝无刺眼荧光纯色？
- [ ] **27. 曲线图主次分明且黑白友好**：本文方法用实测高频深绯红 **`#C40404`** 加粗实线突出，基线用 `#1C74B4`、`#2CA42C`、`#FC7C0C`、`#9464BC` 配不同线型/Marker/斜纹区分？
- [ ] **28. 图表高清矢量与自包含图注**：所有架构图与曲线图均导出矢量 `.pdf/.eps`（字体完整嵌入 `pdf.fonttype=42`），缩放至双栏/单栏印刷尺寸后图内字号 ≥7.5–8 pt，图注平均 ~30 词自包含？
- [ ] **29. 参考文献体量、时效与顶会顶刊平衡**：总量 **45–60 篇**（中位 48 篇），**近 3 年占比 ≥40%（中位 44.8%）、近 5 年占比 ≥65%（中位 66.3%）**，均衡涵盖 **IEEE TMC（8–15 篇）** 及 MobiCom / MobiSys / SenSys / INFOCOM / NSDI / JSAC / ToN？
- [ ] **30. IEEE 引用格式零瑕疵**：按正文出现顺序编号，连引写 `[1], [2]` 或 `[1]–[5]`（绝不写 `[1, 2]`），不以 `[12]` 直接作主语，且所有已发表的 `arXiv` 引用均已更新为正式出版源？
