# IEEE TKDE 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：从头到尾按 `[方括号]` 中的中文提示逐句填空，即可搭出一篇完全契合 **IEEE TKDE 经典 14 页正刊（Regular Paper）** 逻辑、形式化严谨度与 RQ 实证范式的英文论文骨架。
> - **已有草稿定向改稿**：把你的草稿逐段贴在模板旁边，对照每句的“逻辑目的”和文末 **30 条 TKDE 投稿红线自检清单** 逐条排查修改。
> - **双流派适配标注**：凡标注 `[流派 A]` 适用于数据挖掘 / 推荐系统 / 图学习 / 时序 / LLM-for-Data 论文；标注 `[流派 B]` 适用于数据库系统 / 向量检索索引 / 流式图算法 / 轨迹数据管理论文。
> - **Related Work 位置提醒**：TKDE 同时盛行 **格局 A（`Section 2 Related Work` 前置）** 与 **格局 B（`Section 5 Related Work` 后置在 Conclusion 之前）**，下文模板按标准模块给出，你可一键对调第 2 节与第 5 节位置！

---

## 一、Title（题目模板｜黄金长度 8–12 词，52.7% 带冒号）

- **模板 1（缩写名 + 冒号，全库第一，占 33.2%）**：
  > `[Model/SystemAcronym]: [Core Mechanism] for [Specific Data/Knowledge Task]`
  > *真刊范例*：`CoLLM: Integrating Collaborative Embeddings Into Large Language Models for Recommendation`
- **模板 2（方法 + `for` + 任务/数据结构，占 29.5%）**：
  > `[Core Algorithm/Framework] for [Specific Task] in/over [Data Structure/Setting]`
  > *真刊范例*：`Dual Test-Time Training for Out-of-Distribution Recommender System`
- **模板 3（双段冒号——权衡反思/统一范式，占 19.5%）**：
  > `[Core Trade-Off / Unified Paradigm]: [Specific Mechanism or Revisiting Perspective] for [Task]`
  > *真刊范例*：`One Fits All: General Mobility Trajectory Modeling via Masked Conditional Diffusion`
- **模板 4（任务 + `via/with` + 机制，占 9.1%）**：
  > `[Improving/Enhancing Task] via/with [Core Mechanism 1] and [Core Mechanism 2]`
  > *真刊范例*：`Enhancing Hyperedge Prediction With Context-Aware Self-Supervised Learning`

---

## 二、Abstract（摘要逐句填空模板｜严格控制 180–230 词，8–10 句，单一自然段，无引用无公式）

```text
[S1 背景锚定 + 任务价值（约18-24词）]
[Specific Task] ([ACRONYM]) plays a crucial role in [Real-World Application 1], [Application 2], and [Application 3].

[S2 现有主流范式 + 隐含假设或局限切入（约22-28词）]
Existing [paradigm, e.g., GNN-based / LLMRec / streaming counting / hybrid indexing] methods primarily [rely on X / assume ideal condition Y], which [achieves progress in Z] yet overlooks [critical data/structural characteristic].

[S3 核心痛点根因深化（约22-28词；若痛点简洁可与 S2 合并）]
However, in real-world [large-scale / dynamic / heterogeneous / streaming] scenarios, [Root Cause 1, e.g., distribution shift / duplicate edges / missing collaborative signals] and [Root Cause 2, e.g., high inference latency / magnitude heterogeneity] inevitably lead to [concrete degradation or inefficiency].

[S4 提出本文总方案（约20-25词；IEEE 正刊推荐用 "In this article"）]
To address these challenges, in this article, we propose [MethodName], a [core positioning, e.g., heterogeneity-aware / self-supervised / duplicate-edge-aware] framework for [Specific Task].

[S5 核心机制 1——精准打击痛点 1（约24-30词）]
Specifically, we first design a [Module/Component 1] to [exact technical operation], effectively capturing [Key Structural Property 1] while mitigating [Root Cause 1].

[S6 核心机制 2——精准打击痛点 2（约24-30词）]
Furthermore, we introduce a [Module/Component 2] that [exact mechanism, e.g., aligns collaborative embeddings / dynamically routes queries / performs bucket-based priority sampling], thereby addressing [Root Cause 2] without [heavy overhead or unrealistic prior].

[S7 理论保证或复杂度/系统优势（约18-24词；若有理论或加速务必亮剑！）]
Moreover, we provide rigorous theoretical analysis proving [unbiasedness / variance bounds / fairness-informativeness / linear scalability] of [MethodName] (or: By doing so, [MethodName] significantly reduces [time/memory complexity] while maintaining high accuracy).

[S8 多数据集实验验证与核心结论（约20-26词；TKDE 极少堆砌零碎小数，重在多数据集全面胜出）]
Extensive experiments on [N] real-world datasets demonstrate that [MethodName] consistently outperforms state-of-the-art baselines in terms of both effectiveness and efficiency (可选：achieving up to [X× speedup] on large-scale benchmarks).

[S9 代码与数据开源声明（约12-16词；全库 24.8% 放摘要末句，若放引言脚注可省略本句而以 S8 收官）]
Our source code and datasets are publicly available at https://github.com/[user]/[repo].
```

