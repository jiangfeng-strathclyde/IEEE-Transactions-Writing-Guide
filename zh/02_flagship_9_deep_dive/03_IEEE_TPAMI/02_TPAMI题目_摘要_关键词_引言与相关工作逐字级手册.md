# IEEE TPAMI 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标、结构比例、高频句首与真刊逐字案例，均严格来自 ``03_IEEE_TPAMI/papers/`` *(公开版略)* 内 **219 篇已核验 IEEE TPAMI 全文（100% 为 2024–2026 年论文）** 的自动化精准解析与标杆精读，零臆造、可直接对标。

---

## 第一部分：题目（Title）——为什么 TPAMI 偏爱“9 词重剑标题”？

如果把普通工程期刊的题目比作“说明书”（动辄 13–16 词，生怕漏掉一个限定定语），那么 **IEEE TPAMI 的题目就是“教科书封面”——极度精炼、朗朗上口、极具品牌辨识度**。

### 1. 精确字数统计（n = 219）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 3 词 | 6 词 | **8 词** | **9.0 词** | 9.1 词 | **10 词** | 12 词 | 18 词 |

- **TPAMI 标题黄金铁律**：严格控制在 **7–11 个英文实词**（双栏排布刚好 **1–1.5 行**，干净利落！超过 14 词在 TPAMI 中非常罕见，会显得像堆砌修饰语的普通工程稿）。
- **冒号使用率**：高达 **68.0%（149/219 篇）**！超过三分之二的 TPAMI 论文都用冒号 `:` 分隔“品牌名/主题”与“核心价值定位”。

### 2. 219 篇总结出的“6 大起名范式”与真实范例

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（来自本库 219 篇） | 适用流派 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **品牌缩写名 + 冒号 + 精炼副标题** | **112 篇 (51.1%)** | `[BrandName / V2 / ++]: [核心原理/动词短语] for [任务]` | • `Otter: A Multi-Modal Model With In-Context Instruction Tuning` (8词)<br>• `Mini-Gemini: Mining the Potential of Multi-Modality Vision Language Models` (9词)<br>• `YOLO-MS: Rethinking Multi-Scale Representation Learning for Real-Time Object Detection` (9词)<br>• `Octree-GS: Towards Consistent Real-Time Rendering With LOD-Structured 3D Gaussians` (9词)<br>• `SpectralGPT: Spectral Remote Sensing Foundation Model` (6词)<br>• `UniDepthV2: Universal Monocular Metric Depth Estimation Made Simpler` (8词) | **流派 A & B 绝对首选！** 极利于打造同行口口相传的经典 IP（会议扩展版常带 `V2` 或 `++`） |
| **2** | **双段冒号结构（非缩写名）** | **37 篇 (16.9%)** | `[研究领域/主张]: [A Survey / 核心挑战与视角]` | • `Foundation Models Defining a New Era in Vision: A Survey and Outlook` (12词)<br>• `Diffusion Model-Based Image Editing: A Survey` (6词)<br>• `End-to-End Autonomous Driving: Challenges and Frontiers` (6词)<br>• `Beyond Fixed False Discovery Rates: Post-Hoc Conformal Selection With E-Variables` (10词) | **流派 D（权威综述）标配**，以及提出颠覆性主张的**流派 C（理论）**论文 |
| **3** | **方法/机理 + `for` + 任务/领域** | **36 篇 (16.4%)** | `[核心原理/表征机制] for [通用任务或领域]` | • `Frequency-Aware Feature Fusion for Dense Image Prediction` (7词)<br>• `Learning Without Forgetting for Vision-Language Models` (6词)<br>• `Pixel-Inconsistency Modeling for Image Manipulation Localization` (6词)<br>• `Reliable Representation Learning for Incomplete Multi-View Missing Multi-Label Classification` (9词) | 不强行造词、靠**原理本身直击人心**的高级写法 |
| **4** | **极简复合名词短语（无冒号无介词）** | **15 篇 (6.8%)** | `[核心动作/限定词 + 概念或任务]` | • `Demystifying Chains, Trees, and Graphs of Thoughts` (7词)<br>• `Referring Camouflaged Object Detection` (4词)<br>• `Instruction-Guided Scene Text Recognition` (4词)<br>• `Compositional Physical Reasoning of Objects and Events From Videos` (9词) | 仅当你在**定义一个全新任务**或**深度解构大概念**时使用，极简霸气 |
| **5** | **概念宣言 / 反思 / 展望型** | **10 篇 (4.6%)** | `Towards / Rethinking / Exploring [宏大方向]...` | • `Towards Universal Modal Tracking With Online Dense Temporal Token Learning` (10词)<br>• `Towards Accurate Post-Training Quantization of Vision Transformers via Error Reduction` (10词)<br>• `Rethinking Efficient and Effective Point-Based Networks for Event Camera Classification and Regression` (12词) | 适合**反思范式、统一多模态或指明长期趋势**的重量级工作 |
| **6** | **任务 + `via / with` + 机制** | **9 篇 (4.1%)** | `[核心任务] via/with [精准数学或架构机制]` | • `Scaling Spike-Driven Transformer With Efficient Spike Firing Approximation Training` (9词)<br>• `Distributional Soft Actor-Critic With Three Refinements` (6词)<br>• `Continual Action Quality Assessment via Adaptive Manifold-Aligned Graph Regularization` (9词) | 当你的机制简洁有力（1–2 个清晰关键词）时十分优雅 |

