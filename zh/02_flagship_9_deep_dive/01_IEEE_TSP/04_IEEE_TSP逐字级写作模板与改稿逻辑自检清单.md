# IEEE TSP 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：严格按 `[方括号]` 中的中文角色提示逐句填空，即可搭出一篇完全契合 *IEEE Transactions on Signal Processing*（IEEE TSP）顶刊骨架、数学严谨度与表达规范的英文正刊（Regular Paper）全文。
> - **已有草稿定向改稿**：把你的草稿逐段贴在模板旁边，核对每句话是否完成了它应尽的逻辑角色，最后用文末的 **30 条 TSP 投稿前审稿红线自检清单** 逐项扫雷。
> - **三大子流派适配标注**：`[流派 A]` 统计估计/雷达/ISAC/MIMO；`[流派 B]` 凸与非凸优化/分布式与联邦/图信号处理/张量；`[流派 C]` 深度展开/物理引导/可解释统计学习。

---

## 一、Title（题目模板｜严格控制 8–12 词，仅 27.3% 带冒号）

- **模板 1（全流派首选，占 40.5% — `Method for Task/Domain`）**：
  > `[Core Mathematical Method / Framework] for [Specific Signal Processing Task] in/Over [System / Channel / Network Setting]`
  > *范例*：`Flexible WMMSE Beamforming for MU-MIMO Movable Antenna Communications` (8 词)
- **模板 2（理论极限 + 算法双核，占 17.3% — 双段冒号）**：
  > `[Specific Signal Processing Problem / Structural Discovery]: [Theoretical Analysis (CRB / Theory)] and [Algorithm / Estimator Design]`
  > *范例*：`Near-Field 3D Localization via MIMO Radar: Cramér–Rao Bound Analysis and Estimator Design` (13 词)
- **模板 3（突出数学机制或收敛保证，占 15.0% — `Task via/with Mechanism`）**：
  > `[Specific Task / Optimization Problem] via/With [Core Mathematical Mechanism or Convergence Guarantee]`
  > *范例*：`Differentially Private Distributed Optimization Over Time-Varying Unbalanced Networks With Linear Convergence Rates` (12 词)
- **模板 4（流派 C 专属命名，占 10.0% — `Acronym: Subtitle`）**：
  > `[MethodName]: [Principled Statistical/Physics-Informed Mechanism] for [Specific Task]`
  > *范例*：`DANSE: Data-Driven Non-Linear State Estimation of Model-Free Process in Unsupervised Learning Setup` (12 词)

---

## 二、Abstract（摘要逐句填空模板｜严格控制 180–225 词，7–9 句，单一自然段，无引用 `[1]`）

```text
[S1 领域背景与核心信号处理问题定位（约20-25词）]
[Core Signal Processing Task, e.g., Multi-target localization / Beamforming design / Graph signal learning] plays a crucial role in [Target System, e.g., sixth-generation (6G) integrated sensing and communication (ISAC) / massive multiple-input multiple-output (MIMO) / distributed sensor networks].
（或开篇直入型：This paper investigates the problem of [Exact Estimation/Optimization Problem] in [System] under [Key Physical/Statistical Setting].）

[S2 现有范式与数学/物理核心痛点（约25-30词）]
However, existing methods typically rely on [Idealized Assumption, e.g., deterministic signaling / far-field planar wavefronts / doubly-stochastic topologies / high-dimensional matrix inversions], which inevitably lead to [Mathematical Failure, e.g., severe model mismatch / prohibitive computational complexity / unbounded calibration error] when [Realistic Condition].

[S3 正式提出本文数学框架/问题建模（约20-25词；全库第一高频句首 "In this paper, we..."）]
In this paper, we address these challenges by formulating [Exact General Problem, e.g., a joint antenna position and beamforming optimization / a distributionally robust graph learning] framework that explicitly captures [Key Physical/Statistical Structure].

[S4 核心理论突破：结构定理 / CRB / 唯一性 / 标度律（约25-30词★TSP灵魂句！）]
First, we theoretically prove that [any stationary point exhibits a low-dimensional subspace (LDS) structure / the estimation error is lower-bounded by a closed-form Cramér–Rao bound (CRB) / the separation is unique up to ...], and analyze its asymptotic scaling behavior with respect to [System Dimension N / SNR / Distance r].

[S5 核心算法设计 1——利用该理论结构落地求解（约25-30词）]
Leveraging this [structural property / analytical characterization], we propose a computationally efficient [Algorithm 1 Name] based on [MM / ADMM / PDD / alternating optimization / algorithm unrolling] to obtain [closed-form / stationary / globally optimal] solutions.

[S6 算法扩展 / 分布式实现与严格收敛或复杂度保证（约25-30词）]
Furthermore, we [extend the method to general NLoS/multi-target settings / decentralize the algorithm over time-varying networks], establishing provable [convergence to stationary points / O(1/√T) or linear convergence rate / linear complexity O(MK²)] without requiring [Restrictive Old Assumption, e.g., convexity / large batch sizes].

[S7 理论权衡洞察或广泛适用性升华（约18-24词，可与 S6 合并为 7 句版）]
Notably, our analytical findings reveal fundamental tradeoffs between [Metric A, e.g., sensing CRB / communication overhead] and [Metric B, e.g., achievable rate / estimation accuracy], and are broadly applicable to [Extended Scenarios].

[S8 数值仿真 / 实测双重验证收尾（约20-28词）]
Extensive numerical simulations [and real-world/hardware experiments] validate our theoretical analyses and demonstrate that the proposed [algorithm/estimator] closely approaches the [CRB / global optimum] while significantly outperforming existing benchmarks in both accuracy and efficiency.
```

