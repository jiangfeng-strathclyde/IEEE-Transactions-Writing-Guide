# IEEE TWC 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：从头到尾按 `[方括号]` 中的中文功能提示逐句填空，即可搭出一篇完全契合 *IEEE Transactions on Wireless Communications*（IEEE TWC）正刊（Regular Paper，约 13–15 页、40–65 公式）骨架与语言的英文论文初稿。
> - **已有草稿定向改稿**：将草稿逐节对照本模板的“逻辑任务”与文末 **30 条 TWC 投稿红线自检清单** 逐项排雷修正。
> - **三流派适配标注**：`[优化派]` 适用于波束赋形/RIS/SIM/MA/UAV/资源分配联合优化；`[理论/估计派]` 适用于性能分析/随机几何/张量或 CS 信道估计/近场物理建模；`[AI/无线派]` 适用于 DRL/扩散模型/联邦微调/语义通信。

---

## 一、Title（题目模板｜严格控制 8–13 词，中位 10 词）

- **模板 1（TWC 绝对首选，占 46.8%）**：
  > `[Core Architecture/Method] for [Specific 6G/Wireless System] (Under/in the Face of [Key Physical/Hardware Constraint])`
  > *真刊示范*：`Stacked Intelligent Metasurfaces for Multiuser Downlink Beamforming in the Wave Domain`
  > *真刊示范*：`Hybrid Delay-Phase Precoding in Wideband UM-MIMO Systems Under True Time Delay and Phase Shifter Hardware Limitations`
- **模板 2（双段冒号结构，占 26.4%）**：
  > `[Wireless System / Physical Scenario]: [Joint Optimization Variables / Dual Objectives / Unified Methodology]`
  > *真刊示范*：`Tri-Hybrid Beamforming for Radiation-Center Reconfigurable Antenna Array: Spectral Efficiency and Energy Efficiency`
  > *真刊示范*：`Multiuser Communications With Movable-Antenna Base Station: Joint Antenna Positioning, Receive Combining, and Power Control`
- **模板 3（直述复合名词，占 10.9%）**：
  > `[Enabling Technology]-Enabled/Aided [Wireless System or Task]`
  > *真刊示范*：`Movable Antenna Enabled Integrated Sensing and Communication`
- **模板 4（AI/新概念缩写+冒号，占 8.2%，仅限新架构或新概念）**：
  > `[Acronym/Concept]: [Core Mechanism] for [Specific Wireless Task]`
  > *真刊示范*：`LinFormer: A Linear-Based Lightweight Transformer Architecture for Time-Aware MIMO Channel Prediction`

---

## 二、Abstract（摘要逐句填空模板｜严格控制 190–245 词，8–10 句，单一自然段，无引用无公式）

```text
[S1 领域背景与技术价值（约20-25词）]
[Emerging 6G Technology, e.g., Integrated sensing and communication (ISAC) / Movable antenna (MA) / Stacked intelligent metasurface (SIM)] has emerged as a promising technology for [next-generation wireless networks] by [core physical advantage, e.g., sharing spectrum and hardware / reconfiguring the wireless channel in continuous space].

[S2 现有范式局限与核心物理/硬件痛点（约25-30词）]
However, existing [fixed-position antenna / single-layer RIS / narrowband hybrid precoding / full-CSI] schemes suffer from [Root Cause 1, e.g., severe near-field beam split / prohibitive RF power consumption / excessive pilot overhead] when [practical physical or hardware condition].

[S3 提出本文系统框架与研究目标（约20-25词；全库最高频句首 "In this paper, we..."！）]
To address this issue, in this paper, we investigate a [Proposed System Architecture] where [brief description of BS/RIS/MA/UAV/UE setup] to enhance [communication and sensing / spectral and energy efficiency / physical-layer security] performance.

[S4 正式陈述物理建模与核心优化问题 (P1)（约30-35词；TWC 摘要核心句！）]
Specifically, we first model the [channel / signal / field-response / stochastic geometry] relationship and formulate an optimization problem to maximize/minimize [Core Objective, e.g., the achievable sum-rate / energy efficiency / Cramér-Rao bound] by jointly optimizing [Variable 1], [Variable 2], and [Variable 3], subject to [Constraints, e.g., the transmit power budget, minimum QoS/sensing requirements, and hardware/position constraints].

[S5 指出非凸耦合难点并亮出总体算法框架（约20-25词）]
Since the formulated problem is highly non-convex with tightly coupled variables, we propose an efficient [alternating optimization (AO) / two-layer penalty-based / Lyapunov online] algorithm to obtain a high-quality suboptimal solution.

[S6 核心子问题求解技巧与闭式解/近似（约25-30词）]
In particular, by leveraging [fractional programming (FP) / majorization-minimization (MM) / successive convex approximation (SCA) / Lagrange duality], we decompose the original problem into tractable subproblems, where [Variable 1] is updated via a closed-form expression derived from [KKT conditions / Rayleigh quotient] and [Variable 2] is optimized via [PGA / BCD / convex programming].

[S7 理论分析 / 低复杂度变体 / 鲁棒扩展（约20-25词）]
Furthermore, we rigorously analyze the [convergence behavior, computational complexity, and uniqueness/asymptotic bound] of the proposed algorithm [and extend our design to the imperfect CSI / discrete phase-shift / low-complexity case].

[S8 蒙特卡洛仿真结论与核心优势（约25-30词；全库最高频末句起手式！）]
Simulation results validate our theoretical analysis and demonstrate that the proposed scheme significantly outperforms existing benchmark schemes in terms of [Key Metric 1] and [Key Metric 2], while [reducing hardware/computational complexity or approaching the upper bound].
（可选附加开源句：The simulation code is available at https://github.com/[user]/[repo].）
```