### 3. TPAMI 标题逐字避坑铁律
1. **动名词提气法**：观察本库高频优秀副标题，极爱用富有力量感与思考深度的动名词开头——`Rethinking ...`、`Mining ...`、`Taming ...`、`Pushing the Limit of ...`、`Towards ...`、`Demystifying ...`、`Scaling ...`、`Beyond ...`，瞬间拉高学术格调。
2. **绝不堆砌空洞自夸词**：切忌写成 `A Novel, Efficient, Accurate, and Robust Deep Learning Network for...`——TPAMI 审稿人极反感廉价修饰语！
3. **大小写与标点**：严格遵循 IEEE Title Case（所有实词和 ≥4 字母介词如 `With`、`From`、`Into`、`Towards` 首字母大写；冠词及 `in, on, of, for, to, via, and` 小写；冒号后首词必大写；末尾无句号 `.`）。

---

## 第二部分：摘要（Abstract）——208 词里如何装下“殿堂级说服力”？

### 1. 218 篇 TPAMI 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | TPAMI 专属深度解读 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 165 词 | **188 词** | **208.0 词** | 215.5 词 | **236 词** | 271 词 | **最佳靶心：190–235 词**（严格单一自然段，IEEE 官方强烈建议 ~200 词，无文献引用 `[1]`） |
| **总句数** | 7 句 | **8 句** | **9.0 句** | 9.5 句 | **11 句** | 12 句 | **最佳靶心：8–10 句**，每句约 21–25 词，逻辑密度极高 |
| **写细碎具体百分点比例** | — | — | **4.6%** | — | — | — | **★ 重大实证反差！** 不同于普通工程期刊动辄在摘要报 `+0.83% mIoU`，**95.4% 的 TPAMI 摘要不堆砌琐碎百分点**，而是突出**跨任务广度、理论最优界（如 $O(\epsilon^{-3.5})$）、数量级突破（如 100× 压缩 / 1600 万图像 / 排名第一）**！ |
| **摘要末句附代码/主页 URL 比例** | — | — | **47.7%** | — | — | — | **近一半（104/218 篇）** 直接在摘要最后一句放 GitHub / 项目主页链接（全文开源率高达 **68.5%**） |

### 2. 逐句级解剖：TPAMI 摘要 S1 → S9 的“每一句话目的”（基于 218 篇逐句功能统计）