---

## 三、Index Terms（关键词模板｜4–5 个，IEEE CS 规范）

```text
Index Terms—[Domain Broad Category, e.g., Recommender systems], [Specific Task/Data Type, e.g., out-of-distribution recommendation], [Core Paradigm, e.g., large language models], [Key Mechanism, e.g., test-time training], [Optional 5th Term, e.g., contrastive learning].
```
> **核对规则**：4–5 个最佳；首词首字母大写，其余除专有名词/常见全大写缩写（`LLMs`, `GNNs`, `SQL`, `OOD`）外均小写；逗号分隔，末尾加句号 `.`；投稿终稿可按 IEEE 官方偏好整理为 A–Z 字母顺序或按主题重要性排列。

---

## 四、Section 1. INTRODUCTION（引言逐段填空模板｜目标 1,200–1,600 词）

### 第 1 段：宏观场景 + 任务定义 + 现实数据价值（160–220 词）
```text
With the rapid proliferation of [e-commerce platforms / IoT sensor networks / large-scale knowledge bases / urban mobility systems], [Specific Task] ([ACRONYM]) has become a cornerstone of modern data mining and knowledge engineering [1]–[3]. Formally, [ACRONYM] aims to [clear one-sentence definition of the task and its data object] [4], [5]. Accurate and scalable [ACRONYM] directly powers high-impact applications such as [App 1], [App 2], and [App 3] [6]–[8].
```

### 第 2 段：现有范式演进与共性进展（220–300 词）
```text
Over the past decade, substantial research efforts have been devoted to [ACRONYM], evolving from [traditional paradigm, e.g., matrix factorization / rule-based graph mining / linear statistical models] [9]–[12] to [modern deep learning / GNN / foundation model paradigm] [13]–[17]. Traditional approaches typically rely on [handcrafted heuristics / strict linear or static assumptions], which struggle to model complex nonlinear interactions in large-scale data [11], [12]. More recently, [deep neural / LLM-empowered / learned index] methods [13]–[17] have achieved remarkable accuracy gains by [core strength of recent SOTA].
```

### 第 3 段：核心数据结构痛点解剖 + Fig. 1 实证钩子（350–500 词，全引言灵魂！）
```text
Despite these encouraging advances, deploying existing [ACRONYM] methods in real-world data engineering scenarios still confronts [two/three] fundamental bottlenecks, as empirically illustrated in Fig. 1.

1) [痛点 1 精准短标题，如 Missing Collaborative Signals in Warm Scenarios / Breakdown of IID Assumption / Duplicate-Edge Bias]: Most existing studies [18]–[20] implicitly assume [Ideal Assumption 1] or focus exclusively on [Partial Signal A]. However, real-world data exhibit [Concrete Data Property 1]. As shown in Fig. 1, when evaluated under [challenging slice, e.g., warm-start users / distribution shift / duplicate edge streams], representative SOTA [Baseline X] suffers a sharp performance drop of [concrete observation], exposing [Root Cause 1].

2) [痛点 2 精准短标题，如 Scalability and Inference Bottleneck / Heterogeneity and Cardinality Sensitivity]: Although recent works [21], [22] attempt to alleviate this issue via [Prior Patch], they still incur [quadratic complexity / expensive autoregressive decoding / high estimation variance / sensitivity to attribute cardinality], rendering them impractical for [million-scale graphs / real-time online serving].
```