---

## 三、Index Terms（关键词模板｜4–5 个，建议严格按 A–Z 字母顺序排列！）

```text
Index Terms—[1st alphabetically, e.g., Beamforming], [2nd, e.g., fractional programming], [3rd, e.g., integrated sensing and communication (ISAC)], [4th, e.g., movable antenna (MA)], [5th, e.g., non-convex optimization].
```
> **核对规则**：首词首字母大写，其余除专有名词与全大写缩写（如 `6G`, `MIMO`, `ISAC`, `RIS`, `UAV`, `LEO`）外均小写；逗号分隔，末尾加句号 `.`。

---

## 四、Section I. INTRODUCTION（长引言逐段模板｜目标 1,400–1,800 词，融合 Related Work！）

> **TWC 铁律提醒**：92.2% 的 IEEE TWC 论文**不单设 `II. RELATED WORK`**，而是将文献综述直接嵌入 `I. INTRODUCTION` 的第 2–3 段（并可配一张 `TABLE I` 文献特性对比矩阵），第 II 节直接进入 `II. SYSTEM MODEL AND PROBLEM FORMULATION`！

### 第 1 段：6G 宏观背景与主技术崛起（180–250 词）
```text
Sixth-generation (6G) wireless networks are envisioned to support emerging bandwidth-hungry and latency-critical applications, such as autonomous driving, low-altitude economy (LAE), digital twins, and ubiquitous space-air-ground connectivity [1]–[3]. To meet these stringent requirements, [Core Enabling Technology, e.g., integrated sensing and communication (ISAC) / extremely large antenna arrays (ELAAs) / reconfigurable intelligent surfaces (RISs)] has garnered widespread attention from both academia and industry [4]–[6]. By [key physical principle, e.g., integrating radar sensing and communication on shared hardware and spectrum / dynamically reconfiguring the electromagnetic propagation environment], [Technology] offers unprecedented potential to improve spectral efficiency (SE), energy efficiency (EE), and sensing accuracy [7]–[9].
```

### 第 2–3 段：分组文献综述（替代独立 Related Work！450–650 词，可加 `A. Prior Work` 子标题）
```text
[第 2 段：主线 1 —— 系统架构/核心任务既有研究]
Substantial research efforts have been devoted to [Research Line 1, e.g., beamforming and resource allocation in RIS/ISAC/MA systems] [10]–[18]. Specifically, the authors in [10], [11] investigated [classic setup] and proposed [method 1] to maximize [metric 1]. Extending this line of work, [12]–[14] explored [multiuser / wideband / secure scenarios] by jointly designing [variables] via [SCA / SDR / WMMSE]. Meanwhile, [15]–[18] analyzed the fundamental performance limits in terms of [ergodic rate / CRB / DoF] under [assumptions].

[第 3 段：主线 2 —— 关联物理机制/新兴使能技术研究]
On the other hand, to further unlock spatial degrees of freedom (DoFs) / reduce hardware cost, [Research Line 2, e.g., movable antennas (MAs) / stacked intelligent metasurfaces (SIMs) / true time delayers (TTDs) / generative AI priors] has recently been introduced into wireless systems [19]–[26]. For instance, [19], [20] established the [field-response / wave-domain / piecewise-far-field] channel model and demonstrated substantial gains over conventional [FPA / single-layer RIS / narrowband HBF] architectures. Moreover, recent studies in [21]–[26] investigated [specific variants, e.g., channel estimation, discrete phase shifts, or DRL-based control].
```

