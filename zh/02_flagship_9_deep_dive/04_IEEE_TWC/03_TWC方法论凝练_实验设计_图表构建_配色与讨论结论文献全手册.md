# IEEE TWC 方法论凝练、实验设计、图表构建、配色与讨论/结论/文献全手册

> **数据依据**：本手册全部统计数字均来自 **220 篇已核验 IEEE TWC 全文**（``corpus_stats/corpus_summary.json``），所有推荐 HEX 色值均直接提取自本库 **62 篇真实 TWC 矢量绘图 PDF**，彻底杜绝拍脑袋经验主义。

---

## 第一部分：方法论（System Model → Problem Formulation → Proposed Solution）的硬核规范

如果说 IEEE TGRS 的灵魂是“视觉直观与多数据集消融”，那么 **IEEE TWC 的灵魂就是“严密到无懈可击的物理系统建模 + 数学推导与复杂度证明”**。

### 1. 220 篇 TWC 方法论硬核指标实证画像

| 方法论要素 | 220 篇实证数据 | 给纯外行的硬性达标线 |
| :--- | :---: | :--- |
| **编号公式数量** | **中位数 49.5 个**（均值 51.2，**黄金区间 35–66 个**，P10–P90：25.9–82.0 个） | TWC 极度看重推导过程自洽无跳步；**低于 25 个公式大概率会被质疑数学深度不足**，建议控制在 **35–65 个**清晰编号的公式。 |
| **Theorem / Proposition / Lemma** | **65.0%（143/220 篇）包含**；含时**中位数 3.0 个**（均值 4.1，Q1–Q3：2–5 个，P90：9 个） | 把关键等价变换、最优闭式解、可行性/唯一性条件、收敛保证或渐近界单独提炼成 **`Proposition 1` / `Lemma 1` / `Theorem 1` / `Remark 1`**，文章高级感瞬间翻倍！ |
| **正式数学证明（Proof）** | **57.3%** 包含明确 `Proof:` 块 | 简短证明（≤10 行）紧跟命题下方；长证明统一放文末 **`Appendix A / B`**，正文写 `Proof: Please refer to Appendix A.`，保证主线阅读丝滑不卡顿！ |
| **Algorithm 伪代码块** | **71.8%** 包含标准伪代码（1–3 个） | 凡是迭代优化、交替求解、张量/压缩感知估计、在线 Lyapunov/DRL 算法，**必须配标准 `Algorithm 1` 框**，明确写清 Input、Initialize、while/for 停止判据 $\epsilon$ 与 Output！ |
| **复杂度分析（$\mathcal{O}(\cdot)$）** | **83.6%** 必含复杂度分析！ | **几乎是 TWC 审稿的“强制安检项”！** 不分析复杂度几乎必被审稿人要求大修补齐。 |

---

### 2. 手把手教纯外行写透 TWC 方法论“三段式黄金脊梁”

92.2% 的 TWC 论文在 `I. Introduction` 后不设 Related Work，而是直接按以下三步推进核心方法：

#### 第一步：`II. SYSTEM MODEL AND PROBLEM FORMULATION`（占比 64.8% 的标准第 II 节！）
把这一节拆成 3–4 个干净的小节，步步递进，**严禁一上来直接丢 `(P1)` 而不交代物理模型**：
1. **`A. System Architecture / Network Topology`（系统拓扑）**：
   - **必配 `Fig. 1`（系统模型示意图，占全库首图 56.4%！）**。
   - 写清节点与天线规模：例如 1 个配备 $M$ 根天线的基站（BS）、$L$ 层每层 $N$ 个单元的 SIM / RIS、$K$ 个单天线用户（UEs）、$Q$ 个感知目标等，并定义集合 $\mathcal{K} = \{1,\dots,K\}$。
