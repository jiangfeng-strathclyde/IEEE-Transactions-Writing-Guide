# IEEE Transactions on Evolutionary Computation（TEVC）题目、摘要、关键词、引言与相关工作逐字级手册

> **量化标尺**：基于本库 **106 篇全文实证** + Crossref **0 篇全量无偏基线**。

---

## 一、题目（Title）命名黄金规范
- **词数靶心**：全量无偏基线中位 **None 词**（OA 实测中位 **9.0 词**，黄金区间 `7.0–11.0`）。
- **冒号结构偏好**：全量无偏基线带冒号占比 **None%**（OA 实测 **26.4%**）。
  - 若 >45%：鼓励采用 `BrandName: Concise Method for Specific Problem`；
  - 若 <35%：建议采用克制直述式 `Core Mechanism for Domain Problem under Constraint`，避免浮夸造词。
- **高频题型分布（OA 实测）**：`{'Method-for-Task/Domain': 49, 'Two-Part Colon Structure': 15, 'Task-via/with-Mechanism': 14, 'Direct Compound Noun Phrase': 13, 'Acronym/Name: Descriptive Subtitle': 13, 'Conceptual/Declarative/Perspective': 1, 'Survey/Benchmark/Dataset': 1}`

---

## 二、摘要（Abstract）逐句结构公式
- **体量靶心**：中位 **188.5 词**（黄金区间 `162.2–213.0`）、中位 **8.0 句**。
- **代码链接习惯**：摘要末尾直接附 GitHub/项目链接的比例为 **8.8%**（全文代码开源率 **38.7%**）。
- **标准 7–9 句骨架**：
  1. `S1`（背景与价值）：一句话锚定本刊核心物理/系统/算法场景；
  2. `S2–S3`（痛点与根因）：点出 SOTA 在关键约束下失效的深层机理；
  3. `S4`（本文提出）：`In this paper, we propose ...` 给出核心范式；
  4. `S5–S6`（核心机制/理论）：拆解 2–3 个与痛点一一对应的核心设计或理论界；
  5. `S7–S8`（量化验证与结论）：给出最具说服力的实测/仿真/理论验证指标与优势。

---

## 三、关键词（Index Terms）与引言/相关工作骨架
- **Index Terms**：中位 **5.0 个**（黄金区间 `4.0–5.0`），务必覆盖“核心领域 + 核心任务 + 核心方法/物理机制”，按 IEEE 规范字母表排序。
- **Introduction 体量**：中位 **1165.0 词**（黄金区间 `929.0–1684.0`）。
- **Related Work 布局铁律**：本刊实测仅 **39.8%** 单设独立 Related Work（绝大多数**直接将文献综述融入 `I. Introduction`**，第 II 节直奔系统/物理/数学模型与问题定义），切忌套用模板生硬单列冗长综述节！

---

## 四、合规说明：原论文逐字摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库仅保留量化结构统计与原创方法论指南；原论文逐字摘录请在本地合规科研环境中运行脚本生成。