### 第 4 段：痛点爆发与物理/数学鸿沟诊断（250–350 词 + 强烈建议配 `TABLE I` 文献对比矩阵！）
```text
Despite these pioneering advances, several critical challenges remain unresolved for practical deployment in [Target Scenario], as contrasted in Table I:
1) [物理/硬件假设崩塌痛点 1]: Most existing studies [10]–[16] assume [idealized assumption, e.g., far-field planar wavefronts / infinite-resolution phase shifters / perfect instantaneous CSI of all interfering links / fixed antenna positions]. However, in practical [THz wideband / dense LEO / multi-path ISAC] systems, [exact physical phenomenon] inevitably causes [severe beamforming gain loss / prohibitive pilot overhead / eavesdropping leakage].
2) [耦合优化/算法复杂度痛点 2]: Even when [Mechanism X] is introduced [19]–[22], jointly optimizing [Variable A] and [Variable B] under [non-convex hardware/QoS/distance constraints] leads to a tightly coupled non-convex (or non-smooth) optimization problem. Conventional solvers such as [SDR / exhaustive search / direct gradient ascent / black-box DRL] either incur prohibitive computational complexity that scales poorly with array size or get trapped in poor local optima / violate hard physical constraints.
```

> **可选 `TABLE I` 骨架（插在引言第 4 段附近，秒杀式凸显边际创新！）**
> **TABLE I**: CONTRASTING THE NOVELTY OF THIS PAPER TO EXISTING LITERATURE.
> | Literature | [核心物理架构/场景] | [关键约束1，如宽带/近场] | [关键约束2，如有限精度/不完美CSI] | [低复杂度闭式解/收敛证明] | [多目标权衡，如ISAC/PLS/EE] |
> | :--- | :---: | :---: | :---: | :---: | :---: |
> | [10], [11] | ✓ | ✗ | ✗ | ✓ | ✗ |
> | [19], [20] | ✓ | ✓ | ✗ | ✗ | ✗ |
> | [23], [24] | ✓ | ✗ | ✓ | ✗ | ✓ |
> | **This Paper** | **✓** | **✓** | **✓** | **✓** | **✓** |

### 第 5–6 段：本文总体方案 + 显式主要贡献列表（350–450 词；严格 3–4 条！）
```text
Motivated by the above observations, in this paper, we investigate [Proposed Architecture and Core Problem] to fundamentally resolve [Core Bottleneck]. The main contributions of this paper are summarized as follows:
1) [系统架构与物理建模短标题]: We establish a [physics-compliant / hardware-aware] [System Name] model that explicitly accounts for [Key Physical Phenomenon & Constraints], and formulate a joint [Variables] optimization problem to maximize/minimize [Objective] subject to [Key Constraints].
2) [核心算法与闭式/解耦突破短标题]: To solve the resulting highly coupled non-convex problem, we propose a [Algorithm Name] based on [AO / FP / PDD / MM / Lyapunov]. In particular, we derive [closed-form KKT / semi-closed-form / low-complexity] updates for [Key Variables] and design [Targeted Mechanism] to escape poor local optima.
3) [理论保证 / 复杂度 / 鲁棒扩展短标题]: We rigorously prove the [monotonic convergence / uniqueness condition / upper bound / Δ-optimality] of the proposed framework and analyze its computational complexity in closed-form $\mathcal{O}(\cdot)$, [further extending the design to imperfect CSI / discrete hardware resolution].
4) [仿真验证与工程洞见短标题]: Extensive Monte Carlo simulation results verify our theoretical derivations and demonstrate that our proposed scheme achieves [superior performance over SOTA benchmarks] while unveiling key engineering insights, such as [Concrete Insight, e.g., 4 MAs outperforming 8 FPAs / optimal metasurface layer depth].
```

### 第 7 段：全文结构导读（Organization，45.9% 使用）+ 符号声明（Notations，强推！）
```text
The remainder of this paper is organized as follows. Section II presents the system model, channel characterization, and problem formulation. Section III develops the proposed [optimization / estimation / learning] algorithm along with convergence and complexity analyses. Section IV provides numerical results and performance discussions, and Section V concludes this paper.

Notations: Scalars, vectors, and matrices are denoted by italic, boldface lowercase, and boldface uppercase letters, respectively. $(\cdot)^T$, $(\cdot)^*$, $(\cdot)^H$, and $(\cdot)^{-1}$ denote the transpose, conjugate, conjugate transpose, and inverse, respectively. $\mathbb{C}^{M \times N}$ denotes the space of $M \times N$ complex matrices. $|\cdot|$, $\|\cdot\|_2$, $\|\cdot\|_F$, and $\mathrm{Tr}(\cdot)$ denote the absolute value, Euclidean norm, Frobenius norm, and matrix trace, respectively. $\mathrm{diag}(\mathbf{a})$ represents a diagonal matrix with $\mathbf{a}$ on its diagonal, $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ denotes the circularly symmetric complex Gaussian distribution, and $\mathbb{E}[\cdot]$ denotes expectation.
```

---

## 五、Section II. SYSTEM MODEL AND PROBLEM FORMULATION（第 II 节模板）