| 句位 | 本句的唯一逻辑使命 | 218 篇实证占比特征 | 218 篇真刊高频句首模板（直接套用！） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定基础性任务背景与核心价值** | **67.0% (146/218)** 为背景与价值；15.1% 直接以痛点开局 | • `[Fundamental Task] is crucial for / aims to [Core Goal].`<br>• `Despite recent advancements in [Paradigm], [Key Bottleneck] restricts their broader applicability.` |
| **S2** | **切换至现有主流范式 & 抛出一针见血的核心局限** | **46.8% (102/218)** 直接给痛点/挑战；**44.0% (96/218)** 交代现有范式铺垫 | • `However, most existing works suffer from / focus on [Limitation 1], resulting in [Failure].`<br>• `While [Paradigm A] excels at [Strength], it struggles in / overlooks [Fundamental Gap].` |
| **S3** | **深化第二层根因 或 正式推出本文核心方案/统一原理** | 43.6% 进入机制/理论；**29.8% 正式提出方案**；24.8% 深化痛点 2 | • `In this paper / work, we propose [MethodName], a [general/unified/simple] framework for [Task].`（**全库最高频句首：`In this paper, we` 39 次 + `In this work, we` 16 次！**）<br>• `To bridge this gap / To address these challenges / To this end, we introduce...`（合计高频 48 次！） |
| **S4** | **点破总体统一思路 / 展开核心机制 1** | **50.5%** 展开核心技术机制；34.4% 承接方案提出 | • `Specifically, [MethodName] first [Core Mechanism 1] to explicitly address [Root Cause 1].`<br>• `Building upon these observations, we design [Component 1], which...` |
| **S5** | **展开核心机制 2（对应根因 2）** | **61.5% (134/218)** 集中阐述技术机制或理论结果 | • `Furthermore / Additionally, we introduce [Component 2] to [exact mathematical/structural action].`<br>• `For [Sub-problem 2], we propose a [Joint/Adaptive Module] that...` |
| **S6** | **展开核心机制 3 / 理论保证 / 规模化数据或下游通用性** | **65.1% (142/218)** 持续深化技术机制、定理结论或扩展能力 | • `Besides, we prove that [MethodName] achieves [Theoretical Guarantee / Complexity Bound].`<br>• `Equipped with these modules, [MethodName] can be trained on [Scale] / applied to [Multi-Tasks].` |
| **S7** | **凝练系统级协同优势 或 开启实验验证** | 57.3% 收束技术机理；16.5% 切入实验验证 | • `With [MethodName], we facilitate various downstream applications, including [App 1] and [App 2].` |
| **S8（倒数第 2 句）** | **跨任务 / 多基准实验战绩与泛化证明** | 倒数第 2 句是实验验证最高频区（**31.2%**，无代码链接时落至末句） | • `Extensive experiments across [N benchmarks / diverse tasks] demonstrate that [MethodName] consistently outperforms state-of-the-art methods [with landmark edge].`（**全库第一实验句首：`Extensive experiments demonstrate/show...`！**） |
| **S9（末句）** | **开源代码/项目页链接 或 领域影响升华** | **46.8% (102/218)** 末句为代码/资源开源链接！23.4% 为机制收束，16.5% 为实验结论 | • `The code is publicly available at https://github.com/xxx/xxx.`<br>• `Our project webpage and code are available at https://xxx.github.io/xxx/.` |

### 3. 真刊逐句解剖示范：`FreqFusion`（IEEE TPAMI 2024，`TPAMI_217`，189 词，10 句，教科书级典范！）

