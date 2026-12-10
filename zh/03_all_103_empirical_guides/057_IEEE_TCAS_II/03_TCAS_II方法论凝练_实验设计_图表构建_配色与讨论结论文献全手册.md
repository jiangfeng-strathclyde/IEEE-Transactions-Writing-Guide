# IEEE Transactions on Circuits and Systems II: Express Briefs（TCAS-II）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（63 篇实测）
- **编号公式中位**：**7.5 个**（Q1–Q3：`4.0–14.0`）
- **正式定理/引理覆盖率**：**14.3%** ｜ **数学证明覆盖率**：**6.3%**
- **Algorithm 伪代码覆盖率**：**14.3%** ｜ **复杂度分析覆盖率**：**38.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**5.0 张**（Q1–Q3：`4.0–8.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**4.8%** ｜ **全文开源代码占比**：**6.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 34, 'pct': 54.0}, 'mean_plus_minus_std': {'count': 13, 'pct': 20.6}, 'monte_carlo_or_crb_simulations': {'count': 11, 'pct': 17.5}, 'bold_underline_best_second': {'count': 3, 'pct': 4.8}, 'statistical_significance_tests': {'count': 1, 'pct': 1.6}, 'metric_arrows_up_down': {'count': 1, 'pct': 1.6}}`

---

## 三、TCAS-II 真刊 PDF 矢量提取高频配色 DNA（实测 `38` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#04B454` `#FCF4CC` `#FCC404` `#FCCCCC` `#048404` `#548434` `#0474BC` `#4474C4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#7C2C8C` `#04B454` `#048404` `#C40404` `#047C04` `#0474C4` `#CC0404`

```python
# IEEE TCAS-II 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#7C2C8C", "#04B454", "#048404", "#C40404", "#047C04"]
FILL_COLORS   = ["#04B454", "#FCF4CC", "#FCC404", "#FCCCCC", "#048404"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**16.1%** ｜ **Conclusion 词数中位**：**121.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **18.0 篇**（本库 OA 实测中位 **19.5 篇**，Q1–Q3：`17.0–24.8`）
- **文献时效铁律**：近 3 年文献中位占 **32.6%**，近 5 年中位占 **52.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
