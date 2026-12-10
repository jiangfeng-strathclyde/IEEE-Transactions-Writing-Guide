# IEEE TGRS 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标均来自 ``06_IEEE_TGRS/papers/`` *(公开版略)* 内 **260 篇已核验 IEEE TGRS 全文（98.1% 为 2024–2026 年论文）** 的逐篇解析统计，并结合 20 篇跨方向标杆论文逐字精读提炼而成。

---

## 第一部分：题目（Title）——字数、起名方式与避坑指南

题目是审稿人和编辑看到的第一行字。一篇 TGRS 论文的题目必须在 **2 秒内** 让读者看清两件事：**你做什么遥感/地学任务** + **你的核心方法/切入机制是什么**。

### 1. 精确字数统计（n = 260）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 4 词 | 8 词 | **10 词** | **11 词** | 11.5 词 | **13 词** | 15 词 | 23 词 |

- **黄金铁律**：把题目严格控制在 **9–14 个英文实词**（双栏排布刚好 **1.5–2 行**，视觉最舒展；超过 16 词就显得啰嗦像句子，少于 6 词则往往过于空泛像书名或综述）。
- **冒号使用率**：**56.5%（147/260 篇）** 的近年 TGRS 论文题目带有冒号 `:`。

### 2. 260 篇总结出的“5 大起名方式”与适用场景

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（来自本库 260 篇） | 适用流派 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **模型缩写名 + 冒号 + 完整说明** | **128 篇 (49.2%)** | `[Acronym]: [核心机制] for [具体任务] in [数据/场景]` | • `MambaHSI: Spatial–Spectral Mamba for Hyperspectral Image Classification` (8词)<br>• `EdgeRefNet: An Edge-Guided Refinement Network for Building Change Detection in Remote Sensing Images` (13词)<br>• `RemoteCLIP: A Vision Language Foundation Model for Remote Sensing` (9词)<br>• `MiM-ISTD: Mamba-in-Mamba for Efficient Infrared Small-Target Detection` (7词) | **流派 A 首选**（DL/视觉/基础模型，极利于同行记忆与引用） |
| **2** | **方法/框架 + `for` + 任务/领域** | **84 篇 (32.3%)** | `[修饰词 + 核心方法/框架] for [具体任务/观测对象]` | • `An Attention-Based Framework With Multistation Information for Earthquake Early Warnings` (10词)<br>• `Unsupervised Deep Learning for Single-Channel Earthquake Data Denoising...` (18词)<br>• `Alternate Iterative Inversion of Acoustic Impedance and Wavelet Based on Sparse Constraints` (12词) | **流派 B 首选**（地球物理/反演/传统信号处理），也适合偏理论的方法 |
| **3** | **任务 + `via / with / using` + 核心机制** | **24 篇 (9.2%)** | `[任务目标] via/with/using [核心机制/物理约束]` | • `Seismic Data Reconstruction via Least-Squares Generative Adversarial Networks With Inverse Interpolation` (11词)<br>• `Boost UAV-Based Object Detection via Scale-Invariant Feature Disentanglement and Adversarial Learning` (11词)<br>• `Infrared Small Target Detection via Nonconvex Weighted Tensor Rank Minimization and Adaptive Spatial–Temporal Modeling` (16词) | 当你的**任务最抓眼球**、方法由 2 个紧耦合机制组成时极其好用 |
| **4** | **双段冒号结构（非缩写名）** | **19 篇 (7.3%)** | `[任务或核心主张]: [数据集/基准/核心方案]` | • `Infrared Small Target Detection in Satellite Videos: A New Dataset and a Novel Recurrent Feature Refinement Framework` (17词)<br>• `Real-World Remote Sensing Image Dehazing: Benchmark and Baseline` (8词)<br>• `Be the Change You Want to See: Revisiting Remote Sensing Change Detection Practices` (13词) | 含**新数据集+新基准**，或**反思/再审视**类文章 |
| **5** | **无介词直述复合名词** | **4 篇 (1.5%)** | `[限定词 + 任务名词短语]` | • `Self-Supervised Seismic Resolution Enhancement` (4词)<br>• `Open-Vocabulary High-Resolution Remote Sensing Image Semantic Segmentation` (7词) | 极简霸气，仅适合提出全新任务定义时使用 |

