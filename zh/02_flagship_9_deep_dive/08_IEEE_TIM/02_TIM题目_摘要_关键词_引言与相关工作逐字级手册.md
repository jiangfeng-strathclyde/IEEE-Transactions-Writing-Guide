# IEEE TIM 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化标准均直接来自 ``corpus_stats/corpus_summary.json`` 对 **220 篇已核验 IEEE TIM 全文（100% 为 2024–2026 年文献）** 的精确解析统计，所有真刊示例均取自 ``corpus_stats/exemplars_digest.txt`` *(公开版略)* 与 ``corpus_stats/verbatims.txt`` *(公开版略)*。

---

## 第一部分：题目（Title）——12 词精准锚定“测量对象 + 传感器 + 核心方法”

在 IEEE TIM，题目承担着一项比其他期刊更紧迫的任务——**在副主编（AE）扫视的第 1 秒，就用“传感/测量/标定/物理量”词汇打消他的 Out-of-Scope 疑虑！**

### 1. 精确字数统计（n = 220）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 6 词 | 8 词 | **10 词** | **12.0 词** | 12.0 词 | **14 词** | 15 词 | 21 词 |

- **黄金铁律**：TIM 题目中位数为 **12.0 词**（黄金舒适区 **10–14 词**），比 TPAMI/TSP（9–11 词）略长、更具体。原因很直接：TIM 题目通常不仅写方法名，还必须写明**传感器/测量载体**（如 `Imperfect Array`、`LiDAR–Camera`、`Robotic Line Scanner`、`Triaxial MEMS Gyroscopes`、`WiFi CSI`）和**具体物理任务**（如 `DOA Estimation`、`Surface Defect Inspection`、`Remaining Useful Life Prediction`、`Temperature Measurement`）。
- **冒号使用率**：**32.7%（72/220 篇）** 带冒号 `:`——明显低于 TGRS（56.5%），说明 TIM 更加务实克制，**半数论文不强行造英文缩写，而是直述方法与测量对象**！

### 2. 220 篇 TIM 总结出的“5 大主流起名范式”与真刊原例

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊原例（来自本库 220 篇） | 适用流派 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **方法/系统 + `for` + 测量任务/对象** | **110 篇 (50.0%)** | `[核心方法/硬件系统] for [具体测量/检测任务] [条件/传感器]` | • `Evidential Domain Adaptation for Remaining Useful Life Prediction With Incomplete Degradation` (11词, `TIM_006`)<br>• `PSO-Based Optimal Coverage Path Planning for Surface Defect Inspection of 3C Components With a Robotic Line Scanner` (17词, `TIM_007`)<br>• `A Conditional Diffusion Model for Electrical Impedance Tomography Image Reconstruction` (10词, `TIM_015`)<br>• `A Real-Time, Robust, and Versatile Visual-SLAM Framework Based on Deep Learning Networks` (12词, `TIM_014`) | **流派 A & B 通用第一王牌！** 稳重、专业、自带 TIM 正统气质 |
| **2** | **缩写名 + 冒号 + 完整说明** | **55 篇 (25.0%)** | `[Acronym]: [核心机制/架构] for [传感器/测量任务]` | • `SDOA-Net: An Efficient Deep-Learning-Based DOA Estimation Network for Imperfect Array` (10词, `TIM_199`)<br>• `CalibRefine: Deep Learning-Based Online Automatic Targetless LiDAR–Camera Calibration With Iterative and Attention-Driven Post-Refinement` (14词, `TIM_010`)<br>• `YOLO-LLTS: Real-Time Low-Light Traffic Sign Detection via Prior-Guided Enhancement and Multibranch Feature Interaction` (13词, `TIM_002`)<br>• `FedLED: Label-Free Equipment Fault Diagnosis With Vertical Federated Transfer Learning` (10词, `TIM_207`) | **流派 A 优选**（提出成体系的标定/检测/诊断/重建新框架，利于传播与开源引用） |
| **3** | **测量任务/仪器 + `via / with / using / by` + 机制** | **27 篇 (12.3%)** | `[物理测量任务/硬件] via/with/using [核心传感或算法机制]` | • `Wireless Silent Speech Interface Using Multichannel Textile EMG Sensors Integrated Into Headphones` (12词)<br>• `GNSS Spoofing Detection by Crowdsourcing Double Differential Pseudorange Spatial Distribution` (10词)<br>• `Event-Based Stereo Depth Estimation With Motion Guidance and Left–Right Consistency` (11词)<br>• `A Time-to-Digital Converter With Steady Calibration Through Single-Photon Detection` (9词, `TIM_049`) | 当**被测对象或仪器本身极具卖点**，需要紧跟核心机制时极好用 |
| **4** | **双段冒号结构（非模型缩写）** | **17 篇 (7.7%)** | `[测量主题/场景]: [核心方案/综述定位]` | • `Precision Agriculture: Ultra-Compact Sensor and Reconfigurable Antenna for Joint Sensing and Communication` (12词, `TIM_200`)<br>• `Interference Factors and Compensation Methods When Using Infrared Thermography for Temperature Measurement: A Review` (14词, `TIM_003`)<br>• `Underwater Acoustic Signal Denoising Algorithms: A Survey of the State of the Art` (13词, `TIM_001`) | 适合**综述/Survey、场景驱动系统设计、基准评测** |
| **5** | **无介词直述复合名词** | **7 篇 (3.2%)** | `[限定词 + 仪器/测量名词短语]` | • `A Modulo Sampling Hardware Prototype and Reconstruction Algorithms Evaluation` (9词, `TIM_022`)<br>• `A Continuous Dual-Axis Atomic Interferometric Inertial Sensor` (7词, `TIM_052`)<br>• `High-Resolution Atomic Magnetometer-Based Imaging of Integrated Circuits and Batteries` (9词) | **流派 B 硬核精密仪器原型专属！** 简洁霸气 |

