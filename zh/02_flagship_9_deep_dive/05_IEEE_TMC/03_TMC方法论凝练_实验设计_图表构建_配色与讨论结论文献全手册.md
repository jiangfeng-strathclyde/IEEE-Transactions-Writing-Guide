# IEEE TMC 方法论凝练、实验设计、图表构建、配色与讨论/结论/文献全手册

> **数据依据**：本手册全部统计指标均提取自 ``05_IEEE_TMC/corpus_stats/corpus_summary.json``（**220 篇 IEEE TMC 全文统计** + **48 篇真刊 PDF 矢量图实测配色提取**），系统打通一篇 TMC 顶刊从方法论到实验、图表、配色、结论与文献的全流程实操规范。

---

## 第一部分：方法论（Methodology）的双轨凝练法则

IEEE TMC 在方法论严谨度上拥有全计算机/通信顶刊里极具辨识度的**“高数学严密性 × 高系统可落地性”**双标特征。

### 1. 220 篇 TMC 方法论核心指标实证画像

| 方法论要素 | 实证统计（n = 217–220） | 对写作者的硬核指导 |
| :--- | :---: | :--- |
| **编号公式数量** | **中位数 27.0 个**（均值 31.1，**黄金区间 16–43 个**，P10–P90：9–59 个） | 显著高于视觉类期刊！子文化 B（优化/FL/无线）普遍 25–55 个公式；子文化 A（系统原型）则更精炼（1–18 个），重架构与流水线形式化。 |
| **含 `Algorithm` 伪代码块** | **78.2%**（近 4/5 论文标配！） | **强烈建议至少放 1–2 个规范伪代码块！** 把迭代求解流程、在线决策循环、或系统调度逻辑浓缩进 `Algorithm 1 / 2`，审稿人一眼看清执行步骤与输入输出。 |
| **含 `Theorem / Lemma` 与 `Proof`** | **41.8%** 含定理/引理（含定理篇内中位 **4.0 个**，Q1–Q3：**2–7 个**）；**34.1%** 含正式证明 | 凡是子文化 B（收敛分析、NP-hard 证明、Lyapunov 漂移界、博弈均衡存在性、次模单调性、近似比），**正式 Theorem/Lemma + Proof 几乎是拿高分的标配**；过长证明可放 Appendix，正文留核心推论与物理意义解读！ |
| **复杂度 / 系统开销分析** | **91.8%**（几乎全员必做！） | **绝对不可省略的 TMC 铁律！** 优化类必须给出显式时间/空间/通信复杂度 $O(\cdot)$；系统类必须给出运行时决策耗时、显存占用、控制信令开销与能耗预算。 |

---

### 2. 双轨方法论黄金骨架（按你的子文化精准对标！）

#### 轨道 A：移动系统、端侧 AI 与无线感知原型派（MobiCom / MobiSys / SenSys 风格）
典型范例：`EdgeMoE`（`TMC_001`）、`FedPipe`（`TMC_004`）、`TypeFly`（`TMC_006`）、`X5G`（`TMC_012`）、`radarODE`（`TMC_018`）

1. **`II. PILOT EXPERIMENTS AND ANALYSIS / BACKGROUND & MOTIVATION`（先导实测与动机分析）**
   - 用 2–3 张真实硬件实测图（Profiling breakdown、延迟/内存曲线）给出 **2–3 条加粗的 `Observation / Takeaway`**，直接引出后续系统设计的每一个核心模块。
2. **`III-A. System Overview`（系统总览，紧配跨双栏架构图 Fig. 2）**
   - 从输入到输出用 200 词理顺整个系统的数据流、控制流以及“离线阶段（Offline Profiling / Pre-configuration）+ 在线运行时（Online Runtime）”的职责切分。
3. **`III-B / C / D. Core System / Signal Processing Modules`（2–3 个核心模块，与先导 Observation 一一对应）**
   - 每个模块按 **`设计挑战 → 核心机理（公式/状态机/调度伪代码）→ 自身开销控制`** 三步写透（例如 `EdgeMoE` 的存储分层 → 专家位宽自适应 → 计算-I/O 流水线预取；`TypeFly` 的 `MiniSpec` 语法设计 → 流式解释器 → `probe/replan` 机制）。
