# IEEE TGRS 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：从头到尾按 `[方括号]` 里的中文提示逐句填空，就能搭出一篇完全符合 IEEE TGRS 正刊（Regular Paper）逻辑与格式的英文论文骨架。
> - **已有草稿定向改稿**：把你的草稿逐段贴到本模板旁边，对照每句的“逻辑目的”和文末的 **30 条投稿红线自检清单** 逐项排查删改。
> - **双流派适配标注**：凡标注 `[流派 A]` 适用于现代遥感视觉/深度学习/多模态/基础模型论文；标注 `[流派 B]` 适用于地球物理/地震反演/微震去噪/成像物理监测论文。

---

## 一、Title（题目模板｜严格控制 9–14 词）

- **模板 A1（流派 A 首选，占 49.2%）**：
  > `[ModelAcronym]: [Core Mechanism/Architecture] for [Specific Task] in [Sensor/Data Domain]`
  > *示例*：`EdgeRefNet: An Edge-Guided Refinement Network for Building Change Detection in Remote Sensing Images`
- **模板 A2（含数据集/基准，占 7.3%）**：
  > `[Specific Task in Domain]: A [New Benchmark/Dataset] and a [Core Framework]`
- **模板 B1（流派 B 首选，占 32.3%）**：
  > `[Core Mathematical/Physical Method] for [Specific Geophysical/RS Task] Under [Key Physical Constraint]`
- **模板 B2（机制驱动型，占 9.2%）**：
  > `[Specific Task] via [Core Mechanism 1] and [Core Mechanism 2]`

---

## 二、Abstract（摘要逐句填空模板｜严格控制 200–240 词，8–10 句，单一自然段，无引用无公式）

```text
[S1 背景锚定+任务价值（约20-25词）]
[Specific Task] ([ACRONYM]) plays a crucial role in [Application 1], [Application 2], and [Application 3].
（或合并痛点写法：[Specific Task] ([ACRONYM]) has witnessed remarkable progress with [Mainstream Paradigm], yet [Core Challenge] remains an open problem.）

[S2 现有范式与核心痛点1（约25-30词）]
Existing [CNN/Transformer/conventional/physics-blind] methods primarily rely on [Common Practice/Ideal Assumption], which inevitably suffer from [Failure Phenomenon 1, e.g., blurry boundaries / quadratic complexity / steep-slope collapse] due to [Domain-Specific Root Cause 1].

[S3 痛点2深化（若有第2个核心矛盾，约20-25词；若单痛点可跳过）]
Moreover, [Existing Methods / Direct Adaptation of X] often overlook [Domain Physical Characteristic 2, e.g., arbitrary target orientation / spatial wavelet variation / spectral-spatial coupling], leading to [Failure Phenomenon 2].

[S4 提出本文总方案（约20-25词；注意用 IEEE 正刊偏好的 "In this article"）]
To address these challenges, in this article, we propose [MethodName], a [core characterization, e.g., physics-guided / dual-path / omnidirectional state-space] framework for [Specific Task].

[S5 核心机制1——精准打击痛点1（约25-30词）]
Specifically, we first design a [Module 1 Name] ([M1]) to [exact technical operation], thereby effectively [solving Root Cause 1 / preserving fine-grained details with linear complexity].

[S6 核心机制2——精准打击痛点2（约25-30词）]
Furthermore, a [Module 2 Name] ([M2]) is introduced to explicitly [couple / align / regularize] [Feature/Physical Prior A] and [Feature B], enabling [key mechanism benefit].

[S7 核心机制3 / 损失函数 / 物理先验或数据集（约20-25词）]
Combined with [Joint Loss / Sparse Regularization / Newly Constructed Dataset], [MethodName] achieves [holistic structural or theoretical property, e.g., improved semantic consistency and computational efficiency].

[S8 实验验证与最硬量化战绩（约25-35词）]
Extensive experiments on [N] [public benchmark / synthetic and field] datasets ([Dataset 1], [Dataset 2], and [Dataset 3]) demonstrate that [MethodName] consistently outperforms state-of-the-art methods, achieving [+X.XX% mIoU / +X.XX dB SNR / X× faster inference] [under challenging condition Z].

[S9 代码开源或意义升华（约12-20词；流派A强烈建议附代码链接！）]
The source code and pretrained models are publicly available at https://github.com/[user]/[repo].
（流派B不开源替代句：Applications on field [seismic/satellite] data further confirm the practicality and robustness of [MethodName] in real-world [operational scenarios].）
```