2. **`B. Channel Model`（物理信道模型）**：
   - 写清大尺度路径损耗（如 $\beta_k = \beta_0 d_k^{-\alpha}$）与小尺度物理信道模型（例如：莱斯衰落 Rician fading、多径场响应模型 $\mathbf{h}_k(\mathbf{t}) = \mathbf{F}_k^H(\mathbf{t})\boldsymbol{\Sigma}_k\mathbf{g}_k$、近场球面波阵列响应、宽带第 $m$ 子载波频率选择性信道 $\mathbf{H}[m]$、雷达目标回波双向信道 $\mathbf{G}_t = \alpha_t \mathbf{a}(\theta_t)\mathbf{a}^H(\theta_t)$）。
   - 若考虑非理想因素（66.8% TWC 亮点！），在此写出 CSI 误差模型（如统计高斯误差或有界球形误差）或硬件量化模型（如 $b$-bit 离散相移集合 $\mathcal{F}$）。
3. **`C. Signal Model and Performance Metrics`（接收信号与性能指标）**：
   - 写出基站发射信号 $\mathbf{x} = \sum_{k=1}^K \mathbf{w}_k s_k$（必要时加专用感知波形 $\mathbf{s}_0$）及发射功率约束 $\mathbb{E}[\|\mathbf{x}\|_2^2] \le P_{\max}$；
   - 写出第 $k$ 个用户接收信号 $y_k$ 与雷达回波信号 $\mathbf{y}_r$；
   - 推导出核心指标公式：通信 **SINR** $\gamma_k$ 与可达速率 $R_k = \log_2(1 + \gamma_k)$、能量效率 $\mathrm{EE} = \frac{\sum_k R_k}{P_{\text{total}}}$、感知 **SNR / 互信息（MI） / 克拉美罗界（CRB）**、或窃听速率与保密速率 $R_k^{\text{sec}} = [R_k - R_e]^+$。
4. **`D. Problem Formulation`（正式立出核心问题 `(P1)`！）**：
   - 使用标准 IEEE `aligned` 格式完整写出 `(P1)`，每条物理约束单独编号 `(12a), (12b), (12c)...`：
     - 目标函数（如最大化加权和速率 / 最小速率 / EE，或最小化 CRB / 总能耗）；
     - 约束（发射功率上限、用户最小 QoS 速率、感知最小 SNR/CRB 上限、单位模 $|[\boldsymbol{\theta}]_n|=1$ 或离散相移、MA 移动区域边界 $\mathbf{t}_m \in \mathcal{C}$ 与防互耦最小间距 $\|\mathbf{t}_m - \mathbf{t}_j\|_2 \ge D_{\min}$）。
   - **点睛收尾段（必不可少！）**：紧跟 `(P1)` 写 1 段 **Challenge Diagnosis**，用 3–4 句话冷峻指出 `(P1)` 为何极难直接求解（① 目标函数含非凸对数分式/嵌套分式；② 优化变量高度乘性或指数耦合；③ 单位模/离散相移/最小间距约束非凸），自然引出第 III 节！

#### 第二步：`III. PROPOSED SOLUTION / ALGORITHM DESIGN`（剥洋葱式优雅拆解）
- **核心写法心法**：绝不要像写代码一样堆砌无逻辑公式，而是像数学侦探一样 **“先等价变换 → 再分块解耦 → 每块给出闭式解或凸近似 → 最后汇总为伪代码”**！
- **TWC 最受审稿人欢迎的 6 大经典求解工具箱**：
  1. **分式规划（Fractional Programming, FP）**：拉格朗日对偶变换 + 二次变换（Quadratic Transform）把 `log(1 + A/B)` 的和与分式 `SE/Power` 拆成可交替求解的二次形式（见 `TWC_004`、`TWC_006`、`TWC_015`）；
  2. **交替优化 / 块坐标下降（AO / BCD）**：把高度耦合的 $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}, \mathbf{p}\}$ 拆分成 2–4 个子问题交替迭代（见 `TWC_007`、`TWC_012`、`TWC_216`）；
  3. **逐次凸近似（SCA）与优化-最小化（MM）**：用一阶泰勒展开或二次上界代理函数（Surrogate Function）把非凸项（如 MA 最小间距 $\|\mathbf{t}_m - \mathbf{t}_j\|_2^2 \ge D_{\min}^2$、RIS 二次相移项）安全替换为全局下界/上界（见 `TWC_012`）；
  4. **惩罚对偶分解（PDD）与惩罚法**：引入辅助变量把紧耦合等式/非凸约束移入增广拉格朗日罚项，外层递减惩罚系数保证最终可行性（见 `TWC_004`、`TWC_012`）；
  5. **KKT 闭式解 / 瑞利商 / 注水法 / 投影梯度上升（PGA）**：只要某个子问题能推出闭式解（Closed-Form）或一阶梯度步，**千万别偷懒丢给 CVX 内点法**——推出闭式解（如 `TWC_004` 的 LDTFP、`TWC_006` 的 KKT、`TWC_016` 的算力与 UAV 高度闭式解）是 TWC 审稿人眼中的顶级含金量！
  6. **非优化类（流派 B & C）**：张量分解（Vandermonde CPD + 唯一性定理 `TWC_009`/`TWC_220`）、随机几何统计推导（`TWC_008`）、Lyapunov 漂移加惩罚在线拆解 + 收敛上界定理（`TWC_014`）、扩散模型后验采样 + SURE（`TWC_010`）。