### 3. 题目格式与逐字避坑规范（IEEE 官方标准）
1. **大小写规则（Title Case）**：所有实词及长度 ≥4 个字母的介词/连词（如 `With`、`From`、`Over`、`Through`）首字母大写；冠词（`a, an, the`）和短介词/连词（`in, on, of, for, to, via, and`）小写，**但冒号后第一个词永远大写**！
2. **缩写规范**：除业内无人不知的缩写（`SAR`, `UAV`, `3D`, `GPR`）外，副标题里尽量写全称（如写 `Hyperspectral Image Classification` 而非 `HSI Classification`），方便检索。
3. **绝对避讳词**：
   - 慎用空洞自夸词：`Novel`、`Effective`、`Efficient`、`Accurate`、`Improved`、`Robust` 不要连着堆砌（尤其是 `A Novel and Effective Method for...` 非常廉价；如果一定要用 `Efficient`，正文必须给出明确的 FLOPs/显存/FPS 提速铁证！）；
   - 不要出现 `Study on...`、`Research on...`、`Analysis of...`（这是中式英语直译“……的研究”，顶刊几乎绝迹！）；
   - 不要以句号 `.` 结尾。

---

## 第二部分：摘要（Abstract）——字数、句数与“每一句话的目的”逐句解剖

摘要不是正文的“缩小复制品”，而是**一篇独立完整的 200 字微型说服论文**。IEEE TGRS 官方建议摘要在 **150–250 词** 之间（单一自然段、无公式、无文献引用编号 `[1]`、所有缩写首次出现必须拼全称）。

### 1. 252 篇 TGRS 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | 实证解读 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 172 词 | **188 词** | **214.5 词** | 222.7 词 | **243 词** | 268 词 | **最佳靶心：200–240 词**（千万别低于 150 词或超过 280 词） |
| **总句数** | 7 句 | **8 句** | **9.0 句** | 9.6 句 | **11 句** | 12 句 | **最佳靶心：8–10 句**，每句约 22–26 词 |
| **含具体量化提升数字比例** | — | — | **26.2%** | — | — | — | 高被引/物理实证类论文越来越爱写 1–2 个最炸裂数字（如 `8× faster`、`+9.14% mRecall`、`+1.95 dB SNR`） |
| **末尾附开源代码/数据集 URL 比例** | — | — | **53.2%** | — | — | — | **超过一半的近年 TGRS 论文直接在摘要最后一句放 GitHub 链接！** |

### 2. 逐句级解剖：摘要的“每一句话到底是什么目的？”

基于对 **252 篇 TGRS 摘要的逐句功能标注**（`S1` 到 `S_last`），我们还原出了 IEEE TGRS 最经典、命中率最高的 **“9 句黄金架构”**（精简版可压缩为 7–8 句，长版可扩展为 10–11 句）：