---

## 三、Index Terms（关键词模板｜4–5 个，严格按 A–Z 字母顺序排列！）

```text
Index Terms—[Alphabetically 1st: e.g., Change detection], [2nd: e.g., cross-attention], [3rd: e.g., deep learning], [4th: e.g., remote sensing images], [5th: e.g., state space model].
```
> **核对规则**：首词首字母大写，其余除专有名词/全大写缩写（如 `SAR`, `Mamba`, `Sentinel-2`）外均小写；逗号分隔，末尾句号 `.`；严格按英文首字母排序。

---

## 四、Section I. INTRODUCTION（引言逐段填空模板｜目标 1,000–1,350 词）

### 第 1 段：宏观背景 + 任务定义 + 应用场景（150–200 词）
```text
[Earth observation / Subsurface geophysical exploration] powered by [sensor/modality, e.g., high-resolution optical satellites / hyperspectral sensors / microseismic arrays] has become indispensable for [broad mission] [1]–[3]. As a fundamental task in this domain, [Specific Task] ([ACRONYM]) aims to [clear one-sentence definition of input-to-output mapping] [4], [5]. Accurate and reliable [ACRONYM] underpins a wide spectrum of practical applications, including [App 1], [App 2], [App 3], and [App 4] [6]–[8].
```

### 第 2 段：领域技术演进脉络（传统方法 → 主流现代范式，200–250 词）
```text
Over the past decades, [ACRONYM] methods have evolved from [traditional paradigm, e.g., handcrafted descriptors / classical digital filtering / sparse transform-based inversion] [9]–[12] to [modern deep learning / foundation model paradigm] [13]–[17]. Early [traditional] approaches rely heavily on [prior assumptions / manual feature engineering], which exhibit limited adaptability under complex [real-world geophysical/imaging conditions] [11], [12]. Benefiting from strong hierarchical representation learning, [CNN-based / Transformer-based] frameworks have significantly advanced [ACRONYM] performance [13]–[17].
```
> *[流派 B 提示]*：如果你不设独立的 `II. Related Work`（占 TGRS 的 18.7%），请把本段扩展为 **2 个自然段（约 450–600 词）**，按 2–3 个清晰流派梳理完前人方法并过渡到第 3 段痛点。

### 第 3 段：核心痛点纵深解剖（全引言最关键段落！250–350 词 + 强烈建议配 Fig. 1）
```text
Despite these encouraging advances, [ACRONYM] in real-world [remote sensing / geophysical] scenarios still confronts [two/three] fundamental bottlenecks, as illustrated in Fig. 1.
1) [痛点1短标题，如 Local-Global Context Dilemma / Idealized Assumption Breakdown]: [先描述真实遥感/地学物理特性或你的数据审计量化事实，如 "Unlike natural images, RS scenes exhibit..."]. Existing [Paradigm A] methods [解释其底层架构或数学假设为何撞墙], inevitably causing [具体失效后果1] [18], [19].
2) [痛点2短标题，如 Weak Physical Coupling / Spectral-Spatial Distortion]: Although recent efforts [20], [21] attempt to mitigate this by [前人修补做法], they still [点出修补方案为什么治标不治本的深层根因], resulting in [具体失效后果2].
(可选 3) [痛点3短标题，如 Computational Bottleneck / Cross-Region Drift]: ...)
```