### 第 4 段：本文方案提出与核心直觉一对一映射（250–350 词）
```text
To simultaneously overcome the above challenges, in this article, we propose [MethodName], a [core characterization] framework for [Specific Task]. Our key insight is that [一句话点破你的核心数据结构或算法洞见！]. Driven by this insight, [MethodName] consists of [two/three] tightly coupled components: First, to tackle [痛点 1], we design [Component 1], which [非公式化的核心工作原理直觉]. Second, to resolve [痛点 2], we develop [Component 2] that [核心工作原理直觉], achieving [efficiency / robustness / theoretical property]. Furthermore, we establish [theoretical guarantee / complexity bound] demonstrating that [MethodName] guarantees [key property] with [linear / sub-linear] overhead.
```

### 第 5 段：显式贡献列表 Contributions（严格 3 条或 4 条，200–280 词）
```text
In summary, the main contributions of this work are highlighted as follows:
• [问题洞察与新范式定位]: We identify and empirically verify the fundamental bottleneck of [Root Cause 1 & 2] in [Task], and formulate [Formalized New Problem Setting] to bridge this gap.
• [核心模型/算法架构创新]: We propose [MethodName], featuring [Module 1] to [resolve Root Cause 1] and [Module 2] to [resolve Root Cause 2] with low computational overhead.
• [理论/复杂度保证（强烈推荐有则单列第 3 条！）]: We provide rigorous theoretical analysis proving [unbiasedness / variance bound / convergence / fairness-informativeness] and derive an explicit [Big-O time/space complexity] demonstrating linear scalability.
• [多数据集 RQ 驱动实证]: Extensive experiments across [N] real-world benchmarks demonstrate that [MethodName] consistently outperforms state-of-the-art methods in both accuracy and efficiency. Our implementation is publicly released at https://github.com/[user]/[repo].
```
> *注：TKDE 仅 11.9% 写“The remainder of this paper is organized as follows...”，在 14 页预算下可直接省略该套话段落！*

---

## 五、Section 2（或 Section 3）. PRELIMINARIES AND PROBLEM DEFINITION

```text
2 PRELIMINARIES AND PROBLEM DEFINITION

In this section, we first summarize the key notations used throughout this article in Table I, and then formally define our research problem.
```

#### 标准符号汇总表骨架（`TABLE I`——全库出现 90 次，TKDE 审稿人极爱！）
> **TABLE I**  
> SUMMARY OF MAIN NOTATIONS USED IN THIS ARTICLE.

| Notation | Description |
| :---: | :--- |
| $\mathcal{G} = (\mathcal{V}, \mathcal{E})$ | Input graph / interaction network with node set $\mathcal{V}$ and edge set $\mathcal{E}$ |
| $\mathbf{X} \in \mathbb{R}^{N \times d}$ | Node / item feature matrix of dimension $d$ |
| $\mathcal{U}, \mathcal{I}, \mathbf{R}$ | User set, item set, and observed interaction matrix |
| $\mathbf{h}_v^{(l)}$ | Hidden representation of node $v$ at the $l$-th layer |
| $\lambda_1, \lambda_2$ | Trade-off hyperparameters balancing auxiliary losses |

```text
Definition 1 ([核心数据结构定义，如 Streaming Bipartite Graph / Multi-Scale Time Series]). Let [符号严格定义数据对象与属性]...

Problem 1 ([正式问题定义，如 OOD Sequential Recommendation / Hybrid ANNS]). Given [输入集合与约束条件], our objective is to learn a mapping $f_\Theta(\cdot)$ (or design an algorithm $\mathcal{A}$) that outputs [目标预测/检索集合/计数估计], so as to optimize [正式优化目标式 Eq. (1)] subject to [系统/隐私/复杂度约束].
```

---

## 六、Section 3（或 Section 4）. METHODOLOGY（方法论凝练模板｜10–21 个公式 + 伪代码 + 复杂度！）