> - **【S1 宏大任务需求】** *Dense image prediction tasks demand features with strong category information and precise spatial boundary details at high resolution.*（一语点破密集预测的本质矛盾：高语义 + 精边界！）
> - **【S2 主流做法铺垫】** *To achieve this, modern hierarchical models often utilize feature fusion, directly adding upsampled coarse features from deep layers and high-resolution features from lower levels.*
> - **【S3 显微诊断根因 1】** *In this paper, we observe rapid variations in fused feature values within objects, resulting in intra-category inconsistency due to disturbed high-frequency features.*（频域诊断第一刀：类内高频干扰！）
> - **【S4 显微诊断根因 2】** *Additionally, blurred boundaries in fused features lack accurate high frequency, leading to boundary displacement.*（频域诊断第二刀：边缘高频缺失！）
> - **【S5 推出统一框架】** *Building upon these observations, we propose Frequency-Aware Feature Fusion (FreqFusion), integrating an Adaptive Low-Pass Filter (ALPF) generator, an offset generator, and an Adaptive High-Pass Filter (AHPF) generator.*（因果丝滑到极致！）
> - **【S6 机制 1 对应根因 1】** *The ALPF generator predicts spatially-variant low-pass filters to attenuate high-frequency components within objects, reducing intra-class inconsistency during upsampling.*
> - **【S7 机制 2+3 对应根因 2】** *The offset generator refines large inconsistent features and thin boundaries by replacing inconsistent features with more consistent ones through resampling, while the AHPF generator enhances high-frequency detailed boundary information lost during downsampling.*
> - **【S8 机理可视化验证】** *Comprehensive visualization and quantitative analysis demonstrate that FreqFusion effectively improves feature consistency and sharpens object boundaries.*
> - **【S9 跨任务实验战绩】** *Extensive experiments across various dense prediction tasks confirm its effectiveness.*（注意：不写琐碎的 `+0.6% mIoU`，而是强调 **across various dense prediction tasks** 的通用威严！）
> - **【S10 开源代码收尾】** *The code is made publicly available at https://github.com/ying-fu/FreqFusion.*

---

## 第三部分：关键词（Index Terms）——IEEE Computer Society 风格与选词策略

在 IEEE TPAMI 投稿界面（ScholarOne）及官方 `IEEEtran` 计算机学会模板（`compsoc` 选项）中，`Index Terms` 直接用于匹配细分领域副主编（AE）与同行审稿人，并常以 **`✦`** 菱形符与正文分隔。

### 1. 精确统计（n = 191）
- **数量分布**：中位数 **4.0 个**，均值 **4.5 个**，黄金区间 **4–5 个**（常规 P10–P90 为 3–7 个；综述有时放 7–12 个，常规研究论文严格选 **4–5 个** 最干练）。
- **排版格式**：
  - 模板：`Index Terms—Monocular metric depth estimation, surface normal estimation, 3D scene shape estimation.`
  - 预印本中按严格字母序仅占 **8.8%**，但进入 IEEE TPAMI 终稿排版阶段，官方推荐尽量使用规范的 IEEE Taxonomy 术语并按规范字母序整理（首词首字母大写，逗号分隔，末尾句号 `.`）。

### 2. “4 层黄金选词法”（4–5 个词精准锁死审稿人）
1. **核心学科/任务层（1–2 个）**：标定你在 CV/ML/PR 的主战场（如 `semantic segmentation`, `object detection`, `novel view synthesis`, `continual learning`, `image restoration`, `autonomous driving`）；
2. **基础范式/模型底座层（1 个）**：标定方法学流派（如 `foundation model`, `diffusion models`, `vision-language model`, `3D Gaussian splatting`, `graph neural networks`, `self-supervised learning`, `representation learning`）；
3. **细分核心机制/理论层（1–2 个）**：体现本文独特技术标签（如 `in-context learning`, `feature fusion`, `conformal selection`, `e-variables`, `adaptive optimizer`, `catastrophic forgetting`）；
4. **若为综述/基准必加（1 个）**：`survey` 或 `benchmark`。

