# IEEE Transactions on Haptics（ToH）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（37 篇实测）
- **编号公式中位**：**7.0 个**（Q1–Q3：`3.0–15.0`）
- **正式定理/引理覆盖率**：**2.7%** ｜ **数学证明覆盖率**：**2.7%**
- **Algorithm 伪代码覆盖率**：**8.1%** ｜ **复杂度分析覆盖率**：**10.8%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`7.2–13.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**8.1%**
- **高频实验与表格规范（实测覆盖率）**：`{'statistical_significance_tests': {'count': 26, 'pct': 70.3}, 'hardware_or_real_testbed': {'count': 22, 'pct': 59.5}, 'mean_plus_minus_std': {'count': 16, 'pct': 43.2}, 'bold_underline_best_second': {'count': 6, 'pct': 16.2}, 'metric_arrows_up_down': {'count': 2, 'pct': 5.4}, 'monte_carlo_or_crb_simulations': {'count': 1, 'pct': 2.7}}`

---

## 三、ToH 真刊 PDF 矢量提取高频配色 DNA（实测 `20` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCA404` `#FC8C04` `#FC7C04` `#FC4404` `#FCCC04` `#FC3404` `#FCBC04` `#FCD404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#FC7C0C` `#1C74B4` `#0474BC` `#DC541C` `#D4242C` `#2CA42C` `#4C74B4` `#7C2C8C`

```python
# IEEE ToH 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#FC7C0C", "#1C74B4", "#0474BC", "#DC541C", "#D4242C", "#2CA42C"]
FILL_COLORS   = ["#FCA404", "#FC8C04", "#FC7C04", "#FC4404", "#FCCC04"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**71.4%** ｜ **Conclusion 词数中位**：**276.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **44.0 篇**（本库 OA 实测中位 **40.0 篇**，Q1–Q3：`29.0–50.0`）
- **文献时效铁律**：近 3 年文献中位占 **24.7%**，近 5 年中位占 **42.7%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