---

## 三、Index Terms（关键词模板｜4–5 个，遵循 IEEE 官方 A–Z 字母顺序）

```text
Index Terms—[A-Z第1词: e.g., Beamforming design], [第2词: e.g., Cramér–Rao bound (CRB)], [第3词: e.g., integrated sensing and communication (ISAC)], [第4词: e.g., nonconvex optimization], [第5词: e.g., subspace structure].
```
> **核对规则**：首词首字母大写，其余除专有名词/全大写缩写外均小写；逗号分隔，末尾加句号 `.`；严格按字母顺序排列。

---

## 四、Section I. INTRODUCTION（长引言逐块填空模板｜91% 合并相关工作，目标 1,250–1,750 词）

> **排版提示**：由于 IEEE TSP 中 91.0% 不单设 `II. Related Work`，强烈建议在 `I. INTRODUCTION` 内将引言自然分为 5–6 个逻辑块（若超 1,500 词，可用小标题 `A. Related Work / Literature Review` 与 `B. Main Contributions and Organization` 清晰分层）。

### 块 1：宏观背景 + 核心信号处理问题锚定（150–220 词）
```text
[Broad Technological Trend, e.g., Integrated sensing and communications (ISAC) / Distributed signal processing over large-scale networks] has emerged as a cornerstone of [Application Domain, e.g., 6G wireless networks / autonomous sensing / modern data science] [1]–[3]. A fundamental problem in this context is [Exact Signal Processing Task], which seeks to [concise mathematical goal: estimate parameters / design precoders / recover structured signals] from [noisy/incomplete/distributed observations] [4]–[6].
```

### 块 2：系统化文献脉络梳理与“精准归类批判”（500–750 词，可加子标题 `A. Related Works`）
```text
A. Related Works

Existing studies on [Core Task] can be broadly classified into [two/three] main categories according to their [modeling assumptions / algorithmic paradigms].

1) [流派 1 名称，如 Model-Based Deterministic / Centralized Methods]: Early and classical works [7]–[12] formulated [Task] under the assumption of [Idealized Assumption 1, e.g., far-field planar waves / deterministic transmit covariance / doubly-stochastic mixing matrices]. Specifically, [Representative Work A] [8] proposed [Method A] using [Tool], while [Work B] [10] extended it to [Setting]. However, these approaches suffer from [Specific Mathematical Drawback 1, e.g., cubic complexity O(M³) in the number of antennas / severe performance degradation under random data symbols] [11], [12].

2) [流派 2 名称，如 Low-Complexity Heuristics / Data-Driven Learning Methods]: To mitigate computational burdens or model uncertainty, recent efforts [13]–[18] have explored [Suboptimal Heuristics / Deep Learning / Distributed Schemes]. For instance, [Work C] [14] leveraged [Mechanism], and [Work D] [16] applied [Neural Architecture]. Nevertheless, these methods either lack [theoretical convergence / optimality / identifiability guarantees] or fail to account for [Critical Physical/Statistical Coupling, e.g., spherical amplitude-phase variation / non-uniform gradient quantization] [17], [18].

[可选：在此处引用 Table I——全领域方法理论假设与收敛速率横向对比表！]
Table I summarizes the key theoretical differences between our work and representative existing algorithms in terms of [assumptions, complexity, and convergence guarantees].
```