- **219 篇高频词风向标（2024–2026 TPAMI 最热词汇）**：`diffusion model(s)` (14)、`deep learning` (10)、`large language models` (7)、`semantic segmentation` (7)、`representation learning` (7)、`object detection` (6)、`foundation model` (6)、`continual learning` (5)、`autonomous driving` (5)、`novel view synthesis` (4)、`3d gaussian splatting` (4)、`image restoration` (4)、`graph neural networks` (4)、`vision-language model` (4)、`few-shot learning` (4)、`transfer learning` (4)、`point cloud` (4)、`neural rendering` (4)、`unsupervised learning` (4)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）深度架构指南

### 1. 硬核实证答案：TPAMI 的 Introduction 和 Related Work 到底分不分开？

基于 93 篇清晰解析出一级章节树的 TPAMI 全文统计，结论极其一边倒：

| 章节结构模式 | 占比 | 典型章节流向 | TPAMI 审稿人心理预期 |
| :--- | :---: | :--- | :--- |
| **模式 A（压倒性主流）：独立 `2 RELATED WORK`** | **78.5%** | `1 Introduction → 2 Related Work → 3 Methodology → 4 Experiments → (5 Discussion) → 6 Conclusion` | **TPAMI 的绝对默认标准！**（69 篇标题为 `RELATED WORK` / `RELATED WORKS`）。TPAMI 期望作者展示对整个学科演进的** encyclopedic（百科全书级）**驾驭，这必须靠独立、分多条主线的 Related Work 来承载！ |
| **模式 B：合并入 Introduction，第 2 节直接进方法/理论** | **18.3%** | `1 Introduction → 2 Proposed Method / Theory → 3 Experiments → 4 Conclusion` | 仅适合极少数高度聚焦的**纯数学/统计理论推导型**论文或非传统综述结构。 |
| **模式 C：第 2 节先写 `Preliminaries / Formulation`** | **3.2%** | `1 Introduction → 2 Preliminaries → 3 Related Work / Method → 4 Experiments → 5 Conclusion` | 适合涉及较多前置数学定义（如保形预测 e-变量、群等变、离散表征、元学习基础符号）的论文。 |

> **关键排版差异提示**：IEEE TPAMI 属于 IEEE Computer Society（使用 `\documentclass[10pt,journal,compsoc]{IEEEtran}`），其一级节编号常见为**阿拉伯数字 `1 INTRODUCTION`、`2 RELATED WORK`**（部分作者投稿版也用罗马数字 `I. INTRODUCTION`、`II. RELATED WORK`，投稿均接受，录用后按 `compsoc` 模板统一）。

---

### 2. TPAMI 引言（Introduction）逐段蓝图（中位数 1,627 词，约 1.8–2.5 页！）

**极重要发现**：TPAMI 的 Introduction 中位数高达 **1,627 词**（Q1–Q3 为 **1,197–1,717 词**），比一般工程顶刊（约 1,100 词）足足厚实 **40%**！为什么这么长？因为 TPAMI 引言不仅要讲背景和痛点，还要容纳 **Fig. 1 概念/雷达/对比大图**、**深度机理诊断**、以及（如果是扩展版）**详细的顶会差异声明段**！

推荐采用 **6 段黄金骨架**：

- **第 1 段：学科高度背景 + 任务定义 + 现实/通用意义（180–240 词）**
  - 站位要高！从 CV / ML / PR 的基础科学挑战切入（如视觉理解、度量 3D 重建、通用表征、非凸优化），简洁定义任务，给出 4–8 篇奠基性文献引用 `[1]–[8]`。
- **第 2 段：主流范式演进脉络（220–280 词）**
  - 用俯瞰视角将前人方法归为 2–3 代范式（如传统回归 → 仿射不变深度 → 基础模型；或传统固定 FDR → 在线保形选择），客观肯定每代里程碑，但顺势引出尚未攻克的深水区。