```text
3 METHODOLOGY

3.1 Overview
As illustrated in Fig. 2, [MethodName] operates in [three] cohesive stages: (1) [Stage 1], (2) [Module 1 tackling Root Cause 1], and (3) [Module 2 tackling Root Cause 2]. [用 150-200 词串联 Fig. 2 完整数据流。]

3.2 [Core Module 1 Name] (严格对应引言痛点 1！)
[动机句] To overcome [痛点 1] caused by [旧方法缺陷], we introduce [Module 1].
[凝练公式] Given [输入张量/图结构], we compute ...:
    [Eq. (2) – Eq. (6): 核心公式，常规 MLP/LayerNorm 用紧凑符号概括，每个新符号紧随 where 定义]
[设计直觉] By doing so, [Module 1] explicitly decouples/aligns [关键结构信息] without [旧缺陷].

3.3 [Core Module 2 Name] (严格对应引言痛点 2！)
[同上：动机句 → 3–5 个核心公式 Eq. (7)–(11) → 直觉小结]

3.4 Optimization Objective and Algorithm Pipeline
Combining [主任务损失] and [辅助/正则损失], the overall objective is formulated as:
    $\mathcal{L} = \mathcal{L}_{\text{task}} + \lambda_1 \mathcal{L}_{\text{reg1}} + \lambda_2 \mathcal{L}_{\text{reg2}}$   (Eq. 12)
The complete training / inference / indexing procedure is summarized in Algorithm 1.
```

#### 标准伪代码框骨架（`Algorithm 1`——全库 58.2% 必备！）
```text
Algorithm 1: The Overall Procedure of [MethodName]
Input:  Data/Graph G = (V, E), features X, hyperparameters (λ1, λ2, L, d).
Output: Trained model parameters Θ* (or Estimated count / Retrieved Top-K set).
1:  Initialize parameters Θ (or index / priority buckets B);
2:  for epoch t = 1 to T (or for each incoming edge e_t in stream S) do
3:      Compute [Module 1 intermediate representation] via Eqs. (2)–(5);
4:      Compute [Module 2 interaction / routing / sampling] via Eqs. (7)–(10);
5:      Evaluate composite loss L via Eq. (12) and update Θ via AdamW (or update estimate);
6:  end for
7:  return Θ* (or final output).
```

```text
3.5 Theoretical Analysis (可选，全库 23.2% 强加分项！流派 B 与理论导向流派 A 强推)
Theorem 1 ([Unbiasedness / Variance Bound / Fairness-Informativeness / Monotonic Improvement]). Under Assumption 1, [正式数学命题陈述].
Proof Sketch. [给出清晰严谨的核心推导步骤；若篇幅超过半页，保留主干证明并将引理细节移至 Appendix。] □

3.6 Complexity Analysis (TKDE 标志性必写小节！全库 70.0% 覆盖！)
Time Complexity. The time cost of [MethodName] consists of three parts: (1) [Module 1] takes $\mathcal{O}(|\mathcal{E}| d)$; (2) [Module 2] requires $\mathcal{O}(|\mathcal{V}| d^2)$ (or $\mathcal{O}(k \log N)$ per query); and (3) [Loss/Update] takes $\mathcal{O}(B d)$. Thus, the overall time complexity is $\mathcal{O}(L|\mathcal{E}|d + L|\mathcal{V}|d^2)$, which scales linearly with the number of edges $|\mathcal{E}|$ and is strictly superior to the $\mathcal{O}(|\mathcal{V}|^2 d)$ complexity of [Baseline X].
Space Complexity. Storing [embeddings / sampled buckets / lightweight adapters] requires $\mathcal{O}(|\mathcal{V}|d + |\mathcal{E}|)$ memory, remaining highly memory-efficient for large-scale datasets.
```

---

## 七、Section 4（或 Section 5）. EXPERIMENTS（RQ1–RQ4 驱动模板与三大表骨架）

