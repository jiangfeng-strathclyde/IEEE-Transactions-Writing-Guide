# IEEE Transactions on Smart Grid（TSG）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**24.0 个**（Q1–Q3：`16.0–33.0`）
- **正式定理/引理覆盖率**：**41.4%** ｜ **数学证明覆盖率**：**35.5%**
- **Algorithm 伪代码覆盖率**：**45.9%** ｜ **复杂度分析覆盖率**：**45.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–12.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**2.7%** ｜ **全文开源代码占比**：**16.8%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 76, 'pct': 34.5}, 'hardware_or_real_testbed': {'count': 67, 'pct': 30.5}, 'mean_plus_minus_std': {'count': 45, 'pct': 20.5}, 'bold_underline_best_second': {'count': 37, 'pct': 16.8}, 'statistical_significance_tests': {'count': 10, 'pct': 4.5}, 'metric_arrows_up_down': {'count': 8, 'pct': 3.6}}`

---

## 三、TSG 真刊 PDF 矢量提取高频配色 DNA（实测 `51` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#1C74B4` `#ECB424` `#2CA42C` `#FCCCCC` `#DCECFC` `#5C9CD4` `#FC7C0C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#048404` `#0474BC` `#DC541C` `#1C74B4` `#ECB424` `#2CA42C` `#FC7C0C` `#D4242C`

```python
# IEEE TSG 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#048404", "#0474BC", "#DC541C", "#1C74B4", "#ECB424", "#2CA42C"]
FILL_COLORS   = ["#0474BC", "#1C74B4", "#ECB424", "#2CA42C", "#FCCCCC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**15.3%** ｜ **Conclusion 词数中位**：**215.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **37.0 篇**（本库 OA 实测中位 **37.0 篇**，Q1–Q3：`31.0–45.0`）
- **文献时效铁律**：近 3 年文献中位占 **37.0%**，近 5 年中位占 **56.9%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