*(注：另有 3 篇占 1.4% 为陈述/视角型如 `You Can Monitor Your Hydration Level Using Your Smartphone Camera`，1 篇占 0.5% 为专门基准综述型 `A Review of the Quality of Positioning Service of VLP...`。)*

### 3. TIM 题目逐字避坑铁律
1. **必须带“测量/传感锚点词”**：哪怕是纯视觉/信号算法，题目里最好显式出现传感模态或工程场景词（如 `LiDAR–Camera Calibration`、`Infrared Image Destriping`、`Imperfect Array`、`OCT`、`sEMG`、`Low-Light`、`WiFi CSI`、`Surface Defect Inspection`），千万不要起成泛泛的 *“An Improved Attention Network for Object Detection”*（秒拒！）。
2. **慎用“空洞自夸词”，敢用就得给硬证据**：题目里写 `Real-Time` 就必须在正文给 ms/FPS 实测；写 `High-Precision` / `Accurate` 就必须给对比标准仪器的误差值；写 `Lightweight` 就必须给 Params/FLOPs 与边缘端部署数据。
3. **杜绝中式直译与标点错误**：严禁 `Study on...`、`Research on...`、`Discussion on...`；严格遵守 IEEE Title Case（实词与 ≥4 字母介词首字母大写，冒号后首词必大写）；**题目末尾绝不加句号 `.`**。

---

## 第二部分：摘要（Abstract）——193.5 词、8 句的精准“测量说服机器”

### 1. 216 篇 TIM 摘要核心量化画像

| 统计指标 | P10 | Q1 | **中位数（最佳靶心）** | 均值 | Q3 | P90 | 实证解读 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 146 词 | **166 词** | **193.5 词** | 200.6 词 | **228 词** | 252.5 词 | **最佳靶心：180–230 词**（单一自然段，无引用 `[1]`，无复杂公式，严格控制在 250 词内） |
| **总句数** | 6 句 | **7 句** | **8.0 句** | 8.6 句 | **10 句** | 11 句 | **最佳靶心：7–10 句**，每句紧凑有力（约 22–26 词） |
| **含具体量化误差/精度数字** | — | — | **13.4%** | — | — | — | 虽然整体仅 13.4% 写具体数字，但**强烈建议高水平投稿在倒数第 2 句放 1–2 个最硬指标**（如精度提升、误差降至 `0.15 mm`、参数从 `105.7M` 降至 `3.3M`、增益 `5.63 dBi`） |
| **末尾附代码/数据集 URL** | — | — | **18.5%** | — | — | — | 流派 A（视觉/SLAM/PHM/标定/医学分割）开源比例显著高于硬件流派，开源代码极增审稿好感 |

### 2. 逐句级解剖：TIM 摘要的“8 句黄金功能地图”（基于 216 篇实测 `role_by_position`）