#### 第三步：`Convergence and Complexity Analysis`（必写压轴子节！）
在算法伪代码 `Algorithm 1` 之后，**必须单设一个小节**（如 `III-D. Convergence and Computational Complexity Analysis`）：
1. **收敛性证明（Convergence）**：证明每一次交替更新均保证目标函数单调非降（或非增） $f(\mathbf{x}^{(t+1)}) \ge f(\mathbf{x}^{(t)})$，再结合发射功率/区域有限说明目标函数有上界，由单调有界定理严格得出算法必收敛至驻点（Stationary Point）。
2. **复杂度剖析（Complexity）**：逐个子问题写出矩阵求逆/SVD/内点法 SDP/SOCP 的渐近复杂度（例如内点法求解含 $N$ 维变量 SOCP 约为 $\mathcal{O}(\dots)$，闭式更新或 PGA 仅需 $\mathcal{O}(K M^2)$），乘以外层迭代次数 $I_{\text{out}}$ 汇总总复杂度，并与传统基准（如 SDR 的 $\mathcal{O}(N^{4.5})$ 或穷举搜索）放进 **复杂度对比表** 做量化碾压！

---

## 第二部分：实验设计体系（`Simulation Results` / `Numerical Results`）

与 CV/遥感依赖多数据集榜单截然不同，IEEE TWC 仿真部分（常见标题 `SIMULATION RESULTS` 或 `NUMERICAL RESULTS`）的核心使命是 **用蒙特卡洛统计曲线（77.3% 论文）和严谨基线锚定，证明你的理论推导无误、算法增益真实、硬件/CSI 退化下稳健**。

### 1. TWC 顶刊标配的“5 组必做仿真实验”

| 仿真模块 | 必须画什么图/验证什么？ | 审稿人怎么挑刺？怎么封死漏洞？ |
| :--- | :--- | :--- |
| **1. 系统参数与拓扑声明** | 开头 1 段交代拓扑坐标（如 BS 在 `(0,0,10) m`、RIS 在 `(30,10,5) m`、用户随机分布在半径 5 m 圆内）、载频 $f_c$、带宽 $B$、路损模型、噪声功率 $\sigma^2$、**蒙特卡洛独立信道实现次数**（常见 100–1,000 次平均），并配 **Table I 仿真参数表**。 | 参数不符物理常识（如 THz 频段忘了分子吸收、天线间距写错、噪声功率谱密度 $-174\text{ dBm/Hz}$ 算错）会直接被内行秒杀！ |
| **2. 算法收敛性验证（优化派必做！）** | 画 **`Target Metric (Sum-Rate / EE / Objective) vs. Iteration Number`**（常区分不同天线数 $M$ 或功率 $P_{\max}$ 的 3 条曲线）。 | 展示算法在 10–30 步内快速平稳单调收敛，直接印证第 III 节的收敛定理；如果是两层惩罚法，最好再画一条**约束违背残差（Constraint Violation）趋近 $10^{-5}$** 的子图！ |
| **3. 理论 vs 仿真重合校验（理论/估计派必做！）** | 画 **`Analytical (Solid Line) vs. Monte Carlo Simulation (Discrete Markers)`** 以及 **`CRB / Asymptotic Bound`**。 | 解析曲线与仿真散点严丝合缝贴合，是证明你 50 个公式没推错的终极铁证！ |
| **4. 核心物理参数扫描对比（主力 4–6 张图！）** | 依次扫描最关键的物理旋钮：**发射功率 $P_{\max}$ / SNR**、**基站天线数 $M$**、**RIS/SIM 单元数 $N$ 或层数 $L$**、**MA 归一化移动区域大小 $A/\lambda$**、**带宽 $B$**、**通信-感知权衡权重 $\rho$（帕累托前沿曲线！）**。 | **每组对比必须构成“三明治基线体系”**：① **理论上界**（如全数字波束赋形 / 完美 CSI / 连续无限精度相移）；② **本文方案**（含高精度版与低复杂度版）；③ **经典/近期强基线**（如传统 FPA、窄带 HBF、单层 RIS、SDR、ZF/MRC、DGA、已有 SOTA 论文方案）。 |
| **5. 非理想鲁棒性与工程洞见验证（加分利器！）** | ① **非理想 CSI 误差方差** $\sigma_e^2$ 下的性能退化曲线；② **离散相移/TTD 量化比特数**（1-bit / 2-bit / 3-bit vs 连续）对比；③ **实际运行耗时（CPU Runtime）对比**；④（AI/DRL 派必加）**消融实验 + 物理约束满足率检验表**（见 `TWC_013` Table III–IV）。 | 66.8% 的近年 TWC 论文显式回应了现实硬件或 CSI 缺陷！这一组图直接把论文从“玩具仿真”拉升到“工程可落地顶刊”。 |