### 1. TKDE 标志性 RQ 驱动开篇
```text
4 EXPERIMENTS

In this section, we conduct extensive experiments on [N] real-world benchmarks to evaluate [MethodName]. Specifically, we aim to answer the following four research questions:
• RQ1 (Effectiveness): How does [MethodName] perform compared to state-of-the-art baselines across diverse real-world datasets?
• RQ2 (Ablation & Mechanism): How do individual components contribute to performance, and does [MethodName] truly resolve [Specific Pain Point, e.g., warm/cold gap or OOD shift]?
• RQ3 (Efficiency & Scalability): How does [MethodName] compare with baselines in runtime, inference latency, memory footprint, and scalability on large-scale data?
• RQ4 (Sensitivity & Interpretability): How sensitive is [MethodName] to key hyperparameters, and what qualitative insights can be observed from case studies?
```

### 2. 标准子节编排
- `4.1 Experimental Setup`（Datasets 配 **Table II**、Baselines 按流派分组、Evaluation Metrics、Implementation Details 与软硬件环境及开源链接）
- `4.2 Overall Performance Comparison (RQ1)`（配 **Table III 主对比大表**）
- `4.3 Ablation Study and In-Depth Mechanism Analysis (RQ2)`（配 **Table IV 消融表** + 切片诊断表/图）
- `4.4 Efficiency and Scalability Evaluation (RQ3)`（配 **Table V 复杂度/耗时表** + **Fig. 5 对数可扩展性曲线**）
- `4.5 Hyperparameter Sensitivity and Case Study (RQ4)`（配 **Fig. 6 超参敏感性曲线** + **Fig. 7 案例/热力图可视化**）

### 3. 三张最核心 TKDE 标准表骨架（直接套用！）

#### （1）数据集统计表骨架（`TABLE II`）
> **TABLE II**  
> STATISTICS OF THE REAL-WORLD BENCHMARK DATASETS.

| Dataset | #Nodes / #Users | #Edges / #Items | #Interactions / Length | Density / Avg. Deg. | Feature Dim | Split Protocol |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Dataset-1 | 18,420 | 12,150 | 312,480 | 0.14% | 128 | 80/10/10 (Chrono.) |
| Dataset-2 | 54,890 | 36,710 | 1,245,900 | 0.06% | 256 | 80/10/10 (Chrono.) |
| Dataset-3 | 215,600 | 98,340 | 5,840,120 | 0.03% | 256 | 80/10/10 (Chrono.) |

#### （2）主 SOTA 对比大表骨架（`TABLE III`——含 `↑/↓`、加粗/下划线、`% Improv.`、显著性 `*`！）
> **TABLE III**  
> OVERALL PERFORMANCE COMPARISON ON THREE REAL-WORLD DATASETS (MEAN ± STD OVER 5 RUNS). THE BEST RESULTS ARE IN **BOLD**, AND THE SECOND-BEST ARE <u>UNDERLINED</u>. `*` DENOTES STATISTICALLY SIGNIFICANT IMPROVEMENT OVER THE STRONGEST BASELINE ($p < 0.05$, PAIRED $t$-TEST).

| Category | Method | Venue | Dataset 1: Metric-1 ↑ | Metric-2 ↑ | Dataset 2: Metric-1 ↑ | Metric-2 ↑ | Dataset 3: Metric-1 ↑ | Metric-2 ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Classical | Baseline-A [xx] | KDD'21 | 0.7124 ± 0.0021 | 0.6410 ± 0.0019 | 0.6845 ± 0.0024 | 0.6012 ± 0.0020 | 0.6520 ± 0.0018 | 0.4125 |
| Deep / GNN | Baseline-B [xx] | WWW'24 | 0.7580 ± 0.0016 | 0.6922 ± 0.0015 | 0.7318 ± 0.0019 | 0.6590 ± 0.0017 | 0.7014 ± 0.0020 | 0.3680 |
| Recent SOTA | Baseline-C [xx] | TKDE'25 | <u>0.7795 ± 0.0014</u> | <u>0.7185 ± 0.0013</u> | <u>0.7540 ± 0.0015</u> | <u>0.6815 ± 0.0014</u> | <u>0.7288 ± 0.0016</u> | <u>0.3412</u> |
| **Ours** | **[MethodName]** | **Ours** | **0.8162 ± 0.0011*** | **0.7548 ± 0.0010*** | **0.7894 ± 0.0012*** | **0.7180 ± 0.0011*** | **0.7655 ± 0.0013*** | **0.3085*** |
| — | *% Improv.* | — | *+4.71%* | *+5.05%* | *+4.70%* | *+5.36%* | *+5.04%* | *+9.58%* |