| 句位 | 这一句话的唯一目的 | 252 篇实证占比特征 | 高频标准句首模板（直接可用） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定任务背景与重要性**（让读者 1 秒知道你研究什么、为什么重要） | **72.6% (183/252)** 为背景重要性；16.7% 直接抛痛点开局 | • `[Task] plays a crucial/vital role in [Applications].`<br>• `[Task] has achieved remarkable progress with deep learning, yet [Challenge].`（一石二鸟：背景+痛点合一） |
| **S2** | **点出现有主流范式 & 切入核心痛点/局限**（制造逻辑张力！） | **52.4%** 交代现有范式，**41.3%** 立刻转折给核心痛点（S2–S3 是痛点集中爆发区！） | • `However, existing [CNN/Transformer/conventional] methods suffer from [Root Cause 1] and [Root Cause 2].`<br>• `Despite these advances, [Phenomenon] remains challenging due to [Physical/Structural Reason].` |
| **S3** | **深化痛点根因 或 顺势提出本文总方案** | 32.5% 提出方案，30.2% 深化第二个痛点（若有 2 个痛点，S2 讲痛点 1、S3 讲痛点 2，S4 再提出方案） | • `To address these challenges/issues/limitations, in this article, we propose [MethodName], a [core characterization] framework for [Task].`（全库最最高频句首：`In this paper/article, we...` + `To address these challenges/issues...`！） |
| **S4** | **总览框架核心思想 / 展开第 1 个核心模块** | 52.4% 进入技术机制，33.7% 承接总览提出 | • `Specifically, we first design a [Module 1] to [exact function solving Root Cause 1].`<br>• `The proposed network adopts a [dual-path / hierarchical / physics-guided] architecture consisting of...` |
| **S5** | **展开第 2 个核心模块 / 关键交互机制** | **70.2%** 为核心技术机制展开 | • `Furthermore / Secondly, a [Module 2] is introduced to [exact function solving Root Cause 2].`<br>• `Then, [Mechanism] is employed to explicitly couple/fuse [A] and [B].` |
| **S6** | **展开第 3 个核心模块 / 损失函数 / 物理先验或数据集构建** | **70.6%** 为技术机制或创新补充（如损失函数/数据扩展） | • `Finally / Moreover, combined with [Loss / Regularization / Dataset], [MethodName] produces/enables [Key Property].` |
| **S7** | **凝练整个方法的协同增益（承上启下）或进入实验验证** | 过渡到整体机制优势或开启实验验证 | • `By integrating [A] and [B], [MethodName] effectively [solves core trade-off] while maintaining [efficiency/interpretability].` |
| **S8（倒数第 2 句）** | **实验验证与核心结果（基准数 + 对比结论 + 关键量化优势）** | 倒数第 2 句为实验结果最高频区（46.8%），无代码链接时则落于末句 | • `Extensive experiments on [N] public/field datasets ([Names]) demonstrate that [MethodName] consistently outperforms state-of-the-art methods [by +X% / X× faster / +X dB].` |
| **S9（末句）** | **代码/数据集开源声明 或 领域意义升华** | **52.8% (133/252)** 末句直接是代码开源链接！其余为实验结论或价值升华 | • `The source code is available at https://github.com/xxx/xxx.`<br>• （若不开源，则把 S8 拆为“综合性能优越”+“消融/真实数据/鲁棒性验证与领域意义”。） |

### 3. 真刊逐句解剖示范：`EdgeRefNet`（IEEE TGRS 2026，190 词，9 句，教科书级标准！）

> - **【S1 背景+痛点合一】** *Building change detection (BCD) has achieved remarkable progress with deep learning, yet precise boundary delineation remains a challenging problem.*（1 句话完成定位与悬念，绝不废话！）
> - **【S2 痛点根因诊断】** *Existing methods often produce blurry contours, incomplete outlines, and building adhesion, partly because structural edge cues are not sufficiently integrated with semantic change representations.*（现象：轮廓模糊/粘连 → 根因：边缘线索与语义表征耦合不足！）
> - **【S3 提出总方案】** *In this article, we propose EdgeRefNet, a hybrid CNN-transformer architecture for boundary-aware BCD.*（注意 IEEE 正刊偏好 **`In this article`** 而非 `In this paper`！）
> - **【S4 宏观骨架】** *The proposed network adopts a dual-path framework consisting of a context path for high-level semantic modeling and an edge path for fine-grained structural detail preservation.*
> - **【S5 核心模块 1（直击根因）】** *Furthermore, a context-guided cross-attention refinement mechanism is introduced to explicitly couple semantic context and edge features, enabling the latter to be refined under semantic guidance for improved boundary localization.*
> - **【S6 核心模块 2】** *To further enhance the edge pathway, we design an edge detection block (EDB) and an edge enhancement module (EEM) to strengthen and refine structural features from shallow representations.*
> - **【S7 联合监督收束】** *Combined with joint supervision on change and edge predictions, EdgeRefNet produces change maps with improved semantic consistency and structural precision.*
> - **【S8 实验验证】** *Experiments on the LEVIR-CD and WHU-CD datasets demonstrate that the proposed method outperforms existing approaches, particularly in preserving clearer, more complete, and more accurate building boundaries.*（完美呼应 S1 和 S2 的痛点！）
> - **【S9 代码开源】** *The code is available at https://github.com/Wafaa-Hima/EdgeRefNet.*

---

## 第三部分：关键词（Index Terms）——怎么写、写几个、隐藏的字母排序规则

纯外行常觉得关键词随便填几个就行。错！在 IEEE TGRS 的投稿系统里，**`Index Terms` 直接决定副主编（AE）把你的论文分配给哪一类审稿人，并直接影响 Google Scholar 和 IEEE Xplore 的检索曝光！**