### 块 3：本文研究动机与核心数学直觉（180–250 词）
```text
Despite these notable advances, a unified theoretical understanding and a provably efficient algorithm for [Exact Problem Under Realistic Setting] remain largely open. Motivated by this gap, we take a fundamentally different perspective: rather than directly tackling the [high-dimensional / intractable] original formulation via generic solvers or black-box approximations, we first uncover [Core Mathematical Structure / Fundamental Performance Limit, e.g., an inherent low-dimensional subspace structure / the exact fourth-moment governing law / a closed-form spherical-wave CRB]. This theoretical insight directly unlocks [low-complexity / provably convergent / globally optimal] algorithm design.
```

### 块 4：显式贡献列表 Contributions（严格 3–4 条，220–350 词，可加子标题 `B. Main Contributions`）
```text
B. Main Contributions

The main contributions of this paper are summarized as follows:
• [贡献 1 — 精确模型与基本理论极限/结构定理]: We formulate [Exact Problem] under [Realistic Physical/Statistical Model] and theoretically establish [Theorem 1–2: e.g., exact FIM/CRB and its asymptotic scaling law / a universal low-dimensional subspace structure for all positive stationary points / uniqueness of signal separation up to ...].
• [贡献 2 — 结构利用型高效算法设计]: Exploiting this theoretical characterization, we develop [Algorithm 1 Name], which reformulates the coupled nonconvex problem into [tractable subproblems with closed-form updates], reducing per-iteration complexity from O([Old]) to O([New]).
• [贡献 3 — 严格收敛/误差/最优性证明与一般化扩展]: We rigorously prove that [Algorithm 1] achieves [stationary convergence / O(1/√T) or linear convergence rate / bounded variance / minimum MSE] without requiring [restrictive old assumption in [X], [Y]]. Moreover, we extend the framework to [distributed / multi-target / NLoS / general settings].
• [贡献 4 — 蒙特卡洛与实测双重验证]: Extensive numerical simulations [and experiments on real-world/hardware datasets] corroborate our theoretical bounds and demonstrate substantial gains over state-of-the-art benchmarks in both estimation/optimization accuracy and runtime/communication efficiency.
```

### 块 5：全文结构导读（60–90 词，26.8% 使用，多章节强推！）
```text
The remainder of this paper is organized as follows. Section II introduces the system/signal model and formulates the mathematical problem. Section III derives the fundamental theoretical bounds [or structural properties]. Section IV develops the proposed low-complexity algorithm along with its convergence and complexity analyses. Section V presents numerical simulations [and real-data experiments], and Section VI concludes the paper.
```

### 块 6：符号约定段 `Notation`（80–130 词，★ IEEE TSP 强烈必配！）
```text
Notation: Throughout this paper, scalars, vectors, matrices, and sets are denoted by italic ($x$), boldface lowercase ($\mathbf{x}$), boldface uppercase ($\mathbf{X}$), and calligraphic ($\mathcal{X}$) letters, respectively. The superscripts $(\cdot)^{\mathsf{T}}$, $(\cdot)^{*}$, $(\cdot)^{\mathsf{H}}$, $(\cdot)^{-1}$, and $(\cdot)^{\dagger}$ represent the transpose, complex conjugate, Hermitian transpose, inverse, and pseudoinverse, respectively. $\mathbb{R}^{M \times N}$ and $\mathbb{C}^{M \times N}$ denote the sets of $M \times N$ real and complex matrices, while $\mathbf{I}_N$ and $\mathbf{0}$ denote the $N \times N$ identity matrix and all-zero matrix/vector. $\|\cdot\|_2$, $\|\cdot\|_F$, $\mathrm{Tr}(\cdot)$, $\mathrm{rank}(\cdot)$, and $\mathrm{diag}(\cdot)$ represent the Euclidean norm, Frobenius norm, trace, rank, and diagonalization operator, respectively. $\mathbb{E}[\cdot]$ denotes expectation, $\Re\{\cdot\}$ and $\Im\{\cdot\}$ denote real and imaginary parts, and $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ stands for the circularly symmetric complex Gaussian distribution with mean $\boldsymbol{\mu}$ and covariance $\boldsymbol{\Sigma}$.
```

---

## 五、Section II. SYSTEM / SIGNAL MODEL AND PROBLEM FORMULATION（51% TSP 第 II 节标配！）

