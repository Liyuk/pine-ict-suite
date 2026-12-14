# 原书理论蒸馏与个人理解调整

本套件的思想骨架蒸馏自 WADE_FX_SETUPS 所著的《Market Structure And Powerful Setups: Forex Market Price Action》（全书 153 页），并结合了跨市场实战经验与 TradingView 工程约束，做了大量**量化过滤、周期解耦与防重绘改造**。

> [!NOTE]
> **版权说明**：原书 PDF 为第三方版权材料，未随公开仓库分发；本地可将原书副本置于 `references/`（已被 `.gitignore` 排除）对照学习。

---

## 一、原书 8 章核心内容蒸馏

### Chapter 1 · The Basics（基础构件）
- **Expansion（推进）与 Retracement（回撤）**（p.4–6）：趋势由同向脉冲推进（E）与反向修正回撤（R）交替构成。
- **Fibonacci 50% 与 OTE**（p.7–8）：用斐波那契界定回撤终点，重点关注 **50%（平衡位）** 与 **OTE 区间（0.62 / 0.705 / 0.79）**。
- **BMS（Break In Market Structure）**（p.9–10）：价格**收盘**突破已确认摆动高点或跌破摆动低点；顺着 HTF BMS 方向交易，**BMS 之后永远先等回撤，不追突破**。
- **RH / RL（Range High / Range Low）**（p.11–13）：每次 BMS 之后都会形成新的震荡区间边界（RH 与 RL），回撤至该区间的 50%/OTE 形成低风险入场点。
- **SMS（Failure Swing，失败摆动）**（p.14–16）：上升趋势中价格未能再创新高（形成更低高点），随后跌破前低（BMS），标志原趋势终结、反转启动（下降趋势反之）。

### Chapter 2 · Market Structure（市场结构）
- 市场永远处于三种状态之一：**Consolidation（盘整）、Uptrend（上升）、Downtrend（下降）**（p.18）。
- 上升趋势的本质不仅是 HH/HL，而是**不断突破摆动高点（Breaking Swing Highs）并守住摆动低点（Respecting Swing Lows）**（p.19）。
- 明确命名 **LRB（Low Risk Buy）** 与 **LRS（Low Risk Sell）**（p.12, p.21–22）：BMS 之后价格回撤进入 50%/OTE 区域的位置。

### Chapter 3 · Liquidity（流动性与猎杀）
- 流动性即**止损单聚集区**（Banks/MM 需要对手盘才能成交大额仓位，p.25–27）。
- **BSL（Buy Stops Liquidity，卖单止损聚集区）**（p.29–36）：关注 **PMH、PWH、PDH、HOD、Old High（摆动高点）、Equal Highs（零售阻力）**；BSL 被扫后市场倾向向下反转。
- **SSL（Sell Stops Liquidity，买单止损聚集区）**（p.37–44）：关注 **PML、PWL、PDL、LOD、Old Low（摆动低点）、Equal Lows（零售支撑）**；SSL 被扫后市场倾向向上反转。
- **SH（Stop Hunt）与高影响新闻**（p.46–49）：对流动性区的假突破；机构常借 High Impact News 完成扫损与建仓。

### Chapter 4 · Order Blocks（订单块）
- **Bullish OB**（p.52–54）：导致向上 BMS 的推进之前**最后一根阴线**；原书第 53 页示意图以 `Open` 为买单入场、以 `Low` 为止损下沿。
- **Bearish OB**（p.55–57）：导致向下 BMS 的推进之前**最后一根阳线**；原书第 56 页示意图以 `Open` 为卖单入场、以 `High` 为止损上沿。

### Chapter 5 · Daily Range Price Action（日内波幅与时段）
- **Daily Range OHLC**（p.58–60）：由 Open（`D.O`）、LOD、HOD、Close 构成；多头日先下探制造下影（M），再向上推进（D）。
- **三大核心时段（原书采用 UTC+2）**（p.61–71）：
  - **Asian Session**：`02:00–08:00`，通常为 20–40 pips 的低流动性盘整；
  - **London Open（LO）**：`09:00–11:00/12:00`，常制造当日高/低点（向真实方向相反一侧扫流动性）；
  - **New York Open（NYO）**：`14:00–16:00/17:00`，常为伦敦制造日内极值后的回撤延续，有时也会直接制造日内极值。