- **第 3 段：核心痛点的“深度机理诊断” + Fig. 1 震撼登场（350–450 词，全引言灵魂！）**
  - 结合你的 **Fig. 1**（如 `Metric3D v2` 的 16 基准雷达图、`Hyper-YOLO` 的 COCO 参数-精度前沿图、`FreqFusion` 的频域不一致与边界偏移诊断图、`Mini-Gemini` 的多任务能力全景图），把现有范式失效的 **2–3 个底层根因**讲得透彻淋漓。
  - **强建议**：若有两个及以上核心瓶颈，用 `First, ... Second, ...` 或 `(1) ... (2) ...` 清晰分段或标号，让审稿人一目了然。
- **第 4 段：提出本文统一原理与核心机制（280–350 词）**
  - 亮出核心洞见（`Our key insight is...` / `To overcome these limitations, we propose [MethodName]...`），用清晰直觉（不堆砌大段公式）把 2–3 个核心模块如何严丝合缝地击穿第 3 段根因讲明白，并点出跨任务/跨领域的通用性。
- **第 5 段（★ 流派 B 顶会扩展版专属必写段！200–300 词）：会议版回顾与实质性期刊扩展声明**
  - **这是 TPAMI 扩展稿能否过初审的生命线！** 必须极其坦诚、自信且条理分明地写出两件事：① 一句话交代前作发表会议（如 CVPR'23 / ECCV'24）及其核心贡献；② **逐条列出本次 TPAMI 期刊版相较于会议版的实质性新贡献**（架构简化/升级、新理论证明、新任务扩展、跨骨干/大基准深度剖析）。
  - **本库 3 段真实 TPAMI 满分范本（直接照学！）**：
    - `TPAMI_013 (UniDepthV2, 2025)`：*"A preliminary version of this work has appeared in CVPR ... Compared to the aforementioned conference version, this article makes the following additional contributions: 1) A revisited architectural design ... which makes UniDepthV2 simpler, substantially more efficient in computation time and parameters, and at the same time more accurate than UniDepth..."*
    - `TPAMI_034 (HAC++, 2025)`：*"This paper is an extension of our ECCV'2024 work, HAC [21]. By revisiting the original design and incorporating more advanced techniques, we have significantly enhanced its performance. Moreover, this paper offers a comprehensive analysis of the proposed approach."*
    - `TPAMI_019 (UniMatch V2, 2025)`：*"This work greatly updates our CVPR'23 work UniMatch V1 [1], with multiple new contributions: (1) We re-evaluate UniMatch V1 ... with DINOv2. (2) We simplify V1 by fusing its feature-level and input-level augmentations into a single learnable stream... (3) We conduct extensive experiments, including..."*
- **第 6 段：显式贡献列表 Contributions（220–320 词）**
  - **结构导读段提醒**：本库统计显示，仅有 **8.3%** 的近年 TPAMI 论文在引言最后写 `The remainder of this paper is organized as follows...`！除非你的文章结构非常特殊（如复杂理论分多节推导或长篇综述），**现代 TPAMI 常规研究论文大可省去这段套话，把宝贵篇幅留给硬核内容！**

---

### 3. Contribution（贡献）怎么写最符合 TPAMI 口味？（218 篇实证规律）

- **使用比例与条数分布**：
  - **41.7%（91/218 篇）** 使用显式圆点（`•`）或编号（`1) 2) 3)`）列表总结贡献；其余论文则将贡献自然融入引言末段或会议扩展声明段中。
  - 在 91 篇显式贡献列表中，条数分布非常宽厚且均衡：**3 条（21 篇，23.1%）、4 条（24 篇，26.4%）、5 条（22 篇，24.2%）、6 条（24 篇，26.4%）**！
  - **黄金实操建议**：常规研究论文推荐 **3–4 条**（精炼聚焦，如本库 `TPAMI_022 PROOF`、`TPAMI_034 HAC++`、`TPAMI_057 PointGST`、`TPAMI_062 UM-ODTrack` 均采用高质量 **3 条**）；大型基础模型、新基准+方法联合论文或顶会扩展版可写 **4–5 条**（把新数据集/开源生态或会议扩展增量单独凸显）。
