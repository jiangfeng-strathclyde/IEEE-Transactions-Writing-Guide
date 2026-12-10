# IEEE TPAMI 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：严格按每个 `[方括号]` 内的中文提示逐句填入你的研究内容，即可直接搭出一篇完全契合 **IEEE Transactions on Pattern Analysis and Machine Intelligence（IEEE TPAMI）** 旗舰正刊逻辑、气场与排版规范的英文论文骨架。
> - **顶会论文扩展投 TPAMI（流派 B）**：重点使用 **引言第 5 段（Conference-Extension 声明专属模板）** 与 **表骨架中的 V1 → V2 逐项升级拆解**，轻松跨过 TPAMI“30%+ 实质性期刊扩展”硬门槛。
> - **已有草稿定向改稿**：对照每节字数/结构靶心与文末的 **30 条 TPAMI 投稿前红线自检清单** 逐条排查打勾。

---

## 一、Title（题目模板｜严格控制 7–11 词，干练有力！）

- **模板 1（流派 A/B 首选，占 51.1%）**：
  > `[BrandName / ModelV2 / Model++]: [Powerful Action/Principle] for [General CV/ML Task]`
  > *范例*：`Octree-GS: Towards Consistent Real-Time Rendering With LOD-Structured 3D Gaussians` (9词)
  > *范例*：`UniDepthV2: Universal Monocular Metric Depth Estimation Made Simpler` (8词)
- **模板 2（原理直述型，占 16.4%）**：
  > `[Core Unified Principle/Mechanism] for [Broad Task/Domain]`
  > *范例*：`Frequency-Aware Feature Fusion for Dense Image Prediction` (7词)
- **模板 3（理论破壁 / 综述双段冒号型，占 16.9%）**：
  > `[Bold Claim or Field Topic]: [Specific Theoretical Framework / A Survey and Outlook]`
  > *范例*：`Beyond Fixed False Discovery Rates: Post-Hoc Conformal Selection With E-Variables` (10词)
- **模板 4（反思/趋势宣言型，占 4.6%）**：
  > `Towards / Rethinking [Grand Vision/ML Goal] With / via [Core Mechanism]`
  > *范例*：`Towards Universal Modal Tracking With Online Dense Temporal Token Learning` (10词)

---

## 二、Abstract（摘要逐句填空模板｜严格控制 190–235 词，8–10 句，单一自然段，无引用无复杂公式）

```text
[S1 基础任务锚定与核心价值（约20-25词）]
[Fundamental Vision/ML Task] ([ACRONYM]) is a cornerstone capability for [Broad Application 1], [Application 2], and [Application 3].
（或紧凑型背景+痛点合一：Despite remarkable advances in [Mainstream Paradigm], achieving [Generalizable/Accurate/Efficient Goal] in [Task] remains a fundamental challenge.）

[S2 现有主流范式铺垫与核心痛点 1（约25-30词）]
Existing [Paradigm A] methods primarily rely on [Common Assumption/Practice], which inevitably suffer from [Structural/Theoretical Failure 1] due to [Underlying Root Cause 1].

[S3 核心痛点 2 深化（若有双重矛盾，约20-25词；单痛点可跳过）]
Meanwhile / Furthermore, [Paradigm B or Naive Extension] overlooks [Underlying Root Cause 2, e.g., cross-camera ambiguity / high-frequency boundary loss / memory-budget fairness], hindering scalability and zero-shot generalization across diverse domains.

[S4 正式推出本文方案与统一原理（约20-25词；全库最高频句首）]
To address these limitations, in this paper, we propose [MethodName], a [unified / versatile / principled] framework for [Specific General Task].

[S5 核心机制 1——精准击穿根因 1（约25-30词）]
Specifically, we first introduce [Module/Principle 1] ([M1]), which [exact mathematical/structural operation] to explicitly resolve [Root Cause 1] [without incurring heavy overhead / while preserving X].

[S6 核心机制 2——精准击穿根因 2（约25-30词）]
Second / Furthermore, we design [Module/Principle 2] ([M2]) to [couple / regularize / distill / adapt] [Representation A] and [Representation B], enabling [key structural or generalization capability].

[S7 理论保证 / 规模化能力 / 跨任务通吃特性（约20-25词）]
[流派A/B] Equipped with these designs, [MethodName] seamlessly scales to [Scale/Modalities] and generalizes across [Multi-Tasks / Diverse Backbones].
[流派C理论] Theoretically, we prove that [MethodName] enjoys [exact finite-sample guarantee / optimal O(·) convergence rate] under mild assumptions.

[S8 跨基准与下游验证战绩（约25-30词；重广度与里程碑突破，忌堆砌琐碎小数点！）]
Extensive experiments across [N] [diverse benchmarks / zero-shot and non-zero-shot tasks] demonstrate that [MethodName] consistently outperforms state-of-the-art methods, achieving [landmark edge, e.g., >100× compression / 2× faster training / ranking 1st across 16 benchmarks] and significantly benefiting downstream [Application].

[S9 代码与项目主页开源声明（约12-18词；47.7% TPAMI 摘要以此收尾！）]
The source code and pretrained models are publicly available at https://github.com/[user]/[repo].
```

