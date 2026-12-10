# IEEE TKDE 方法论凝练、实验设计、图表构建、配色与讨论/结论/文献全手册

> **数据依据**：本手册每一项量化规范、表格模板与配色 HEX 值，均来自本目录 **220 篇 IEEE TKDE 全文实证统计** 与 **57 篇含矢量图形真刊 PDF 的直接颜色解析**，旨在帮初学者把论文最硬核的中后半段写到 CCF-A 顶级期刊水准。

---

## 第一部分：方法论（Methodology）的严谨度与 TKDE 四大招牌武器

对比其他偏应用或纯视觉期刊，IEEE TKDE 对方法论（Preliminaries + Methodology）有极高的**形式化严谨度与工程可算性要求**。220 篇语料的实证数据清晰揭示了 TKDE 方法论的“四大硬指标”：

### 1. 220 篇 TKDE 方法论实证画像

| 方法论核心要素 | 实证统计（n = 206–220） | 与普通应用论文的本质差距 & 写作指令 |
| :--- | :---: | :--- |
| **编号公式数量** | **中位数 15.0 个**（均值 17.0，**黄金区间 9–21 个**，P10–P90：5–29 个） | 严禁“全篇只有 3 个公式+大段文字描述”！所有核心目标函数、消息传递/注意力变换、采样概率与优化更新都必须用严谨数学公式表达；同时勿为 `ReLU` 等平凡激活单独编号。 |
| **复杂度分析（Big-O）覆盖率** | **70.0%（154/220 篇）** | **TKDE 绝对标志性硬门槛！** 7 成论文在方法论末尾专设 **`Complexity Analysis`** 小节（或附复杂度对比表），严格推导**时间复杂度与空间复杂度** $O(\cdot)$，并与强基线逐项对比！ |
| **Algorithm 伪代码覆盖率** | **58.2%（128/220 篇）** | **近 6 成 TKDE 论文配有结构化 `Algorithm 1` 伪代码块**（远超 TGRS 的 25.4%！）。把完整训练/推理/索引构建/流式采样流程浓缩成 15–25 行带输入输出与行号的伪代码，审稿人一眼看清可复现性！ |
| **Theorem / Lemma & Proof 覆盖率** | **23.2%（51/220 篇）含定理 / 22.7% 含完整证明**；含定理时中位 **2.0 个**（Q1–Q3：1–5 个） | **强力加分武器！** 约 1/4 的 TKDE 论文包含正式定理与证明（流派 B 算法论文中极常见，如 `DEABC` 证明无偏性与方差上界；流派 A 也非常加分，如 `DT3OR`、`FairDgcl`、`CommFormer` 证明泛化/公平性/单调提升）。 |

### 2. TKDE 方法论“黄金五件套”结构（直接照搬不踩坑）

1. **形式化问题定义 + 符号汇总表（`Table I: Notations`）**：
   - 本库共出现 **90 张专门的 Notation / Parameters 汇总表**！当你的论文涉及图 $\mathcal{G}=(\mathcal{V}, \mathcal{E})$、多视图/多尺度张量、时间窗口、用户-物品交互矩阵与多个超参数时，**强烈推荐在 `Preliminaries / Problem Formulation` 放一张精炼的 `TABLE I: SUMMARY OF MAIN NOTATIONS`**，审稿人极度好评！
   - 紧随其后用正式环境写 **`Definition 1 (Core Data Object)`** 和 **`Problem 1 (Formal Problem Statement)`**：`Given ..., our goal is to learn / find ... such that ...`。
2. **全局框架总览（`Overview` + 跨双栏架构图 Fig. 2）**：
   - 先讲森林再讲树木：用 150–200 词串联 Fig. 2 从左到右的数据流，明确标出每个创新组件分别解决引言中的哪一个痛点。
3. **核心模块/算法分节展开（1-to-1 映射引言痛点）**：
   - 每个模块遵守“**动机衔接（1–2 句）→ 严谨数学定义（3–5 个核心公式）→ 设计直觉小结（1–2 句）**”三段论；避免像写代码注释那样把常规 MLP/LayerNorm 拆成流水账。