---

## 第三部分：实验图（Figures）构建与 62 篇真刊矢量图实测配色规范

### 1. 220 篇 TWC 论文的图量与构图统计
- **图的总数（n = 220）**：中位数 **10.0 张**（均值 10.2，**黄金区间 8–12 张**，P10–P90：7.0–14.1 张）。
- **多子图排版**：**51.8%** 使用 `(a), (b), (c)` 复合子图（如并排两张单栏曲线，或 Fig. 1(a) 场景图 + Fig. 1(b) 硬件架构图）。
- **图注（Caption）长度**：中位数 **31.5 词**（均值 31.9，Q1–Q3：27.9–36.1 词）——简洁精炼、说明横纵轴/关键固定参数条件（如 `$M=16, K=4, P_{\max}=30\text{ dBm}$`）。
- **Fig. 1 黄金规律**：**56.4%（124/220 篇）的 Fig. 1 是系统模型/硬件架构/物理几何示意图**，放在第 2–3 页（Section II 开头），让审稿人 3 秒看懂全部发射机、超表面、信道符号（$\mathbf{H}, \mathbf{G}, \mathbf{h}_k$）、用户与目标几何关系！

### 2. TWC 最常见的“6 类核心图”黄金排布
1. **Fig. 1：物理系统模型与几何/硬件框图**（Visio / PowerPoint / TikZ / Illustrator 矢量绘制；务必把正文核心矩阵符号 $\mathbf{W}, \boldsymbol{\Phi}, \mathbf{h}_k, \mathbf{t}_m$ 直接标在图上对应链路上！）。
2. **Fig. 2：算法框架 / 硬件子结构 / 物理现象示意图**（如近场球面波 vs 远场平面波波束分裂对比、SIM 多层传播结构、时频训练帧结构图）。
3. **Fig. 3：迭代收敛曲线**（Sum-Rate / Objective vs. Iterations，必要时内嵌局部放大子图 Zoom-in Inset）。
4. **Fig. 4–7：主力性能对比曲线组**（Rate / SE / EE / NMSE / CRB vs. SNR / $P_{\max}$ / $M$ / $N$ / $A/\lambda$ / 带宽）。
5. **Fig. 8–9：物理机制与权衡洞察图**（通信速率 vs 感知 CRB/MI 的 **Pareto Trade-off 曲线**、波束方向图/空间能量热力图、UAV 飞行 2D/3D 轨迹图、天线优化前后的移动位置分布图）。
6. **Fig. 10：非理想 CSI / 硬件量化比特 / 复杂度耗时对比图**。

---

### 3. 基于 62 篇真实 TWC 矢量 PDF 实测提取的“顶刊配色全规范”