---

## 三、Index Terms（关键词模板｜4–5 个，IEEE Computer Society 风格）

```text
Index Terms—[Core Task, e.g., Dense image prediction], [Foundation/Paradigm, e.g., vision-language models], [Core Mechanism/Theory, e.g., frequency-aware feature fusion], [Generality/Setting, e.g., zero-shot generalization].
```
> **核对规则**：4–5 个词最精炼；首词首字母大写，专有名词/全大写缩写保留大写（如 `3D`, `VLM`, `GNN`），其余小写，逗号分隔，末尾加句号 `.`；终稿建议按规范字母序排列。

---

## 四、Section 1. INTRODUCTION（引言逐段填空模板｜目标 1,300–1,700 词，约 1.8–2.4 页）

### 第 1 段：学科级背景 + 任务定义 + 广泛价值（180–240 词）
```text
[Broad AI/CV/PR Problem], which aims to [precise one-sentence definition of core problem], is fundamental to machine intelligence and visual understanding [1]–[4]. Accurate and generalizable [Task] serves as an indispensable building block for a wide spectrum of downstream applications, including [App 1], [App 2], [App 3], and [App 4] [5]–[8].
```

### 第 2 段：领域技术范式演进脉络（220–280 词）
```text
Over the past decade, research on [Task] has progressed through several major paradigms. Early [classical / task-specific] approaches [9]–[12] primarily relied on [handcrafted priors / closed-world assumptions], which struggled to scale to complex real-world environments. More recently, driven by [deep hierarchical representations / foundation models / large-scale generative priors] [13]–[18], [Paradigm A] and [Paradigm B] have achieved impressive progress on standard benchmarks.
```

### 第 3 段：底层机理深度诊断（全引言最核心段落！350–450 词 + 必配 Fig. 1！）
```text
Despite these encouraging advances, our systematic analysis reveals that existing methods remain fundamentally constrained by [two/three] underlying bottlenecks, as illustrated in Fig. 1:
1) [底层根因 1 短标题，如 Metric Scale Ambiguity Across Cameras / Intra-Category High-Frequency Disturbance]: [先给出你的微观诊断、频域/几何分析或定量审计现象]. Existing [Paradigm A] methods [点破其底层数学假设或架构为何从根源失效] [19], [20], inevitably leading to [具体退化后果 1].
2) [底层根因 2 短标题，如 Weak Generalization Beyond Closed Benchmarks / Unstructured Context Waste]: Although recent efforts [21], [22] attempt to alleviate this issue via [前人修补策略], they still [指出为何治标不治本、缺乏统一性或引入巨额算力负担], which prevents [关键理想特性 2].
(可选 3) [底层根因 3 短标题，如 Evaluation Protocol Inconsistency / Rigid Theoretical Assumptions]: ...)
```

### 第 4 段：提出本文统一原理与核心设计映射（280–350 词）
```text
To overcome these fundamental barriers, in this paper, we propose [MethodName], a [simple / unified / theoretically grounded] paradigm for [Task]. Our key insight is that [用不超过 35 词的一句话点破统一原理！]. Guided by this insight, [MethodName] is structured around [two/three] orthogonal and tightly synergetic components. First, to eliminate [根因 1], we formulate [Module/Principle 1], which [用非公式化直觉讲清如何釜底抽薪]. Second, to resolve [根因 2], we introduce [Module/Principle 2] that [核心机理直觉]. [流派 C 补一句理论保证：Furthermore, we establish rigorous theoretical guarantees showing that ...] Benefiting from its generality, [MethodName] can be seamlessly integrated into diverse [backbones / tasks / downstream pipelines].
```

