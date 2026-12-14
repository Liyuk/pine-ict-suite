# 实盘验收与排错清单

> **当前验证状态**：`v1.0.0` 已在本地完成静态代码逻辑、防重绘结构、有界队列与参数一致性核验；**TradingView 云端编译与 Bar Replay 实盘图表验收仍标记为 `pending_verification`**，请在导入 TradingView 后按以下清单逐项打勾确认。

---

## 一、TradingView 上线验收清单

1. **编译零报错**：
   - 5 个脚本全部成功 Save 并 `Add to chart`，Pine 控制台无红字错误、无运行时 500 对象上限警告。
2. **指标 01（结构、OB、OTE、HTF 投射）**：
   - 切到 `GBPUSD 4H`（可对照原书 2020-09 至 2020-10）：检查 Swing 突破标签、`OB [Fresh] -> OB [RTO]`、50%+OTE 区域与 `LRB? / LRB✓` 是否按收盘确认出现；开启 `Show SMS` 后检查 `SMS?` → `CHoCH + SMS✓`（或 `BMS + SMS✓`）。
   - 切到 `GBPUSD 15m`：检查右上角面板是否正确显示 `HTF (1H)` 方向，图上出现虚线 `HTF (1H) Bull/Bear OB`。
3. **指标 02（关键位与两阶段 SH）**：
   - 切到 `GBPUSD 4H` / `15m`：核对 `PDH/PDL`、`PWH/PWL`、`PMH/PML`、`D.O` 是否与前日/周/月极值及当日开盘一致。
   - 切到 `EURUSD 15m` 或 `USDCAD 4H`：核对快速收回是否先标 `TS▲ / TS▼`，出现反向 `iBMS` 后升级为 `SH+iBMS` 并画出 `SH SL` 参考线。
4. **指标 03（全周期独立 AMD）**：
   - 在 `4H`、`1H`、`15m` 上分别检查：窄幅盘整 `A` → 扫边界 `M` → 反向结构确认 `D✓`，右下角面板正确显示当前 Phase 与 `Last D✓`。
5. **指标 04（SMT 背离）**：
   - 分别测试正相关（`EURUSD` vs `FX:GBPUSD`、`BTCUSDT` vs `BYBIT:ETHUSDT.P`）与负相关（`XAUUSD` vs `TVC:DXY` `Inverse`），检查左下角面板 `Data Status` 为 `OK`。
6. **指标 05（日内时段）**：
   - 切到 `15m / 1H`：确认默认 `GMT+2` 下亚盘 `02:00–08:00` 黄色框及高低点延伸线正常；切到 `4H` 自动隐藏，不乱画箱体。
7. **Bar Replay（K 线回放）防重绘自检**：
   - 在 `15m` 或 `1H` 上用 TradingView **Bar Replay** 连续回放 20–30 根 K 线，记录已出现的 `BOS/BMS`、`OB`、`TS/SH`、`D✓`、`SMT✓`；退出回放并刷新图表后，所有已确认标签位置与价格应 **100% 一致**。

---

## 二、常见问题排查（Troubleshooting）

| 现象 | 常见原因与排查方法 |
| :--- | :--- |
| **某些旧 OB 或旧结构线突然消失** | 触发了有界对象回收（GC）或距离/年龄裁剪：检查 `Max Active OBs per Side`（默认 `1`）、`Max Visible OB Distance`（默认 `20×ATR`）、`Max Active OB Age`（默认 `250` 根）。需要看更多历史 OB 时可调大这些上限。 |
| **4H 图上看不到 `05_ICT_Sessions` 箱体** | 这是预期行为：`05` 内置 `timeframe <= 1H` 守卫，防止高周期跨时段失真。切回 `≤1H` 周期即可恢复显示。 |
| **明明看到一根反向 K 线却没生成 OB** | `01` 默认开启 `Require Displacement (ATR/FVG)`，要求推进段存在 `≥1.1×ATR` 实体或 FVG 缺口；若想还原原书纯几何 OB，可临时关闭该开关。 |
| **`02` 与 `03` 状态面板重叠** | 两者面板均在右下角（`bottom_right`），在其中任意一个脚本的设置里关闭 `Show Status Panel` / `Show Near-Term Liquidity & SH Radar` 即可。 |
| **`04` 面板显示 `Unavailable` 或橙色警告** | `Unavailable` 表示 `Comparison Symbol` 代码有误或该交易所无当前周期数据；橙色 `OK (Check Inverse!)` 表示主图与美元指数 `DXY` 对比时忘了把 `Correlation Direction` 设为 `Inverse`。 |