#### （3）消融实验表骨架（`TABLE IV`）
> **TABLE IV**  
> ABLATION STUDY OF KEY COMPONENTS IN [METHODNAME] ON DATASET 1 AND DATASET 2.

| Variant | Dataset 1: Metric-1 ↑ | Metric-2 ↑ | Dataset 2: Metric-1 ↑ | Metric-2 ↑ | Inference Time (ms) ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **w/o Module 1** | 0.7840 (-3.95%) | 0.7210 (-4.48%) | 0.7582 (-3.95%) | 0.6850 (-4.60%) | 11.4 |
| **w/o Module 2** | 0.7935 (-2.78%) | 0.7325 (-2.95%) | 0.7690 (-2.58%) | 0.6968 (-2.95%) | 10.9 |
| **w/o Aux Loss $\mathcal{L}_{\text{reg}}$** | <u>0.8048 (-1.40%)</u> | <u>0.7436 (-1.48%)</u> | <u>0.7785 (-1.38%)</u> | <u>0.7072 (-1.50%)</u> | 12.1 |
| **[MethodName] (Full)** | **0.8162** | **0.7548** | **0.7894** | **0.7180** | **12.1** |

### 4. 自包含图注（Caption）与“四步归因讨论段”模板
- **架构图 Caption（目标 28–36 词）**：
  > `Fig. 2. Overall framework of [MethodName]. (a) [Module 1] encodes [X] via Eqs. (2)–(5) to mitigate [Root Cause 1]. (b) [Module 2] performs [key operation] via Eqs. (7)–(10) to resolve [Root Cause 2] with linear complexity.`
- **可扩展性图 Caption**：
  > `Fig. 5. Scalability and efficiency comparison across varying data scales (20%–100% of edges) on Dataset 3. (a) Training/query runtime (log scale); (b) Peak memory footprint (GB). [MethodName] exhibits near-linear growth.`
- **每张表/图通用“四步结果归因讨论段”**：
  ```text
  [Step 1 核心发现] Table III summarizes the overall comparison across all benchmarks, showing that [MethodName] consistently achieves the best performance on every metric (p < 0.05).
  [Step 2 关键数字锚定] Specifically, [MethodName] outperforms the strongest baseline [Baseline-C] by +4.71%–5.04% on Metric-1 and reduces error by 9.58% on the largest Dataset 3.
  [Step 3 数据结构与机制归因] We attribute this consistent margin to two factors: (i) unlike [Baseline-B] which overlooks [Root Cause 1], [Module 1] explicitly models [Structural Property], yielding larger gains on sparser/larger datasets; and (ii) [Module 2] prevents [Failure Mode 2], as further corroborated by the 3.95% drop when removing Module 1 in Table IV.
  [Step 4 权衡/边界洞察] Notably, while [Baseline-C] runs slightly faster on small datasets, Fig. 5 confirms that [MethodName] scales near-linearly and achieves 3.4× lower latency once the scale exceeds 1M edges.
  ```

---

## 八、Section 5（或 Section 2）. RELATED WORK（相关工作模板｜80.5% 独立设节！）

> **位置选择**：可置于 **`Section 2`**（经典前置格局）或 **`Section 5`（紧邻 Conclusion 之前，KDD/VLDB/TKDE 热门后置格局）**！

```text
5 RELATED WORK

5.1 [主线 1：目标任务主流范式，如 LLM-Empowered Recommender Systems / Streaming Graph Counting]
Existing studies on [Task] can be broadly categorized into [two/three] lines of research: [Line 1] [23]–[26] and [Line 2] [27]–[31]. Early [Line 1] works ... However, they suffer from [limitation 1]. Recently, [Line 2] methods such as [Method A] [28] and [Method B] [30] have explored ... Nevertheless, they still [concrete shared bottleneck]. Different from these works, our [MethodName] explicitly [clear differentiation sentence!].

5.2 [主线 2：核心支撑技术，如 Test-Time Adaptation / Contrastive Graph Learning / Hybrid Vector Indexing]
[严格执行“总起分类 → 代表作脉络（含近年 KDD/VLDB/TKDE 工作）→ 共性短板 → 末句划清与本文本质区别”四步曲。]
```