- **AMD（Accumulation, Manipulation, Distribution）**（p.72–78）：
  - `A` 常见于亚盘盘整（但不局限于亚盘，p.72 明确指出 *"it may not be the Asian session"*）；
  - `M` 多发生于 LO/NYO 开盘，向真实方向反侧假突破扫流动性；
  - `D` 为机构平仓/主趋势释放阶段。

### Chapter 6 · Powerful Setups（四大核心战法）
1. **Turtle Soup（TSS / TSL）**（p.80–86）：等价于针对关键流动性位的 Stop Hunt 假突破；原书外汇经验值为扫过 `5–20 pips` 后反向入场，最小 `10 pips` 止损。
2. **SH + BMS + RTO**（p.87–92）：先扫流动性（SH）→ 出现反向结构突破（BMS）确认 SH → 价格首次回到订单块（RTO）入场。
3. **SMS + BMS + RTO**（p.93–98）：先出现失败摆动（SMS）→ 反向 BMS 确认趋势反转 → 回到对应订单块（RTO）入场。
4. **AMD**（p.99–101）：A 盘整 → M 扫边界 → 在 D 阶段通过 `Simple RTO`、`SH+BMS+RTO` 或 `SMS+BMS+RTO` 顺势入场。

### Chapter 7 & 8 · Confluence、多周期协同与实盘案例（p.102–152）
- **至少 2 个共振因子（Confluence）才入场**（p.103–104）：HTF 分析、LO/NYO 时段、HTF 关键位在 LTF 精炼入场、多战法组合、高影响新闻窗口。
- **多周期搭配（p.106）**：
  - **Swing Trading**：HTF `W / D / 4H` → 入场 `1H / 30m / 15m`（有时 4H）
  - **Short Term Trading**：HTF `D / 4H / 1H` → 入场 `30m / 15m`（有时 1H）
  - **Day Trades & Scalps**：HTF `4H / 1H / 30m` → 入场 `15m / 5m / 1m`（有时 30m）
- **Chapter 8 经典验证标的**：`EUR/USD`、`GBP/USD`、`GBP/CHF`、`USD/CAD`、`AUD/USD`、`NASDAQ (US100)`，覆盖了 `D.O`（p.139–140, 144）与 `HOTW`（p.134, 139）等关键位。

---

## 二、原书概念 → 代码实现与个人理解调整对照表

在将原书理论转化为跨市场（外汇、黄金、加密、美股指期货）可用的 Pine v6 指标时，加入了以下**关键的个人理解与工程化调整**：