```text
II. SYSTEM MODEL AND PROBLEM FORMULATION

A. Physical Observation / Signal Model
Consider a [System Description, e.g., monostatic near-field MIMO radar / multi-cell MU-MIMO / decentralized network of N agents] as depicted in Fig. 1. [清晰描述物理几何与维度变量]. The received observation vector/matrix at [time slot / node] is modeled as
    $\mathbf{y} = \mathbf{H}(\boldsymbol{\theta})\mathbf{x} + \mathbf{n},$    (1)
where $\mathbf{H}(\boldsymbol{\theta}) \in \mathbb{C}^{M \times N}$ denotes the [channel/steering/sensing matrix] parameterized by the unknown vector $\boldsymbol{\theta}$, $\mathbf{x}$ is the [transmitted signal / source vector], and $\mathbf{n} \sim \mathcal{CN}(\mathbf{0}, \sigma^2 \mathbf{I}_M)$ represents additive white Gaussian noise (AWGN).

[把全篇证明依赖的数学前提亮在明处！]
Before proceeding, we state the following standard assumptions used in our theoretical analysis:
• Assumption 1 (Smoothness / Boundedness / Regularity): [例：The local objective function $f_i(\cdot)$ is $L$-smooth, i.e., $\|\nabla f_i(\mathbf{x}) - \nabla f_i(\mathbf{y})\|_2 \le L\|\mathbf{x}-\mathbf{y}\|_2$, $\forall \mathbf{x}, \mathbf{y}$.]
• Assumption 2 (Network Connectivity / Identifiability / Noise Statistics): [例：The communication graph $\mathcal{G}$ is strongly connected and the mixing matrix $\mathbf{W}$ is column-stochastic.]

B. Problem Formulation
Our goal is to [estimate $\boldsymbol{\theta}$ / jointly optimize variables $(\mathbf{W}, \mathbf{t})$] to [minimize MSE/CRB / maximize weighted sum rate] subject to [hardware/power/communication constraints]. Formally, the optimization problem is formulated as
    $(\text{P1}) \quad \min_{\mathbf{W}, \mathbf{t}} \; f(\mathbf{W}, \mathbf{t}) \quad \text{s.t.} \; g_k(\mathbf{W}, \mathbf{t}) \le 0, \; \forall k \in \mathcal{K}, \quad \mathbf{t} \in \mathcal{C},$    (2)
where [定义 $f, g_k, \mathcal{C}$ 的物理含义].

[必须主动剖析 (P1) 的数学难点，证明“这绝不是调个 CVX 就能解的简单题”！]
Problem (P1) is highly challenging to solve directly for three main reasons: (i) the objective function $f(\mathbf{W}, \mathbf{t})$ is strongly nonconvex with respect to [variable $\mathbf{t}$]; (ii) the variables $\mathbf{W}$ and $\mathbf{t}$ are intricately coupled inside [term]; and (iii) the dimension of $\mathbf{W}$ scales with the large array size $M$, rendering conventional solvers computationally prohibitive.
```

---

## 六、Section III & IV. THEORETICAL ANALYSIS, PROPOSED ALGORITHM & COMPLEXITY（TSP 皇冠骨架！）

### 1. 基本极限 / 解结构定理 + `Remark` 翻译骨架
```text
III. FUNDAMENTAL PERFORMANCE LIMITS [OR: STRUCTURAL PROPERTIES OF (P1)]

To gain theoretical insights into (P1) and establish a rigorous performance benchmark, we first derive [the Cramér–Rao bound / the optimal solution structure].

Lemma 1 (Intermediate Technical Result): Under Assumption 1, [辅助矩阵恒等式 / 等价松弛关系 / FIM 分块表达式]:
    [Eq. (12)]
Proof: [若仅 4-6 行可直接放正文；若繁琐则写] See Appendix A. □

Theorem 1 (Main Theoretical Result — CRB / Optimal Structure / Uniqueness): Under Assumptions 1–2, [任意正驻点满足的低维子空间形式 / 一般多目标 CRB 闭式表达 / 唯一性定理]:
    [Eq. (15)]
Proof: See Appendix B. □

Corollary 1 (Asymptotic Scaling Law / Special-Case Closed Form): In the [single-target / high-SNR / large-array $M \to \infty$] regime, the bound in (15) simplifies to
    [Eq. (18)]
which scales as $\mathcal{O}(1 / [M^3 \cdot \text{SNR}])$ [or: yields a maximum performance gain upper-bounded by X.XX dB over conventional fixed systems].

Remark 1 (Physical and Engineering Insights): Theorem 1 and Corollary 1 reveal two important insights. First, [用大白话翻译公式背后的物理机制]. Second, when [特例参数退化为 0], Eq. (15) smoothly reduces to the classical result in [12], serving as a consistency check.
```

