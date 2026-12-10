# IEEE Transactions on Circuits and Systems I: Regular Papers（TCAS-I）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **127 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TCAS-I** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TCAS-I 专属领域问题基因与避坑红线

### `#52` IEEE Transactions on Circuits and Systems I: Regular Papers（TCAS-I）
- **基本定位与主办学会**：IEEE Circuits and Systems Society（CASS）核心旗舰长文正刊（与 JSSC、TCAS-II 并称电路界顶流），在刊正常，覆盖模拟、射频、混合信号、电源管理、数字电路、非线性动力学与电路理论。
- **一句话看懂审稿人口味**：**“电路与系统级原创深度 + 严密电路小信号/噪声/稳定性解析推导 + 压倒性综合优值（FoM）量化对比！”** 无论是流片实测芯片（Silicon Measurement）还是极具理论突破的后仿真（Post-Layout Simulation）/非线性电路数学理论，都要把电路底层物理与权衡讲透。
- **科学问题基因与高命中切入范式**：
  1. **高精度模拟/混合信号与射频集成电路**：超低功耗 ADC/DAC、亚皮秒抖动 PLL、高能效 PMIC/DC-DC 芯片、宽带 LNA/PA 与感存算混合电路。
  2. **高速数字/通信基带与信号处理电路**：极化码/LDPC/后量子密码低延迟高吞吐硬件架构、近似计算与高能效 DSP 核。
  3. **非线性电路、忆阻器与混沌系统理论**：忆阻神经网络硬件电路、复杂同步动力学与抗物理攻击硬件安全电路（PUF/TRNG）。
- **典型写作骨架与证据硬通货**：10–14 页；极少独立 Related Work（常在引言和文末大型 `Comparison Table` 中与近 5 年 JSSC/ISSCC/TCAS-I 论文逐项硬刚）；硬通货为**完整晶体管级电路原理图 + 噪声/增益/带宽/稳定性解析公式 + 芯片显微照片（Die Photo，流片实测极度加分！）或工艺角 PVT/蒙特卡洛后仿结果 + 标准化 FoM 对比总表**。
- **高频拒稿红线**：① 模拟/射频电路仅跑理想原理图前仿（无寄生版图后仿、无 PVT/蒙特卡洛失配分析、无流片实测）；② 对比表里故意遗漏近 3 年 JSSC/TCAS-I 先进指标；③ 纯软件算法无任何电路架构或硬件综合落地。
- **近亲分流**：5 页单点快报去 **TCAS-II**；专攻 AI 芯片电路去 **TCASAI**；纯数字 VLSI 系统去 **TVLSI**；纯器件物理去 **TED**。

---

---

## 二、从全量无偏热点看 TCAS-I 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`accelerator`(20), `architecture`(18), `cmos`(17), `control`(13), `bit`(11), `adc`(11), `voltage`(10), `sensor`(9), `ghz`(9), `sup`(9), `achieving`(9), `error`(9), `circuits`(9), `energy-efficient`(9), `reconfigurable`(8)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - An RRAM-Based Compute-in-Memory Ising Machine With Application-Adaptive Reconfigurable Topology and Precision
  - Complex Frequency as Generalized Eigenvalue
  - A 2.82--4.76 mV/LSB Ultra-High-Resolution and Wide-Range All-Digital Voltage Sensor at 2 GHz for Fast Droop Detection and Mitigation
  - EVA: A 16-mm <sup>2</sup> 1.54 TFLOPS Tile-Based Accelerator for Evolvable Edge Computing
  - A Digitally Enhanced Capacitively Coupled VCO-Based CTDSM Featuring Mostly Digital Configurable RRL and PLL-Based Impedance Boosting for Biopotential Recording
  - A 2.4-GHz Fully Integrated CMOS Rectifier With a Self-Optimizing Inductive Matching Network Achieving 22-dB PDR for RF Energy Harvesting
  - A 23--33-GHz Variable-Gain Phase Shifter With X-Type Attenuator Array and Complementary Control Scheme
  - A Refresh-Free eDRAM-CIM Accelerator With UniPD Design-Space Exploration for Unified Prefill-Decoding LLM Inference
  - A 5-bit 30-GHz-Bandwidth Attenuation Adjustable Channel Emulator for 56Gbaud SerDes Testing System
  - An Energy-and Area-Efficient AdEx Neuron Design Based on a Novel Area-Efficient Fast-Convergence CORDIC
  - An ES <sup>2</sup> VPWM Technique for Current Reconstruction and Error Suppression in T-Type Three-Level Inverters With Neutral Current Sensor
  - MUSE: A Multi-User Multi-Stream Channel Estimator for Next-Generation CF-mMIMO Systems

---

## 三、TCAS-I “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **20.0 个**、定理覆盖率 **15.7%**、伪代码 **26.8%**、复杂度 **48.8%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **12.5 张**、表数中位 **3.0 张**、消融覆盖率 **7.9%**、开源代码 **15.7%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TCAS-I**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