### 第 5 段（★ 流派 B：顶会扩展版专属声明段！若非会议扩展则跳过；约 200–300 词）
```text
A preliminary version of this work appeared in [Conference Name, e.g., CVPR 2024 / ECCV 2024] as [OldName] [xx]. Compared to the conference version, this journal article substantially extends our prior work in the following major aspects:
(1) [实质架构简化/升级] We revisit and simplify the [original module/coupling] by introducing [New Mechanism 1], making [MethodName] simultaneously simpler, more computationally efficient, and significantly more accurate than [OldName].
(2) [全新问题维度/理论深化] We extend the framework from [original narrow scope] to [new task / unified multimodal setting / rigorous theoretical convergence proof (Theorems 1–3)].
(3) [大规模跨骨干与深度诊断验证] We conduct substantially expanded evaluations across [N new benchmarks], [M diverse foundation backbones], zero-shot in-the-wild stress tests, downstream applications, and exhaustive ablation studies to thoroughly dissect why and when each component works.
```

### 第 6 段：显式贡献列表 Contributions（建议 3–4 条，扩展/基础模型可 4–5 条；约 220–300 词）
```text
In summary, the main contributions of this paper are as follows:
• [统一框架/新范式定位]: We propose [MethodName], a general [and theoretically grounded] framework for [Task] that fundamentally resolves [Core Dilemma] via [Unified Principle].
• [核心机制 1]: We design [Module 1 Name] ([M1]) to [exact technical/mathematical mechanism], directly addressing [Root Cause 1] while maintaining [efficiency/simplicity advantage].
• [核心机制 2 或理论/数据基准]: We introduce [Module 2 / Theoretical Guarantee / Large-Scale Dataset], which [exact contribution solving Root Cause 2].
• [跨任务/跨基准/下游实证洞察]: Extensive experiments across [N] benchmarks, [M] diverse tasks/backbones, and real-world downstream applications verify that [MethodName] establishes new state-of-the-art performance and reveals [key reusable scientific takeaway].
```
*(注：仅 8.3% 的近年 TPAMI 写文章结构导读段，常规研究论文可直接省略，直接进入 Section 2！)*

---

## 五、Section 2. RELATED WORK（百科级相关工作模板｜78.5% TPAMI 独立设置，1,000–1,600 词）

```text
2 RELATED WORK

2.1 [主线 1：核心任务演进全景，如 Monocular Depth & Surface Normal Estimation]
[总起分类句] Existing methods for [Task] can be broadly grouped into three paradigms: [Group A], [Group B], and [Group C].
[分述与近 3 年顶会顶刊覆盖] Early [Group A] works [23]–[27] ... Subsequently, [Group B] approaches [28]–[34] advanced the field by ... Most recently, [Group C] methods [35]–[42] (e.g., [Recent CVPR/ICCV/TPAMI Works]) explored ...
[共性局限批判] Nevertheless, these approaches still suffer from [common structural/theoretical limitation].
[末尾必转回本文！] Distinct from these works, our [MethodName] explicitly [一句话划清本质创新边界].

2.2 [主线 2：核心依托范式/底座，如 Vision Foundation Models / 3D Gaussian Splatting / Conformal Selection]
[严格执行“总起分类 → 脉络代表 → 瓶颈诊断 → 与本文区别”四步法。]

2.3 [主线 3：最接近的直接竞品或关键交叉机制，如 Frequency-Domain Learning / Parameter-Efficient Tuning]
[直面最相似竞品！明确对比彼此设计哲学，说明为何不能直接套用、本文在通用性/理论/效率上的代差优势。]
（强烈加分项：可配一张轻量 Taxonomy 对比小表，用 ✓/✗ 一眼对比本文与经典范式的能力覆盖！）
```

---

## 六、Section 3. METHODOLOGY（方法论凝练模板｜中位 13 个公式，34.7% 配 Algorithm，19.6% 配 Theorem）