### 1. 精确统计与“隐藏的正式刊排序铁律”
- **数量分布（n = 225）**：中位数 **5 个**，均值 **4.7 个**，黄金区间 **4–5 个**（常规 3–6 个；超过 7 个显得杂乱，少于 3 个覆盖面太窄）。
- **极其重要的发现（正式刊 vs 预印本对比）**：
  - arXiv 预印本中按字母排序的仅占 **6.6%**；
  - 但在 **IEEE Xplore 正式排版正刊 PDF 中，高达 68.0% 严格按英文字母 A→Z 顺序排列！**（IEEE 官方排版指南明确要求：`Index Terms` 应按字母顺序排列，首词首字母大写，其余除专有名词/缩写外均小写，逗号分隔，末尾加句号 `.`）。
  - **正确格式示范**：`Index Terms—Alternate iterative optimization, Lp norm, sparse constraints, wavelet estimation.`

### 2. 给外行的“4 层黄金选词法”（5 个词怎么挑最精准？）
凑齐 **4–5 个** 关键词时，按下面 4 层各选 1–2 个，覆盖率最高、审稿人匹配最准：
1. **第 1 层：核心任务词（1 个）**——精确标定细分赛道（如 `change detection`、`hyperspectral image classification`、`infrared small target detection`、`seismic data reconstruction`、`landslide mapping`）。
2. **第 2 层：传感器 / 数据模态词（1 个）**——凸显 TGRS 特色（如 `synthetic aperture radar (SAR)`、`Sentinel-2`、`hyperspectral image`、`microseismic recordings`、`remote sensing images`）。
3. **第 3 层：核心方法 / 基础架构词（1–2 个）**——匹配懂方法论的审稿人（如 `state space model`、`Mamba`、`diffusion model`、`vision-language model`、`Bayesian filtering`、`sparse constraints`）。
4. **第 4 层：本文特色机制词（1 个）**——体现你的独特技术切入点（如 `feature disentanglement`、`cross-attention`、`physics-guided`、`unsupervised learning`、`wavelet estimation`）。

- **260 篇高频词风向标（2024–2026 TGRS 最热赛道）**：`remote sensing` (55)、`deep learning` (34)、`change detection` (15)、`semantic segmentation` (14)、`Mamba` / `state space model` (21)、`infrared small target detection` (14)、`hyperspectral image (classification)` (16)、`attention mechanism` (7)、`transformer` (6)、`foundation model` (6)、`diffusion model` (6)、`oriented/object detection` (10)、`SAR` (4)、`contrastive learning` (4)、`cloud removal` (4)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）全解

这是您最关心的结构问题之一：**“Introduction 怎么写？Introduction 和 Related Work 是不是写在一起？Contribution 怎么描述？”** 下面给出 260 篇 TGRS 全文的精确答案。

### 1. 硬核实证答案：Introduction 和 Related Work 到底是不是写在一起？

基于 246 篇清晰解析出一级章节树的 TGRS 论文统计：