4. **完整算法流程框（`Algorithm 1`）与理论保证（`Theoretical Analysis`，若适用）**：
   - 在方法论倒数第 2 小节放入 `Algorithm 1`，清晰标明 `Input`、`Output`、迭代循环与关键公式引用（如 `Update via Eq. (12)`）；
   - 若能推导出**无偏性、误差/方差上界、信息论互信息界、收敛性或近似比**，专设一小节给出 1–2 个 `Theorem / Proposition` 及简洁严谨的 `Proof`（长证明可精简核心步并将完整推导放 Appendix）。
5. **时间与空间复杂度分析（`Complexity Analysis`，必写！）**：
   - 逐模块分解计算量，给出最终总时间复杂度（如 $O(L |\mathcal{E}| d + L |\mathcal{V}| d^2)$）与空间复杂度，明确指出**是否关于节点数 $|\mathcal{V}|$、边数 $|\mathcal{E}|$ 或序列长度 $T$ 呈线性（Linear Scalability）**，并与典型强基线列成 3–4 行小对比表。

---

## 第二部分：实验设计体系——TKDE 标志性的 `RQ1–RQ4` 研究问题驱动范式

如果说 TGRS 的实验灵魂是“多基准+局部放大视觉对比”，那么 **IEEE TKDE 实验部分的灵魂就是“以显式研究问题（Research Questions: RQ1, RQ2, RQ3, RQ4）统领全节的假设检验式实证”**！

### 1. TKDE 标配 `RQ1–RQ4` 实验开篇与逐问闭环
在 `Experiments` 节开头，绝大多数高分 TKDE 论文都会先列出 **3–5 个清晰的研究问题**，随后每个小节精准回答一个 RQ，审稿人读起来逻辑丝滑到无可挑剔：

| 研究问题编号 | 典型英文发问方式（直接复用！） | 必配核心实验内容与硬证据 |
| :---: | :--- | :--- |
| **RQ1：整体性能优越性**（Effectiveness） | *How does [MethodName] perform compared with state-of-the-art baselines across diverse real-world datasets?* | **主 SOTA 对比大表（Table II / III）**：横跨 **3–6 个公认真实数据集**（流派 B 算法常测 **5–11 个**），覆盖 **8–14 个代表性基线**（涵盖经典方法 + 近 2 年 KDD/VLDB/WWW/SIGIR/TKDE 最强 SOTA），报告多指标 + **`% Improv.` 相对提升行** + **统计显著性检验星号 `*`**！ |
| **RQ2：消融与核心机制归因**（Ablation & Mechanism） | *How do the key components (e.g., [M1], [M2], [Loss]) contribute to the overall performance, and does [MethodName] really resolve [Specific Bottleneck]?* | **消融表（62.3% 全库覆盖，常规 ML/DM 论文 80%+ 必做）** + **针对性切片诊断实验**（例如：`CoLLM` 必做温启动 vs 冷启动分组表；图学习必做不同异配率/稀疏度/噪声率下的退化曲线；时序必做长/短预测步长分解表）。 |
| **RQ3：可扩展性与运行效率**（Efficiency & Scalability） | *How efficient and scalable is [MethodName] compared to baselines in terms of training/inference time, throughput, and memory footprint?* | **TKDE 重中之重！** 绘制**随数据规模/边数/节点数/序列长度增长的运行时间与显存曲线图（常取对数坐标）** + 端到端训练耗时、在线查询延迟（ms）或每秒吞吐量（QPS / Edges per second）对比表。 |
| **RQ4：超参数敏感性与案例/可解释性分析**（Sensitivity & Case Study） | *How sensitive is [MethodName] to key hyperparameters, and what intuitive insights can be observed from qualitative case studies?* | **超参数敏感性曲线/热力图**（检验平衡系数 $\lambda$、嵌入维度 $d$、图深度 $L$、桶数量/采样率等在宽区间内是否稳定）+ **可视化案例分析**（学习到的自适应邻接矩阵热力图、t-SNE 节点聚类、真实推荐/SQL/社区搜索案例展示）。 |