4. **`IV. IMPLEMENTATION`（真实软硬件实现细节——子文化 A 极重要加分节！）**
   - 明确写出代码行数（LoC）、底层框架（PyTorch / C++ / CUDA / OpenAirInterface / TensorRT / Android NDK / ROS / USRP UHD）、内核优化（如自定义算子、异步线程、零拷贝共享内存、报文格式）与部署硬件平台规格。

#### 轨道 B：移动边缘计算、在线优化与移动联邦学习派（INFOCOM 风格）
典型范例：`HSFL`（`TMC_003`）、`TACO`（`TMC_209`）、`DRO Aerial MEC`（`TMC_008`）、`MVTORA`（`TMC_213`）、`PACP`（`TMC_215`）、`Movable Antennas`（`TMC_217`）

1. **`III-A. System Model`（系统模型——严密定义所有物理层与计算层方程）**
   - 通常细分为：**网络拓扑与移动性模型**（如 Gaussian-Markov 移动轨迹、UAV 3D 运动学、卫星轨道几何）、**无线通信模型**（如香农速率、多径/Rician 衰落、不完美 CSI 误差模型、协同波束赋形阵列因子）、**计算与能耗模型**（如本地/边缘 CPU 周期、DVFS 能耗 $\kappa f^3$、UAV 推进能耗、模型训练/推理延迟）。
   - **符号铁律**：全文变量极多时，**强烈建议放一张 `Table I: Summary of Main Notations`**（全库有 161 张符号/参数表！），并且正文中每个符号首次出现必须立刻定义。
2. **`III-B. Problem Formulation & Complexity/Hardness Analysis`（问题形式化与难度刻画）**
   - 用规范的 $\mathcal{P}1: \min / \max \text{ s.t. } \text{(C1)–(Ck)}$ 写出目标函数与物理约束（时延、能耗、带宽、算力、隐私/精度、队列稳定）；
   - **必写分析**：紧接着指出 $\mathcal{P}1$ 的数学挑战（非凸、混合整数非线性规划 MINLP、长期随机耦合、多时间尺度异步），并最好用 **Theorem 1 证明其为 NP-hard**，从而顺理成章证明“不可能直接用常规商用求解器在线求精确解，必须设计分解/近似/在线算法”。
3. **`IV. Algorithm Design & Theoretical Analysis`（算法分解、伪代码与理论证明）**
   - **清晰分解路径**：如 `Lyapunov 漂移加惩罚`（转长期随机为逐时隙瞬时问题）→ `问题分解（BCD / 交替优化 / 原对偶 / 分层博弈）` → `子问题精确/近似求解（KKT / SCA / CVaR-MISOCP / 次模贪心 / 扩散强化学习 D2SAC/GDMTD3）`。
   - **三大硬核支柱**：① 规范 **`Algorithm 1 / 2` 伪代码块**；② **核心定理证明**（收敛上界、Lyapunov $[O(1/V), O(V)]$ 权衡、博弈纳什/稳定匹配均衡、近似比）；③ **`Complexity Analysis` 子节**（精确给出每次迭代与总时间复杂度 $O(\cdot)$ 及信令交换轮次）。

---

## 第二部分：实验设计体系（Experiments / Evaluation）——双轨把证据做“铁”

IEEE TMC 审稿人看实验，绝不止看“主指标比别人高几个点”，而是死磕**真实性（Realism）、归因性（Breakdown）、鲁棒性（Robustness）与可扩展性（Scalability）**四大维度。

### 1. 220 篇 TMC 实验范式统计与双流派标配清单
- **真实硬件/物理测试床提及率高达 55.9%（123/220 篇）**！
- **蒙特卡洛仿真或理论界验证占 43.6%（96/220 篇）**；
- **显式消融研究占 35.9%**，**全文开源代码仓库占 27.7%**。