我们直接解析了本库 **62 篇含矢量图形的 IEEE TWC 真刊 PDF** 的填充色（Fill）与描边/曲线色（Stroke），得出了一个极具通信学科特色的惊人实证发现：

> **核心实证发现**：IEEE TWC 数值曲线图的 Top 7 描边色（`#0474BC`, `#DC541C`, `#ECB424`, `#7C2C8C`, `#74AC34`, `#4CBCEC`, `#A4142C`）几乎精准对应通信界最经典的 **MATLAB 科学 7 色循环**，再叠加 **`#C40404`（深绯红高亮主推线）** 与 **`#142C54`（深藏青上界/参考线）**；而系统模型框图（Fig. 1）的填充色则是完全分离的**低饱和柔和粉彩色（Pastel Fill）**！

#### 色板一：Fig. 1 系统模型 / 硬件框图专用填充色（低饱和柔雅风——绝不用刺眼荧光色！）

| 视觉角色 | 62 篇真实提取高频 Fill HEX | 推荐配对描边 Border HEX | TWC 系统图典型用途 |
| :--- | :---: | :---: | :--- |
| **柔和学术蓝（Soft Blue）** | `#DCE4F4` (11篇) / `#DCECF4` (9篇) / `#B4C4E4` (8篇) | `#0474BC` / `#142C54` | 基站（BS）/ 数字基带模块 / 发射端框体 / 通信链路区 |
| **暖米黄（Soft Cream）** | `#FCF4CC` (10篇) / `#FCFCDC` (5篇) | `#ECB424` / `#C45C14` | 模拟移相器 / TTD 网络 / 控制器（FPGA）/ 算法核心块 |
| **浅薄荷绿（Soft Mint）** | `#E4F4DC` (7篇) / `#ACD48C` (7篇) | `#74AC34` / `#548434` | RIS / SIM 超表面层 / 无线信道与传播环境框 |
| **柔蜜桃橙（Soft Peach）** | `#FCE4D4` (7篇) / `#F4B484` (8篇) | `#DC541C` / `#C45C14` | **本文核心创新硬件/模块高亮**（如 MA 移动区域 / 感知目标模块） |
| **浅玫瑰粉（Soft Rose）** | `#F4DCDC` (5篇) | `#A4142C` / `#C40404` | 窃听者（Eve）/ 干扰源 / 硬件缺陷警示模块 |

#### 色板二：数值仿真曲线图（MATLAB / Matplotlib）实测 Top 曲线描边色（62 篇直接提取！）

| 曲线优先级 | 62 篇真实高频 Stroke HEX | 出现篇数 | 色系名 | 推荐线型 + Marker（**保障 IEEE 黑白打印 100% 可区分！**） |
| :---: | :---: | :---: | :--- | :--- |
| **主推高亮（Ours）** | **`#C40404`**（或 `#A4142C`） | 8 / 8 篇 | **深绯红 / 枣红** | 实线 `'-'`，线宽 `2.0 pt`，实心圆 `'o'` 或五角星 `'*'` |
| **曲线 1（Ours 变体 / 强主线）** | **`#0474BC`** | **25 篇（第 1！）** | **经典通信蓝** | 实线 `'-'`，线宽 `1.8 pt`，实心方块 `'s'` |
| **曲线 2（强基线 1）** | **`#DC541C`** | **21 篇（第 2！）** | **经典朱橙** | 虚线 `'--'`，线宽 `1.6 pt`，上三角 `'^'` |
| **曲线 3（强基线 2）** | **`#ECB424`** | **20 篇（第 3！）** | **琥珀金黄** | 点划线 `'-.'`，线宽 `1.6 pt`，菱形 `'D'` |
| **曲线 4（基线 3）** | **`#7C2C8C`** | **19 篇（第 4！）** | **沉稳紫罗兰** | 虚线 `'--'`，线宽 `1.6 pt`，下三角 `'v'` |
| **曲线 5（基线 4）** | **`#74AC34`** | **13 篇（第 5！）** | **草木学术绿** | 点线 `':'`，线宽 `1.6 pt`，空心圆 `'o'`（`mfc='none'`） |
| **曲线 6（理论上界 Upper Bound）** | **`#142C54`**（或 `#000000`） | **8 篇** | **深藏青 / 纯黑** | 黑色/深蓝粗虚线 `'--'` 或实线，配 `'x'` 或 `'+'` |
| **曲线 7（辅助基线）** | **`#4CBCEC`** | **7 篇** | **清透天青蓝** | 点划线 `'-.'`，线宽 `1.4 pt`，星号 `'p'` |