### 2. 必须遵守的 4 条 TKDE 实验严谨度铁律（来自 220 篇实证统计）
1. **统计显著性检验（`17.7%` 使用，推荐/图/数据挖掘强加分！）**：在主对比表上，用独立多次随机种子（如 5 seeds）运行本方法与最强次优基线，做 **配对 t 检验（Paired $t$-test）或 Wilcoxon 符号秩检验**，在表格中用 `*` 标注 $p < 0.05$（或 `**` 标注 $p < 0.01$）的统计显著超越！
2. **多次运行报方差（`25.5%` 使用）**：随机训练类实验强烈建议报告 `mean ± std`（例如 `0.8421 ± 0.0018`），杜绝“单次挑最好种子”的作弊嫌疑。
3. **杜绝数据泄露与不公平调参**：明确写出训练/验证/测试划分方式（时序与推荐**严禁随机打乱未来数据，必须严格按时间戳切分**！），声明所有基线均采用官方开源代码并在同一硬件与统一验证集上调优。
4. **代码可复现声明（全库 `62.3%` 开源！）**：在引言脚注、摘要末句或实验设置开头提供匿名/公开 GitHub 复现仓库链接，写明 GPU/CPU 型号、内存、PyTorch/C++ 版本与关键超参搜索范围。

---

## 第三部分：实验图（Figures）构建与 57 篇真刊实测矢量配色规范

### 1. 219 篇 TKDE 论文的图量与构图统计
- **图的数量**：中位数 **7.0 张**（均值 8.5 张，**黄金区间 6–10 张**，P10–P90：4–14 张）。
- **多子图使用率**：**43.4%** 的论文采用 `(a), (b), (c)...` 紧凑多子图排布，充分利用 14 页双栏空间。
- **图注（Caption）长度**：中位数 **32.0 词**（均值 31.6 词，Q1–Q3：**28.2–35.3 词**），要求高度自包含（不翻正文即可看懂坐标轴、曲线含义与核心结论）。

### 2. IEEE TKDE 最核心的“6 类高频图”及实证频次（来自 `all_fig_types`）

| 推荐图位 | 图的类型 | 220 篇中实测频次 | 构建核心要点（TKDE 审稿人视角） |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **动机痛点实证图 / 核心思想对比图** | 架构/概念图 86 篇 + 实证/对比图 104 篇 | **第 1 页必杀钩子！** 要么像 `CoLLM` 用一组极简柱状图直接揭露“旧方法温启动掉点、冷启动涨点”的反差事实；要么像 `Heterophilic GNN` / `ST-MetaNet+` 用清晰示意图对比旧范式 vs 新范式核心差异。 |
| **Fig. 2** | **整体框架/系统架构图（Architecture / Workflow）** | **408 张** | 跨双栏（`figure*`）居中排版，从左到右呈现输入数据 → 核心模块（用虚线分组框标清模块名及对应公式编号）→ 输出预测/损失；**严守低饱和柔和盒体填色！** |
| **Fig. 3–4** | **超参数敏感性与权衡曲线图（Sensitivity / Trade-off）** | **267 张** | 展示 $\lambda, d, K, L$ 等关键超参变化对双指标（如 `Recall@20` & `NDCG@20`，或 `MAE` & `RMSE`）的影响；常采用**双 Y 轴折线图**或 **2D 参数网格热力图**，并用星号标出默认选取点！ |
| **Fig. 5** | **可扩展性与运行效率图（Scalability / Efficiency）** | **123 张** | **TKDE 特色王牌图！** 横轴为数据规模（如 20%→100% 边数、10K→10M 节点、或预测步长），纵轴为运行时间（秒，常取 **Log 对数刻度**）或内存占用（GB）或吞吐量（QPS），直观展示本方法斜率最平缓、无 OOM！ |
| **Fig. 6** | **特征分布 / 收敛曲线 / 误差与方差分析图** | **191 张** | 包括训练收敛曲线、不同稀疏度/节点度/属性基数分组柱状图、近似计数方差分布箱线图、t-SNE 节点/用户表征聚类图。 |
| **Fig. 7** | **定性案例与可解释性可视化（Case Study / Heatmap）** | **197 张** | 学习到的自适应多尺度邻接矩阵热力图、注意力权重可视化、知识图谱推理路径案例、真实社区搜索子图对比。 |