```text
3 METHODOLOGY

3.1 Problem Formulation and Preliminaries
Let $\mathcal{D} = \{(\mathbf{X}_i, \mathbf{Y}_i)\}_{i=1}^{N}$ denote [data distribution / task setup], where $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ represents [input] and $\mathbf{Y}$ denotes [target]. Formally, our objective is to learn a generalizable mapping $f_\theta: \mathbf{X} \mapsto \hat{\mathbf{Y}}$ by optimizing:
    [Eq. (1): 核心数学目标或生成/几何约束公式]
where [逐一严谨定义每一个首次出现的数学符号].
[若有前置概念] Briefly, conventional [Paradigm] computes [Eq. (2)], which exposes [exact mathematical bottleneck motivating Section 3.3].

3.2 Overview of [MethodName]
As illustrated in Fig. 2, [MethodName] establishes a unified pipeline comprising [Module 1] and [Module 2]. Given an input $\mathbf{X}$, [用 150-220 词对照 Fig. 2 从左到右讲清张量流与模块协作].

3.3 [Module/Principle 1 Name] (对应引言根因 1)
[动机衔接] To directly eliminate [Root Cause 1], we design [M1] (Fig. 2(b)).
[核心数学表达] Given feature representation $\mathbf{F} \in \mathbb{R}^{N \times D}$, [M1] computes:
    [Eq. (3) – Eq. (6): 核心公式，常规层用紧凑算子表达]
[机制直觉小结] Unlike [naive operation], Eq. (6) explicitly guarantees [key geometric/frequency/statistical property].

3.4 [Module/Principle 2 Name] (对应引言根因 2)
[同 3.3：动机衔接 → 核心数学表达 → 直觉小结]
[流派 C 或含理论分析时插入命题/定理]
Theorem 1 ([Core Property / Convergence Rate / Coverage Guarantee]): Under Assumptions 1–2, for any ..., the proposed [MethodName] satisfies:
    [Eq. (K): 严格数学不等式或渐近复杂度界]
Proof Sketch: [正文给 4-6 行核心思路直觉；完整严密证明放 Appendix A。]

3.5 Training Objective, Algorithm, and Complexity Analysis
We jointly optimize [MethodName] with the composite loss:
    $\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{task}} + \lambda_1 \mathcal{L}_{\text{reg1}} + \lambda_2 \mathcal{L}_{\text{reg2}}$   (Eq. M)
[若涉及迭代/推理/优化流程，插入 Algorithm 1 伪代码块]
Complexity Analysis: Compared with [Baseline]'s $\mathcal{O}(N^2 D)$ time and memory complexity, [MethodName] reduces the overhead to $\mathcal{O}(N D)$ (verified empirically in Table V).
```

---

## 七、Section 4. EXPERIMENTS（跨基准实验、3 大标准表骨架、图注与讨论模板）

### 1. 标准实验子节布局
- `4.1 Experimental Setup`（多基准数据集清单与划分表 `TABLE I`、评测指标定义、实现细节、随机种子、公平对比协议说明）
- `4.2 Comparisons With State-of-the-Art Methods`（多基准/多任务主对比表 `TABLE II–III` + 局部放大定性视觉对比图）
- `4.3 Zero-Shot Generalization, Cross-Backbone & Downstream Applications`（展现 TPAMI 级广度与通用性！）
- `4.4 Ablation Studies and Diagnostic Analysis`（逐组件消融表 `TABLE IV` + 内部设计替代对比 + 超参数敏感性曲线 + 特征/频谱可视化）
- `4.5 Computational Complexity and Efficiency Analysis`（效率权衡表 `TABLE V` + 帕累托散点图）

### 2. 三张最核心 TPAMI 标准表骨架（直接套用！）

#### （1）多基准分组 SOTA 主对比表骨架（`TABLE II`）
> **TABLE II**  
> QUANTITATIVE COMPARISON WITH STATE-OF-THE-ART METHODS ACROSS [BENCHMARK 1], [BENCHMARK 2], AND ZERO-SHOT [BENCHMARK 3]. METHODS ARE GROUPED BY BACKBONE/PARADIGM. **BOLD** AND <u>UNDERLINE</u> DENOTE THE BEST AND SECOND-BEST RESULTS, RESPECTIVELY.

