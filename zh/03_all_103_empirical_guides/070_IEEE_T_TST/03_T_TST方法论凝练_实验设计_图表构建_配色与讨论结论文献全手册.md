# IEEE Transactions on Terahertz Science and Technology（T-TST）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（48 篇实测）
- **编号公式中位**：**7.5 个**（Q1–Q3：`3.0–11.0`）
- **正式定理/引理覆盖率**：**0.0%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**0.0%** ｜ **复杂度分析覆盖率**：**6.2%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`8.0–12.8`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**6.2%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 34, 'pct': 70.8}, 'mean_plus_minus_std': {'count': 24, 'pct': 50.0}, 'bold_underline_best_second': {'count': 7, 'pct': 14.6}, 'monte_carlo_or_crb_simulations': {'count': 4, 'pct': 8.3}, 'statistical_significance_tests': {'count': 1, 'pct': 2.1}}`

---

## 三、T-TST 真刊 PDF 矢量提取高频配色 DNA（实测 `28` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FCFC04` `#0474BC` `#DC541C` `#C4DCF4` `#04BCFC` `#0484FC` `#FCC404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#ECB424` `#DC541C` `#FC8404` `#048404` `#042CFC` `#FC84FC` `#3CAC6C`

```python
# IEEE T-TST 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#ECB424", "#DC541C", "#FC8404", "#048404", "#042CFC"]
FILL_COLORS   = ["#A4CC3C", "#FCFC04", "#0474BC", "#DC541C", "#C4DCF4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**25.6%** ｜ **Conclusion 词数中位**：**213.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **35.0 篇**（本库 OA 实测中位 **30.5 篇**，Q1–Q3：`24.8–40.0`）
- **文献时效铁律**：近 3 年文献中位占 **25.0%**，近 5 年中位占 **35.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