---

### 3. 基于 57 篇真实 TKDE PDF 矢量图提取的“顶刊配色全规范”（附实测 HEX 与代码）

我们对本库中 **57 篇包含原生矢量绘图的 IEEE TKDE PDF** 进行了逐对象填充色（Fill）与描边色（Stroke）频次解析，提炼出 TKDE 最经典、最耐看的两套**纯实测原生色板**：

#### 色板一：整体框架图 / 流程图盒体填充色（实测低饱和学术粉彩色——高级耐读、绝不刺眼！）
> **实测规律**：57 篇 TKDE 矢量架构图中，高频盒体填充色清一色是高明度低饱和柔色，配深色细边框（`0.75–1.0 pt`）与纯黑/深藏青字体，黑白打印也能清晰分明！

| 视觉角色 | 57 篇 TKDE 实测高频 Fill HEX（附出现篇数） | 推荐配对实测边框 Stroke HEX | 典型架构图用途 |
| :--- | :---: | :---: | :--- |
| **暖米黄 / 柔和金（Warm Cream）** | `#FCE49C` (15篇) / `#FCF4CC` (14篇) | `#D49C04` (9篇) / `#EC7C34` (9篇) | 注意力层、门控/自适应图学习模块、关键超参权重 |
| **学术浅天蓝（Soft Academic Blue）** | `#DCECF4` (14篇) / `#BCD4EC` (11篇) / `#DCE4F4` (7篇) | `#1C74B4` (15篇) / `#4474C4` (10篇) | 编码器主干、图卷积/Transformer 主流模块、输入数据表征 |
| **柔薄荷鼠尾草绿（Soft Sage Green）** | `#C4E4B4` (11篇) / `#ACD48C` (10篇) / `#E4F4DC` (8篇) | `#2CA42C` (11篇) / `#048404` (8篇) | 融合模块、检索器/索引结构、自监督对齐分支 |
| **柔珊瑚粉 / 浅蜜桃橙（Soft Coral / Peach）** | `#FCCCCC` (10篇) / `#FCE4D4` (9篇) / `#FCCCAC` (7篇) | `#D4242C` (10篇) / `#BC5454` (8篇) | **本文核心创新模块高亮底框**、损失函数/对抗判别器 |
| **中灰虚线分组背景** | `#F6F7F9`（中性浅灰） | `#6C8CBC` (9篇) 或 `#8C96A5`（虚线） | 阶段性虚线容器大框（如 `Stage 1: Tokenization`） |

#### 色板二：实验折线图 / 可扩展性曲线 / 分组柱状图高对比色板（实测高频 Stroke & Bar Fill HEX）
> **铁律**：在曲线图与柱状图中，**把深蓝 `#1C74B4`（全库描边第 1、填充第 1！）或高对比深红 `#D4242C` / `#C40404` 专门留给“本文方法（Ours）”**，线宽加粗至 **`2.0–2.2 pt`**、配实心五角星/圆点 Marker；其余基线用橙、绿、钢蓝、金黄、紫、灰搭配不同线型（`--`, `-.`, `:`）与不同 Marker（`^`, `s`, `D`, `v`），保证即使黑白打印也能 100% 区分！