### 第 4 段：本文方案提出与核心直觉映射（200–250 词）
```text
To overcome the aforementioned limitations, in this article, we propose [MethodName], a [core positioning] framework tailored for [Specific Task]. Our key insight is that [一句话点破你的核心物理/数学洞见！]. Driven by this insight, [MethodName] integrates [two/three] tightly coupled designs: First, to resolve [痛点1], we construct a [Module 1], which [非公式化的核心工作原理直觉]. Second, to tackle [痛点2], we introduce a [Module 2] that [核心工作原理直觉]. Finally, [Joint Optimization / Physical Regularization / Benchmark Strategy] is incorporated to ensure [最终理想特性].
```

### 第 5 段：显式贡献列表 Contributions（严格 3 条或 4 条，180–250 词）
```text
The main contributions of this article are summarized as follows:
1) [总问题/总体框架短标题]: We formulate/propose [MethodName], a [core architecture/paradigm] for [Task] that fundamentally resolves [Core Dilemma] by [Key Principle].
2) [核心创新机制1短标题]: We design a [Module 1 Name] ([M1]) to [exact technical mechanism], effectively mitigating [Root Cause 1] while maintaining [secondary benefit, e.g., linear complexity / physical interpretability].
3) [核心创新机制2或先验/数据集短标题]: We introduce [Module 2 / Physical Prior / Dataset Name], which [exact mechanism or data-scaling innovation] to address [Root Cause 2].
4) [硬核实证与机制洞察（可选第4条）]: Extensive experiments across [N] [public benchmarks / synthetic and field datasets] demonstrate that [MethodName] surpasses state-of-the-art competitors [with concrete edge in accuracy/efficiency/generalization], and comprehensive ablations reveal [key scientific takeaway].
```

### 第 6 段（可选，23.7% 使用）：全文结构导读（50–70 词）
```text
The remainder of this article is organized as follows. Section II reviews related work. Section III elaborates on the proposed [MethodName]. Section IV presents the experimental setup, quantitative comparisons, visualizations, and ablation studies. Section V discusses [key analyses and limitations], and Section VI concludes this article.
```

---

## 五、Section II. RELATED WORK（相关工作模板｜75.6% TGRS 采用，700–1,000 词）

```text
II. RELATED WORK

A. [主线 1：目标任务主流方法演进，如 Remote Sensing Building Change Detection]
[1句总起分类] Existing [Task] approaches can be broadly categorized into [Category 1], [Category 2], and [Category 3].
[2-3句述评 Category 1 + 引用] Early [Category 1] methods [22]–[25] ... However, they [局限1].
[3-4句述评 Category 2 & 3 + 重点引用近2-3年 IEEE TGRS 最新方法] Recently, [Category 2/3] works such as [Method A] [26], [Method B] [27], and [Method C] [28] have explored ... Nevertheless, these methods still struggle with [具体短板].
[最后1句必转回本文！] Different from the above methods, our [MethodName] explicitly [点出本质差异].

B. [主线 2：你依托的核心技术范式，如 Visual State Space Models / Physics-Guided Inversion]
[同样严格执行：总起分类 → 代表作脉络 → 共性局限 → 最后 1 句说明本文为何不能直接照搬、做了什么领域原生改造！]

C. [主线 3（可选）：细分关键机制，如 Edge-Aware Feature Refinement / Multi-Sensor Fusion]
[同上四步曲，收尾紧扣本文对应模块。]
```

---

## 六、Section III. METHODOLOGY（方法论凝练模板｜目标 10–20 个核心编号公式）

