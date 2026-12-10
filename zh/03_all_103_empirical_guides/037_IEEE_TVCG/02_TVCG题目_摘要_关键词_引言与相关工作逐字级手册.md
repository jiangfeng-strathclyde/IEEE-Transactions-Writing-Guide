# IEEE Transactions on Visualization and Computer Graphics（TVCG）题目、摘要、关键词、引言与相关工作逐字级手册

> **量化标尺**：基于本库 **217 篇全文实证** + Crossref **0 篇全量无偏基线**。

---

## 一、题目（Title）命名黄金规范
- **词数靶心**：全量无偏基线中位 **None 词**（OA 实测中位 **11.0 词**，黄金区间 `9.0–13.0`）。
- **冒号结构偏好**：全量无偏基线带冒号占比 **None%**（OA 实测 **57.1%**）。
  - 若 >45%：鼓励采用 `BrandName: Concise Method for Specific Problem`；
  - 若 <35%：建议采用克制直述式 `Core Mechanism for Domain Problem under Constraint`，避免浮夸造词。
- **高频题型分布（OA 实测）**：`{'Acronym/Name: Descriptive Subtitle': 90, 'Method-for-Task/Domain': 58, 'Two-Part Colon Structure': 34, 'Conceptual/Declarative/Perspective': 13, 'Task-via/with-Mechanism': 12, 'Direct Compound Noun Phrase': 9, 'Survey/Benchmark/Dataset': 1}`

---

## 二、摘要（Abstract）逐句结构公式
- **体量靶心**：中位 **193.5 词**（黄金区间 `172.0–229.0`）、中位 **8.0 句**。
- **代码链接习惯**：摘要末尾直接附 GitHub/项目链接的比例为 **11.1%**（全文代码开源率 **34.6%**）。
- **标准 7–9 句骨架**：
  1. `S1`（背景与价值）：一句话锚定本刊核心物理/系统/算法场景；
  2. `S2–S3`（痛点与根因）：点出 SOTA 在关键约束下失效的深层机理；
  3. `S4`（本文提出）：`In this paper, we propose ...` 给出核心范式；
  4. `S5–S6`（核心机制/理论）：拆解 2–3 个与痛点一一对应的核心设计或理论界；
  5. `S7–S8`（量化验证与结论）：给出最具说服力的实测/仿真/理论验证指标与优势。

---

## 三、关键词（Index Terms）与引言/相关工作骨架
- **Index Terms**：中位 **4.0 个**（黄金区间 `4.0–6.0`），务必覆盖“核心领域 + 核心任务 + 核心方法/物理机制”，按 IEEE 规范字母表排序。
- **Introduction 体量**：中位 **1688.0 词**（黄金区间 `1193.8–1750.2`）。
- **Related Work 布局铁律**：本刊实测 **73.6%** 的论文**单设独立 `II. Related Work`**，请务必按技术脉络分 2–3 个子维度系统评述近 3–5 年 SOTA，并在每小节末尾精准收束到本文的差异化定位。

---

## 四、合规说明：原论文逐字摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库仅保留量化结构统计与原创方法论指南；原论文逐字摘录请在本地合规科研环境中运行脚本生成。