| 实验维度 | 子文化 A（移动系统 / 无线感知 / 端侧 AI）标配 | 子文化 B（MEC / FL / UAV / 卫星优化）标配 |
| :--- | :--- | :--- |
| **1. 实验平台与数据底座** | **真实 COTS 硬件测试床**（如多款 Android 手机、Jetson Orin/Nano、树莓派、RTX 边缘服务器、Tello/PX4 无人机、TI 毫米波雷达、USRP + OAI 5G 专网），明确列出硬件规格与能耗测量仪（如 Monsoon 电源仪/板载 PMU） | **真实轨迹/数据集驱动仿真（Trace-driven Simulation）**（如真实蜂窝带宽 Trace、出租车/车辆 GPS 轨迹、真实图像/文本 Non-IID 数据集、星历数据）+ **小规模实物原型验证**（加分核弹！如 4–8 台树莓派/Jetson/RTX 节点实测墙钟时间） |
| **2. 端到端主对比（Overall Performance）** | 与 4–8 个最新顶会/顶刊系统基线（MobiCom / MobiSys / NSDI / TMC）对比：**端到端时延（含 P50/P90/P99 尾延迟或 CDF）、吞吐量/Token 速率、内存峰值、能耗/温控、任务精度/成功率** | 与 5–8 个经典+前沿基线（含理论最优上界/穷举小规模基准 + 经典启发式 + 近年 DRL/凸优化/FL SOTA）对比：**目标效用、总时延、总能耗、收敛轮次与墙钟时间、违约率** |
| **3. 微基准与延迟/开销拆解（Micro-benchmarks & Breakdown）** | **TMC 系统类灵魂实验！** 把端到端时延/能耗拆成堆叠柱状图（计算 vs 通信 vs I/O 换入 vs 调度开销），证明系统自身控制开销极小（如 <5%），并对每个子模块单独测性能 | **算法收敛曲线（Convergence）+ 理论界拟合验证 + 求解运行时间表**（如证明你的 BCD/启发式在毫秒级求解，比商用求解器快 2–3 个数量级且差距 <3%） |
| **4. 环境鲁棒性与压力测试（Robustness & Scalability）** | **物理环境全维度横扫**：无线感知必测**距离、角度、NLOS 遮挡、多人干扰、跨人/跨环境泛化、移动速度**；端侧系统必测**不同硬件机型、并发负载、长时间运行热节流（Thermal Throttling）** | **大规模可扩展性与非理想扰动**：横扫**用户/UAV/边缘节点数量、任务到达率、带宽/算力异构度、Non-IID 狄利克雷 $\alpha$、CSI 估计误差方差、突发节点掉线/故障** |
| **5. 消融实验（Ablation Study）** | 逐一开关每个系统模块（如 `w/o Bitwidth Adaptation`、`w/o Preloading`、`w/o Replan`），量化每项设计对延迟、内存和精度的独立贡献 | 移除联合优化中的某维变量（如固定切分点、静态资源分配、无优先级匹配、无扩散策略头），证明跨层联合优化的真实净增益 |

---

## 第三部分：实验图（Figures）构建与 48 篇真刊实测矢量配色规范

### 1. 220 篇 TMC 图表体量与类型实证统计
- **图的总数**：中位数 **10.0 张**（均值 10.9，**黄金区间 8–13 张**，P10–P90：6–17 张）——TMC 非常看重用多维折线图、CDF 和柱状图把系统表现讲透！
- **多子图使用率**：**55.5%** 采用 `(a)(b)(c)(d)` 组合排版；
- **图注（Caption）长度**：中位数 **30.3 词**（Q1–Q3：**26.6–34.0 词**），讲究紧凑自包含；
- **Fig. 1 绝对霸主**：**51.8%（114/220 篇）** 的 Fig. 1 是**系统架构 / 网络拓扑 / 端到端工作流图**！

### 2. IEEE TMC 最标志性的“7 类高分实验图”构建要点