```text
III. METHODOLOGY

A. Problem Formulation (and Preliminaries)
Let $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ denote the input [remote sensing image / seismic record / multi-sensor time series], and let $\mathbf{Y} \in \{0,1\}^{H \times W}$ represent the corresponding [ground-truth label / target quantity]. Formally, [ACRONYM] seeks to learn a mapping $f_\theta: \mathbf{X} \mapsto \hat{\mathbf{Y}}$ subject to [physical/causal/complexity constraint]:
    [Eq. (1): 核心目标优化或物理正向观测模型]
where [逐一定义每一个首次出现的符号，无一遗漏！].

B. Overall Architecture
As illustrated in Fig. 2, the proposed [MethodName] follows a [encoder-decoder / dual-path / iterative alternating] pipeline comprising three core stages: (1) [Stage 1], (2) [Module 1], and (3) [Module 2]. Given an input $\mathbf{X}$, [用 150-200 词按 Fig. 2 从左到右流畅讲清数据流向与张量尺寸变化].

C. [Module 1 Name] (对应引言痛点 1！)
[动机句] To address [痛点 1] caused by [旧机制缺陷], we design [M1], whose detailed structure is depicted in Fig. 2(b) (or Fig. 3).
[数学凝练表达] Given the intermediate feature $\mathbf{F}_l \in \mathbb{R}^{H_l \times W_l \times C_l}$, [M1] first computes ...:
    [Eq. (2) – Eq. (5): 核心变换公式，常规层合并用紧凑算子表达]
[直觉与复杂度小结] By doing so, [M1] reduces computational complexity from $\mathcal{O}(N^2 C)$ to $\mathcal{O}(N C)$ while explicitly preserving [物理/几何特性].

D. [Module 2 Name] (对应引言痛点 2！)
[同 C 节：动机句 → 3-5 个干净核心公式 → 物理/结构直觉小结]

E. Loss Function and Training/Optimization Strategy
To jointly enforce [semantic accuracy] and [structural/physical fidelity], we optimize [MethodName] using a composite objective:
    $\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{main}}(\hat{\mathbf{Y}}, \mathbf{Y}) + \lambda_1 \mathcal{L}_{\text{aux1}} + \lambda_2 \mathcal{L}_{\text{aux2}}$   (Eq. K)
where $\lambda_1$ and $\lambda_2$ are balancing hyperparameters (analyzed in Section IV-E).
（若是流派 B 迭代优化算法，此处插入 Algorithm 1 伪代码块，并给出收敛判据与复杂度分析。）
```

---

## 七、Section IV. EXPERIMENTS（实验、表骨架、图注与讨论模板）

### 1. 标准子节安排
- `A. Datasets and Evaluation Metrics`（配 **Table I：数据集统计与划分表**；流派 B 则写 `A. Synthetic Data Model Testing` 与 `B. Field Data Application`）
- `B. Implementation Details and Baselines`（硬件、框架、优化器、学习率、Batch Size、Epoch、随机种子、对比方法清单与引用）
- `C. Quantitative and Qualitative Comparisons With State-of-the-Art Methods`（配 **Table II–III 主对比表** + **Fig. 5–7 局部红框放大视觉对比图**）
- `D. Ablation Studies`（配 **Table IV 消融矩阵表** + 关键内部变体消融）
- `E. Hyperparameter Sensitivity, Efficiency, and Feature Visualization`（配 **Table V 复杂度/FPS 表** + **Fig. 8–9 敏感性曲线 / 注意力热力图 / 残差图**）

### 2. 三张最核心 TGRS 标准表骨架（直接套用！）

#### （1）主 SOTA 对比表骨架（Table II）
> **TABLE II**  
> QUANTITATIVE COMPARISON WITH STATE-OF-THE-ART METHODS ON [DATASET 1] AND [DATASET 2]. THE BEST RESULTS ARE IN **BOLD**, AND THE SECOND-BEST ARE <u>UNDERLINED</u>.