```text
II. SYSTEM MODEL AND PROBLEM FORMULATION

A. System Architecture
As illustrated in Fig. 1, we consider a [downlink/uplink] [System Name] consisting of a BS equipped with $M$ [antennas / MAs / an $L$-layer SIM], [optional RIS with $N$ reflecting elements], $K$ single-antenna communication users indexed by $\mathcal{K} = \{1, \dots, K\}$, and [optional $Q$ sensing targets / an eavesdropper]. [交代硬件连接结构与物理几何坐标系，严格与 Fig. 1 标注符号完全一致！]

B. Channel Model
Let $\mathbf{h}_k \in \mathbb{C}^{M \times 1}$ denote the channel vector from the BS to user $k \in \mathcal{K}$, which is modeled as [写清大尺度路损 $\beta_k$ + 小尺度多径/场响应/近场球面波/宽带子载波模型，配 Eq. (1)–(4)].
[若有感知回波或窃听信道] Similarly, the target response matrix $\mathbf{G}_t \in \mathbb{C}^{M \times M}$ is expressed as $\mathbf{G}_t = \alpha_t \mathbf{a}(\theta_t)\mathbf{a}^H(\theta_t)$ [Eq. (5)], where $\alpha_t$ is the complex reflection coefficient and $\mathbf{a}(\theta_t)$ is the steering vector.
[若含非理想 CSI / 硬件量化] In practice, due to [estimation error / finite hardware resolution], the imperfect CSI is modeled as $\mathbf{h}_k = \hat{\mathbf{h}}_k + \Delta\mathbf{h}_k$ with $\|\Delta\mathbf{h}_k\|_2 \le \varepsilon_k$ (or $\Delta\mathbf{h}_k \sim \mathcal{CN}(\mathbf{0}, \sigma_e^2 \mathbf{I})$) [Eq. (6)].

C. Signal Model and Performance Metrics
The transmitted baseband signal from the BS is given by $\mathbf{x} = \sum_{k=1}^{K} \mathbf{w}_k s_k$ (+ $\mathbf{s}_0$) [Eq. (7)], where $\mathbf{w}_k \in \mathbb{C}^{M \times 1}$ is the beamforming vector for user $k$ and $s_k \sim \mathcal{CN}(0,1)$ is the data symbol. The received signal at user $k$ is:
    $y_k = \mathbf{h}_k^H \mathbf{w}_k s_k + \sum_{j \neq k} \mathbf{h}_k^H \mathbf{w}_j s_j + n_k$,   (Eq. 8)
where $n_k \sim \mathcal{CN}(0, \sigma_k^2)$ is the additive white Gaussian noise (AWGN). Accordingly, the SINR and achievable rate of user $k$ are formulated as:
    $\gamma_k = \frac{|\mathbf{h}_k^H \mathbf{w}_k|^2}{\sum_{j \neq k} |\mathbf{h}_k^H \mathbf{w}_j|^2 + \sigma_k^2}$,   $R_k = \log_2(1 + \gamma_k)$.   (Eq. 9–10)
[若有感知/安全/能效指标，在此依次写出 Sensing SNR / CRB / Mutual Information / EE 表达式，Eq. (11)。]

D. Problem Formulation
In this paper, we aim to maximize [the weighted sum-rate / EE / max-min rate] by jointly optimizing [beamforming $\mathbf{W}$, phase shifts $\boldsymbol{\Theta}$, and antenna positions $\mathbf{t}$]. The optimization problem is mathematically formulated as:
    (P1):  $\max_{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}} \quad \sum_{k=1}^{K} \omega_k R_k(\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t})$                                  (12a)
           $\text{s.t.} \quad \sum_{k=1}^{K} \|\mathbf{w}_k\|_2^2 \le P_{\max}$,                                        (12b)
                     $R_k(\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}) \ge R_k^{\min}, \quad \forall k \in \mathcal{K}$,     (12c)
                     $\text{CRB}(\theta_t) \le \Gamma_{\text{th}}$  (or $\text{SNR}_r \ge \Gamma_{\min}$),            (12d)
                     $|[\boldsymbol{\theta}]_n| = 1$ (or $[\boldsymbol{\theta}]_n \in \mathcal{F}$), $\forall n$,   (12e)
                     $\mathbf{t}_m \in \mathcal{C}, \quad \|\mathbf{t}_m - \mathbf{t}_j\|_2 \ge D_{\min}, \quad \forall m \neq j$. (12f)

[紧接 Challenge Diagnosis 过渡段，必写！]
Problem (P1) is challenging to solve optimally due to three key obstacles: (i) the objective function (12a) involves non-convex logarithmic-fractional SINR terms with tightly coupled optimization variables $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}\}$; (ii) the [unit-modulus / discrete phase-shift / minimum inter-antenna distance] constraints (12e)–(12f) define non-convex feasible sets; and (iii) the [channel vector $\mathbf{h}_k(\mathbf{t})$] depends on $\mathbf{t}$ through highly nonlinear exponential phase functions. In the next section, we develop an efficient algorithm to tackle (P1).
```