| 推荐图位 | 图的类型 | 220 篇实证频次 | TMC 顶刊构图核心要点 |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **移动/边缘网络场景拓扑图 或 端到端系统工作流图** | **114 篇首页首选**（全库 534 张） | 必须一眼看清**物理层次**（云-边-端 / 卫星-HAP-UAV-地面用户 / 雷达-人体-处理管线）与**数据/控制交互箭头**（强烈推荐像 `TypeFly` 一样用带圈数字 `①→②→③` 标清步骤，或像 `HSFL` 一样清晰区分前向/反向/聚合虚实箭头）。 |
| **Fig. 2** | **先导实测瓶颈图（子文化 A）或 详细系统架构图** | 高频核心 | 子文化 A 在第 II 节放 2–3 个并排子图（如内存占用 vs 延迟拆解柱状图），直接用数据钉死痛点；子文化 B 放算法迭代求解流程图或双时间尺度时序轴示意图。 |
| **Fig. 3–4** | **真实测试床实拍图 / 场景布置图（Testbed Setup）** | 82 张（子文化 A 标配！） | **无线感知/机器人/O-RAN/边缘硬件论文的信任核弹！** 实拍照片叠加干净的矢量标注框（标出设备型号、距离标尺、天线方向、硬件连接关系），绝不要放杂乱无标注的桌面随手拍！ |
| **Fig. 5–6** | **累积分布函数图（CDF Plot）与收敛曲线图** | 314 张（收敛/性能类） | **移动计算最经典的王牌统计图！** 汇报感知误差、端到端时延、速率时，单纯给均值会掩盖长尾；画 CDF 曲线（横轴误差/延迟、纵轴 CDF `0→1`），并在图上用虚线标出 **P50 中位值与 P90/P95 尾延迟**，专业度瞬间拉满！ |
| **Fig. 7–8** | **分组柱状图（带误差棒/堆叠拆解）** | 617 张领域主力图 | 对比多设备/多模型/多基线时的延迟拆解（Compute / Comm / I/O / Sync 堆叠）或消融结果；**强烈建议给不同方法配不同填充斜纹（Hatch: `///`, `...`, `xxx`）+ 标准差误差棒**，黑白打印也绝不混淆！ |
| **Fig. 9** | **多参数敏感性与可扩展性曲线图（Scalability / Trade-off）** | **333 张** | 横轴扫用户数、任务大小、带宽、移动速度、CSI 误差、Lyapunov 参数 $V$ 等，纵轴看总能耗/总时延/准确率/效用；常以 1×3 或 2×2 子图紧凑排布。 |
| **Fig. 10** | **帕累托权衡散点图（Latency/Energy vs. Accuracy）** | 136 张效率/扩展图 | 横轴放通信量/能耗/时延，纵轴放精度/效用，用箭头标出 **"Better"（左上角）**，把本文方法用深红色五角星高亮在帕累托最优前沿！ |

---

### 3. 基于 48 篇真实 IEEE TMC PDF 矢量图提取的“顶刊配色全规范”（实测 HEX 色板）

我们通过底层矢量解析工具直接从 **48 篇含真实矢量绘图的 IEEE TMC PDF** 中提取了最高频的填充色（Fill）与描边/曲线色（Stroke）。你会发现：**TMC 顶刊的配色高级感，源自“架构图低饱和马卡龙柔色 + 实验曲线高对比经典科学色”的严格分治！**

#### 色板一：系统拓扑与架构图盒体填充色（48 篇真刊高频 Fill HEX）
| 视觉角色 | 48 篇实测高频 Fill HEX（附出现篇数） | 推荐配对边框 Stroke HEX | TMC 典型架构用途 |
| :--- | :---: | :---: | :--- |
| **柔蜜桃橙（Soft Peach）** | **`#FCE4D4`**（16 篇，全库第 1！） | `#EC7C34` / `#C45C14` | **本文核心创新模块 / 调度优化器 / 关键控制器高亮** |
| **暖米黄（Soft Cream）** | **`#FCF4CC`**（15 篇，全库第 2！） | `#FCC404` / `#C45C14` | 边缘服务器节点 / 缓存层 / 策略推理模块 |
| **浅天蓝（Soft Sky Blue）** | **`#DCECF4`**（12 篇） | `#1C74B4` / `#0474BC` | 云端/基站/物理层通信链路背景框 |
| **浅学术蓝（Soft Academic Blue）** | **`#DCE4F4`**（12 篇） | `#4474C4` / `#2C548C` | 移动终端/客户端设备组 / 标准数据流模块 |
| **浅薄荷绿（Soft Mint Green）** | **`#E4F4DC`**（11 篇） / `#C4E4B4`（8 篇） | `#048404` / `#2CA42C` / `#74AC44` | 感知前端 / 特征提取 / 反馈与执行环路 |
| **中性浅灰虚线容器** | `#F5F6F8` | `#666666`（虚线） | 区分云层 / 边缘层 / 端侧物理边界的虚线分组框 |

#### 色板二：实验折线图 / CDF / 分组柱状图高对比色板（48 篇真刊高频 Stroke & Bar HEX）
> **视觉主次铁律**：把最抢眼的 **深绯红（`#C40404` / `#D4242C`）** 专门锁定给 **本文方法（Ours）**（线宽 `2.2 pt`，实线 + 实心圆/五角星 Marker），其余基线按下面顺序排开并搭配不同线型（`--`, `-.`, `:`）与不同 Marker（`s`, `^`, `D`, `v`），保证彩色高级、黑白打印也 100% 可辨！

