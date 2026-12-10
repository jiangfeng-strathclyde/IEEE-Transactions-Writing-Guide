# IEEE Transactions on Green Communications and Networking（TGCN）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（92 篇实测）
- **编号公式中位**：**39.0 个**（Q1–Q3：`23.0–53.0`）
- **正式定理/引理覆盖率**：**45.7%** ｜ **数学证明覆盖率**：**44.6%**
- **Algorithm 伪代码覆盖率**：**56.5%** ｜ **复杂度分析覆盖率**：**70.7%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`7.0–11.2`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–4.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**8.7%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 57, 'pct': 62.0}, 'hardware_or_real_testbed': {'count': 52, 'pct': 56.5}, 'bold_underline_best_second': {'count': 22, 'pct': 23.9}, 'mean_plus_minus_std': {'count': 9, 'pct': 9.8}, 'statistical_significance_tests': {'count': 2, 'pct': 2.2}}`

---

## 三、TGCN 真刊 PDF 矢量提取高频配色 DNA（实测 `51` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#DC541C` `#4474C4` `#FCE49C` `#ECB424` `#FCF4CC` `#D4ECD4` `#DCECF4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#74AC34` `#ECB424` `#7C2C8C` `#048404` `#4CBCEC` `#FCA404`

```python
# IEEE TGCN 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#74AC34", "#ECB424", "#7C2C8C", "#048404"]
FILL_COLORS   = ["#0474BC", "#DC541C", "#4474C4", "#FCE49C", "#ECB424"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**10.1%** ｜ **Conclusion 词数中位**：**214.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **40.0 篇**（本库 OA 实测中位 **40.5 篇**，Q1–Q3：`32.0–50.0`）
- **文献时效铁律**：近 3 年文献中位占 **41.5%**，近 5 年中位占 **64.3%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