### 2. 算法设计与 `Algorithm 1` 伪代码骨架（73.2% TSP 必配！）
```text
IV. PROPOSED LOW-COMPLEXITY ALGORITHM AND CONVERGENCE ANALYSIS

A. [Alternating / Majorization-Minimization / ADMM / Unrolled] Framework
Exploiting the [structure in Theorem 1], we decouple (P1) into two tractable subproblems and solve them iteratively.
1) Updating $\mathbf{W}$ with fixed $\mathbf{t}$: [给出等价转化 Proposition 1 与闭式更新公式 (24)].
2) Updating $\mathbf{t}$ with fixed $\mathbf{W}$: [构造凸代理上界函数 (27) 并给出梯度投影/闭式步 (30)].

The overall procedure is summarized in Algorithm 1.

------------------------------------------------------------------------
Algorithm 1: Proposed [Acronym] Algorithm for Solving Problem (P1)
------------------------------------------------------------------------
Input:  Channel/observation data $\mathbf{y}$, system parameters $(M, K, \sigma^2)$,
        step sizes $\{\eta^{(t)}\}$, tolerance $\varepsilon > 0$, max iterations $T_{\max}$.
Output: Optimized solution $(\mathbf{W}^{\star}, \mathbf{t}^{\star})$ [or estimate $\hat{\boldsymbol{\theta}}$].
1: Initialize $\mathbf{W}^{(0)}$ and $\mathbf{t}^{(0)}$ via [smart initialization, e.g., geometric/ZF init]; set $t \leftarrow 0$.
2: repeat
3:    Update auxiliary variable $\mathbf{U}^{(t+1)}$ in closed form via (21);
4:    Update $\mathbf{W}^{(t+1)}$ in the reduced subspace via (24);
5:    Construct surrogate function via (27) and update $\mathbf{t}^{(t+1)}$ via (30);
6:    $t \leftarrow t + 1$;
7: until $|f^{(t)} - f^{(t-1)}| / |f^{(t-1)}| \le \varepsilon$ or $t = T_{\max}$.
8: Return $(\mathbf{W}^{(t)}, \mathbf{t}^{(t)})$.
------------------------------------------------------------------------

B. Convergence and Complexity Analysis
Theorem 2 (Convergence Guarantee / Rate): Suppose Assumptions 1–2 hold and the step size satisfies [条件]. Then, the objective sequence $\{f(\mathbf{W}^{(t)}, \mathbf{t}^{(t)})\}$ generated by Algorithm 1 is monotonically non-increasing and every limit point is a stationary point of (P1) [or: converges to an $\epsilon$-stationary point at a rate of $\mathcal{O}(1/\sqrt{T})$ / linearly as $\mathcal{O}(\rho^t)$].
Proof: See Appendix C. □

[复杂度分析段（72.7% TSP 必配！）]
Complexity Analysis: In each iteration of Algorithm 1, Step 3 requires $\mathcal{O}(MK^2)$ floating-point operations (flops), Step 4 incurs $\mathcal{O}(K^3)$ flops owing to the low-dimensional subspace reduction, and Step 5 costs $\mathcal{O}(MN)$. Hence, the total per-iteration computational complexity is $\mathcal{O}(MK^2 + MN)$, which scales linearly with the array size $M$, in sharp contrast to the cubic complexity $\mathcal{O}(M^3)$ of conventional full-dimensional methods [10], [14] (see Table II).
```

---

## 七、Section V. NUMERICAL / SIMULATION RESULTS（仿真、精简表骨架、图注与四步讨论模板）

### 1. 标准子节与仿真设定段
```text
V. NUMERICAL RESULTS

A. Simulation Setup and Benchmarks
In this section, we evaluate the performance of the proposed [MethodName] through Monte Carlo simulations averaged over [N_mc = 500 / 1000] independent trials [and validate it on real-world/hardware data]. Unless otherwise specified, the default system parameters are summarized in Table I [或直接行文写清关键参数: carrier frequency $f_c = 28$ GHz, $M = 64$, $K = 8$, $\varepsilon = 10^{-4}$]. We compare our method against the following benchmarks: (1) Theoretical CRB (Theorem 1) [或 Global Optimal BT-BFS]; (2) [Benchmark 1] [10]; (3) [Benchmark 2] [14]; and (4) [Benchmark 3] [18].
```

### 2. 两张最典型的 IEEE TSP 高价值精简表骨架

#### （1）理论特性与复杂度横向对比表（Table I — 放 Sec. I 或 Sec. IV，极其镇场！）
> **TABLE I**  
> COMPARISON OF THEORETICAL ASSUMPTIONS, PER-ITERATION COMPLEXITY, AND CONVERGENCE GUARANTEES WITH EXISTING ALGORITHMS.