---

## 九、Section 6. CONCLUSION（结论模板｜目标 130–215 词，6–8 句，严禁照抄摘要！）

```text
6 CONCLUSION

In this article, we investigated the critical challenge of [Core Scientific Problem] in [Task/Domain] and proposed [MethodName], a [core positioning] framework. By integrating [Module 1] to address [Root Cause 1] and [Module 2] to resolve [Root Cause 2], [MethodName] effectively achieves [key trade-off breakthrough] while maintaining [linear complexity / theoretical guarantee]. Both theoretical analysis and extensive RQ-driven experiments across [N] real-world datasets verified that [MethodName] consistently surpasses state-of-the-art baselines in effectiveness, efficiency, and scalability. Furthermore, our ablation and sensitivity analyses revealed that [1句升华核心科学洞见]. Despite these promising results, [MethodName] currently [1句诚实交代已知边界或局限，如 assumes static schema / incurs extra pre-processing for cold-start side features]. In future work, we plan to extend this framework toward [具体技术延伸方向 1，如 continual streaming adaptation under non-stationary drift] and explore [具体方向 2，如 hardware-aware distributed deployment on billion-scale graphs].
```

---

## 十、IEEE TKDE 投稿前“30 条逻辑与写作红线自检清单”（改稿必刷！）

每次定稿或大修一篇拟投 IEEE TKDE 的论文前，请逐条打勾核验：

### A. 科学问题与逻辑闭环（1–8）
- [ ] **1. 直击真实数据/系统瓶颈**：核心痛点是否根植于真实数据/知识结构问题（稀疏、异构、冷启动、OOD 漂移、重复流边、公平性、可扩展性），而非空泛的“精度不够高”？
- [ ] **2. 痛点与模块严格 1-to-1**：引言解剖的 2–3 个痛点根因，是否与方法论的核心模块及消融变体**严格一一对应**，无多余缝合模块？
- [ ] **3. Fig. 1 强力实证/概念钩子**：Fig. 1 是否在第 1 页 5 秒内让审稿人看清旧方法为何失效或本文核心洞见？
- [ ] **4. 形式化定义无歧义**：是否包含正式的 `Definition 1` 与 `Problem 1`，清晰界定输入、输出、目标函数与系统约束？
- [ ] **5. 零过度吹嘘（No Overclaiming）**：已删去无证据支撑的 `first ever`、`completely solves`、`always optimal` 等绝对化表述？
- [ ] **6. 子流派定位清晰**：已明确属于流派 A（数据挖掘/推荐/图/时序/LLM-Data）还是流派 B（数据库/索引/流式图算法），并匹配对应理论与实证标配？
- [ ] **7. 五处口径 100% 一致**：摘要、引言贡献、方法模块、RQ 实验、结论五处的声称范围与核心结论是否完全对齐？
- [ ] **8. 诚实边界与局限**：是否在 Discussion 或 Conclusion 客观交代了 1–2 个真实局限及有深度的 Future Work？

### B. 门面、篇幅与章节骨架（9–16）
- [ ] **9. 严守 14 页黄金预算**：常规研究论文双栏排版是否精准控制在 **12–14 页（约 9,800–13,000 词）**，紧凑高密度不灌水？
- [ ] **10. 题目精炼合规**：**8–12 个英文词**，符合 IEEE Title Case，无 `Study on / Research on`，末尾无句号？
- [ ] **11. 摘要精准 200 词**：单一自然段 **180–230 词（8–10 句）**，无文献引用 `[1]`、无复杂公式，未堆砌零碎小数点，缩写首次出现已拼全称？
- [ ] **12. Index Terms 精准 4–5 个**：覆盖领域大类+细分任务+核心技术+特色机制，逗号分隔、末尾加句号？
- [ ] **13. 引言厚实有深度**：词数在 **1,100–1,700 词**区间，含范式演进、编号痛点解剖与清晰方法直觉（已删去占空间的“全文结构导读套话”）？
- [ ] **14. 贡献列表精悍有力**：显式列出 **3 条或 4 条** 核心贡献（问题洞察 + 核心机制 + 理论/复杂度 + 多数据集实证）？
- [ ] **15. Related Work 格局清晰**：已明确选择前置（Section 2）或后置（Conclusion 前）独立成节，且每个小节结尾均有划清与本文本质区别的转折句？
- [ ] **16. Conclusion 非摘要复读**：130–215 词（6–8 句），过去时总结机制洞见与未来方向，未照搬摘要句式？