| 结构模式 | 篇数与占比 | 典型章节流向 | 什么时候选这种结构？ |
| :--- | :---: | :--- | :--- |
| **模式 A（绝对主流）：独立 `II. RELATED WORK`** | **186 篇 (75.6%)** | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → V. Conclusion`（单这一条精确骨架就占全库 **37.8%**, 93 篇！） | **默认首选！** 尤其是流派 A（深度学习、多模态、视觉、基础模型、目标检测、分割、变化检测），需要把 2–3 条技术脉络清晰展开对比时。 |
| **模式 B：合并在 `I. INTRODUCTION` 中，第 II 节直接写方法** | **46 篇 (18.7%)** | `I. Introduction → II. Methodology → III. Experiments/Examples → (IV. Discussion) → V. Conclusion` | **流派 B（地震去噪/反演、微震、信号处理、物理模型）非常常见！** 当你的前人文献脉络单一清晰、在引言第 2–3 段用 400–600 词就能梳理完并直接切入数学推导时，合并写更紧凑利落。 |
| **模式 C：第 II 节先写 `Study Area / Data` 或 `Preliminaries`** | **14 篇 (5.7%)** | `I. Introduction → II. Study Area and Data / Preliminaries → III. Methodology → IV. Experiments → V. Discussion → VI. Conclusion` | 地理/滑坡/气象/星载监测类（需先介绍复杂研究区与多源卫星数据）或数学先备知识较重（如状态空间模型 SSM / 图信号处理）的文章。 |

> **一句话决策法则**：除非你的文章属于**传统地球物理/单线反演去噪**（可以走模式 B），否则投 IEEE TGRS 时，**强烈建议采用最稳妥的模式 A——单独设 `II. RELATED WORK`**！
> *关键提醒*：即使设了独立的 `II. Related Work`，**`I. Introduction` 里也必须用 1～2 段做高度浓缩的“范式级文献脉络回顾”**，以便引出痛点；而 `II. Related Work` 则负责按技术路线分小节展开细节，并在每个小节结尾用 1～2 句明确点出“与本文的核心区别”。**千万不要把两者写成重复的两遍！**

---

### 2. Introduction 逐段写作地图（中位数 1,172 词，约 1.2–1.6 页双栏）

257 篇 TGRS 论文的 Introduction 词数黄金区间为 **960–1,376 词**（中位数 **1,172 词**）。对于纯外行，把 Introduction 固定拆成 **5～6 个逻辑段落**，每一段的唯一任务如下：

- **第 1 段（宏观背景 + 任务定义 + 现实价值，约 150–200 词）**
  - 先用 1–2 句说清遥感/地学观测背景（例如高光谱百波段、VHR 光学影像、微震监测、星载 SAR/光学），再明确给出**任务的定义**（“X 旨在从……中估计/检测/分割出……”），最后列举 3–4 个真实应用场景（城市规划、灾害应急、资源勘探、环境监测等）并配 3–6 篇权威综述或经典引用 `[1]–[6]`。
- **第 2 段（领域演进简史：传统方法 → 深度学习主流范式，约 200–250 词）**
  - 按“范式类别”高度概括前人进展（如：传统手工特征/滤波/稀疏变换 → CNN 时代 → Transformer / 基础模型时代），**每类点到即止，迅速点出其固有局限**（如传统方法依赖人工先验且泛化差；CNN 感受野受限；Transformer 二次复杂度算力爆炸）。
- **第 3 段（痛点纵深解剖——全引言的“灵魂段”！约 250–350 词，强烈建议配 Fig. 1 动机图！）**
  - **聚焦到你这篇文章真正要解决的 2～3 个核心瓶颈**！结合遥感/地学物理特性（或你的实证审计数据，如 `TGRS_004` 的 61.7% 云量统计、`TGRS_060` 的 Fig. 1 目标尺度统计分布、`TGRS_212` 的 Fig. 1 局部-全局-线性复杂度三方对比图），把“为什么现有最好方法依然失效”讲得让审稿人拍案叫绝。
  - **高分写法**：把痛点直接编号列成 `1) ... 2) ...` 或 `First, ... Second, ...`（如 `TGRS_005`、`TGRS_204`、`TGRS_020`），视觉上极其清晰！
- **第 4 段（提出本文方法 + 总体直觉与核心机制映射，约 200–250 词）**
  - 经典转折句启动：`To address these challenges, in this article, we propose [MethodName], a ...`
  - 用非公式化的清晰直觉语言，依次说明你的 2～3 个核心模块/机制是如何**精准对应并解决第 3 段的 2～3 个痛点**的。
- **第 5 段（显式贡献列表 Contributions，约 180–250 词）**
  - 详看下面第 3 节！
- **第 6 段（可选：文章结构导读段，约 50–70 词）**
  - 260 篇中 **23.7%** 包含 `The remainder of this article is organized as follows. Section II reviews...` 这类结构说明段。**实用建议**：如果版面充裕或属于流派 B（偏传统/理论结构较复杂），加上很规范；如果版面紧张，现代流派 A 论文完全可以省略，不会扣分。

---

### 3. Contribution（贡献）怎么描述？（257 篇实证规律 + 高分模板）

#### （1）精确统计规律
- **显式列出贡献的比例**：**57.2%（147/257 篇）** 使用显式**编号列表（`1) 2) 3)`）或圆点列表（`•`）**总结贡献；3.9% 用叙述性段落总结；其余多为传统流派 B 论文，直接把方法价值融入第 4 段收尾。
- **条数铁律（极度集中！）**：在显式列出贡献的 147 篇论文中：
  - **3 条贡献：75 篇（51.0%）** —— 绝对第一首选！
  - **4 条贡献：54 篇（36.7%）** —— 第二主流（常见于同时包含“新数据集/基准 + 方法 + 机制 + 实验”的论文）
  - **3 条或 4 条合计占 87.8%！**（仅 5 篇写 2 条，9 篇写 5 条）。**黄金建议：严格写 3 条或 4 条，绝不超过 4 条！**

#### （2）IEEE TGRS 最高分的 2 种 Contribution 写法（真刊实战对比）

- **顶级高分写法一：编号 + 加粗/斜体核心短标题 + 精准动作（推荐度 ★★★★★）**
  > 参照 `TGRS_004 (2026)`、`TGRS_015 (2025)`、`TGRS_024 (2025)`：
  > *The main contributions of this article are summarized as follows:*
  > 1) ***[问题/框架级总贡献短标题]***: *We formulate/propose [MethodName], a [核心定位] framework that [解决什么本质痛点] by [宏观思路].*
  > 2) ***[核心机制/模块 1 短标题]***: *To tackle [具体痛点 1], we design a [Module 1] that [做了什么具体操作], thereby [带来什么机制收益].*
  > 3) ***[核心机制/模块 2 或物理先验/数据集短标题]***: *We introduce [Module 2 / Physical Prior / Benchmark], which [解决具体痛点 2 / 填补什么数据空白].*
  > 4) ***[实证验证与科学发现短标题（可选第 4 条）]***: *Extensive experiments on [N] benchmarks/field datasets demonstrate [量化领先幅度与效率/泛化优势], and controlled ablations reveal [反直觉或关键机制洞见].*

- **标准流畅写法二：圆点/编号直接强动词起句（推荐度 ★★★★☆）**
  > 参照 `TGRS_012 (2026)`、`TGRS_035 (2025)`：
  > 直接以强动作短语起句：`We propose...` / `We design...` / `We construct...` / `Extensive experiments demonstrate...`，每条 2–3 句话，约 45–65 词。

#### （3）写 Contribution 必须避开的 4 大雷区
1. **忌“把模块拆碎凑条数”**：不要把一个大网络里的 Conv、BN、Loss 强行凑成 5 条贡献。
2. **忌“空洞形容词替代机制”**：不要写“提出了一个高精度、鲁棒的新模块”，要写清**通过什么机制**（如跨层级通道交叉注意力、非凸加权张量核范数、轨道相对归一化 SAR 可靠性先验）达成什么效果。
3. **忌“只写‘我们做了大量实验’凑一条”**：如果把实验单列为最后一条，必须写出**具体验证规模、核心优势维度（如跨区零样本/效率/边界精度）或机制新发现**。
4. **忌“与引言痛点脱节”**：贡献第 1–3 条必须让审稿人一眼看出对应了前一段的痛点 1–3！

---

### 4. `II. RELATED WORK` 怎么写才不像“文献记账本”？

纯外行写 Related Work 最致命的毛病是写成：*“Zhang et al. [10] proposed A. Li et al. [11] proposed B. Wang et al. [12] proposed C.”*——审稿人看完只觉得你在凑字数。

**TGRS 顶刊的 Related Work 标准写法（2–3 个小节 `A. / B. / C.`，总长约 700–1,100 词）**：
1. **按技术维度拆成 2–3 个清晰子节**：
   - 子节 `A`：目标任务的主流发展脉络（如 `A. Hyperspectral Image Classification` 或 `A. Remote Sensing Change Detection`）；
   - 子节 `B`：你所依托的核心技术工具/范式（如 `B. State Space Models in Vision` 或 `B. Physics-Guided Deep Learning`）；
   - 子节 `C`（可选）：与你痛点最直接相关的细分机制（如 `C. Edge-Aware / Boundary Refinement Methods` 或 `C. Multi-Sensor Fusion`）。
2. **每个子节内部采用“总-分-批-转”四步曲**：
   - **总**：先用 1 句把该方向的方法归成 2–3 个学派（如传统滤波派 vs CNN 派 vs Transformer 派）；
   - **分**：每类用 2–3 句点出 3–5 篇代表作（尤其是**近 2–3 年发表在 IEEE TGRS 本刊上的最新工作**！）及其核心思想；
   - **批**：用 `However / Nevertheless / Despite their progress` 精准指出这一大类的共性短板；
   - **转（最关键的 1 句话！）**：每个子节的最后一句必须落回你自己——`In contrast to these approaches, our [MethodName] explicitly ...`（和本文划清界限！）。

---

> **下一篇衔接**：门面和骨架搭好后，最硬核的“血肉与证据”在于方法论凝练度、实验设计、图与真实配色方案、表格构建规范、结果讨论、总结以及参考文献规模。请继续阅读 [`03_TGRS方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md`](./03_TGRS方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md)。