| 顺序 | 57 篇 TKDE 实测高频 HEX（附出现篇数） | 色系名称 | 实验图视觉角色建议 |
| :---: | :---: | :--- | :--- |
| **1（主推高亮）** | **`#D4242C`** (Stroke 10篇) / **`#C40404`** (Stroke 8篇) | **深绯红（TKDE Alert Red）** | **Ours（本文方法曲线/主柱高亮，视觉抓眼度最高！）** |
| **2（经典主色）** | **`#1C74B4`** (Fill 17篇 / Stroke 15篇，全库第一！) | **经典学术蓝（Tableau/IEEE Blue）** | 最强 SOTA 基线 1（或在单色/双色柱状图中作 Ours 主色） |
| **3** | **`#FC7C0C`** (Stroke 14篇 / Fill 13篇) / **`#EC7C34`** (Fill 15篇) | **活力暖橙（Vibrant Orange）** | 强基线 2 / 次级指标双轴曲线 |
| **4** | **`#2CA42C`** (Stroke 11篇 / Fill 10篇) / **`#74AC44`** (Fill 11篇) | **学术翠绿（Academic Green）** | 基线 3 |
| **5** | **`#4474C4`** (Fill 14篇 / Stroke 10篇) | **IEEE 钢蓝（Steel Blue）** | 基线 4 / 柱状图辅助色 |
| **6** | **`#FCC404`** (Fill 15篇) / **`#D49C04`** (Stroke 9篇) | **琥珀金黄（Amber Gold）** | 基线 5（折线用偏深 `#D49C04` 防白底发虚，柱图可用 `#FCC404`） |
| **7** | **`#9464BC`** (Stroke 5篇) / **`#9474A4`** (Stroke 5篇) | **沉稳紫罗兰（Muted Purple）** | 基线 6 |
| **8** | **`#142C54`** (Stroke 9篇) / **`#6C8CBC`** (Stroke 9篇) | **深藏青 / 灰蓝** | 坐标轴边框、理论参考线、传统弱基线 |

#### 可直接复用的 IEEE TKDE Matplotlib 顶刊绘图配置代码（支持可扩展性对数曲线 & 敏感性图）
```python
import matplotlib.pyplot as plt
import numpy as np

# IEEE TKDE 57篇真刊实测矢量色板（Ours 用高对比深红，其余按频次排序）
TKDE_COLORS = {
    "ours":   "#D4242C",  # 高对比绯红（本文方法）
    "base1":  "#1C74B4",  # 经典学术蓝（全库 #1 频次）
    "base2":  "#FC7C0C",  # 活力暖橙（全库 #2 频次）
    "base3":  "#2CA42C",  # 学术翠绿（全库 #3 频次）
    "base4":  "#9464BC",  # 沉稳紫罗兰
    "base5":  "#D49C04",  # 琥珀深金
    "navy":   "#142C54",  # 深藏青参考线
}

plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman", "DejaVu Serif"],
    "mathtext.fontset": "stix",
    "font.size": 9,
    "axes.titlesize": 9.5,
    "axes.labelsize": 9,
    "xtick.labelsize": 8,
    "ytick.labelsize": 8,
    "legend.fontsize": 7.8,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.3,
    "savefig.bbox": "tight",
    "pdf.fonttype": 42,   # 保证 PDF 内嵌 TrueType 矢量字体，IEEE Xplore 过检！
})

# 示例：TKDE 经典双子图（左：RQ3 可扩展性对数耗时曲线；右：RQ4 超参数敏感性曲线）
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(7.16, 2.55))  # IEEE 双栏标准宽度 7.16 inch

# (a) Scalability Plot (Log-scale Y axis)
scales = np.array([20, 40, 60, 80, 100])
ax1.plot(scales, [1.2, 2.3, 3.5, 4.6, 5.8], color=TKDE_COLORS["ours"], marker="*", ms=7, lw=2.2, label="Ours")
ax1.plot(scales, [3.1, 9.8, 22.4, 41.0, 68.5], color=TKDE_COLORS["base1"], marker="o", ms=4.5, lw=1.4, ls="--", label="SOTA-A")
ax1.plot(scales, [2.0, 5.4, 11.2, 19.5, 31.0], color=TKDE_COLORS["base2"], marker="s", ms=4.2, lw=1.4, ls="-.", label="SOTA-B")
ax1.set_yscale("log")
ax1.set_xlabel("Data Scale (%)")
ax1.set_ylabel("Runtime (s, log scale)")
ax1.set_title("(a) Scalability wrt. Data Size")
ax1.grid(True)
ax1.legend(frameon=True, facecolor="white", framealpha=0.9)

# (b) Hyperparameter Sensitivity Plot
lambdas = [0.01, 0.05, 0.1, 0.5, 1.0]
ax2.plot(range(len(lambdas)), [0.812, 0.829, 0.842, 0.838, 0.821], color=TKDE_COLORS["ours"], marker="o", ms=5, lw=2.0, label="NDCG@20")
ax2.set_xticks(range(len(lambdas)))
ax2.set_xticklabels([str(x) for x in lambdas])
ax2.set_xlabel(r"Regularization Weight $\lambda$")
ax2.set_ylabel("NDCG@20")
ax2.set_title(r"(b) Sensitivity to $\lambda$")
ax2.grid(True)
ax2.legend(frameon=True, facecolor="white", framealpha=0.9)

plt.tight_layout()
# plt.savefig("fig_tkde_scalability_sensitivity.pdf")  # 务必导出矢量 PDF！
```