| 句位 | 这一句话的唯一逻辑目的 | 216 篇实证分布特征 | 高频高分句首模板（直接套用） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定物理测量任务与重要性**（交代测什么、用什么传感器、有何工程/临床价值） | **78.1% (168/215)** 为背景与任务重要性；11.2% 直接抛痛点开局 | • `The estimation/measurement of [Physical Quantity] is a crucial issue in [Domain].`<br>• `[Sensor/Modality] ([ACRONYM]) is widely used for [Task], which plays a vital role in [Applications].` |
| **S2** | **交代现有主流范式并立刻转折抛出传感/工程痛点！** | **53.0%** 铺垫现有范式，**34.0%** 直接抛痛点（S2–S3 是痛点集中区！） | • `However, low-cost systems / existing methods often suffer from [Hardware Defect / Environmental Interference], which significantly degrades [Measurement Metric].`<br>• `However, it is challenging to achieve accurate [Measurement] due to [Root Cause 1] and [Root Cause 2].` |
| **S3** | **深化第 2 个痛点 或 顺势提出本文总方案** | 54.0% 进入方案/机制，25.1% 明确 Proposal，19.5% 深化第 2 痛点 | • `To address this issue/challenge, in this article, we propose [MethodName], a [core positioning] framework/system for [Task].`（全库最最高频句首：`In this paper/article, we...` 34 次 + `To address this issue/challenge(s)...` 31 次！） |
| **S4** | **核心机制 1 / 硬件结构或物理模型创新（精准打击痛点 1）** | **63.3%** 展开核心技术机制，20.0% 承接总方案提出 | • `Unlike existing [X] methods, [MethodName] uses [Input/Physical Principle] instead of [Old Practice] to [solve Root Cause 1].`<br>• `Specifically, we first design a [Module/Sensor Structure 1] to [exact technical operation].` |
| **S5** | **核心机制 2 / 标定补偿或特征融合机制（精准打击痛点 2）** | **75.1%** 为核心技术机制展开（全摘要技术密度峰值！） | • `Furthermore / Meanwhile, a [Module 2 / Calibration Strategy] is introduced to [handle Root Cause 2 / suppress interference].` |
| **S6** | **核心机制 3 / 误差抑制 / 轻量化或数据集构建优势** | **69.7%** 技术机制收束，12.9% 提前切入实验结果 | • `Consequently / Finally, [MethodName / Joint Optimization] achieves [structural/efficiency property, e.g., faster convergence, lower complexity, or insensitivity to interference].` |
| **S7（倒数第 2 句）** | **实验台架/基准验证与核心量化战绩** | 倒数第 2 句中 **28.8%** 为实验验证（占比高峰），其余结合核心技术结果收尾 | • `Extensive experiments on [N] public datasets and [real-world testbed / self-collected data / edge hardware] demonstrate that [MethodName] outperforms state-of-the-art methods, achieving [Key Quant Metric, e.g., X% RMSE reduction / 0.15 mm accuracy / real-time Y FPS].` |
| **S8（末句）** | **代码/数据集开源声明 或 工程应用/普适价值升华** | **18.6% (40/215)** 直接放代码链接；**16.3%** 放实验结果；**15.3%** 放结论/工程意义 | • `The source code (and dataset) is publicly available at https://github.com/xxx/xxx.`<br>• （流派 B/不开源替代句）：`The fabricated prototype and experimental results confirm the accuracy, repeatability, and practicality of the proposed system for [industrial/clinical application].` |

### 3. 真刊全摘要逐句精细解剖（双流派各 1 篇标杆！）

