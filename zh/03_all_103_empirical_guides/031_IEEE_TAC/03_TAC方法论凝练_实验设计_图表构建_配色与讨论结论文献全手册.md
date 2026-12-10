# IEEE Transactions on Automatic Control（TAC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**40.0 个**（Q1–Q3：`25.2–63.8`）
- **正式定理/引理覆盖率**：**97.7%** ｜ **数学证明覆盖率**：**91.4%**
- **Algorithm 伪代码覆盖率**：**33.2%** ｜ **复杂度分析覆盖率**：**30.5%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**4.0 张**（Q1–Q3：`3.0–6.0`）
- **表数中位**：**1.0 张**（Q1–Q3：`1.0–2.0`）
- **消融实验占比**：**0.9%** ｜ **全文开源代码占比**：**19.1%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 48, 'pct': 21.8}, 'mean_plus_minus_std': {'count': 47, 'pct': 21.4}, 'bold_underline_best_second': {'count': 30, 'pct': 13.6}, 'hardware_or_real_testbed': {'count': 14, 'pct': 6.4}, 'statistical_significance_tests': {'count': 11, 'pct': 5.0}, 'metric_arrows_up_down': {'count': 7, 'pct': 3.2}}`

---

## 三、TAC 真刊 PDF 矢量提取高频配色 DNA（实测 `40` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#4CBCEC` `#1C74B4` `#FC7C0C` `#ECB424` `#04B454` `#A4142C` `#DC541C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#ECB424` `#7C2C8C` `#048CDC` `#4CBCEC` `#74AC34` `#A4142C`

```python
# IEEE TAC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#7C2C8C", "#048CDC", "#4CBCEC"]
FILL_COLORS   = ["#0474BC", "#4CBCEC", "#1C74B4", "#FC7C0C", "#ECB424"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**7.0%** ｜ **Conclusion 词数中位**：**161.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **35.0 篇**（本库 OA 实测中位 **38.0 篇**，Q1–Q3：`28.0–48.0`）
- **文献时效铁律**：近 3 年文献中位占 **17.0%**，近 5 年中位占 **32.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
