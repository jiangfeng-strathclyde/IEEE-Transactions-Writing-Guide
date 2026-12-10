# IEEE Transactions on Antennas and Propagation（TAP）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**16.0 个**（Q1–Q3：`7.0–29.0`）
- **正式定理/引理覆盖率**：**3.6%** ｜ **数学证明覆盖率**：**1.8%**
- **Algorithm 伪代码覆盖率**：**7.7%** ｜ **复杂度分析覆盖率**：**25.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**11.0 张**（Q1–Q3：`8.0–15.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.5%** ｜ **全文开源代码占比**：**2.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 119, 'pct': 54.1}, 'mean_plus_minus_std': {'count': 113, 'pct': 51.4}, 'monte_carlo_or_crb_simulations': {'count': 80, 'pct': 36.4}, 'bold_underline_best_second': {'count': 26, 'pct': 11.8}, 'statistical_significance_tests': {'count': 6, 'pct': 2.7}, 'metric_arrows_up_down': {'count': 2, 'pct': 0.9}}`

---

## 三、TAP 真刊 PDF 矢量提取高频配色 DNA（实测 `36` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#DC541C` `#0404CC` `#04BCFC` `#FCDC04` `#74AC34` `#EC1C24` `#048CFC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#7C2C8C` `#74AC34` `#ECB424` `#4CBCEC` `#048404` `#A4142C`

```python
# IEEE TAP 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#7C2C8C", "#74AC34", "#ECB424", "#4CBCEC"]
FILL_COLORS   = ["#0474BC", "#DC541C", "#0404CC", "#04BCFC", "#FCDC04"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**15.2%** ｜ **Conclusion 词数中位**：**251.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **35.0 篇**，Q1–Q3：`25.0–47.8`）
- **文献时效铁律**：近 3 年文献中位占 **23.5%**，近 5 年中位占 **40.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