| Paradigm | Method | Venue | Dataset 1: Pre (%) ↑ | Rec (%) ↑ | F1 (%) ↑ | IoU (%) ↑ | Dataset 2: F1 (%) ↑ | IoU (%) ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| CNN | Baseline-A [xx] | TGRS'22 | 88.12 | 86.45 | 87.28 | 77.43 | 85.10 | 74.06 |
| Transformer | Baseline-B [xx] | TGRS'24 | 90.41 | 89.20 | 89.80 | 81.49 | 88.74 | 79.76 |
| Mamba / FM | Baseline-C [xx] | TGRS'25 | <u>91.50</u> | <u>90.12</u> | <u>90.80</u> | <u>83.15</u> | <u>90.12</u> | <u>82.02</u> |
| **Ours** | **[MethodName]** | **Ours** | **92.84** | **91.65** | **92.24** | **85.60** | **91.85** | **84.93** |
| — | *Gain vs. 2nd Best* | — | *+1.34* | *+1.53* | *+1.44* | *+2.45* | *+1.73* | *+2.91* |

#### （2）消融实验矩阵表骨架（Table IV）
> **TABLE IV**  
> ABLATION STUDY OF EACH PROPOSED COMPONENT ON [DATASET 1] (MEAN ± STD OVER 3 RANDOM SEEDS).

| Variant | Module 1 | Module 2 | Aux Loss | Params (M) ↓ | FLOPs (G) ↓ | F1 (%) ↑ | mIoU (%) ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline | — | — | — | 12.40 | 24.1 | 88.42 ± 0.25 | 79.24 ± 0.31 |
| + M1 | ✓ | — | — | 13.15 | 25.3 | 90.35 ± 0.18 | 82.40 ± 0.22 |
| + M2 | — | ✓ | — | 12.92 | 24.9 | 89.88 ± 0.21 | 81.62 ± 0.27 |
| + M1 + M2 | ✓ | ✓ | — | 13.67 | 26.1 | <u>91.60 ± 0.15</u> | <u>84.50 ± 0.19</u> |
| **Full (Ours)** | **✓** | **✓** | **✓** | **13.67** | **26.1** | **92.24 ± 0.12** | **85.60 ± 0.15** |

#### （3）计算效率对比表骨架（Table V）
> **TABLE V**  
> COMPARISON OF MODEL COMPLEXITY AND INFERENCE EFFICIENCY ON 512 × 512 INPUTS (NVIDIA RTX 4090).

| Method | Params (M) ↓ | FLOPs (G) ↓ | Peak GPU Mem (GB) ↓ | Latency (ms) ↓ | FPS ↑ | mIoU (%) ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Strong-SOTA-1 | 48.2 | 112.6 | 6.8 | 42.5 | 23.5 | <u>83.15</u> |
| **[MethodName] (Ours)** | **13.7** | **26.1** | **2.1** | **10.8** | **92.6** | **85.60** |

### 3. 自包含图注（Figure Caption）模板（目标 30–40 词）
- **架构图 Fig. 2**：
  > `Fig. 2. Overall architecture of the proposed [MethodName]. (a) Main dual-path pipeline from input [X] to output [Y]. (b) Detailed structure of [Module 1], implementing Eqs. (2)–(5). (c) Internal workflow of [Module 2] for [key function].`
- **视觉对比图 Fig. 6**：
  > `Fig. 6. Qualitative visual comparisons on representative scenes from [Dataset]. (a) Input image, (b) Ground truth, (c)–(f) results of [Method A–D], and (g) ours. Red boxes highlight challenging regions with zoom-in views; white, black, red, and blue denote TP, TN, FP, and FN, respectively.`

### 4. 结果讨论“四步归因段”填空模板（每张表/图通用！）
```text
[Step 1 核心论断] Table II demonstrates that [MethodName] achieves consistent superiority across all evaluated metrics on both datasets.
[Step 2 关键数字锚定] Specifically, on [Dataset 1], [MethodName] attains [92.24%] F1 and [85.60%] IoU, surpassing the strongest recent competitor [Baseline-C] by [+1.44%] and [+2.45%], respectively, while requiring [76% fewer FLOPs] (Table V).
[Step 3 机制与视觉归因] This margin primarily stems from [Module 1]'s ability to [物理/结构根因解释]. As visually corroborated in the red zoom-in boxes of Fig. 6, [Baseline-B] suffers from [building adhesion / false alarms in clutter], whereas [MethodName] produces noticeably sharper contours and fewer FPs.
[Step 4 边界与深入思考（Discussion 节展开）] Nevertheless, we observe that in extreme cases where [极端条件，如 severe shadow occlusion / SNR < -10 dB], [具体轻微退化表现], which stems from [诚实原因分析] and points toward [可行的物理约束改进方向].
```