| Algorithm | Network / Channel Setting | Nonconvexity Allowed | Per-Iteration Complexity | Convergence Rate |
| :--- | :--- | :---: | :---: | :---: |
| Baseline A [10] | Centralized / Ideal FPA | No | $\mathcal{O}(M^3)$ | Sublinear $\mathcal{O}(1/T)$ |
| Baseline B [14] | Doubly-Stochastic | Yes (Large Batch) | $\mathcal{O}(M^2 K)$ | $\mathcal{O}(1/\sqrt{T})$ |
| Baseline C [18] | Left-Stochastic | Yes | $\mathcal{O}(M^2 K + K^3)$ | Asymptotic |
| **Proposed (Alg. 1)** | **Time-Varying / General** | **Yes (No Large Batch)** | **$\mathcal{O}(MK^2 + MN)$** | **Linear / $\mathcal{O}(1/\sqrt{T})$** |

#### （2）仿真默认参数汇总表（Table II — 让仿真节一目了然）
> **TABLE II**  
> DEFAULT SIMULATION PARAMETERS.

| Parameter | Symbol | Default Value | Parameter | Symbol | Default Value |
| :--- | :---: | :---: | :--- | :---: | :---: |
| Number of BS antennas | $M$ | $64$ | Carrier frequency | $f_c$ | $28\text{ GHz}$ |
| Number of users / targets | $K$ | $8$ | Noise variance | $\sigma^2$ | $-90\text{ dBm}$ |
| Number of snapshots | $L$ | $100$ | Convergence tolerance | $\varepsilon$ | $10^{-4}$ |
| Monte Carlo trials | $N_{\text{mc}}$ | $500$ | Max iterations | $T_{\max}$ | $200$ |

### 3. TSP 黄金自包含图注（Figure Caption）模板（目标 30–40 词）
- **系统几何模型图 Fig. 1**：
  > `Fig. 1. Illustration of the considered [near-field MIMO radar / MA-enabled ISAC / distributed sensor network] system with $M$ antennas and $K$ targets/users, highlighting the [spherical wavefront geometry / movable aperture region / communication topology].`
- **对数坐标 RMSE vs. SNR（带 CRB 基准）Fig. 3**：
  > `Fig. 3. Position estimation RMSE versus SNR for different algorithms over $N_{\text{mc}} = 500$ Monte Carlo trials ($M = 64$, $K = 4$, $L = 100$). The theoretical CRB derived in Theorem 1 is plotted as a dashed reference line.`
- **收敛曲线与耗时权衡 Fig. 2 / Fig. 6**：
  > `Fig. 2. Convergence behavior of Algorithm 1 under different array sizes $M \in \{32, 64, 128\}$ at $\text{SNR} = 10\text{ dB}$: (a) objective value versus iteration index, and (b) normalized optimality residual on a logarithmic scale.`

### 4. TSP 仿真结果“四步理论印证讨论段”填空模板（每张图通用！）
```text
[Step 1 宏观趋势直指] Fig. 3 plots the estimation RMSE versus SNR for the proposed estimator and all benchmarks, alongside the theoretical CRB derived in Theorem 1.
[Step 2 严格核对理论界★TSP核心！] As observed, in the moderate-to-high SNR regime ($\text{SNR} \ge 5\text{ dB}$), the RMSE curve of Algorithm 1 tightly coincides with the theoretical CRB, achieving a reduction of approximately [X.X dB] over [Benchmark A] [10] and verifying the asymptotic efficiency established in Theorem 1.
[Step 3 物理/数学根因剖析] In contrast, [Benchmark B] [14] exhibits a noticeable error floor at high SNR because it relies on the [far-field planar-wave / deterministic covariance] approximation, introducing an irreducible model-mismatch bias that cannot be eliminated by increasing transmit power.
[Step 4 边界现象与权衡说明] At very low SNR ($\text{SNR} < -5\text{ dB}$), all practical estimators slightly depart from the CRB due to the well-known threshold effect, while our method still maintains the lowest error floor and requires [85% less CPU runtime] as reported in Table III.
```

---

## 八、Section VI. CONCLUSION & APPENDIX（总结与附录模板）

