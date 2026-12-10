# IEEE Transactions on Systems, Man, and Cybernetics: Systems（TSMC:S）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（80 篇实测）
- **编号公式中位**：**24.0 个**（Q1–Q3：`10.0–39.0`）
- **正式定理/引理覆盖率**：**48.8%** ｜ **数学证明覆盖率**：**48.8%**
- **Algorithm 伪代码覆盖率**：**51.2%** ｜ **复杂度分析覆盖率**：**46.2%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`6.0–12.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**8.8%** ｜ **全文开源代码占比**：**18.8%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 25, 'pct': 31.2}, 'hardware_or_real_testbed': {'count': 24, 'pct': 30.0}, 'mean_plus_minus_std': {'count': 23, 'pct': 28.8}, 'bold_underline_best_second': {'count': 12, 'pct': 15.0}, 'statistical_significance_tests': {'count': 7, 'pct': 8.8}, 'metric_arrows_up_down': {'count': 4, 'pct': 5.0}}`

---

## 三、TSMC:S 真刊 PDF 矢量提取高频配色 DNA（实测 `43` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#FCCCCC` `#0474BC` `#DC541C` `#DCECF4` `#ECB424` `#FCDC64` `#FCFCDC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#74AC34` `#DC541C` `#ECB424` `#FC7C0C` `#2CA42C` `#1C74B4` `#FC8404`

```python
# IEEE TSMC:S 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#74AC34", "#DC541C", "#ECB424", "#FC7C0C", "#2CA42C"]
FILL_COLORS   = ["#FCF4CC", "#FCCCCC", "#0474BC", "#DC541C", "#DCECF4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**22.7%** ｜ **Conclusion 词数中位**：**265.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **47.0 篇**（本库 OA 实测中位 **46.0 篇**，Q1–Q3：`38.0–54.0`）
- **文献时效铁律**：近 3 年文献中位占 **25.8%**，近 5 年中位占 **43.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