> **IEEE TWC 曲线图 5 条铁律（黑白打印审稿人最看重！）**：
> 1. **双通道编码（颜色 + 线型 + Marker）**：绝不能只靠颜色区分曲线！每条曲线必须拥有**唯一组合的 Marker 形状与线型**，这样哪怕审稿人用黑白打印机打出来，依然一目了然！
> 2. **合理抽稀 Marker**：若横轴有 100 个采样点，务必用 `markevery=5`（Matplotlib）或 `MarkerIndices`（MATLAB），避免所有点糊成一条黑粗绳。
> 3. **网格线克制**：开启浅灰细虚线网格 `grid(True, linestyle='--', alpha=0.35)`，绝不用粗黑实线网格抢戏。
> 4. **双栏精确尺寸 + 矢量导出**：单栏图宽 **`3.5 inch`**（高 `2.6–2.8 inch`），跨双栏宽 **`7.16 inch`**；字体统一 `Times New Roman`，轴标签 `9–10 pt`，刻度与图例 `8 pt`；**100% 导出矢量 `.pdf` 或 `.eps`**，严禁贴模糊 PNG 截图！
> 5. **善用局部放大框（Zoom-in Inset）与箭头标注**：当两条高 SNR 曲线贴得很近、或需要直观标出“+2.8 dB gain”时，加一个带指引线的局部放大框，高级感拉满。

#### 可直接运行的 IEEE TWC 顶刊风格 Python/Matplotlib 绘图模板

```python
import numpy as np
import matplotlib.pyplot as plt

# IEEE TWC 矢量图全局标准配置（62 篇真刊实测提取色板）
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 9,
    "axes.labelsize": 9.5,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.8,
    "xtick.labelsize": 8.5,
    "ytick.labelsize": 8.5,
    "lines.linewidth": 1.6,
    "lines.markersize": 5.2,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.35,
    "savefig.bbox": "tight",
    "savefig.pad_inches": 0.03,
})

# 62 篇 TWC 真实提取高对比曲线样式表（色盲友好 + 黑白打印清晰区分）
TWC_STYLES = {
    "upper_bound": dict(color="#142C54", ls="--", marker="x", lw=1.6, label="Upper Bound (Full Digital)"),
    "proposed":    dict(color="#C40404", ls="-",  marker="o", lw=2.0, label="Proposed Scheme"),
    "proposed_lc": dict(color="#0474BC", ls="-",  marker="s", lw=1.7, label="Proposed Low-Complexity"),
    "baseline1":   dict(color="#DC541C", ls="--", marker="^", lw=1.5, label="Benchmark 1 (SDR / SOTA)"),
    "baseline2":   dict(color="#ECB424", ls="-.", marker="D", lw=1.5, label="Benchmark 2 (Conventional FPA)"),
    "baseline3":   dict(color="#7C2C8C", ls=":",  marker="v", lw=1.5, label="Benchmark 3 (ZF / Random)"),
    "baseline4":   dict(color="#74AC34", ls="-.", marker="o", lw=1.4, mfc="none", label="Benchmark 4 (Imperfect CSI)"),
}

fig, ax = plt.subplots(figsize=(3.5, 2.7))  # IEEE 单栏黄金尺寸 3.5 in
P_dBm = np.arange(10, 45, 5)
# 替换为你的真实蒙特卡洛均值数据
ax.plot(P_dBm, 0.36 * P_dBm + 3.2, **TWC_STYLES["upper_bound"])
ax.plot(P_dBm, 0.34 * P_dBm + 2.8, **TWC_STYLES["proposed"])
ax.plot(P_dBm, 0.32 * P_dBm + 2.3, **TWC_STYLES["proposed_lc"])
ax.plot(P_dBm, 0.27 * P_dBm + 1.5, **TWC_STYLES["baseline1"])
ax.plot(P_dBm, 0.21 * P_dBm + 1.0, **TWC_STYLES["baseline2"])

ax.set_xlabel(r"Maximum Transmit Power $P_{\max}$ (dBm)")
ax.set_ylabel(r"Achievable Sum-Rate (bps/Hz)")
ax.set_xlim(10, 40)
ax.grid(True)
ax.legend(loc="upper left", frameon=True, edgecolor="#CCCCCC", framealpha=0.92)
fig.savefig("fig_sum_rate_vs_power.pdf")  # 始终导出矢量 PDF/EPS！
```