### C. 方法论、复杂度、RQ 实验、图表配色与文献（17–30）
- [ ] **17. 符号表与符号零漏洞**：复杂符号体系已配 `TABLE I: SUMMARY OF MAIN NOTATIONS`；编号公式约 **10–21 个**，所有首次出现的符号均紧接定义？
- [ ] **18. 伪代码框可复现**：复杂训练/推理/索引/采样流程已配结构清晰的 **`Algorithm 1` 伪代码块**（58.2% TKDE 标配）？
- [ ] **19. 必含 Big-O 复杂度分析**：已在方法论专设 **`Complexity Analysis`** 小节（70.0% TKDE 硬门槛！），明确给出时间/空间复杂度并与基线对比？
- [ ] **20. 理论保证锦上添花**：流派 B 算法或涉及无偏性/方差界/收敛性/公平性的论文，是否给出了严谨的 `Theorem / Proposition` 与 `Proof`？
- [ ] **21. 实验由 RQ1–RQ4 清晰统领**：是否显式提出 RQ1（效果）、RQ2（消融/机制）、RQ3（效率/可扩展性）、RQ4（超参/案例）并逐节精准作答？
- [ ] **22. 数据集广度与切分防泄露**：至少 **3–6 个**（算法类 5–11 个）真实公开基准并附 `Dataset Statistics` 表；时序/推荐严格按时间切分，零未来泄露？
- [ ] **23. 对比基线够新够强**：包含近 1–2 年发表于 **KDD / VLDB / SIGMOD / WWW / SIGIR / NeurIPS / TKDE** 的最新最强 SOTA，且同环境公平调优？
- [ ] **24. 统计显著性与方差达标**：主对比表已报 `mean ± std`（多次随机种子）、最优加粗+次优下划线、`↑/↓` 箭头、`% Improv.` 相对提升行及 **`*` 显著性检验（$p<0.05$）**？
- [ ] **25. 可扩展性实测铁证**：已实测并绘制随数据规模增长的运行时间（对数刻度）/显存/吞吐量曲线，与理论 Big-O 复杂度相互印证？
- [ ] **26. 结果讨论拒绝念数字**：每张表/图均严格写出“核心论断 → 精准增益数字 → 数据结构机制归因 → 消融/可视化交叉呼应”？
- [ ] **27. 架构图遵循 TKDE 柔雅配色**：使用实测低饱和粉彩填充（如 `#FCE49C`、`#DCECF4`、`#C4E4B4`、`#FCCCCC`）配清晰细边框，绝无刺眼荧光纯色？
- [ ] **28. 曲线图高对比 & 矢量高清**：Ours 用高对比绯红（`#D4242C`）或经典学术蓝（`#1C74B4`）加粗线+醒目 Marker，全部导出内嵌字体的矢量 `.pdf`，图注自包含约 **30–35 词**？
- [ ] **29. 代码与复现声明到位**：已写明软硬件配置与超参搜索空间，并附开源 GitHub 链接（全库 62.3% 标配）？
- [ ] **30. 参考文献体量、时效与社区配比达标**：总量 **50–75 篇**，**近 3 年 ≥38%、近 5 年 ≥60%**，均衡涵盖 KDD/VLDB/SIGMOD/WWW/ICDE/NeurIPS 及 **8–15 篇近年 *IEEE TKDE* 本刊文献**，无裸 `[12]` 作主语，已发表 arXiv 均已更新正式刊源！