| 维度 | 原书做法（PDF） | 套件中的个人调整与工程改造 | 所在模块 |
| :--- | :--- | :--- | :--- |
| **结构命名与确认** | 统一称 `BMS`，默认等收盘 | 同时支持 `BOS / CHoCH` 与 `BMS` 两种标签风格；严格在 `barstate.isconfirmed` 后落盘，盘中仅用淡色 `BMS (Live)` 临时提示（不重绘） | [01](../indicators/01-structure-ob-ote.md) |
| **SMS 与 BMS 关系** | 先失败摆动，再破结构 | 拆为两态：`SMS?`（锚定在失败摆动点）→ 反向突破确认时合并标注 `BMS + SMS✓`（或 `CHoCH + SMS✓`），不要求第二次重复突破 | [01](../indicators/01-structure-ob-ote.md) |
| **OB 质量过滤** | 突破前最后一根反向 K 线 | **新增位移/FVG 硬过滤（`requireDispOb`）**：要求推进段存在 `≥ 1.1×ATR` 实体或 FVG 缺口，大幅减少假 OB 噪音 | [01](../indicators/01-structure-ob-ote.md) |
| **OB 区间口径与精炼** | 示意图多用 `Open–Extreme` | 同时支持 `Body Only`（默认，更紧凑）、`Open to Extreme (PDF)`、`Full Candle`；**新增超大 OB 自动精炼（`refineLargeOb`）**：宽度 `> 1.5×ATR` 时自动砍半取近端 50% | [01](../indicators/01-structure-ob-ote.md) |
| **Pending OB（前瞻）** | 仅事后看 BOS 后的 OB | **新增 `Pending OB`**：在尚未完成 BOS、但已出现 `≥ 1.1×ATR` 位移且锚定近 10 根极值时提前画出虚线 `OB? [Pending]`，突破后自动转正 | [01](../indicators/01-structure-ob-ote.md) |
| **OB 生命周期与视觉减噪** | 静态画框 | 引入 `Fresh → RTO → Inval` 3 态管理 + 每侧最多保留 `maxObPerSide=1`（默认）+ `20×ATR` 距离过滤 + `250` 根年龄淘汰 | [01](../indicators/01-structure-ob-ote.md) |
| **LRB / LRS 确认** | 回撤到 50%/OTE 即标注 | 拆为 **候选 `LRB?/LRS?`（进入 OTE）→ 确认 `LRB✓/LRS✓`（叠加内部结构反向 iBMS）**，且可选顺应大周期 Swing 趋势过滤 | [01](../indicators/01-structure-ob-ote.md) |
| **HTF 投射** | 人工切大周期画框再切回小周期 | 自动按当前图周期匹配 HTF（15m→1H、1H→4H、4H→1D…），用 `[1]` 收盘偏移零重绘投射 HTF 方向与最近 HTF OB | [01](../indicators/01-structure-ob-ote.md) |
| **跨品种容差与扫损距离** | 经验固定值（如 20–40 pips、5–20 pips） | **全部改用 `ATR(14)` 比例归一化**（如 EQH/EQL 容差 `0.15×ATR`、最小扫损 `0.10×ATR`），外汇/黄金/BTC/纳指无需手工换算点数 | [02](../indicators/02-liquidity-sh.md) |
| **HTF 关键位自动分层** | 人工按需画 D/W/M | **新增 `autoHtfLayers`**：`≤1H` 不画 PWH/PWL、`≤4H` 以下不画 PMH/PML，防止日内图表被周/月线撑变形 | [02](../indicators/02-liquidity-sh.md) |
| **SH / Turtle Soup 双阶段** | p.80–86 快速收回 vs p.88 SH+BMS | 融合为**两阶段引擎**：Stage 1 实时收回 `TS▲/TS▼`（`reclaimBars=3`）→ Stage 2 反向内部 `iBMS` 确认 `SH+iBMS`；叠加 **影线 ≥35% 或放量（≥20-SMA）** 质量过滤与 `Smart/Strict` 趋势过滤 | [02](../indicators/02-liquidity-sh.md) |
| **SH 止损参考线** | 人工标 SL | **新增 `showShSlRef`**：确认 SH 后自动在扫损极值处画 `SH▼ SL / SH▲ SL` 参考线，被实体/价格打穿后自动清除 | [02](../indicators/02-liquidity-sh.md) |
| **AMD 与时段解耦** | 传统上常把 AMD 绑定在亚盘/伦敦盘 | **彻底解耦为 03 与 05 两个独立指标**：03 在 **4H/1H/15m/5m 全周期** 自动识别紧致盘整 `A` → 扫边界 `M` → 反向 BMS 派发 `D✓`；05 专注 `≤1H` 时段箱体 | [03](../indicators/03-amd.md), [05](../indicators/05-sessions.md) |
| **SMT 跨品种背离** | 原书未系统展开 | **新增第 4 模块 `04_ICT_SMT_Divergence.pine`**：支持正相关/负相关标的、摆动点窗口对齐与防误配提示 | [04](../indicators/04-smt-divergence.md) |