#### 示范 A（流派 A 经典标杆）：`TIM_199` *SDOA-Net*（IEEE TIM 2024，**176 词，9 句**——教科书级 TIM 误差感知结构！）
> - **【S1 测量背景锚定】** *The estimation of direction of arrival (DOA) is a crucial issue in conventional radar, wireless communication, and integrated sensing and communication (ISAC) systems.*（点明物理测量量 DOA 与三大核心工程场景）
> - **【S2 硬件非理想痛点直击】** *However, low-cost systems often suffer from imperfect factors, such as antenna position perturbations, mutual coupling effect, inconsistent gains/phases, and non-linear amplifier effect, which can significantly degrade the performance of DOA estimation.*（**极其地道的 TIM 笔法！** 一口气列出 4 个真实硬件非理想误差源！）
> - **【S3 提出总方案】** *This paper proposes a DOA estimation method named superresolution DOA network (SDOA-Net) based on deep learning (DL) to characterize the realistic array more accurately.*（正式投稿建议把 `This paper` 统一为 IEEE 正刊风格 `This article`）
> - **【S4 核心机制 1（输入革新）】** *Unlike existing DL-based DOA methods, SDOA-Net uses sampled received signals instead of covariance matrices as input to extract data features.*（一针见血对比现有范式的本质区别）
> - **【S5 核心机制 2（输出解耦）】** *Furthermore, SDOA-Net produces a vector that is independent of the DOA of the targets but can be used to estimate their spatial spectrum.*
> - **【S6 机制带来的工程收益】** *Consequently, the same training network can be applied to any number of targets, reducing the complexity of implementation.*
> - **【S7 效率/收敛优势】** *The proposed SDOA-Net with a low-dimension network structure also converges faster than existing DL-based methods.*
> - **【S8 实验验证】** *The simulation results demonstrate that SDOA-Net outperforms existing DOA estimation methods for imperfect arrays.*（若补上结论里的 `reducing RMSE by 39.13% at 10 dB SNR` 则更具冲击力！）
> - **【S9 代码开源】** *The SDOA-Net code is available online at https://github.com/chenpengseu/SDOA-Net.git.*

#### 示范 B（流派 B 硬件传感标杆节选）：`TIM_200` *Precision Agriculture: Ultra-Compact Sensor and Reconfigurable Antenna*（IEEE TIM 2024）
> - **硬件传感摘要核心特点**：S1–S2 简明交代感通一体系统组成（UCSMS + PRA）→ S3–S7 **直接用实测硬物理指标说话**（工作频点 `180/102/86 MHz`、因低频共振对土样体积 VUT 不敏感、天线实测最大增益 `5.63 dBi`、4 个变容二极管实现 6 种方向图重构、待机能量收集供电）→ 末两句交代**核心计量指标**：高灵敏度 `2.05%`，可测介电常数范围 `1–23`。**纯外行记住：写流派 B 硬件摘要，绝不能只说“性能好”，必须把工作频段/量程/分辨率/灵敏度/误差精度写进摘要！**

---

## 第三部分：关键词（Index Terms）——用 5 个词把 AE 拉进 TIM 舒适区

### 1. 精确量化规律（n = 200）
- **数量规范**：中位数 **5.0 个**，均值 **4.9 个**，黄金区间 **4–5 个**（常规 3–7 个；千万别像某些综述那样堆 12 个，也别只写 2 个）。
- **排序与标点规范**：虽然 arXiv 预印本中仅 15.7% 按字母排序，但 **IEEE Transactions 正式出版排版规范明确要求 `Index Terms` 严格按英文字母 A→Z 顺序排列**，首词首字母大写，其余除专有名词/缩写外均小写，逗号分隔，末尾加句号 `.`。
  - *规范示范*：`Index Terms—Calibration, deep learning, imperfect array, inertial navigation, sensor fusion.`

### 2. TIM 专属“4 层防偏题选词法”（给 AE 看的 Scope 定位雷达！）
在挑选 4–5 个关键词时，**至少要有 2 个词明确带有仪器、传感、测量、标定或诊断属性**，严禁 5 个词全是纯机器学习词（如 `Deep learning, Transformer, Attention mechanism, Contrastive learning, Feature fusion`——这等于在首页大喊“请拒稿”！）：

1. **第 1 层：被测物理量 / 核心测量任务（1–2 个，必选！）**
   - 如 `remaining useful life prediction`、`temperature measurement`、`3-D reconstruction`、`direction of arrival (DOA) estimation`、`power measurement`、`surface defect inspection`、`inertial navigation`。
2. **第 2 层：前端传感器 / 仪器模态（1 个，必选！）**
   - 如 `electrical impedance tomography (EIT)`、`fringe projection profilometry`、`infrared thermography`、`tactile sensors`、`wearable devices`、`channel state information (CSI)`、`kibble balance`、`microwave sensor`。
3. **第 3 层：测量核心环节 / 工程挑战（1 个，强加分！）**
   - 如 `calibration`、`sensor fusion`、`uncertainty`、`temperature compensation`、`anomaly detection`、`non-invasive methods`、`edge device deployment`。
4. **第 4 层：核心算法 / 建模方法（1 个）**
   - 如 `deep learning`、`domain adaptation`、`extended Kalman filter`、`self-supervised learning`、`wavelet transform`、`compressed sensing`。