---

## 六、Section III. PROPOSED ALGORITHM / THEORETICAL ANALYSIS（第 III 节模板）

```text
III. PROPOSED [ALGORITHM NAME] FOR SOLVING (P1)

A. Problem Reformulation via [Fractional Programming / Penalty Method / Lyapunov]
To decouple the fractional SINR terms in (12a), we invoke [Lagrangian dual transform and quadratic transform (FP)] by introducing auxiliary variables $\boldsymbol{\alpha}$ and $\boldsymbol{\beta}$.

[Proposition / Lemma 模板（65.0% TWC 标配！）]
Proposition 1: Problem (P1) is equivalent to the reformulated problem (P2) over $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}, \boldsymbol{\alpha}, \boldsymbol{\beta}\}$, in the sense that they share the same globally optimal objective value and optimal solutions $\{\mathbf{W}^*, \boldsymbol{\Theta}^*, \mathbf{t}^*\}$.
Proof: Please refer to Appendix A. (若证明 ≤8 行，可直接在此展开，以 $\blacksquare$ 结束。)

B. Alternating Subproblem Decomposition
We partition the variables into blocks and optimize each block iteratively while fixing the others:
1) Closed-Form Update of Auxiliary Variables / Beamforming $\mathbf{W}$:
   Given $\{\boldsymbol{\Theta}, \mathbf{t}\}$, the subproblem with respect to $\mathbf{W}$ is convex (or quadratic). By applying the first-order optimality (KKT) conditions, the optimal $\mathbf{w}_k^*$ admits the closed-form solution:
       $\mathbf{w}_k^* = (\mu^* \mathbf{I} + \mathbf{A})^{-1} \mathbf{b}_k$,   (Eq. XX)
   where the Lagrange multiplier $\mu^* \ge 0$ is efficiently found via bisection search to satisfy (12b).
2) Optimization of [Phase Shifts $\boldsymbol{\Theta}$ / Antenna Positions $\mathbf{t}$] via [MM / SCA / PGA]:
   [写出 Surrogate 下界函数构造或一阶泰勒展开，构造出凸子问题 (P2-b) 或投影梯度步，并指出如何严格满足 (12e)/(12f)。]

[Remark 模板（提炼物理或数学洞见！）]
Remark 1: From Eq. (XX), it is observed that [揭示物理直觉，例如在低信噪比下波束趋向最大比传输，或天线移动自动对齐强多径建设性干涉方向].

C. Overall Algorithm Summary
[插入标准 Algorithm 1 伪代码块]
----------------------------------------------------------------------
Algorithm 1: Proposed [AO/FP/MM-Based] Algorithm for Solving (P1)
----------------------------------------------------------------------
Input: Channel parameters, power budget $P_{\max}$, tolerance $\epsilon > 0$, max iterations $I_{\max}$.
1: Initialize feasible $\mathbf{W}^{(0)}, \boldsymbol{\Theta}^{(0)}, \mathbf{t}^{(0)}$ and iteration index $r = 0$.
2: repeat
3:   Update auxiliary variables $\boldsymbol{\alpha}^{(r+1)}, \boldsymbol{\beta}^{(r+1)}$ via Eqs. (XX)–(XX);
4:   Update $\mathbf{W}^{(r+1)}$ via closed-form Eq. (XX) with bisection for $\mu^*$;
5:   Update $\boldsymbol{\Theta}^{(r+1)}$ by solving subproblem (P2-b) via [MM / PGA];
6:   Update $\mathbf{t}^{(r+1)}$ via [SCA / SPGA];
7:   Set $r \leftarrow r + 1$;
8: until $|f^{(r)} - f^{(r-1)}| / |f^{(r-1)}| \le \epsilon$ or $r \ge I_{\max}$.
Output: Optimized solution $\{\mathbf{W}^*, \boldsymbol{\Theta}^*, \mathbf{t}^*\}$.
----------------------------------------------------------------------

D. Convergence and Computational Complexity Analysis（83.6% 必写！）
1) Convergence Analysis: At each iteration $r$, every subproblem update ensures a non-decreasing objective value, i.e., $f(\mathbf{W}^{(r)}, \boldsymbol{\Theta}^{(r)}, \mathbf{t}^{(r)}) \le f(\mathbf{W}^{(r+1)}, \boldsymbol{\Theta}^{(r)}, \mathbf{t}^{(r)}) \le \dots \le f(\mathbf{W}^{(r+1)}, \boldsymbol{\Theta}^{(r+1)}, \mathbf{t}^{(r+1)})$. Moreover, since the feasible region defined by (12b)–(12f) is compact and $f$ is upper-bounded by the finite transmit power budget, Algorithm 1 is guaranteed to converge monotonically to a stationary point of (P1).
2) Computational Complexity: In each inner iteration, updating $\mathbf{W}$ requires matrix inversion with complexity $\mathcal{O}(I_{\text{bi}} K M^3)$, updating $\boldsymbol{\Theta}$ via [MM/PGA] requires $\mathcal{O}(I_{\text{in}} N^2)$, and updating $\mathbf{t}$ requires $\mathcal{O}(M^{3.5})$ (or $\mathcal{O}(I_t M^2 L_p)$). Therefore, the overall complexity of Algorithm 1 is $\mathcal{O}(I_{\text{out}}(I_{\text{bi}} K M^3 + I_{\text{in}} N^2 + \dots))$, which is significantly lower than [SDR-based benchmark $\mathcal{O}((N+1)^{4.5})$], as summarized in Table III.
```