### 1. Conclusion（目标 150–210 词，6–8 句，过去时为主，严禁照抄摘要！）
```text
VI. CONCLUSION

In this paper, we investigated [Exact Signal Processing Problem] in [System Setting] by explicitly accounting for [Key Physical/Statistical Realism]. We first established a rigorous theoretical foundation by deriving [Theorem 1: e.g., the closed-form CRB and asymptotic scaling laws / the universal LDS structure of stationary points / uniqueness conditions]. Building upon these analytical properties, we developed [Algorithm 1 Name] and its [distributed / general] extension, proving [monotonic convergence to stationary points / exact convergence rate] with significantly reduced complexity $\mathcal{O}(\cdot)$. Extensive Monte Carlo simulations [and real-data validations] corroborated our theoretical findings, demonstrating that the proposed framework closely approaches the fundamental performance limits while outperforming existing benchmarks in both accuracy and computational efficiency. Future work will extend this theoretical framework to [Concrete Theoretical Extension, e.g., wideband beam-squint regimes / asynchronous time-varying topologies / nonlinear observation models].
```

### 2. Appendix 完整证明骨架（保持正文清爽的终极利器！）
```text
APPENDIX A
PROOF OF THEOREM 1

To prove Theorem 1, we first examine the Karush–Kuhn–Tucker (KKT) optimality conditions [or: block structure of the Fisher information matrix (FIM)] of problem (P1). Let $\boldsymbol{\lambda} \ge \mathbf{0}$ denote the Lagrange multipliers associated with constraints (2b). Setting the Wirtinger gradient with respect to $\mathbf{W}^{*}$ to zero yields
    [Eq. (A.1)]
Applying Lemma 1 and [Matrix Inversion Lemma / Cauchy–Schwarz / Jensen's inequality] to (A.1), we obtain
    [Eq. (A.2)]
Finally, combining (A.2) with Assumption 1 establishes (15), which completes the proof. □
```

---

## 九、IEEE TSP 投稿前“30 条逻辑与写作红线自检清单”（改稿必刷！）

每次定稿或修改一篇拟投 *IEEE Transactions on Signal Processing* 的论文前，像审稿人一样逐条打勾核验：

### A. 科学问题与数学立意闭环（1–8）
- [ ] **1. 告别“黑盒/微调”伪问题**：本文是否提出了真正的信号处理数学结构洞见、基本性能极限（CRB/标度律/唯一性）或放松苛刻条件的收敛理论，而非纯黑盒堆网络？
- [ ] **2. 观测模型物理自洽**：Section II 的信号/系统观测方程 $\mathbf{y} = \mathbf{H}(\boldsymbol{\theta})\mathbf{x} + \mathbf{n}$ 是否无歧义？维度、物理单位、统计分布、硬件约束是否全部严丝合缝？
- [ ] **3. 四维闭环零断层**：引言痛点 → 核心定理/引理 → 算法步骤 → 仿真曲线是否严格一一对应，无“孤儿定理”也无“没被验证的吹嘘”？
- [ ] **4. 明确亮出 `Assumptions`**：所有定理依赖的数学前提（光滑性、有界性、连通性、阵元间距等）是否全部诚实写出且合理？
- [ ] **5. 标题承诺与定理匹配**：若标题写了 `Optimal`、`Low-Complexity`、`Linear Convergence`、`Variance-Bounded`，正文是否有对应的严格证明（而非只给局部启发式）？
- [ ] **6. 问题难点剖析到位**：在给出问题 `(P1)` 后，是否明确指出了它的 2–3 个数学障碍（非凸、变量紧耦合、高维求逆），解释为何不能直接套现成求解器？
- [ ] **7. 退化一致性检验（Sanity Check）**：核心定理或闭式公式在退化特例下（如单目标、固定天线、无噪、对称图），能否自然退化回经典已知结论？
- [ ] **8. 诚实界定边界**：是否清晰标明了定理成立的精确条件（如“至多差一常数均值”、“中高 SNR 区域”、“LoS 全局最优 vs NLoS 驻点”）？