---

## 八、Section V/VI. CONCLUSION（总结模板｜目标 160–220 词，6–8 句，严禁照抄摘要！）

```text
In this article, we proposed [MethodName], a [core positioning] framework to tackle [Core Scientific Problem] in [Remote Sensing / Geophysical Task]. By integrating [Core Mechanism 1] and [Core Mechanism 2], our approach effectively bridges the gap between [old trade-off A] and [old trade-off B] without relying on [undesirable heuristic or heavy cost]. Specifically, [用 1-2 句高度概括核心设计的协同逻辑，不重复公式细节]. Extensive evaluations across [N] [benchmark / synthetic and field] datasets confirmed that [MethodName] achieves state-of-the-art accuracy alongside favorable computational efficiency. Moreover, controlled ablation and visualization analyses verified that [关键科学洞见，如 injecting physical priors at temporal fusion rather than hard input masking is decisive]. Despite these encouraging results, [MethodName] currently [1句诚实交代已知局限]. In future work, we plan to extend this framework toward [具体可落地的延伸方向 1，如 onboard lightweight deployment / cross-sensor zero-shot transfer] and incorporate [具体方向 2，如 explicit geometric/physical constraints].
```

---

## 九、IEEE TGRS 投稿前“30 条逻辑与写作红线自检清单”（改稿必刷！）

每次定稿或修改一篇拟投 IEEE TGRS 的论文前，逐条打勾核验：

### A. 科学问题与逻辑闭环（1–8）
- [ ] **1. 真痛点落地地学/遥感物理**：核心痛点是否紧扣遥感/地学特有成像或物理机制（而非空泛的“局部+全局”套话）？
- [ ] **2. 无“伪问题/缝合怪”嫌疑**：引言提出的 2–3 个痛点根因，是否与方法的 2–3 个核心模块**严格一一对应**？
- [ ] **3. Fig. 1 钩子效应**：Fig. 1 是否在 5 秒内让审稿人看懂痛点/核心思想或直观优势？
- [ ] **4. 逻辑无断层**：摘要、引言贡献、方法模块、消融实验、结论五处的核心主张是否 100% 口径一致？
- [ ] **5. 零过度吹嘘（No Overclaiming）**：已删除毫无根据的 “first ever”、“completely solves”、“universal” 等词，主张范围与实验证据严格匹配？
- [ ] **6. 流派选择正确**：已明确本文属于流派 A（遥感视觉/AI）还是流派 B（地球物理/物理监测），并匹配对应的章节与实验范式？
- [ ] **7. 痛点有实证支撑**：是否用文献引用、量化统计审计或基线失效案例图证明了痛点真实存在？
- [ ] **8. 诚实局限交代**：是否在 Discussion 或 Conclusion 中客观、精准地交代了 1–2 个真实边界条件？