| 顺序 | 实测高频 HEX（48 篇真刊验证） | 色系名 | 视觉角色定位 |
| :---: | :---: | :--- | :--- |
| **1（主推高亮）** | **`#C40404`**（11 篇 Fill / 10 篇 Stroke）或 **`#D4242C`**（9 篇） | **深绯红 / 砖红** | **Ours（本文方法，视觉第一焦点！）** |
| **2** | **`#1C74B4`**（11 篇 Stroke / 10 篇 Fill）或 **`#4474C4`**（12 篇） | **经典学术钢蓝** | 最强 SOTA 基线 1（或理论最优参考线） |
| **3** | **`#2CA42C`**（11 篇）或 **`#048404`**（11 篇 Stroke，并列第 1！） | **深翠绿 / 森林绿** | 强基线 2 |
| **4** | **`#FC7C0C`**（10 篇）或 **`#EC7C34`**（7 篇） | **活力暖橙** | 基线 3 |
| **5** | **`#9464BC`**（8 篇 Fill & Stroke） | **优雅学术紫** | 基线 4 |
| **6** | **`#FCC404`**（11 篇 Fill / 10 篇 Stroke；线条偏深可用 `#D9A404`） | **琥珀金黄** | 基线 5 / 高亮标注区域 |
| **7** | **`#0474BC`**（9 篇）或 **`#04B4F4`**（7 篇） | **深海青蓝 / 天青** | 基线 6 |
| **8** | **`#8C544C`**（7 篇） / **`#2C548C`**（7 篇） / **`#142C54`**（5 篇） | **沉稳棕 / 深藏青** | 经典弱基线 / 上下界参考虚线 |

#### TMC 专属可复用 Matplotlib 绘图代码（含 CDF + 带误差棒分组柱状图 + 权衡散点图）
```python
import numpy as np
import matplotlib.pyplot as plt

# 1. IEEE TMC 双栏/单栏出版级全局配置（48 篇真刊实测色板）
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman", "DejaVu Serif"],
    "mathtext.fontset": "stix",
    "font.size": 8.5,
    "axes.labelsize": 9.0,
    "axes.titlesize": 9.5,
    "xtick.labelsize": 8.0,
    "ytick.labelsize": 8.0,
    "legend.fontsize": 7.5,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.25,
    "pdf.fonttype": 42,   # 保证矢量 PDF 字体完整嵌入，IEEE 审查零报错
    "ps.fonttype": 42,
})

TMC_COLORS = {
    "ours": "#C40404",       # 深绯红（本文高亮）
    "b1":   "#1C74B4",       # 经典钢蓝
    "b2":   "#2CA42C",       # 森林绿
    "b3":   "#FC7C0C",       # 学术橙
    "b4":   "#9464BC",       # 学术紫
    "navy": "#142C54",       # 深藏青参考线
}

# 2. 示例：IEEE TMC 最经典双子图（跨双栏宽 7.16 inch，高 2.55 inch）
# (a) 端到端时延 CDF 图 + P90 尾延迟标注；(b) 多设备分组柱状图 + 误差棒 + 斜纹
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(7.16, 2.55), dpi=300)

# --- (a) CDF Plot ---
x = np.linspace(10, 120, 200)
cdf_ours = 1 / (1 + np.exp(-(x - 32) / 6))
cdf_b1   = 1 / (1 + np.exp(-(x - 54) / 9))
cdf_b2   = 1 / (1 + np.exp(-(x - 76) / 11))

ax1.plot(x, cdf_ours, color=TMC_COLORS["ours"], lw=2.2, ls="-",  label="Ours")
ax1.plot(x, cdf_b1,   color=TMC_COLORS["b1"],   lw=1.5, ls="--", label="Baseline-1")
ax1.plot(x, cdf_b2,   color=TMC_COLORS["b2"],   lw=1.5, ls="-.", label="Baseline-2")
ax1.axhline(0.9, color=TMC_COLORS["navy"], lw=0.9, ls=":")
ax1.text(92, 0.92, "P90 Tail", fontsize=7.5, color=TMC_COLORS["navy"])
ax1.set_xlabel("End-to-End Latency (ms)")
ax1.set_ylabel("CDF")
ax1.set_ylim(0, 1.03)
ax1.grid(True)
ax1.legend(loc="lower right", frameon=True, framealpha=0.9)
ax1.set_title("(a) Latency CDF Comparison", y=-0.30)

# --- (b) Grouped Bar Chart with Error Bars & Hatches ---
devices = ["Jetson Nano", "Orin NX", "Smartphone"]
idx = np.arange(len(devices))
w = 0.24
ours_m, ours_s = [28.4, 14.2, 35.1], [1.6, 0.9, 2.1]
b1_m,   b1_s   = [52.0, 24.8, 66.5], [3.2, 1.8, 4.0]
b2_m,   b2_s   = [74.5, 36.1, 91.2], [4.5, 2.5, 5.2]

ax2.bar(idx - w, b2_m,   w, yerr=b2_s,   color="#DCECF4", edgecolor=TMC_COLORS["b2"], hatch="///", capsize=2.5, label="Baseline-2")
ax2.bar(idx,     b1_m,   w, yerr=b1_s,   color="#DCE4F4", edgecolor=TMC_COLORS["b1"], hatch="...", capsize=2.5, label="Baseline-1")
ax2.bar(idx + w, ours_m, w, yerr=ours_s, color="#FCE4D4", edgecolor=TMC_COLORS["ours"], lw=1.2, capsize=2.5, label="Ours")
ax2.set_xticks(idx)
ax2.set_xticklabels(devices)
ax2.set_ylabel("Energy per Task (mJ)")
ax2.grid(True, axis="y")
ax2.legend(loc="upper left", frameon=True, framealpha=0.9)
ax2.set_title("(b) Energy Across Edge Devices", y=-0.30)

plt.tight_layout()
plt.savefig("tmc_demo_fig.pdf", bbox_inches="tight")  # 务必保存矢量 PDF！
```