---

## 第四部分：实验表（Tables）的 6 大经典角色与顶刊排版规范

### 1. 217 篇 TKDE 表格统计与 6 类黄金表格分布
- **表数量**：中位数 **6.0 张**（均值 6.5 张，**黄金区间 4–8 张**，P10–P90：2–11 张）。
- **全库实测 6 类高频表格**：
  1. **主量化性能对比表（Quantitative Comparison，432 张）**——核心重头戏，常跨双栏排布；
  2. **细分维度/场景量化表（Quantitative Results / Other，348 张）**——如温冷分组表、不同预测步长表、不同属性基数表；
  3. **数据集统计表（Dataset Statistics，308 张）**——**几乎每篇常规 TKDE 必放！**（节点数、边数、用户/物品数、交互数、稀疏度 Density、特征维度、类别/时间跨度）；
  4. **消融实验表（Ablation Study，140 张）**——逐模块移除（`w/o M1`、`w/o M2`）或逐项叠加矩阵表；
  5. **复杂度与运行效率对比表（Complexity & Efficiency，97 张）**——理论 Big-O 复杂度 + 实测训练耗时/推理延迟/显存占用；
  6. **符号汇总与实验超参表（Notation / Settings，90 张）**——`Table I` 符号定义表，极大提升数学可读性！

### 2. TKDE 表格的 5 条排版铁律（实证覆盖率直接对标）
1. **最优加粗 + 次优下划线（`52.7%` 使用）**：这是数据挖掘/推荐/图学习顶刊最通用、最省审稿人眼神的视觉规范，并在表题末尾注明：`Best results are in bold and second-best are underlined.`
2. **明确标注指标优化方向 `↑` / `↓`（`20.5%` 使用）**：如 `Recall@20 ↑`、`NDCG@20 ↑`、`MAE ↓`、`RMSE ↓`、`Latency (ms) ↓`。
3. **强烈推荐增加 `% Improv.`（相对次优基线提升百分比）底行 + 显著性星号 `*`（`17.7%` 使用）**：在推荐/时序/图任务里，把相对最强基线的相对增益（如 `+4.82%`）单独列一行，再标上 `*`（注：`* indicates statistically significant improvement over the best baseline at p < 0.05 via paired t-test`），说服力瞬间拉满！
4. **严格三线表（Booktabs）**：仅保留顶粗线 `\toprule`、表头中细线 `\midrule`、底粗线 `\bottomrule`（以及分组分隔细线），**绝不使用竖线**！表题置表**上方**，罗马数字编号（`TABLE I`、`TABLE II`），全大写小号标题（IEEE 标准模板自动处理）。
5. **结果讨论拒绝“念数字”**：紧接每张表/图，必须按 **“核心发现论断 → 精准增益数字锚定 → 数据/结构机制归因（解释为什么赢）→ 与基线失效或消融的交叉呼应”** 四步写法展开分析！

---

## 第五部分：Discussion、Conclusion 与 References 实证规范

