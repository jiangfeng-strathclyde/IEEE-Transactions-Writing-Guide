# IEEE TUFFC/T-USON 逐字级写作模板与改稿逻辑自检清单

---

## 一、可直接填空的英文骨架模板（已按 TUFFC/T-USON 实证指标定制）

```latex
% Target: IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control (TUFFC/T-USON) | Pages Target: ~11.5 | Refs Target: ~46.5
\title{[Target 11.0 words; Colon Rate 13.0% — State Core Mechanism & Domain Constraint]}

\begin{abstract}
% Target: 205.5 words, 8.0 sentences
[S1: Importance of domain task in TUFFC/T-USON.]
[S2-S3: Existing SOTA methods suffer from <specific physical/mathematical/system bottleneck> due to <root cause>.]
[S4: In this paper, we propose <Method>, which addresses this challenge by <core insight>.]
[S5-S6: Specifically, we formulate <model/problem> and develop <Module/Algorithm 1 & 2>, achieving <theoretical/structural guarantee>.]
[S7-S8: Extensive experiments/simulations/measurements on <benchmarks/testbed> demonstrate that <Method> outperforms state-of-the-art baselines by <key metrics>.]
\end{abstract}

\begin{IEEEkeywords}
% Target: 5.0 terms, A-Z sorted
[Domain], [Core Task], [Core Mechanism], [Key Property], [Validation Paradigm]
\end{IEEEkeywords}
```

### 正文标准章节骨架
```markdown
## I. INTRODUCTION (Target ~848.0 words)
- Para 1: High-stakes real-world / scientific significance anchored in TUFFC/T-USON scope
- Para 2: Concise critical synthesis of existing SOTA approaches
- Para 3: Root-cause diagnosis of the fundamental failure mode / trade-off (the "Aha!" gap)
- Para 4: High-level overview of our principled solution (1-to-1 mapped to Para 3)
- Para 5: 3–4 crisp bulleted Contributions (+ Notation / Organization paragraph if theoretical)

## II. SYSTEM / SIGNAL / PHYSICAL MODEL AND PROBLEM FORMULATION
- Formalize exact observation/physical/control/circuit equations and constraints
- State Assumptions 1–K and exact Optimization / Estimation Problem (P1)

## III. PROPOSED METHODOLOGY & THEORETICAL ANALYSIS
- Target Equations: ~8.0 | Theorems/Proofs: 1.4%/1.4% | Algorithm: 5.4% | Complexity: 13.5%

## IV. EXPERIMENTS / SIMULATIONS / HARDWARE VALIDATION
- Target: ~9.0 Figures, ~2.0 Tables | Ablation: 2.7% | Open Code: 10.8%
- Subsections: Setup & Baselines -> Main Quantitative/Physical Comparison -> Ablation & Sensitivity -> Mechanism Visualization / Real-World Validation -> Complexity & Failure Cases

## V. CONCLUSION (Target ~178.0 words)
- Restate core insight + verified quantitative boundary + honest limitations & future directions
```

---

## 二、TUFFC/T-USON 投稿前 15 条审稿人硬核自检清单（全打勾再投！）

- [ ] **1. Scope 100% 对口**：题目、摘要、引言首段均紧扣 **TUFFC/T-USON** 核心学会定位，未落入近亲期刊分流误区。
- [ ] **2. 痛点真实可证**：引言痛点有文献、物理/数学剖析或失效可视化证据，绝非“没人把 A 和 B 拼在一起”的伪问题。
- [ ] **3. 贡献与方法一一对应**：引言列出的 3–4 条贡献与方法节核心模块及实验验证严格闭环，无多余缝合模块。
- [ ] **4. 标题与摘要对标**：标题贴近 `11.0` 词（冒号习惯 `13.0%`）；摘要控制在 `205.5` 词左右，包含明确量化结果。
- [ ] **5. Related Work 位置正确**：遵循本刊 `0.0%` 独立 Related Work 惯例。
- [ ] **6. 数学/物理深度过线**：公式密度（对标 `8.0`）、定理与证明（`1.4%`）、伪代码（`5.4%`）与复杂度（`13.5%`）不低于本刊中位要求。
- [ ] **7. 强基线时效性**：主对比表/图包含近 1–2 年本刊及顶会最强 SOTA，绝不只跟 5 年前老方法比。
- [ ] **8. 生死证据齐备**：核对本刊领域硬通货（例如硬件/电路/电力/机器人是否具备实测样机、生医是否严防患者级泄露、理论刊是否有界与证明）。
- [ ] **9. 统计稳健性**：多随机种子/多工况均报 `mean ± std` 或置信区间/显著性检验，避免单次挑最好值。
- [ ] **10. 消融与敏感性闭环**：针对每个核心组件做完整消融（本刊消融率 `2.7%`）与关键超参敏感性分析。
- [ ] **11. 效率与成本透明**：汇报复杂度 `Big-O`、真实运行耗时/吞吐/内存或硬件开销。
- [ ] **12. 真刊级视觉呈现**：采用本刊矢量配色 DNA，矢量 PDF 导出，字号清晰、图注自解释（30–50 词）。
- [ ] **13. 讨论四步法**：每张主表/主图均执行“结论 → 数据定位 → 机制归因 → 边界条件”，绝不只念数字。
- [ ] **14. 文献体量与时效**：参考文献总量贴近无偏中位 `46.5` 篇，近 5 年文献占比达 `39.5%` 左右，无幻觉文献。
- [ ] **15. 诚实局限与可复现**：主动交代适用边界与 Limitations，按本刊习惯提供清晰复现细节或开源代码链接（`10.8%`）。
