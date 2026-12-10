# IEEE Transactions on Parallel and Distributed Systems（TPDS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（150 篇实测）
- **编号公式中位**：**9.0 个**（Q1–Q3：`4.0–19.2`）
- **正式定理/引理覆盖率**：**36.0%** ｜ **数学证明覆盖率**：**30.0%**
- **Algorithm 伪代码覆盖率**：**63.3%** ｜ **复杂度分析覆盖率**：**94.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`7.0–14.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**5.3%** ｜ **全文开源代码占比**：**45.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 115, 'pct': 76.7}, 'monte_carlo_or_crb_simulations': {'count': 28, 'pct': 18.7}, 'bold_underline_best_second': {'count': 27, 'pct': 18.0}, 'mean_plus_minus_std': {'count': 22, 'pct': 14.7}, 'statistical_significance_tests': {'count': 9, 'pct': 6.0}, 'metric_arrows_up_down': {'count': 7, 'pct': 4.7}}`

---

## 三、TPDS 真刊 PDF 矢量提取高频配色 DNA（实测 `49` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#A4CC3C` `#1C74B4` `#048404` `#FC7C0C` `#2CA42C` `#4474C4` `#FCC404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#048404` `#1C74B4` `#FC7C0C` `#2CA42C` `#EC7C34` `#FCA404` `#D4242C` `#4474C4`

```python
# IEEE TPDS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#048404", "#1C74B4", "#FC7C0C", "#2CA42C", "#EC7C34", "#FCA404"]
FILL_COLORS   = ["#FCF4CC", "#A4CC3C", "#1C74B4", "#048404", "#FC7C0C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**11.1%** ｜ **Conclusion 词数中位**：**240.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **49.0 篇**（本库 OA 实测中位 **46.0 篇**，Q1–Q3：`33.0–57.0`）
- **文献时效铁律**：近 3 年文献中位占 **27.0%**，近 5 年中位占 **45.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