### B. 门面与文字规范（9–16）
- [ ] **9. 题目黄金长度**：9–14 个英文词，符合 Title Case，无 `Study on / Research on`，无空洞修饰词堆砌，末尾无句号？
- [ ] **10. 摘要黄金体量**：单一自然段 **190–250 词（8–10 句）**，无文献引用 `[1]`，无复杂公式，所有缩写首次出现已拼全称？
- [ ] **11. 摘要逐句完整**：是否依次走完“背景 → 痛点 → 提出（In this article）→ 核心机制 → 实验结果（+建议代码链接）”全链条？
- [ ] **12. 关键词合规**：4–5 个，覆盖任务+模态+方法+机制，且已按 **A–Z 严格字母顺序** 排列，末尾加句号？
- [ ] **13. 引言与相关工作结构清晰**：流派 A 是否独立设 `II. Related Work`？Related Work 每个小节结尾是否都有一句明确划清与本文区别的转折句？
- [ ] **14. 贡献条数与质量**：显式列出了 **3 条或 4 条** 贡献（强烈推荐“编号 + 加粗短标题”），无把普通实验或常规层凑数当贡献？
- [ ] **15. 全文称呼统一**：IEEE 正刊中全文统一使用 `this article`（避免混用 `this paper`、`this study`、`this letter`）？
- [ ] **16. Conclusion 非摘要复读**：Conclusion 使用过去时回顾工作，升华了机制洞见与未来方向，而非改写一遍摘要？

### C. 方法论、实验、图表、配色与文献（17–30）
- [ ] **17. 符号体系零漏洞**：全篇矩阵/向量/标量排版统一，编号公式约 10–21 个，每一个符号在首次出现时均已定义？
- [ ] **18. 拒绝代码流水账**：方法论先给全局架构图与数据流总览，再展开核心公式，常规卷积/激活层已凝练表达？
- [ ] **19. 对比基线够新够强**：包含至少 3–5 个近 1–2 年发表在 TGRS / CVPR / TPAMI 的最新强 SOTA？
- [ ] **20. 数据集/实测双稳妥**：流派 A 至少 2–4 个公认基准；流派 B 严格具备“合成数值模拟 + 野外/星载实测”双轨验证？
- [ ] **21. 消融实验成闭环**：包含逐模块叠加/移除消融表，且证明每个核心模块确实带来了可观增益（最好附参数/FLOPs 增量）？
- [ ] **22. 复杂度与效率必报**：已报告 `Params (M)`、`FLOPs (G)`、`Inference Time (ms)` 或 `FPS` 对比表/权衡图？
- [ ] **23. 表格信息构建达标**：表题在表上方（罗马数字 `TABLE I`），对比行按范式/年份分组，已标 **`↑/↓` 箭头**、**最优加粗 + 次优下划线**，随机实验报告 `mean ± std`？
- [ ] **24. 结果讨论拒绝念数字**：每张表/图均按“核心论断 → 关键增益数字 → 物理/结构机制归因 → 视觉图局部呼应”四步写出？
- [ ] **25. 架构图高级低饱和配色**：框体填充采用低饱和柔色（如 `#DCE4F4`、`#FCF4CC`、`#E4F4DC`、`#FCE4D4`）配清晰细边框，绝无刺眼荧光纯色？
- [ ] **26. 曲线图主次分明**：本文方法用高对比深红（`#C40404`）加粗线型+实心 Marker 突出，其余基线用蓝/橙/绿/紫/灰加不同线型清晰区分？
- [ ] **27. 视觉图有局部放大与色彩编码**：定性对比图已加红/黄框局部放大图（Zoom-in），二值误差或热力图已标注明确图例/色条？
- [ ] **28. 图表高清与字号达标**：矢量图（PDF/EPS）+ 栅格 ≥300–600 DPI，缩放至双栏/单栏印刷尺寸后图内文字 ≥7–8 pt，Caption 平均 30–40 词自包含？
- [ ] **29. 参考文献体量与时效达标**：总量 **50–70 篇**，**近 3 年占比 ≥40%、近 5 年占比 ≥60%**，且引用了 **10–20 篇近年 *IEEE TGRS* 本刊直接相关工作**？
- [ ] **30. IEEE 引用格式零瑕疵**：按正文出现顺序编号，多篇引用用 `[1], [2], [3]` 或 `[1]–[5]`（绝无 `[1, 2, 3]`），无用 `[12]` 直接作主语，且所有已发表的 arXiv 引用均已更新为正式刊源？