---

## 第四部分：表格（Tables）设计规范——精简到 3 张，每一张都直击要害

与视觉/遥感期刊动辄 7–9 张密集表格不同，**IEEE TMC 的表格中位数仅为 3.0 张（均值 4.0，黄金区间 2–5 张）**！这是因为 TMC 的大部分多维扫描结果用折线图、CDF 和柱状图呈现，表格则专用于**高信息密度的参数汇总、测试床规格与总战绩定锚**。

### 204 篇 TMC 最常见的“四大主力表格类型”
1. **符号定义或仿真/系统参数表（161 张，如 `TMC_008 TABLE I: PARAMETER SETTING`、`TMC_016 TABLE I: SIMULATION PARAMETERS`）**：
   - 把通信带宽、发射功率、CPU 频率、噪声功率谱密度、移动速度、UAV 高度、超参数等集中列成双栏或四栏紧凑表，彻底解放正文段落的可读性！
2. **硬件测试床 / 模型 / 基准任务规格表（92 张，如 `TMC_001 TABLE I: MoE models used in experiments`、`TMC_006 Table 1: Benchmark tasks`、`TMC_012 Table 1: main features and operational...`）**：
   - 交代每台实测设备（CPU/GPU/RAM/OS/功耗）、测试模型参数量或实验任务分类，确保 100% 可复现。
3. **跨模型/跨场景定量对比与系统开销汇总表（443 张，含定量对比 216 + 综合结果 227 + 复杂度/效率 68，如 `TMC_004 TABLE II/IV`、`TMC_010 TABLE I`）**：
   - 同时呈现**精度/效用 + 时延 + 通信量/显存 + 复杂度 $O(\cdot)$**；虽然全库仅 15.9% 使用加粗/下划线、15.5% 使用 `↑/↓` 箭头、14.5% 报告 `mean ± std`，但在近年 AI/边缘智能类 TMC 论文中，**加上 `↑/↓` 方向箭头、最优加粗 + 次优下划线、并报告多次运行 `mean ± std`（或置信区间）会显得异常专业规范！**
4. **关键组件消融表（56 张，如 `TMC_006 Table 3: with/without replan`、`TMC_010 TABLE II–IV`）**：
   - 专门隔离验证 2–3 个核心机制的净收益与额外开销。

> **IEEE TMC 表格排版硬规则**：采用三线表（`\toprule / \midrule / \bottomrule`）；表题在**表格正上方**，居中大写 `TABLE I` 换行配表题（如 `TABLE I` / `SIMULATION PARAMETERS`）；单位统一写在列头括号中（如 `Latency (ms) ↓`、`Energy (J) ↓`），数据单元格内绝不重复写单位。

---

## 第五部分：结果讨论（Discussion）、结论（Conclusion）与参考文献（References）