### B. 门面、长引言与符号规范（9–16）
- [ ] **9. 题目精炼克制**：**8–12 词**（不超 15 词），符合 Title Case，未强行造生硬缩写加冒号，无空洞自夸形容词，末尾无句号？
- [ ] **10. 摘要硬核凝练**：单一自然段 **180–225 词（7–9 句）**，无引用 `[1]`，无未定义缩写，中段（S3–S7）清晰亮出了核心理论结论、算法机制与收敛/复杂度保证？
- [ ] **11. 关键词合规精准**：4–5 个，覆盖大类+任务+数学工具+物理约束，并已按 IEEE 官方建议的 **A–Z 字母顺序** 排列、末尾加句号？
- [ ] **12. 契合 TSP 章节基因**：已将文献综述自然融入 **`I. INTRODUCTION`**（不盲目照搬视觉期刊单开冗余 `II. Related Work`），第 II 节直接切入 `System Model / Preliminaries / Problem Formulation`？
- [ ] **13. 长引言体量与分层得当**：Introduction 约 **1,250–1,750 词**；文献梳理按数学范式分类批判（而非“A 做了啥、B 做了啥”记账本）？
- [ ] **14. 贡献条数与硬核度**：显式列出 **3–4 条** 贡献，每条均点明具体数学结果（如 $\mathcal{O}(\cdot)$ 速率、闭式 CRB、破除前人 `[X]` 的哪条假设）？
- [ ] **15. 必配标准 `Notation` 段**：Section I 末尾是否附有完整 `Notation:` 段，且全文粗体矩阵/向量、转置 $(\cdot)^{\mathsf{T}}$、共轭转置 $(\cdot)^{\mathsf{H}}$、范数符号 100% 统一？
- [ ] **16. Conclusion 非摘要复读**：使用过去时精炼总结理论成果、算法保证与仿真印证（150–210 词），给出具体克制的理论延伸方向？

### C. 公式定理、算法、仿真图表、配色与文献（17–30）
- [ ] **17. 理论厚度达标**：编号公式逻辑完整（TSP 中位约 **55 个**），包含正式 `Theorem / Lemma / Proposition / Corollary`（85.9% 标配，中位约 **6 条**）？
- [ ] **18. 证明完备且排版清爽**：每条定理均有严格证明（绝无“obviously”跳过核心步），超过 15 行的繁琐矩阵/放缩证明已优雅移入文末 **`Appendix A / B`**？
- [ ] **19. `Remark` 翻译物理直觉**：每条核心定理后是否紧跟简短深刻的 `Remark`，把抽象数学式翻译成物理/工程洞见？
- [ ] **20. Algorithm 伪代码规范**：已用规范伪代码块列出 `Input / Output / Initialize / repeat-until`，每步清晰指向正文公式编号？
- [ ] **21. 复杂度分析双闭环**：不仅推导了理论大 $\mathcal{O}(\cdot)$ 算力或通信开销，还在仿真中给出了对应的 CPU 耗时或比特开销验证？
- [ ] **22. 理论极限基准上曲线**：估计类实验是否画出了 **CRB / CRLB 虚线基准**（65.5% 标配）？优化类是否画出了收敛曲线或小规模全局最优基准？
- [ ] **23. 蒙特卡洛次数与参数透明**：已写明蒙特卡洛独立试验次数（如 500–1000 次）、噪声定义、步长与初始化策略，确保同行可复现？
- [ ] **24. 对数坐标与标度律检验**：MSE/RMSE/NMSE/残差收敛图是否使用对数坐标（`semilogy`）？是否通过扫描关键维度（$M, L, r, K$）直接检验了理论标度律？
- [ ] **25. 仿真配色符合 TSP 矢量标准**：曲线图采用高对比色序（如 `#0474BC`, `#DC541C`, `#ECB424`, `#7C2C8C`, `#74AC34`, `#142C54` 虚线 CRB），**且同时搭配不同线型 + 不同 Marker，保证黑白打印仍 100% 可区分**？
- [ ] **26. 系统框图柔雅配色与高清矢量**：系统图使用低饱和柔色填充（`#DCECF4`, `#FCE4D4`, `#FCF4CC`, `#ACD48C`）配小面积点缀色（`#A4CC3C`），全部曲线与框图导出矢量 `.pdf/.eps`，缩至单栏 `3.5 in` 后图内字号 ≥ 7.5–8 pt？
- [ ] **27. 精简高价值表格规范**：不堆砌冗余数字表（1–3 张精炼表如理论特性对比表/参数表/复杂度表），表题在表上方（`TABLE I`），三线表无竖线，最优加粗 + 次优下划线？
- [ ] **28. 图解讨论拒绝复读坐标**：每张图均按“宏观趋势 → 核对 Theorem/CRB 吻合度 → 物理/数学失配归因 → 边界/门限说明”四步写出？
- [ ] **29. 参考文献经典与前沿平衡**：总量 **42–60 篇**（中位 49 篇），**近 3 年占 ~28%–40%、近 5 年占 ~45%–60%**，同时精准涵盖经典数学基石与 **12–20 篇 *IEEE TSP* 本刊文献**？
- [ ] **30. IEEE 引用格式零瑕疵**：按正文出现顺序编号，多篇并列用 `[1]–[5]` 或 `[1], [3], [5]`（绝无 `[1, 3, 5]`），无用 `[12]` 直接作主语，且所有已正式发表的 arXiv 文献均已更新为正式刊源？