| Paradigm / Backbone | Method | Venue | Bench 1: Metric A ↑ | Metric B ↓ | Bench 2: Metric A ↑ | Zero-Shot Bench 3 ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *Specialist / CNN* | Baseline-A [xx] | CVPR'23 | 78.4 | 0.142 | 74.1 | 61.5 |
| *Specialist / ViT* | Baseline-B [xx] | ICCV'23 | 81.2 | 0.121 | 77.8 | 66.2 |
| *Foundation / Generalist* | Baseline-C [xx] | CVPR'24 | 83.6 | 0.105 | 80.4 | 73.8 |
| *Conference Version* | OldName V1 [xx] | ECCV'24 | <u>84.5</u> | <u>0.098</u> | <u>81.6</u> | <u>75.4</u> |
| **Unified (Ours)** | **[MethodName]** | **Ours** | **87.2** | **0.081** | **84.9** | **80.6** |

#### （2）组件消融与 V1 → V2 演进拆解表骨架（`TABLE IV`）
> **TABLE IV**  
> ABLATION STUDY OF EACH PROPOSED COMPONENT ON [BENCHMARK 1] AND ZERO-SHOT [BENCHMARK 3] (MEAN ± STD OVER 3 RUNS).

| Variant | Module 1 | Module 2 | Loss / Strategy | Params (M) ↓ | Latency (ms) ↓ | Bench 1 ↑ | Zero-Shot ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (or V1) | — | — | — | 45.2 | 31.4 | 84.5 ± 0.18 | 75.4 ± 0.24 |
| + Module 1 | ✓ | — | — | 38.6 | 24.1 | 85.8 ± 0.15 | 77.9 ± 0.20 |
| + Module 2 | — | ✓ | — | 46.1 | 32.0 | 85.4 ± 0.16 | 77.2 ± 0.21 |
| + M1 + M2 | ✓ | ✓ | — | 39.4 | 24.8 | <u>86.6 ± 0.12</u> | <u>79.5 ± 0.17</u> |
| **Full (Ours)** | **✓** | **✓** | **✓** | **39.4** | **24.8** | **87.2 ± 0.11** | **80.6 ± 0.15** |

#### （3）计算效率与可扩展性对比表骨架（`TABLE V`）
> **TABLE V**  
> COMPARISON OF MODEL SIZE, COMPUTATIONAL COST, STORAGE, AND INFERENCE SPEED ON A SINGLE NVIDIA A100 GPU.

| Method | Params (M) ↓ | FLOPs (G) ↓ | Peak Mem (GB) ↓ | Throughput (FPS) ↑ | Primary Metric ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Strong-SOTA-1 [xx] | 124.5 | 286.4 | 11.2 | 18.4 | <u>83.6</u> |
| **[MethodName] (Ours)** | **39.4** | **82.7** | **3.6** | **64.2** | **87.2** |

### 3. 自包含图注（Figure Caption）模板（中位靶心 30–38 词）
- **Fig. 1 首页王牌图**：
  > `Fig. 1. Overview of [MethodName] compared against state-of-the-art methods across [N] benchmarks. Left: Radar/Pareto comparison highlighting consistent gains in both zero-shot accuracy and efficiency. Right: Representative qualitative improvements in [challenging scenario].`
- **Fig. 2 整体架构图**：
  > `Fig. 2. Overall framework of [MethodName]. (a) Unified pipeline mapping input X to output Y. (b) Detailed structure of [Module 1], implementing Eqs. (3)–(6). (c) Mechanism of [Module 2] for [key function].`
- **定性视觉对比图**：
  > `Fig. 6. Qualitative comparisons on challenging scenes from [Dataset]. Red/amber zoom-in boxes highlight fine-grained details where existing SOTA methods suffer from [artifact/blur/drift], whereas [MethodName] produces noticeably sharper and more consistent predictions.`

### 4. 结果讨论“四步归因段”填空模板
```text
[Step 1 核心 Takeaway 结论] Table II demonstrates that [MethodName] establishes consistent state-of-the-art performance across both in-domain and zero-shot benchmarks.
[Step 2 锚定关键增益数字] Specifically, compared to the strongest foundation baseline [Baseline-C] and our conference predecessor [OldName V1], [MethodName] improves [Metric A] by [+3.6] and [+2.7] on [Bench 1], while widening the zero-shot margin to [+5.2] on [Bench 3] with [21% fewer parameters] (Table V).
[Step 3 底层机理与可视化归因] This substantial gain stems directly from [Module 1]'s ability to [数学/几何/频域根因解释]. As corroborated in the zoom-in views of Fig. 6 and the ablation rows of Table IV, removing [Module 1] causes [具体退化现象], confirming that [核心洞见].
[Step 4 边界与深入思考] Notably, we observe in [extreme condition] that [具体轻微局限], which we further analyze in Section 5.
```