### 1. Discussion（讨论与局限性）怎么写才不掉价？
- **统计真相**：仅 **11.9%** 的 TMC 论文设独立 `DISCUSSION` 节，大多数论文把深入机制讨论融入 `Evaluation` 末尾，或在 `Conclusion` 简短交代局限性（`13.8%`）。
- **什么时候建议单设 `Discussion` 节？** 当你的系统涉及**实际部署边界条件**（如无线感知遇到极端多径/穿墙、端侧大模型面对超长上下文或并发后台 App 抢占内存、分布式算法遭遇恶意拜占庭节点或极端通信中断、通信协议标准兼容性）时，单设 300–500 词的 `Discussion & Limitations` 会极大赢得系统审稿人的好感——证明你是真正跑过真机、踩过坑的实干派！
- **结果分析段禁止“念数字”**：每张图/表下方必须严格遵循 **“总结论断 → 关键量化数字（含相对百分比/倍数）→ 底层系统/数学机制归因 → 边界或权衡说明”** 四步写法。

### 2. Conclusion（结论）黄金体量与避坑铁律（n = 152）
- **精确指标**：中位数 **159.5 词**（均值 184.9，**黄金区间 130–215 词**），中位数 **7.0 句**（Q1–Q3：**5–9 句**）。
- **高频内容要素**：**40.1%** 明确给出具体可落地的 **Future Work**，**13.8%** 诚实点出当前 **Limitations**。
- **核心写法（严禁复制粘贴摘要！）**：
  1. 用**一般过去时/现在完成时**（`In this paper, we proposed / have designed...`）高度概括解决的移动系统科学问题与核心架构/理论贡献（3–4 句）；
  2. 提炼 1–2 句超越具体数字的**系统级或理论级核心洞见**（如 `TMC_003` 总结收敛界指导联合优化的有效性，`TMC_001` 总结存储分层与预取对端侧稀疏大模型实时推理的解锁价值）；
  3. 用 1–2 句指出当前局限与**具体、有技术含量的 Future Work**（如向异构多机协同推理、动态非平稳无线环境在线自适应、真实 6G/O-RAN 原型大规模部署延伸）。

### 3. References（参考文献）用量、时效与顶刊顶会配比（n = 217–220）

| 文献指标 | P10 | Q1 | **中位数（最佳靶心）** | 均值 | Q3 | P90 | 实证建议 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **参考文献总数** | 35 篇 | **41 篇** | **48.0 篇** | 51.1 篇 | **60 篇** | 73 篇 | **黄金目标：45–60 篇**（切忌少于 30 篇显得调研不足，也无需无脑堆到 100+ 篇） |
| **近 3 年文献占比** | 22.6% | **34.1%** | **44.8%** | 46.2% | **59.4%** | 69.9% | **至少 ≥40%！** 让审稿人确信你站在 2024–2026 最前沿 |
| **近 5 年文献占比** | 43.9% | **54.5%** | **66.3%** | 65.4% | **77.1%** | 84.0% | **至少 ≥65%！** |

- **IEEE TMC 审稿人最买账的“顶刊+顶会黄金引用结构”**：
  1. **本刊锚定（8–15 篇）**：精准引用近 3 年发表在 ***IEEE Transactions on Mobile Computing (TMC)*** 的直接相关工作，表明你的工作自然契合 TMC 社区脉络；
  2. **移动系统与网络顶会基石（10–18 篇）**：根据方向平衡引用 **ACM MobiCom、MobiSys、SenSys、UbiComp/IMWUT、SIGCOMM、USENIX NSDI/OSDI/ATC**（子文化 A 核心）与 **IEEE INFOCOM、ACM MobiHoc**（子文化 B 核心）；
  3. **兄弟顶刊支撑（10–15 篇）**：**IEEE/ACM ToN、IEEE JSAC、IEEE TWC、IEEE TCOM、IEEE IoT-J、IEEE TPDS**；
  4. **AI/算法基础奠基（5–10 篇）**：若涉及 LLM / Diffusion / DRL / FL，补充 NeurIPS / ICML / ICLR / MLSys 的源头文献；
  5. **格式零容错**：按正文出现顺序编号；多篇连引写 `[1], [2], [3]` 或 `[1]–[5]`（IEEE 标准绝不写 `[1, 2, 3]`）；不把 `[12]` 直接作句子主语（应写 `Zhang et al. [12] proposed...`）；投稿前务必把所有已见刊的 `arXiv` 预印本更新为正式期刊/会议出处！