- **TPAMI 顶级贡献句式（源自本库 `verbatims.txt` 真刊实录）**：
  1. **总框架/范式定位（第 1 条）**：*"To the best of our knowledge, we offer the first universal ... model (`UM-ODTrack`)."* / *"We propose a general framework that enables ... without catastrophic forgetting (`PROOF`)."*
  2. **核心机制/理论原理（第 2–3 条）**：*"We design a novel [Module 1] to ... and a [Module 2] to ... (`PROOF`)."* / *"We divide the update gradient of value distribution into two parts: (a) ... and (b) ... (`DSAC-T`, `TPAMI_030`)."* / *"We introduce a birth-death process ... and determine the steady state through both theoretical and experimental analyses (`TPAMI_056`)."*
  3. **多基准通吃与通用性实证（末条）**：*"PROOF achieves state-of-the-art performance on nine benchmark datasets and a non-overlapping dataset. Benefiting from its universality, PROOF also shows strong performance on continual cross-modal retrieval tasks (`TPAMI_022`)."*

---

### 4. `2 RELATED WORK`：如何写出 TPAMI 审稿人叹服的“百科级综述视野”？

TPAMI 参考文献中位数高达 **88 篇**（常规论文中位 **81 篇**），其中绝大部分都沉淀在独立设置的 **`2 RELATED WORK`（通常 1,000–1,600 词，拆为 2–4 个子节 `2.1 / 2.2 / 2.3 / 2.4`）** 里！

**绝对大忌**：写成按年份堆叠的流水账（“A did X. B did Y. C did Z.”），或者只引 2021 年以前的老文章、漏掉近两年 CVPR/ICCV/ECCV/NeurIPS/TPAMI 的直接竞品（**审稿人本人大概率就是你漏引的那篇近两年竞品的作者！**）。

**TPAMI 顶级 Related Work 四步构建法**：
1. **构建正交分类树（Multi-Taxonomy Organization）**：
   - `2.1 [核心任务演进]`：把本领域方法按底层范式划成 2–3 派（例如：传统非学习派 → 单任务深度学习派 → 基础模型/零样本派）；
   - `2.2 [所依托的关键底层技术]`：例如 `Vision-Language Model Tuning`、`3D Gaussian Splatting Compression`、`Conformal Prediction & E-Variables`；
   - `2.3 [最接近的直接竞品或交叉机制]`：专门单列一小节直面与你最相似的工作（如 `Frequency-Domain Learning in Vision` 或 `In-Context Learning in MLLMs`），**主动对比而不是假装看不见**！
2. **每小节严格遵循“分类 → 脉络代表 → 共性瓶颈 → 与本文本质差异”**：
   - 开头给宏观分类句：`Existing research on [Topic] can be broadly categorized into [Group A], [Group B], and [Group C].`
   - 中间按逻辑脉络而非时间流水账评述代表作，**密集覆盖近 3 年（占全篇文献 ~45%）CVPR / ICCV / ECCV / NeurIPS / ICML / ICLR / TPAMI 顶会顶刊**；
   - 结尾**必须用 1–2 句锋利收束回本文**：`Unlike these methods that rely on [Limitation], our [MethodName] ...`，让审稿人看完每个小节都明确记住“为什么现有这几十篇工作都不能替代你”。
3. **高级加分项（适合范式对比复杂的论文）**：在 `2 Related Work` 中放一张 **概念属性对比小表（Taxonomy Comparison Table）**，列出 6–10 个经典范式与本文在 `Zero-Shot / Metric Scale / Linear Complexity / Multi-Task / Theory Guarantee` 等维度上的 `✓ / ✗` 对比，5 秒立分高下！

---

> **下一篇衔接**：门面和综述视野立稳之后，真正决定论文能否经得起 TPAMI 审稿人三轮拷问的，是方法论的数学/理论深度、跨任务实验的严密性、10 图 8 表的构建规范、以及 53 篇真刊实测矢量配色方案。请继续阅读 [`03_TPAMI方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md`](./03_TPAMI方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md)。
