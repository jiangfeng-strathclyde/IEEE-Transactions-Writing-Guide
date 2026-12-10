# IEEE Transactions on Molecular, Biological, and Multi-Scale Communications（TMBMC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（40 篇实测）
- **编号公式中位**：**32.5 个**（Q1–Q3：`14.0–49.5`）
- **正式定理/引理覆盖率**：**40.0%** ｜ **数学证明覆盖率**：**32.5%**
- **Algorithm 伪代码覆盖率**：**20.0%** ｜ **复杂度分析覆盖率**：**27.5%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–10.5`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**2.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 25, 'pct': 62.5}, 'hardware_or_real_testbed': {'count': 14, 'pct': 35.0}, 'mean_plus_minus_std': {'count': 9, 'pct': 22.5}, 'bold_underline_best_second': {'count': 7, 'pct': 17.5}, 'metric_arrows_up_down': {'count': 2, 'pct': 5.0}, 'statistical_significance_tests': {'count': 1, 'pct': 2.5}}`

---

## 三、TMBMC 真刊 PDF 矢量提取高频配色 DNA（实测 `31` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#049C04` `#FC6C2C` `#04B454` `#A4CC3C` `#D4ECFC` `#0474BC` `#1C74B4` `#04048C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#048404` `#049C04` `#DC541C` `#A4142C` `#2CA42C` `#FC3434` `#FC6C2C`

```python
# IEEE TMBMC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#048404", "#049C04", "#DC541C", "#A4142C", "#2CA42C"]
FILL_COLORS   = ["#049C04", "#FC6C2C", "#04B454", "#A4CC3C", "#D4ECFC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**25.6%** ｜ **Conclusion 词数中位**：**250.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **35.5 篇**（本库 OA 实测中位 **38.0 篇**，Q1–Q3：`28.2–49.2`）
- **文献时效铁律**：近 3 年文献中位占 **26.9%**，近 5 年中位占 **43.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