---

## 八、Section 5. DISCUSSION & LIMITATIONS（可选独立节，24.7% 使用）与 Section 6. CONCLUSION（中位 182 词，6–9 句）

### Discussion & Limitations 核心段模板
```text
5 DISCUSSION AND LIMITATIONS
Despite its strong performance across diverse benchmarks, [MethodName] exhibits two primary limitations that merit further investigation. First, under extreme [boundary condition, e.g., severe motion blur / ultra-sparse observations / adversarial distribution shifts], [honest failure analysis with reference to Fig. X failure cases]. Second, [computational/data/theoretical assumption boundary, e.g., reliance on large-scale pretraining or specific calibration assumptions]. Addressing these bottlenecks via [concrete technical direction] represents a promising avenue for future research.
```

### Conclusion 总结模板（严禁复制改写摘要！用过去时收束 + 科学洞见升华）
```text
6 CONCLUSION
In this paper, we presented [MethodName], a unified and principled framework addressing [Core Fundamental Problem] in [Domain]. By diagnosing [Root Cause 1] and [Root Cause 2], we demonstrated that [core unified principle] provides an elegant alternative to complex ad-hoc designs. Specifically, integrating [Module 1] and [Module 2] enabled [key theoretical/structural synergy] while improving computational efficiency. Extensive evaluations across [N] benchmarks, [M] diverse tasks/backbones, and real-world downstream applications confirmed that [MethodName] not only achieves state-of-the-art performance, but also validates [reusable scientific insight for the community]. Looking forward, we plan to extend this paradigm toward [concrete future direction 1] and explore [concrete future direction 2, e.g., tighter theoretical bounds / broader multimodal generalization].
```

---

## 九、IEEE TPAMI 投稿前“30 条逻辑与写作红线自检清单”（改稿必刷！）

每次定稿或大修一篇拟投 **IEEE TPAMI** 的论文前，请严格逐条打勾核验：

### A. 科学格局、创新深度与扩展门槛（1–8）
- [ ] **1. 格局达到 TPAMI 档案级高度**：核心问题面向 CV/PR/ML 的**基础性通用瓶颈**，而非只适用于某小众数据集的窄补丁？
- [ ] **2. 顶会扩展跨过“30%+ 实质跃升”红线**（若适用）：引言中已明确交代前作会议及引用，且新贡献包含**实质性架构简化/升级、新理论或新任务维度**，绝非“多跑两个表凑字数”？
- [ ] **3. 底层诊断有据可查**：引言提出的 2–3 个痛点根因，是否有频域/几何/理论/数据审计证据或 Fig. 1 直观支撑？
- [ ] **4. 统一原理防缝合**：能否用一句话说清核心统一思想？引言痛点、方法模块、消融表、结论四处主张是否 100% 严丝合缝？
- [ ] **5. 零过度吹嘘（No Overclaiming）**：所有声称（如 universal / zero-shot / optimal / real-time）均有对应多基准、跨骨干、复杂度或定理铁证？
- [ ] **6. 子流派定位清晰**：已明确本文归属（A 通用范式/基础模型 / B 顶会封神扩展 / C 理论 ML / D 权威综述或基准），结构与体量完全匹配？
- [ ] **7. 诚实交代边界与失败案例**：在 Discussion 或 Conclusion 中客观分析了至少 1–2 个真实局限性或失败场景？
- [ ] **8. 代码/生态可复现承诺**：全库 **68.5%** 开源代码（**47.7%** 直接写在摘要末句）——是否已准备清洁可复现仓库与预训练权重链接？