---

## 七、Section IV. SIMULATION RESULTS（仿真、核心表格骨架、图注与曲线分析四步段）

### 1. TWC 三大经典表格骨架（精简实用，中位 2 张表！）

#### （1）仿真参数汇总表骨架（`TABLE II`）
> **TABLE II**  
> DEFAULT SIMULATION PARAMETERS

| Parameter | Symbol | Value | Parameter | Symbol | Value |
| :--- | :---: | :---: | :--- | :---: | :---: |
| Carrier frequency | $f_c$ | 28 GHz | Noise power | $\sigma_k^2$ | $-90$ dBm |
| System bandwidth | $B$ | 100 MHz | Path-loss at 1 m | $\beta_0$ | $-30$ dB |
| Number of BS antennas | $M$ | 16 | Path-loss exponent | $\alpha$ | 2.8 |
| Number of RIS/SIM elements | $N$ | 64 | Min inter-MA distance | $D_{\min}$ | $\lambda/2$ |
| Number of users | $K$ | 4 | Convergence tolerance | $\epsilon$ | $10^{-4}$ |
| Max transmit power | $P_{\max}$ | 30 dBm | Monte Carlo realizations | $N_{\text{MC}}$ | 500 |

#### （2）计算复杂度与运行耗时对比表骨架（`TABLE III`）
> **TABLE III**  
> COMPUTATIONAL COMPLEXITY AND AVERAGE CPU RUNTIME COMPARISON ($M=16, N=64, K=4$)

| Algorithm / Scheme | Analytical Complexity Order | Average CPU Time (s) ↓ | Sum-Rate (bps/Hz) ↑ |
| :--- | :---: | :---: | :---: |
| Exhaustive / SDR Benchmark [xx] | $\mathcal{O}(I_{\text{out}}(N+1)^{4.5})$ | 48.62 | <u>18.95</u> |
| DGA-Based Benchmark [xx] | $\mathcal{O}(I_{\text{out}}(K M^3 + I_g M^2))$ | 0.94 | 15.82 |
| **Proposed High-Precision Scheme** | **$\mathcal{O}(I_{\text{out}}(K M^3 + I_{\text{in}} N^2))$** | **1.45** | **19.42** |
| **Proposed Low-Complexity Scheme** | **$\mathcal{O}(I_{\text{out}}(K M^2 + N^2))$** | **0.28** | **18.88** |

### 2. TWC 标准自包含图注（Caption）模板（中位 31.5 词）
- **Fig. 1（系统模型）**：
  > `Fig. 1. Illustration of the considered [MA-aided RIS-ISAC / SIM-aided CF mMIMO] system, where a BS serves $K$ communication users while simultaneously sensing [a target] under [key physical constraint].`
- **Fig. 3（收敛曲线）**：
  > `Fig. 3. Convergence behavior of the proposed Algorithm 1 under different numbers of BS antennas $M \in \{8, 16, 32\}$ ($P_{\max} = 30\text{ dBm}, K = 4, N = 64$).`
- **Fig. 4（主性能对比曲线）**：
  > `Fig. 4. Achievable sum-rate versus maximum transmit power $P_{\max}$ for different schemes ($M = 16, K = 4, N = 64$, averaged over 500 Monte Carlo realizations).`

