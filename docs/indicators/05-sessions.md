# 05 · Sessions & Killzones (Intraday)

- **源码文件**：[`indicators/05_ICT_Sessions.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/05_ICT_Sessions.pine)
- **TradingView 指标名**：`ICT/SMC 5/5: Sessions & Killzones (Intraday)`（简称 `ICT Sessions`）
- **适用周期**：仅日内 `≤1H`（`1m / 5m / 15m / 30m / 1H`）；高于 `1H` 自动停止绘制
- **状态面板位置**：顶部居中（`position.top_center`，2×3，**默认关闭** `showTable=false`）

---

## 1. 定位与设计动机

本指标严格还原原书第 5 章（p.61–71）的三大日内流动性时间窗口，专门用于日内找 **LO / NYO 扫亚盘高低点、制造当日高/低点（HOD/LOD）与回撤入场** 的时间共振。

为避免与全周期结构/AMD 冲突，本脚本内置 `isValidTf = timeframe.in_seconds(timeframe.period) <= 3600` 守卫：当用户切到 `4H` 或 `1D` 看大方向时，脚本自动静默不画多余箱体，不必手动反复隐藏。

---

## 2. 核心逻辑与时段边界

- **无条件时段检测**：使用 `not na(time(timeframe.period, sessStr, tzStr))` 逐根判断当前 K 线是否处于三大窗口内：
  - **Asian Session（黄色箱体）**：默认 `0200-0800`（`GMT+2`，精确复现原书 p.62）。
  - **London Open Killzone · LO（蓝色箱体）**：默认 `0900-1200`（原书 p.65 关注伦敦开盘前 2–3 小时）。
  - **New York Open Killzone · NYO（紫色箱体）**：默认 `1400-1700`（原书 p.68 关注纽约开盘前 2–3 小时）。
- **亚盘高低点延伸（`extendAsia = true`）**：亚盘窗口结束（`asiaEnd`）时，自动从 `asiaEndBar` 向右拉出两条黄色虚线（`asiaH` 与 `asiaL`）并持续延伸至当日下一轮亚盘开始，方便直接观察 LO / NYO 是否对亚盘高低点实施 Stop Hunt。
- **有界对象回收**：按 `maxSessDays × 4`（默认 `10 × 4 = 40`）上限滚动清理历史箱体与延伸线。

---

## 3. 完整参数配置表（对照 `v1.0.0` 源码）

| 参数组 | 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `1. Timezone & Sessions` | `Session Timezone` | `"GMT+2"` | 默认 `GMT+2` 复现原书；可改 IANA 时区（如 `America/New_York`、`Asia/Shanghai`） |
| `1. Timezone & Sessions` | `Show Asian Session` / `Window` | `true` / `"0200-0800"` | 亚盘开关与时间窗口 |
| `1. Timezone & Sessions` | `Extend Asian High/Low Through Day` | `true` | 亚盘结束后向右延伸高低点虚线 |
| `1. Timezone & Sessions` | `Show London Open Killzone (LO)` / `Window` | `true` / `"0900-1200"` | 伦敦开盘窗口 |
| `1. Timezone & Sessions` | `Show New York Open Killzone (NYO)` / `Window` | `true` / `"1400-1700"` | 纽约开盘窗口 |
| `1. Timezone & Sessions` | `Max Historical Session Days` | `10` (`1–30`) | 保留最近多少个交易日的时段箱体 |
| `2. Visuals` | `Show Session Status Panel (Top Center)` | `false` | 顶部居中状态面板（默认关闭以保持图面清爽） |

---

## 4. 实战使用建议

1. **外汇（EUR/USD、GBP/USD）**：保持默认 `GMT+2` 与 `0200-0800 / 0900-1200 / 1400-1700`，与原书第 5 章及第 8 章案例完全对齐。
2. **美股指期货（NQ1!、ES1!）或美股日内**：可将时区切为 `"America/New_York"`，并根据需要把 NYO 调整为 `"0930-1130"`（美东开盘）。
3. **加密货币（BTC/ETH 24×7）**：可保留 `GMT+2`（或切 `"UTC"`）观察欧美盘开盘流动性切换。