### 1. Discussion（讨论与局限性）
- **独立设节率**：**18.8%**（28/149 篇）设置独立 `Discussion` 节；另外约 80% 将深度机制洞察与局限性融入 `Experiments` 末段或 `Conclusion`。
- **该写什么才能让审稿人觉得有大师格局？**
  1. **方法成立的边界条件（Limitations）**：不要粉饰太平！诚实指出在极端条件下的局限（如极度稀疏冷启动、超大规模动态图实时更新内存开销、大模型 API 调用延迟、特定假设放宽方向）；
  2. **跨领域推广性 / 工业部署启示（Practical Implications）**：说明如何即插即用到工业流水线或迁移至相关数据结构。

### 2. Conclusion（结论）
- **精确体量（n = 144）**：中位数 **163.5 词**（均值 210.9 词，**黄金区间 128–218 词**，P10–P90：107–308 词）；中位数 **7.0 句**（Q1–Q3：**6–10 句**）。
- **关键内容构成**：**42.4%** 给出具体可落地的 `Future Work`，**20.8%** 诚实提及 `Limitations`。
- **绝对红线**：**绝不允许把摘要改几个词复制粘贴成结论！** 摘要用现在时“推销你的工作”，结论用过去时简洁回顾“我们解决了什么科学问题、验证了什么核心机制洞见”，并用 2 句提出**有技术含量的未来延伸方向**（如 `MAGNN` 在结论中精准列出动态邻接矩阵正则化、NAS 自动架构搜索、图匹配 AGL 三个具体延伸点）。

### 3. References（参考文献用量、时效与顶会/顶刊黄金配比）

| 参考文献实证指标 | 有效样本 `n` | 中位数 (Median) | 均值 (Mean) | 黄金区间 (Q1–Q3) | 常规范围 (P10–P90) | 对标建议 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **参考文献总数** | 210 | **59.5 篇** | 81.4 篇 | **48.2–75.0 篇** | 41.9–168.7 篇 | 常规 14 页论文瞄准 **50–75 篇**（均值偏高是因综述有 150–268 篇！） |
| **近 3 年文献占比** | 217 | **39.7%** | 39.4% | **25.5%–52.1%** | 12.7%–65.6% | **铁律：近 3 年最新文献尽量达到 ≥38%–45%**，证明紧跟前沿！ |
| **近 5 年文献占比** | 220 | **61.8%** | 59.2% | **45.9%–73.3%** | 29.6%–84.2% | **铁律：近 5 年文献占比 ≥60%**，同时保留 15%–20% 奠基性经典名作 |

#### TKDE 审稿人最看重的“顶会 + 本刊”文献结构黄金配比
- **数据挖掘/数据库/信息检索 CCF-A 顶会主力（占 45%–55%）**：**KDD、VLDB (PVLDB)、SIGMOD、WWW (TheWebConf)、ICDE、SIGIR、WSDM、CIKM**；
- **通用 AI/机器学习顶会前沿（占 20%–30%）**：**NeurIPS、ICML、ICLR、AAAI、IJCAI、ACL/EMNLP**（尤其在 GNN、时序、LLM-for-Data 方向）；
- **IEEE TKDE 本刊直接相关工作（强烈建议占 12%–20%，即 8–15 篇！）**：不仅展示你深度融入了 TKDE 学术社区、精准对话本刊近期进展，也能帮助 AE 快速从你引用的 TKDE 作者中匹配到最懂你方向的审稿人！
- **IEEE 参考文献格式零瑕疵检查**：严格按正文首次引用顺序编号 `[1]`, `[2]`；多篇引用用 `[1], [2], [3]` 或 `[1]–[5]`（IEEE 标准格式）；**绝不用 `[12]` 直接作英文句子主语**（应写 `Zhang et al. [12] proposed...` 而非 `[12] proposed...`）；务必核查所有曾是 arXiv 预印本的论文，凡已正式发表于 KDD/VLDB/NeurIPS/TKDE 的一律替换为正式出版卷期页码！