- **220 篇 TIM 最高频关键词风向标**：`deep learning` (17)、`calibration` (5)、`electrical impedance tomography` (5)、`domain adaptation` (4)、`machine learning` (4)、`image fusion` (3)、`self-supervised learning` (3)、`sensor fusion` (3)、`semantic segmentation` (3)、`image reconstruction` (3)、`multi-task learning` (3)、`localization` (3)、`kibble balance` (3)、`3d reconstruction` (3)、`extended kalman filter` (3)、`inertial navigation` (3)、`fringe projection profilometry` (3)、`infrared thermography` (2)、`wearable devices` (2)、`power measurement` (2)、`harmonic analysis` (2)、`non-invasive methods` (2)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）全解

### 1. 硬核实证答案：TIM 里 Related Work 到底要不要单独成节？（双流派明确决策法则！）

与 TGRS（75.6% 独立设 Related Work）截然不同，**IEEE TIM 在章节排布上呈现高度务实的“四六分流”**（基于 208 篇解析出完整一级章节树的论文）：

| 结构模式 | 208 篇中占比 | 典型一级章节流向 | **明确决策法则：你的论文该选哪一种？** |
| :--- | :---: | :--- | :--- |
| **模式 A：合并入 `I. INTRODUCTION`，第 II 节直奔方法/硬件设计** | **51.9%**（108 篇） | `I. Introduction → II. Methodology / Design → III. Experiments → (IV. Discussion) → V. Conclusion` | **流派 B（经典硬件传感、精密计量、单线物理标定/补偿）首选！** 以及篇幅紧凑（10–12 页）、前人路线单一清晰的短平快算法文。把文献评述直接融在引言第 2–3 段（约 450–650 词），丝毫不啰嗦！ |
| **模式 B：单独设 `II. RELATED WORK`（或 `RELATED WORKS`）** | **40.9%**（85 篇） | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → V. Conclusion`（单这一条精确骨架达 29 篇，位列全库第一！） | **流派 A（智能视觉检测、SLAM、故障诊断/PHM、域适应、多模态融合、医学分割、深度学习标定）强烈推荐首选！** 当你需要交叉对比 2–3 条独立技术路线（如“传统标定 vs 深度学习标定”+“不确定度/联邦学习”）时，单独设节最清晰、最不容易让引言臃肿！ |
| **模式 C：第 II 节先设 `II. SYSTEM MODEL / MEASUREMENT PRINCIPLE / PROBLEM FORMULATION`** | **7.2%**（15 篇） | `I. Introduction → II. System Model / Measurement Principle → III. Proposed Method → IV. Experiments → V. Conclusion` | **物理机理/误差传播建模较重**的文章（如 `TIM_199 SDOA-Net` 先写 `II. THE SYSTEM MODEL FOR PRACTICAL DOA`、`TIM_003` 先写 `II. TEMPERATURE MEASUREMENT PRINCIPLE OF IRT`、`TIM_204` 先写 `II. SYSTEM ARCHITECTURE`）。先把传感正向物理模型与误差项写死，第 III 节再出解法，极其专业！ |

> **纯外行防错提醒**：不管选模式 A 还是模式 B，**绝对禁止在 `I. Introduction` 和 `II. Related Work` 里重复罗列同一批文献！** 选模式 B 时，引言只做**高屋建瓴的“范式级痛点归纳”**（200 词），具体代表方法分组点评留在第 II 节，且 **Related Work 每个小节的最后一句必须转回本文**（*“Different from the above approaches, our method explicitly...”*）。

### 2. Introduction 精准体量与“五段式高命中蓝图”

- **引言词数统计（n = 217）**：中位数 **1,081 词**，均值 **1,135 词**，**黄金舒适区 866–1,332 词**（P10–P90：733–1,664 词），约占全文的 12%–14%（双栏排布约 **1.2–1.6 页**，切忌超过 2 页半）。
- **逐段写作蓝图**：
  1. **第 1 段（物理测量背景 + 传感意义，150–200 词）**：直接点明被测物理量、传感器类型与工业/医疗/导航核心应用（例：`TIM_197` 开头直入三轴陀螺仪与加速度计组成的 IMU；`TIM_202` 开头切入灵巧手多模态触觉感知与现有压电/电容传感器原理）。
  2. **第 2 段（现有测量/算法范式演进，200–280 词；若不设独立 Related Work 则扩充为 2 段约 450–600 词）**：按“经典机理/传统标定法 → 现有数据驱动/深度学习法”脉络分组梳理，客观肯定前人贡献。
  3. **第 3 段（真实测量痛点纵深解剖——全引言最核心段落！250–350 词 + 强烈建议在首页/次页配 Fig. 1）**：
     - 切忌泛泛而谈！必须按 1)、2)（最多 3 条）直击**传感器物理误差、环境干扰、工况偏移、标注/退化缺失或实时性瓶颈**，并说明现有方法为什么修补不了这个根因（参考 `TIM_006 EviAdapt` 在 Fig. 1 直观对比“全局对齐导致早期与晚期错位 vs 分阶段对齐”）。
  4. **第 4 段（本文方案总览与直觉映射，180–230 词）**：用 `To address the aforementioned challenges, in this article, we propose...` 总起，清晰说明你的设计/模块如何**一一对应**破解第 3 段的痛点。
  5. **第 5 段（显式贡献列表 Contributions，160–220 词）+ 可选第 6 段（全文结构导读，50–60 词）**：
     - **结构导读比例**：全库仅 **21.7%** 附带 `The rest of this article is organized as follows...`（若篇幅紧张完全可以省掉；若章节含独立 System Model / Discussion 等超过 6 节，加上一段 50 词导读会更清晰）。

### 3. Contribution（贡献点）怎么写最像 TIM 顶刊？（附 217 篇统计 + 真实原句！）

- **217 篇实证分布**：
  - **44.2%（96 篇）** 采用显式编号 `1), 2), 3)` 或圆点 `•` 列出贡献（流派 A 极高比例）；
  - **51.2%（111 篇）** 采用自然段落隐式融入正文（流派 B 硬件/计量文很常见）；
  - **4.6%（10 篇）** 采用叙述句串联（First, ... Second, ...）。
- **显式列贡献时的黄金条数（n = 96）**：
  - **3 条：43 篇（44.8%）**
  - **4 条：37 篇（38.5%）**
  - **合计 3–4 条占 83.3%！**（2 条略显单薄仅占 3.1%，5–6 条易显琐碎凑数）。
- **真刊高质量 Contribution 原句拆解（摘自 ``verbatims.txt`` *(公开版略)*）**：
  - **【范例 1·问题-机制-实证三连击（`TIM_006`, 2025, 3 条圆点）】**：
    > • *We propose a stage-wise alignment strategy that aligns sample within the same degradation stage across different domains, effectively addressing the misalignment of degradation stage of incomplete lifecycle data in the target domain.*（贡献 1：精准打击痛点 1！）
    > • *We introduce a novel evidential uncertainty alignment technique that aligns uncertainty levels between corresponding degradation stages.*（贡献 2：精准打击痛点 2！）
    > • *We conduct extensive experiments on the C-MAPSS, N-CMAPSS and PHM2010 datasets to demonstrate that our EviAdapt approach significantly outperforms existing state-of-the-art methods in cross-domain RUL prediction, validating the effectiveness of our strategies in practical scenarios.*（贡献 3：多工业基准实证！）
  - **【范例 2·加粗短标题+传感物理/数据集双硬货（`TIM_002`, 2025 & `TIM_016`, 2025, 编号列表）】**：
    - `TIM_002` 把第 1 条贡献写成 **`1) Chinese Nighttime Traffic Sign Sample Set:`**（交代跨 17 城、黄昏到深夜、晴雨多场景自建实测库），第 2 条写成 **`2) High-Resolution Feature Map for Small Object Detection (HRFM-SOD):`**（直指低照度微小目标特征模糊）。
    - `TIM_016` 第 1 条直接亮出硬指标：**`1) To our best knowledge, this is the first lightweight model that simultaneously completes underwater image enhancement and object detection tasks, with a model size of 33.8M.`** 第 2 条紧扣**水下物理成像建模先验**。
    - `TIM_028` 直接在贡献第 1 条亮出跨异构传感器数据集的硬量化战绩（`classification accuracies exceeding 98%, with R² values consistently above 0.96 for concentration estimation`）。

> **新手写 Contribution 的三条避坑准则**：
> 1. 优先采用 **`1) 加粗短标题: 具体机制 + 解决什么测量痛点`**（共 **3 条或 4 条**）；
> 2. 严禁把“写了一个常规 MSE 损失函数”或“收集了 50 张普通照片”吹成核心贡献；
> 3. **硬件/实测/轻量化部署是 TIM 极吃香的独立贡献点**（比如：新设计的紧凑传感器原型、无靶标现场标定协议、多城/多工况实采数据集、或在 Jetson/Android/FPGA 上的实机实时验证）。