---

## 第四部分：实验表（Tables）的精简艺术——TWC 标志性“三大经典表格”

### 1. 220 篇 TWC 表格数量实证
- **惊人真相**：在 220 篇 TWC 中，有 **72 篇（32.7%）全文零表格**！在其余 **148 篇有表的论文中，中位数仅 2.0 张表**（均值 2.4，黄金区间 **1–3 张**，P10–P90：1–5 张）。
- **结论**：TWC 绝不靠堆 8 张指标大表凑篇幅；**只放最能替读者省时间的 1–3 张高价值精华表**！

### 2. TWC 最具代表性的“三大经典表格”（附本库真刊实例）

1. **表格类型一：文献特性对比矩阵表（`TABLE I`，放在 `I. Introduction`！）**
   - *真刊实例*：`TWC_007`（`TABLE I: A COMPARISON BETWEEN WAVE-BASED BEAMFORMING AND OTHER BEAMFORMING SCHEMES`）、`TWC_008`（`TABLE I: CONTRASTING THE NOVELTY OF OUR PAPER TO THE EXISTING LEO SATELLITE COMMUNICATIONS LITERATURE`）。
   - *作用*：用 `✓ / ✗` 一眼凸显你的工作填补了哪几项前人未同时覆盖的物理/算法空白。
2. **表格类型二：仿真参数汇总表（`TABLE I / II`，放在 `Simulation Results` 开头！）**
   - *全库高频（82 张表）*：见 `TWC_001`（`SIMULATION PARAMETERS`）、`TWC_002`（`SYSTEM PARAMETERS FOR SIMULATION`）、`TWC_005`（`SUMMARY OF DEFAULT SIMULATION PARAMETERS`）、`TWC_016`（`MAIN SYSTEM PARAMETERS`）。
   - *作用*：把载频、带宽、天线数、噪声功率、路径损耗指数、移动区域、蒙特卡洛次数整齐列出（三列：`Parameter | Symbol | Value`，或双栏紧凑排布为 6 列），避免在正文里塞满枯燥数字，审稿人核查复现性极其舒心！
3. **表格类型三：计算复杂度与耗时对比表（`TABLE II / III`，放在方法论末节或仿真节！）**
   - *全库高频（45 张表）*：见 `TWC_003`（`COMPLEXITY ORDER FOR THE PROPOSED COMPRESSIVE...`）、`TWC_008`（`COMPLEXITY OF THE MMSE RC METHODS BASED ON VARIOUS LEVELS OF CSI`）、`TWC_010`（`COMPLEXITY, LATENCY, AND PARAMETERS COMPARISON`）。
   - *作用*：左侧给解析渐近复杂度 $\mathcal{O}(\cdot)$，右侧给实测单次迭代/总 CPU 运行时间（ms/s）与性能损失对比，让“低复杂度近最优”主张铁证如山！
4. **（流派 C：AI/DRL/语义通信增配表）**：网络超参数表（`TWC_013` Table I）、定量指标对比表（46.8% 用加粗/下划线标最优次优；18.6% 报 `mean ± std`）、以及物理约束满足率校验表（`TWC_013` Table III–IV）。

---

## 第五部分：结果讨论（Discussion）、结论（Conclusion）与参考文献（References）规范

