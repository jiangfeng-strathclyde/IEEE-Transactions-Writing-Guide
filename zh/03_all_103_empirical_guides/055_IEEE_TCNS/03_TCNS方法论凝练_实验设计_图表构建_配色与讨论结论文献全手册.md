# IEEE Transactions on Control of Network Systems（TCNS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（150 篇实测）
- **编号公式中位**：**33.0 个**（Q1–Q3：`21.0–48.0`）
- **正式定理/引理覆盖率**：**93.3%** ｜ **数学证明覆盖率**：**79.3%**
- **Algorithm 伪代码覆盖率**：**34.0%** ｜ **复杂度分析覆盖率**：**36.7%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**6.0 张**（Q1–Q3：`4.0–7.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**1.3%** ｜ **全文开源代码占比**：**13.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 39, 'pct': 26.0}, 'monte_carlo_or_crb_simulations': {'count': 33, 'pct': 22.0}, 'bold_underline_best_second': {'count': 25, 'pct': 16.7}, 'hardware_or_real_testbed': {'count': 13, 'pct': 8.7}, 'metric_arrows_up_down': {'count': 7, 'pct': 4.7}, 'statistical_significance_tests': {'count': 2, 'pct': 1.3}}`

---

## 三、TCNS 真刊 PDF 矢量提取高频配色 DNA（实测 `48` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#DC541C` `#A4CC3C` `#1C74B4` `#74AC34` `#7C2C8C` `#0474BC` `#4CBCEC` `#ECB424`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#048CDC` `#DC541C` `#7C2C8C` `#ECB424` `#A4142C` `#1C74B4` `#74AC34`

```python
# IEEE TCNS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#048CDC", "#DC541C", "#7C2C8C", "#ECB424", "#A4142C"]
FILL_COLORS   = ["#DC541C", "#A4CC3C", "#1C74B4", "#74AC34", "#7C2C8C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**11.0%** ｜ **Conclusion 词数中位**：**175.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **38.0 篇**（本库 OA 实测中位 **35.0 篇**，Q1–Q3：`30.2–41.8`）
- **文献时效铁律**：近 3 年文献中位占 **18.9%**，近 5 年中位占 **35.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
