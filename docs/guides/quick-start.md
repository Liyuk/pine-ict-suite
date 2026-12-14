# 快速上手指南

## 1. 导入 5 个指标到 TradingView

1. 打开 TradingView 图表底部或右侧的 **Pine Editor**。
2. 依次新建 5 个空白指标，分别复制以下 5 个文件完整源码并粘贴：
   - [`indicators/01_ICT_Structure_OB_OTE.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/01_ICT_Structure_OB_OTE.pine)
   - [`indicators/02_ICT_Liquidity_SH.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/02_ICT_Liquidity_SH.pine)
   - [`indicators/03_ICT_AMD.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/03_ICT_AMD.pine)
   - [`indicators/04_ICT_SMT_Divergence.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/04_ICT_SMT_Divergence.pine)
   - [`indicators/05_ICT_Sessions.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/05_ICT_Sessions.pine)
3. 每次粘贴后点击 **Save** 保存到你的云端脚本库，再点击 **Add to chart** 确认控制台无报错。
4. 建议在 TradingView 图表工具栏保存为 **Chart Indicator Template（指标模板）**，方便一键切换不同看盘场景。

---

## 2. 推荐看盘模板（结合原书 Chapter 7 多周期法则）

原书第 106 页按交易风格给出三套多周期搭配：
- **Swing Trading（波段）**：HTF `1W / 1D / 4H` → 入场 `1H / 30m / 15m`
- **Short Term Trading（短线）**：HTF `1D / 4H / 1H` → 入场 `30m / 15m`
- **Day Trades & Scalps（日内/剥头皮）**：HTF `4H / 1H / 30m` → 入场 `15m / 5m / 1m`

对应本套件的推荐挂载组合：

| 场景 | 推荐开启指标 | 说明 |
| :--- | :--- | :--- |
| **4H / 日线定大方向** | `01` + `02` + `03`（按需加 `04`） | `01` 看 Swing 结构/OB/OTE，`02` 看 PWH/PWL/PMH/PML 与 SH，`03` 看大周期 AMD；不开 `05` |
| **15m / 5m 日内找入场** | `01` + `02` + `03` + `05`（按需加 `04`） | `01` 自动投射 `1H/4H` 方向与 HTF OB，`02` 看 PDH/PDL/D.O 与 TS/SH+iBMS，`05` 标出亚盘/LO/NYO 窗口 |

> [!TIP]
> **面板防重叠提示**：`02`（流动性雷达）与 `03`（AMD 状态面板）均位于图表右下角（`bottom_right`）。如果同时开启 `01 + 02 + 03`，建议根据当前侧重点在设置里关掉其中一个的 `Show Status Panel`（通常保留 `02` 雷达或 `03` 面板之一即可）。

---

## 3. 常见品种快速配置建议

- **外汇（EURUSD / GBPUSD）**：全部保持默认参数即可（`05` 默认 `GMT+2` 完美对应原书；`04` 默认对比 `FX:GBPUSD`）。
- **黄金（XAUUSD）**：`04` 对比标的改 `OANDA:XAGUSD`（`Positive`）或 `TVC:DXY`（`Inverse`）；其余保持默认 ATR 归一化参数即可。
- **加密货币（BTCUSDT 永续）**：`04` 对比标的改 `BYBIT:ETHUSDT.P` 或 `BINANCE:ETHUSDT`（`Positive`）；如日内波动极大，可将 `01` 的 `Max Active OBs per Side` 保持 `1` 以免图面过乱。
- **美股指期货（NQ1!）**：`04` 对比标的改 `CME_MINI:ES1!`（`Positive`）；`05` 时区可改 `America/New_York` 并将 NYO 设为 `0930-1130`。