### 1. 结果讨论：为什么仅 6.4% 单设 Discussion 节？
- 220 篇统计显示，**93.6% 的 TWC 论文不设独立 `Discussion` 节**！但这绝不意味着不讨论，而是把**深度物理解释与工程洞见（Physical Insights）直接紧跟在每一张仿真图的分析段末尾**（每张图 1 个扎实段落，按 **“趋势现象 → 关键量化增益 → 底层电磁/数学机理解释 → 系统工程设计启示”** 四步写透，绝不只念“随着功率增加，曲线上升”的废话！）。
- **示例（来自 `TWC_006` 的顶级工程洞见写法）**：不仅说 MA 比 FPA 增益 59.8%，更点破 *“仅需 4 根 MA 即可超越 8 根 FPA，从而在工程部署中显著削减射频链与硬件成本”*；不仅夸优点，还诚实分析 *“MA 在多径丰富环境下增益更显著，而在纯 LoS 场景下空间重构自由度收窄”*。

### 2. Conclusion（结论）精确体量与写法规范（n = 218）
- **实证体量**：中位数 **185.5 词**（均值 218.9，**黄金区间 143–260 词**，P10–P90：123–363 词），中位数 **8.0 句**（Q1–Q3：6–10 句）。
- **特征统计**：**23.9%** 在末句展望 `Future Work`（如扩展至多基站/多 UAV、动态移动目标、不同类型可重构天线、实际硬件原型与 OOD 理论分析），**9.6%** 明确点出 `Limitations`。
- **绝对禁区**：不要把 Abstract 复制粘贴改几个时态当 Conclusion！Conclusion 应用**过去时 / 现在完成时**回顾完成了什么，重点提炼 **2–3 条从理论和仿真中沉淀出的物理/系统级核心结论（Takeaway Insights）**（见 `TWC_007` 末段：“First, increasing the number of metasurface layers...”），最后 1–2 句自然收束于有价值的未来延伸方向。

### 3. 参考文献（References）精确体量、时效性与 IEEE 格式红线（n = 219）

| 参考文献指标 | P10 | Q1 | **中位数（最佳靶心）** | 均值 | Q3 | P90 | 审稿人潜台词 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **文献总篇数** | 31 篇 | **36 篇** | **43.0 篇** | 43.9 篇 | **50 篇** | 59 篇 | **黄金靶心：38–52 篇**（比 TGRS 的 59 篇更精炼紧凑，切忌为了凑数硬塞 80+ 篇无关文献） |
| **近 3 年文献占比** | 27.7% | **37.8%** | **50.0%** | 50.5% | **63.6%** | 76.9% | **一半以上必须是近 3 年文献！** 无线 6G 迭代极快，引文太老直接被判“课题过时” |
| **近 5 年文献占比** | 45.4% | **56.6%** | **68.1%** | 67.0% | **78.9%** | 85.9% | 近 5 年占比务必稳在 **65%–80%**，其余 20%–35% 留给信息论/凸优化/MIMO/雷达经典奠基之作 |

- **顶刊引文生态配比建议**：在 40–50 篇参考文献中，强烈建议包含 **12–20 篇近年发表在 *IEEE TWC* 本刊的直接相关工作**，并合理搭配无线与信号处理顶刊顶会（*IEEE JSAC*、*IEEE TSP*、*IEEE TCOM*、*IEEE TVT*、*IEEE WCL/CL*、*IEEE GLOBECOM / ICC*），以及经典工具书（如 Boyd & Vandenberghe *Convex Optimization*）。
- **IEEE 引用格式 4 条零容错红线**：
  1. 按正文首次出现顺序严格编号 `[1], [2], ...`；
  2. 多篇引用严格使用 IEEE 规范：**两篇写 `[1], [2]`，三篇及以上连续写 `[1]–[5]`**（绝不允许出现 `[1, 2, 3]` 或 `[1-5]` 的短连字符！）；
  3. 避免直接拿 `[12]` 当主语（应写 `The authors in [12] investigated...` 或 `In [12], a joint beamforming scheme was proposed...`）；
  4. **投前必洗 arXiv 预印本**：凡是 2023–2025 年引用了 arXiv 编号的论文，投稿前务必核查是否已在 IEEE TWC/JSAC/TCOM 正式见刊并更新为正式卷期页码或 DOI！

接下来，直接打开最终实战文件 [`04_IEEE_TWC逐字级写作模板与改稿逻辑自检清单.md`](./04_IEEE_TWC逐字级写作模板与改稿逻辑自检清单.md)，照着填空就能落笔成文！
