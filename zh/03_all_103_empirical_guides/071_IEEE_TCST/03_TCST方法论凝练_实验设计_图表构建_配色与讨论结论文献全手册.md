# IEEE Transactions on Control Systems Technology（TCST）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（150 篇实测）
- **编号公式中位**：**38.0 个**（Q1–Q3：`26.0–53.0`）
- **正式定理/引理覆盖率**：**68.0%** ｜ **数学证明覆盖率**：**54.7%**
- **Algorithm 伪代码覆盖率**：**24.7%** ｜ **复杂度分析覆盖率**：**28.7%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`8.0–13.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**12.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 55, 'pct': 36.7}, 'hardware_or_real_testbed': {'count': 53, 'pct': 35.3}, 'monte_carlo_or_crb_simulations': {'count': 38, 'pct': 25.3}, 'bold_underline_best_second': {'count': 21, 'pct': 14.0}, 'statistical_significance_tests': {'count': 4, 'pct': 2.7}, 'metric_arrows_up_down': {'count': 2, 'pct': 1.3}}`

---

## 三、TCST 真刊 PDF 矢量提取高频配色 DNA（实测 `44` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#DC541C` `#A4CC3C` `#749CCC` `#FC8404` `#4474C4` `#840404` `#7C2C8C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#ECB424` `#7C2C8C` `#74AC34` `#4CBCEC` `#A4142C` `#048CDC`

```python
# IEEE TCST 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#7C2C8C", "#74AC34", "#4CBCEC"]
FILL_COLORS   = ["#0474BC", "#DC541C", "#A4CC3C", "#749CCC", "#FC8404"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**10.9%** ｜ **Conclusion 词数中位**：**220.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **36.0 篇**（本库 OA 实测中位 **37.0 篇**，Q1–Q3：`31.0–47.0`）
- **文献时效铁律**：近 3 年文献中位占 **19.1%**，近 5 年中位占 **33.3%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