### 3. 每张仿真曲线图的“四步硬核分析段”填空模板（严禁只念数字！）
```text
[Step 1 总体趋势判断] Fig. 4 illustrates the achievable [sum-rate / EE / NMSE] versus [maximum transmit power $P_{\max}$ / SNR / number of elements $N$] for all considered schemes. As expected, the [sum-rate] of all schemes increases monotonically with $P_{\max}$, while the proposed scheme consistently outperforms all conventional benchmarks across the entire evaluated regime.
[Step 2 关键量化坐标与身位锚定] Specifically, at $P_{\max} = 30\text{ dBm}$, the proposed scheme achieves [19.42 bps/Hz], delivering a gain of [+3.60 bps/Hz (+22.8%)] over the conventional [FPA / narrowband HBF / single-layer RIS] benchmark and reaching within [97.4%] of the ideal [full-digital / continuous-phase] upper bound.
[Step 3 物理与数学根因归因] This significant improvement stems from two coupled factors: (i) [Physical Mechanism 1, e.g., repositioning MAs constructively aligns multipath components while suppressing inter-user interference]; and (ii) [Algorithmic Mechanism 2, e.g., the proposed SPGA/MM update escapes poor stationary points encountered by DGA].
[Step 4 工程设计洞见（TWC 审稿人最爱！）] Notably, an insightful observation is that [e.g., deploying 4 MAs with our proposed algorithm surpasses 8 conventional FPAs / increasing SIM layers beyond $L=4$ yields diminishing returns due to inter-layer propagation loss], providing a practical guideline for cost-effective 6G transceiver design.
```

---

## 八、Section V. CONCLUSION & APPENDIX（结论与附录模板｜目标 150–230 词，6–9 句）

```text
V. CONCLUSION
In this paper, we investigated a [System Architecture] for [Wireless Task] under [Practical Constraints]. First, we established a [physics-compliant channel/signal model] and formulated a joint [Variables] optimization problem to maximize/minimize [Objective]. To resolve the tight variable coupling and non-convexity, we developed an efficient [Algorithm Name] leveraging [FP / AO / MM / PDD / Lyapunov], where [key closed-form or low-complexity highlight], accompanied by rigorous convergence and $\mathcal{O}(\cdot)$ complexity analyses. Extensive numerical results confirmed our theoretical derivations and demonstrated that the proposed scheme achieves substantial performance gains over existing benchmarks while maintaining robustness against [imperfect CSI / discrete hardware quantization]. Moreover, our findings revealed that [1–2 条最深刻的物理/系统工程洞见]. In future work, we will extend this framework to [具体可落地方向，如 multi-BS cooperative sensing / fast time-varying doubly-selective channels / real-world hardware prototyping].

APPENDIX A
PROOF OF PROPOSITION 1
[给出严密无跳步的数学证明过程，结尾以 $\blacksquare$ 收束。]
```

---

## 九、IEEE TWC 投稿前“30 条逻辑与写作红线自检清单”（提交前逐条核验！）

### A. 科学问题、物理真实性与逻辑闭环（1–8）
- [ ] **1. 绝非“热词叠叠乐”**：组合的新技术（如 RIS/MA/ISAC/UAV/LEO）是否暴露并解决了**耦合后新出现的真实物理或数学瓶颈**？
- [ ] **2. 物理模型零硬伤**：载频、波长 $\lambda$、路径损耗、噪声功率 $\sigma^2 = N_0 B$、近/远场边界、能量守恒、最小天线间距 $D_{\min}$ 是否 100% 符合通信物理常识？
- [ ] **3. 拒绝空中楼阁**：是否至少直面 1–2 个现实物理/硬件/开销瓶颈（如有限分辨率相移/TTD、不完美/统计 CSI、宽带波束分裂、互耦、低复杂度实时性）？
- [ ] **4. 无纯黑盒 AI 嫌疑（流派 C 必查）**：若使用 DRL/Diffusion/DL，是否讲清了“传统优化为何失效”，是否设计了物理约束保障机制，并与传统优化/估计强基线及耗时做了公平对比？
- [ ] **5. 四维逻辑闭环**：`引言痛点` ↔ `系统模型与 (P1) 约束` ↔ `算法核心模块与命题` ↔ `仿真对比曲线与工程洞见` 是否 100% 一一对应、无孤立冗余模块？
- [ ] **6. 无过度吹嘘（No Overclaiming）**：已删除毫无证据支撑的 “first ever”、“optimal” 滥用（非凸交替算法只能严谨称 **`locally optimal / stationary / high-quality suboptimal solution`**，切忌乱称 globally optimal！）。
- [ ] **7. 明确所属 TWC 子流派**：已匹配优化派 / 理论估计派 / 无线 AI 派各自对应的定理、伪代码与仿真范式。
- [ ] **8. 凝练出工程洞见**：仿真分析与结论是否提炼出 2–3 条对 6G 系统设计有直接指导意义的物理/工程规律（而非只会念折线升降）？

