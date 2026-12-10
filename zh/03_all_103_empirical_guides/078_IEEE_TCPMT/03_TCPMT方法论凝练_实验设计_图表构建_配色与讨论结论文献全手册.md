# IEEE Transactions on Components, Packaging and Manufacturing Technology（TCPMT）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（33 篇实测）
- **编号公式中位**：**5.0 个**（Q1–Q3：`3.0–11.5`）
- **正式定理/引理覆盖率**：**3.0%** ｜ **数学证明覆盖率**：**3.0%**
- **Algorithm 伪代码覆盖率**：**9.1%** ｜ **复杂度分析覆盖率**：**12.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**12.0 张**（Q1–Q3：`9.0–16.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`2.0–4.0`）
- **消融实验占比**：**3.0%** ｜ **全文开源代码占比**：**0.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 19, 'pct': 57.6}, 'mean_plus_minus_std': {'count': 12, 'pct': 36.4}, 'monte_carlo_or_crb_simulations': {'count': 6, 'pct': 18.2}, 'bold_underline_best_second': {'count': 2, 'pct': 6.1}, 'statistical_significance_tests': {'count': 1, 'pct': 3.0}, 'metric_arrows_up_down': {'count': 1, 'pct': 3.0}}`

---

## 三、TCPMT 真刊 PDF 矢量提取高频配色 DNA（实测 `24` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#5C9CD4` `#04B454` `#0474BC` `#DC541C` `#FCFC04` `#1C74B4` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#5C9CD4` `#0474C4` `#04B454` `#FC8404` `#2CCC74` `#2C3C54`

```python
# IEEE TCPMT 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#5C9CD4", "#0474C4", "#04B454", "#FC8404"]
FILL_COLORS   = ["#A4CC3C", "#5C9CD4", "#04B454", "#0474BC", "#DC541C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**36.4%** ｜ **Conclusion 词数中位**：**233.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **29.0 篇**（本库 OA 实测中位 **26.0 篇**，Q1–Q3：`23.0–33.0`）
- **文献时效铁律**：近 3 年文献中位占 **15.2%**，近 5 年中位占 **31.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
