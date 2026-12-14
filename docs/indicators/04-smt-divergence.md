# 04 · SMT Divergence

- **源码文件**：[`indicators/04_ICT_SMT_Divergence.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/04_ICT_SMT_Divergence.pine)
- **TradingView 指标名**：`ICT/SMC 4/5: SMT Divergence`（简称 `ICT SMT`）
- **适用周期**：全周期按需开启（切换品种时需同步调整对比标的）
- **状态面板位置**：左下角（`position.bottom_left`，2×4）

---

## 1. 定位与核心职责

本指标是原书之外**个人新增的机构共振模块**（Smart Money Technique Divergence），用于捕捉高度相关品种在关键摆动高低点上的“不同步”——当主图创出新高（或新低）而对比标的拒绝跟随时，往往意味着主导资金在制造假突破或派发。

---

## 2. 核心算法与防误配置保护

1. **同周期无未来函数数据获取**：
   - 使用 `request.security(compareSym, timeframe.period, [high, low, close], gaps=barmerge.gaps_off, lookahead=barmerge.lookahead_off)` 同步对比标的当前周期序列。
   - 若 `na(cClose)`（如代码写错或无历史数据），面板 `Data Status` 显示红色 `Unavailable`，不猜测、不报错中断。
2. **双边摆动点确认与入队**：
   - 主图与对比标的均采用相同的 `ta.pivothigh / ta.pivotlow(pivLeft=5, pivRight=5)`；仅在 `barstate.isconfirmed` 后将确认摆动点 `PivotRec(barIdx, price)` 存入各自最近 20 条队列。
3. **时间窗口对齐（`f_findNearest`）与背离判定**：
   - **Bearish SMT✓**：主图最近两个确认高点满足 `m2.price > m1.price`（Higher High），且两摆动间距 `<= maxSwingSpan`（默认 120 根）；在 `matchWindow`（默认 ±5 根）内寻找对比标的对应高点（正相关找 `cmpH`，负相关找 `cmpL`）：
     - `Positive` 模式：`c2 <= c1`（对比标的未创新高）→ 触发 `Bear SMT✓`；
     - `Inverse` 模式：`c2 >= c1`（对比标的未创对应新低）→ 触发 `Bear SMT✓`。
   - **Bullish SMT✓**：主图最近两个确认低点满足 `m2.price < m1.price`（Lower Low），对比标的在对应方向未能确认更低低点（正相关 `c2 >= c1`，负相关 `c2 <= c1`）→ 触发 `Bull SMT✓`。
4. **防反向相关性误配置提醒**：
   - 面板内置自动检测：当主图包含 `XAU / XAG / EUR / GBP / BTC / ETH` 且对比标的包含 `DXY` 或非 USDT 的 `USD1!`、而 `Correlation Direction` 仍设为 `Positive` 时，状态栏高亮橙色警告 `OK (Check Inverse!)`。

---

## 3. 完整参数配置表（对照 `v1.0.0` 源码）

| 参数组 | 参数名 | 默认值 | 可选/范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `1. SMT Comparison Settings` | `Comparison Symbol` | `"FX:GBPUSD"` | TradingView 代码 | 对比标的（需带交易所前缀） |
| `1. SMT Comparison Settings` | `Correlation Direction` | `"Positive"` | `"Positive"`, `"Inverse"` | 正相关或负相关 |
| `1. SMT Comparison Settings` | `Swing Pivot Left / Right` | `5 / 5` | `1–30` | 摆动点左右确认 K 线数 |
| `1. SMT Comparison Settings` | `Max Pivot Alignment Window (Bars)` | `5` | `0–20` | 主图与对比标的摆动点允许的最大时间偏移 |
| `1. SMT Comparison Settings` | `Max Bars Between Two Swings` | `120` | `10–500` | 前后两个摆动点允许的最大 K 线跨度 |
| `1. SMT Comparison Settings` | `Max SMT Lines / Labels` | `40` | `5–150` | 线与标签各自保留上限 |
| `2. Visuals & Alerts` | `Show SMT Status Panel` | `true` | bool | 左下角 4 行状态面板 |
| `2. Visuals & Alerts` | `Enable Dynamic Alert() Messages` | `true` | bool | 启用动态 `alert()` 消息 |

### 常用对比标的速查
| 主图品种 | 推荐 `Comparison Symbol` | `Correlation Direction` |
| :--- | :--- | :--- |
| `EURUSD` | `FX:GBPUSD`（或 `TVC:DXY`） | `Positive`（或 `Inverse`） |
| `XAUUSD`（黄金） | `OANDA:XAGUSD`（或 `TVC:DXY`） | `Positive`（或 `Inverse`） |
| `BTCUSDT` | `BYBIT:ETHUSDT.P` / `BINANCE:ETHUSDT` | `Positive` |
| `NQ1!`（纳指期货） | `CME_MINI:ES1!` | `Positive` |

---

## 4. 提醒事件清单（`alertcondition`）

1. `Bullish SMT Divergence`
2. `Bearish SMT Divergence`