### B. 门面、结构与文字规范（9–16）
- [ ] **9. 题目克制精准**：8–13 个英文词，符合 Title Case，无 `Study on / Research on`，无空洞修饰词堆砌，末尾无句号？
- [ ] **10. 摘要压线达标**：单一自然段 **190–245 词（≤250 词硬线！）**，8–10 句，无文献引用 `[1]`，无编号公式，所有缩写首次出现已拼全称？
- [ ] **11. 摘要中段信息饱满**：是否用足 3–5 句清晰交代了系统模型、优化问题 `(P1)`（目标+变量+约束）与核心算法求解机制？
- [ ] **12. 关键词合规**：4–5 个，覆盖系统+任务+物理约束+算法工具，按 **A–Z 字母顺序** 排列，末尾加句号？
- [ ] **13. 遵守 TWC 引言合并铁律**：是否将文献综述自然融入 `I. INTRODUCTION`（目标 1,400–1,800 词，并视情况加 `TABLE I` 对比矩阵），第 II 节直接进入 `II. SYSTEM MODEL (AND PROBLEM FORMULATION)`？
- [ ] **14. 贡献、导读与符号三件套齐全**：显式列出 **3–4 条** 贡献，引言末尾已附 `Organization` 段落与规范的 `Notations` 声明段落？
- [ ] **15. 全文称呼与符号绝对统一**：全篇统一用 `this paper`（或统一 `this article`）；全篇标量斜体、向量粗体小写、矩阵粗体大写，**无符号重名冲突**（如同一字母既表天线数又表迭代次数）！
- [ ] **16. Conclusion 非摘要复制**：150–230 词，使用过去时总结，突出理论/仿真沉淀的工程洞见与具体 Future Work？

### C. 数学推导、仿真、图表配色与文献红线（17–30）
- [ ] **17. 数学体量与严谨度达标**：编号公式约 **35–65 个**，推导无大跨度跳步；`(P1)` 目标与每条约束编号清晰，紧接挑战诊断段？
- [ ] **18. 定理/命题与附录分流**：核心等价变换、闭式最优性、唯一性或收敛界已提炼为 `Proposition / Lemma / Theorem / Remark`，长证明已移入 `Appendix`？
- [ ] **19. Algorithm 伪代码完整**：已配 1–3 个规范 `Algorithm` 伪代码块，输入、初始化、迭代更新引用公式号、收敛判据 $\epsilon$ 与输出齐全？
- [ ] **20. 收敛性与 $\mathcal{O}(\cdot)$ 复杂度必写**：算法节末尾明确给出了单调有界收敛证明与逐子问题累加的解析复杂度 $\mathcal{O}(\cdot)$？
- [ ] **21. 蒙特卡洛次数与可复现参数齐全**：已写明独立信道实现次数（如 500–1,000 次）与完整拓扑/物理参数表（`TABLE I / II`）？
- [ ] **22. 收敛曲线与三明治基线完备**：已画算法收敛曲线（优化派）或解析-仿真重合曲线（理论派）；主性能对比曲线同时包含“理论上界 + 本文方案 + 3–5 个经典/近期强基线”？
- [ ] **23. 现实鲁棒性验证**：已补充至少 1 组非理想因素测试（如不完美 CSI 误差方差、离散相移/TTD 量化比特、或实测 CPU 运行耗时对比表）？
- [ ] **24. Fig. 1 矢量系统模型清晰**：Fig. 1 完整画出了收发拓扑、物理几何与核心矩阵符号，框体填充采用低饱和柔色（如 `#DCE4F4`、`#FCF4CC`、`#E4F4DC`、`#FCE4D4`）？
- [ ] **25. 曲线配色与黑白打印双友好**：曲线采用高对比 TWC 实测色板（如 `#C40404` / `#0474BC` / `#DC541C` / `#ECB424` / `#7C2C8C` / `#74AC34` / `#142C54`），且每条曲线具备**唯一“线型 + Marker”组合**，黑白打印依然 100% 可辨？
- [ ] **26. 图表高清矢量与字号合规**：所有曲线图与系统框图导出矢量 `.pdf`/`.eps`，按 IEEE 单栏 `3.5 in` / 双栏 `7.16 in` 精确绘制，图内文字缩放后 ≥8 pt，图注约 30 词且标明固定参数条件？
- [ ] **27. 表格精简专业**：全篇保留 1–3 张高含金量精华表（文献对比表 / 仿真参数表 / 复杂度对比表），表题居于表上方（罗马数字 `TABLE I`），单位与最优加粗清晰？
- [ ] **28. 每张图均写出“四步分析”**：每张仿真图均涵盖“趋势现象 → 量化增益坐标 → 物理/数学根因 → 工程设计洞见”，绝不流水账念数字？
- [ ] **29. 参考文献体量与时效达标**：总量 **38–52 篇**，**近 3 年占比 ≥50%、近 5 年占比 ≥68%**，且包含 **12–20 篇近年 *IEEE TWC* 本刊直接相关文献**（搭配 JSAC/TSP/TCOM）？
- [ ] **30. IEEE 引用格式零瑕疵**：按正文出现顺序编号，多篇引用严格写 `[1], [2]` 或 `[1]–[5]`（绝无 `[1, 2, 3]`），不用 `[12]` 直接作主语，且所有已正式发表的 arXiv 预印本均已更新为正式 IEEE 卷期/DOI？
