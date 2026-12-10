# IEEE Transactions on Cybernetics（TCYB）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（94 篇实测）
- **编号公式中位**：**21.0 个**（Q1–Q3：`11.0–36.0`）
- **正式定理/引理覆盖率**：**31.9%** ｜ **数学证明覆盖率**：**24.5%**
- **Algorithm 伪代码覆盖率**：**52.1%** ｜ **复杂度分析覆盖率**：**42.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`5.0–11.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.0–7.0`）
- **消融实验占比**：**16.0%** ｜ **全文开源代码占比**：**22.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 30, 'pct': 31.9}, 'bold_underline_best_second': {'count': 27, 'pct': 28.7}, 'hardware_or_real_testbed': {'count': 25, 'pct': 26.6}, 'statistical_significance_tests': {'count': 15, 'pct': 16.0}, 'monte_carlo_or_crb_simulations': {'count': 15, 'pct': 16.0}, 'metric_arrows_up_down': {'count': 6, 'pct': 6.4}}`

---

## 三、TCYB 真刊 PDF 矢量提取高频配色 DNA（实测 `49` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#04B454` `#DCECF4` `#4474C4` `#A4CC3C` `#FC8C04` `#4C84BC` `#FCCCCC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#7C2C8C` `#74AC34` `#ECB424` `#04B454` `#1C74B4` `#4CBCEC`

```python
# IEEE TCYB 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#7C2C8C", "#74AC34", "#ECB424", "#04B454"]
FILL_COLORS   = ["#0474BC", "#04B454", "#DCECF4", "#4474C4", "#A4CC3C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**16.7%** ｜ **Conclusion 词数中位**：**222.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **45.0 篇**（本库 OA 实测中位 **49.0 篇**，Q1–Q3：`39.0–61.0`）
- **文献时效铁律**：近 3 年文献中位占 **26.9%**，近 5 年中位占 **44.6%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