### B. 门面、骨架与学术文字规范（9–16）
- [ ] **9. 9 词重剑标题**：长度控制在 **7–11 词**（中位 9 词），Title Case 规范，无空洞自夸词堆砌，无末尾句号？
- [ ] **10. 摘要黄金靶心**：单一自然段 **190–235 词（8–10 句）**，无文献引用 `[1]`，无复杂大公式，所有缩写首次出现已拼全称？
- [ ] **11. 摘要格局高级**：未堆砌细碎百分点（TPAMI 仅 4.6% 堆碎小数），重点突出统一原理、理论界、跨任务广度或数量级突破？
- [ ] **12. 关键词精准合规**：4–5 个核心词，兼顾任务+范式+机制，IEEE CS 规范大小写，末尾加句号 `.`？
- [ ] **13. 独立百科级 Related Work**：是否独立设置 `2 RELATED WORK`（78.5% TPAMI 标准）？是否按正交分类树组织，且每小节末尾都有 1 句明确划清与本文区别的转折句？
- [ ] **14. 厚重引言与精准贡献**：Introduction 约 **1,200–1,750 词**，Fig. 1 极具第一眼冲击力；若列显式贡献，控制在 **3–5 条**且每条硬核不凑数？
- [ ] **15. 省去冗余结构废话**：现代 TPAMI 仅 8.3% 写 `The remainder of this paper is organized as follows...`——除非章节极其复杂，否则已删去冗长套话？
- [ ] **16. Conclusion 绝非摘要复读**：用过去时回顾工作，提炼了可沉淀的普适科学洞见与具体未来方向？

### C. 方法论、实验、图表、配色与参考文献（17–30）
- [ ] **17. 数学凝练且符号零歧义**：核心编号公式约 **8–21 个**（理论型按需增加），矩阵/向量/标量格式全篇统一，每个首次出现符号均已定义？
- [ ] **18. 理论/算法清晰呈现**：复杂迭代或训练推理管线已配 **Algorithm 伪代码**（34.7% 使用）；有数学定理时正文清晰陈述、长证明移至 Appendix（19.6% 含定理）？
- [ ] **19. 理论与实测复杂度双全**：已给出 $O(\cdot)$ 渐近复杂度或 `Params / FLOPs / Latency / FPS / Peak Mem` 对比（63.5% 覆盖）？
- [ ] **20. 实验广度达到 TPAMI 标准**：覆盖多基准（建议 4+ 基准或跨多任务/跨骨干）、含零样本/域外压力测试及下游应用反哺？
- [ ] **21. 公平对比基线够强够新**：包含近 1–2 年 CVPR / ICCV / ECCV / NeurIPS / ICML / ICLR / TPAMI 最新强 SOTA，且按骨干/协议公平分组？
- [ ] **22. 消融实验形成完整因果闭环**：含逐组件消融矩阵 + 关键内部替代变体对比 + 超参数敏感性曲线（流派 B 含 V1 → V2 逐项增益拆解）？
- [ ] **23. 表格专业度满分（中位 8 表）**：表题在表上方，表头标 **`↑/↓` 箭头**（54.3%），**最优加粗 + 次优下划线**（47.5%），随机敏感实验报告 `mean ± std`（21.5%）？
- [ ] **24. 结果讨论拒绝念数字**：每张表/图均严格走完“核心 Takeaway → 关键增益数字 → 底层机理因果 → 可视化/消融呼应”四步？
- [ ] **25. 架构图柔雅低饱和配色**：框体填充采用实测 TPAMI 粉彩色板（`#E4F4DC`、`#FCF4CC`、`#DCECF4`、`#FCE4D4`、`#DCE4F4`）配清晰细边框（`#142C54` / `#4474C4` / `#548434`），绝无刺眼荧光纯色？
- [ ] **26. 曲线图/雷达图主次分明**：本文方法（Ours）用高对比深绯红 **`#C40404`** 加粗实线+实心 Marker 突出，其余基线用蓝/紫/绿/橙加不同线型清晰区分？
- [ ] **27. 视觉图有局部放大与自包含图注**：定性图配红/金框 Zoom-in 局部放大，所有图 Caption 约 **30–38 词**高度自包含，缩放至单栏（3.5 in）/双栏（7.16 in）后图内文字 ≥ 7.5–8 pt？
- [ ] **28. 高清矢量导出零模糊**：所有框架图、折线图、柱状图导出矢量 `.pdf`/`.eps`，栅格视觉图 ≥ 300–600 DPI？
- [ ] **29. 参考文献体量与时效达标**：常规论文 **70–110 篇**（全库中位 **88 篇**，综述 170–350+ 篇），**近 3 年占 ~45%、近 5 年占 ~65%–75%**，且涵盖充分的 *IEEE TPAMI* 本刊及近 2 年顶会直接竞品？
- [ ] **30. IEEE 引用与预印本清洗无瑕**：按正文出现顺序编号，多篇用 `[1]–[5]` 或 `[1], [3]`（绝无 `[1, 3]`），无 `[12]` 直接作主语，所有已发表 arXiv 文献均已更新为正式刊源？
