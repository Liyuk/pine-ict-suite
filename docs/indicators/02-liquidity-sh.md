# 02 · Liquidity, Key Levels & Stop Hunt

- **源码文件**：[`indicators/02_ICT_Liquidity_SH.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/02_ICT_Liquidity_SH.pine)
- **TradingView 指标名**：`ICT/SMC 2/5: Liquidity, Key Levels & Stop Hunt`（简称 `ICT Liquidity+SH`）
- **适用周期**：全周期常驻（`4H / 1H / 15m / 5m`）
- **状态面板位置**：右下角（`position.bottom_right`，2×5，近端流动性与 SH 雷达）

---

## 1. 定位与核心职责

本指标对应原书第 3 章（Liquidity）与第 6 章（Turtle Soup / SH+BMS+RTO），负责：
1. **自动绘制已确认的高周期关键流动性位**：`PDH/PDL`、`PWH/PWL`、`PMH/PML`、`D.O`（当日开盘价），以及可选动态位 `HOD/LOD`、`HOTW/LOTW`。
2. **构建摆动流动性池**：自动识别等高/等低点 `EQH [BSL]` / `EQL [SSL]` 与普通摆动高低点 `Old High` / `Old Low`。
3. **两阶段 Stop Hunt（SH）与 Turtle Soup 猎杀引擎**：区分“快速收回（Stage 1 `TS`）”与“反向内部结构确认（Stage 2 `SH+iBMS`）”，并自动给出止损参考线 `SH SL`。

---

## 2. 核心算法与状态机

### 2.1 HTF 关键位自动分层（`autoHtfLayers`）

所有前周期高低点均通过 `request.security(..., [high[1], low[1]], lookahead=barmerge.lookahead_on)` 读取**已完成周期**的极值（零重绘）。开启 `autoHtfLayers = true`（默认）时：
- `PDH / PDL` & `D.O`：仅在 `< 1D` 日内周期显示；
- `PWH / PWL`：在 `1H ≤ TF < 1W` 时显示（防止 5m/15m 图被周线撑扁）；
- `PMH / PML`：在 `4H ≤ TF < 1M` 时显示。

### 2.2 EQH / EQL 容差与去重

- 默认采用 `ATR Ratio`：`eqTol = atr14 * 0.15`（可选 `Ticks` 或 `Price Points`），解决不同品种点值差异。
- 新确认 `liqPh` / `liqPl` 与最近 15 个历史摆动点比对，若价差 `<= eqTol` 则归类为 `EQH` / `EQL`；否则在 `trackOldHlSh` 或 `showOldHl` 开启时作为 `Old High` / `Old Low` 入池。
- 若池中已有活跃水平与新水平价差 `<= eqTol`，自动去重避免重叠线条。

### 2.3 两阶段 Stop Hunt 引擎（Stage 1 `TS` → Stage 2 `SH+iBMS`）

```mermaid
stateDiagram-v2
    [*] --> Active: "入池 (PDH/PWH/PMH/EQH/OldHigh 等)"
    Active --> Swept: "越界 > minSweepAtr (0.10×ATR)"
    Swept --> Stage1_TS: "≤ reclaimBars(3) 收回内侧 + 质量过滤通过<br/>标 TS▼ / TS▲ (若 requireBmsForSh=true)"
    Swept --> Stage2_SH: "若 requireBmsForSh=false 且快速收回<br/>直接标 SH▼ / SH▲"
    Stage1_TS --> Stage2_SH: "≤ bmsConfirmBars(15) 内出现反向 iBMS 且收盘在内侧<br/>升级为 SH▼+iBMS / SH▲+iBMS"
    Swept --> Stage2_SH: "未快速收回但 ≤15 根内出现反向 iBMS<br/>直接标 SH+iBMS (PDF p.88)"
    Swept --> Consumed: "超时无收回/无 iBMS"
    Stage1_TS --> Consumed: "超时无 iBMS"
```

- **质量过滤（`useShQualFilter = true`）**（针对流动性池）：扫损或停留期间至少有一根 K 线满足**长影线拒绝**（上/下影线占整根 K 线振幅 `≥ 35%`）或**放量**（`volume >= ta.sma(volume, 20)`）。
- **趋势过滤（`shTrendMode`）**：内置轻量级 Swing 趋势追踪器（镜像 `01` 的 Swing Bias）：
  - `Off (All Signals)`（默认）：显示所有 SH；
  - `Smart`：逆势单阶段快速收回过滤掉，但只要升级到 `Stage 2 (iBMS)` 仍放行；
  - `Strict`：仅保留顺应大趋势方向的 SH。
- **去重冷却（`shCooldownBars = 5`）**：同方向 5 根 K 线内不重复打标。
- **SL 参考线（`showShSlRef = true`）**：每次确认 SH 后，在扫损极值 `sweepExt` 处画一条 `SH▼ SL` / `SH▲ SL` 虚线；后续若价格收盘/触及打穿该极值，自动清除参考线。

---

## 3. 完整参数配置表（对照 `v1.0.0` 源码）

### 组 1：`1. HTF Key Levels (Confirmed)`
| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `Auto-Filter HTF Levels by Chart TF` | `true` | 按当前图周期自动过滤 PWH/PMH 防止撑扁视图 |
| `Show PDH / PDL (Prev Day)` | `true` | 前一日高低点 |
| `Show PWH / PWL (Prev Week)` | `true` | 前一周高低点 |
| `Show PMH / PML (Prev Month)` | `true` | 前一月高低点 |
| `Show Daily Open (D.O)` | `true` | 当日开盘价分水岭 |
| `Show HOD / LOD (Dynamic Today)` | `false` | 当日动态高低点 |
| `Show HOTW / LOTW (Dynamic Week)` | `false` | 本周动态高低点 |

### 组 2：`2. EQH / EQL & Swing Liquidity (BSL / SSL)`
| 参数名 | 默认值 | 可选/范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `Show EQH / EQL Lines` | `true` | bool | 绘制等高/等低线 |
| `Detect SH on Old High / Old Low (Swing)` | `true` | bool | 后台追踪摆动高低点扫损（即使不画线） |
| `Draw Old High / Old Low Lines` | `false` | bool | 是否在图上画出普通 Old H/L 虚线 |
| `Liquidity Pivot Length` | `5` | `2–30` | 摆动流动性左右确认长度 |
| `EQH/EQL Tolerance Mode` | `"ATR Ratio"` | `"ATR Ratio"`, `"Ticks"`, `"Price Points"` | 容差模式 |
| `ATR(14) Multiplier` | `0.15` | `0.01–1.0` | ATR 容差系数 |
| `Tolerance (Ticks) / (Price Points)` | `10` / `0.0005` | 整数 / 浮点 | 非 ATR 模式下的固定容差 |
| `Max Active Swing/EQ Levels per Side` | `6` | `2–30` | 多/空每侧最大活跃水平数 |
| `Max Visible Liquidity Distance (ATR, 0=Off)` | `20.0` | `0–200` | 超出当前价多少倍 ATR 隐藏 |
| `Max Liquidity Age (Bars, 0=Off)` | `250` | `0–5000` | 水平最大存活 K 线数 |
| `Keep Swept Levels Greyed Out` | `false` | bool | 被扫后是否变灰保留历史痕迹 |

### 组 3 & 4：`3. Stop Hunt (SH) & Turtle Soup` / `4. Visuals & Alerts`
| 参数名 | 默认值 | 可选/范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `Show SH / Turtle Soup Confirmations` | `true` | bool | 显示 SH / TS 标签 |
| `SH Trend Filter` | `"Off (All Signals)"` | `"Off..."`, `"Smart..."`, `"Strict..."` | SH 顺势过滤模式 |
| `Stage 1: Realtime Reclaim Alert (TS▲/TS▼)` | `true` | bool | 收回即标 Stage 1 `TS` |
| `Stage 2: Require Opposite iBMS for Solid SH` | `true` | bool | 是否要求反向 `iBMS` 才升级为实心 `SH` |
| `Filter SH by Wick Rejection / Volume Surge` | `true` | bool | 流动性池扫损的质量过滤 |
| `Show Sweep Candidates (Pending Reclaim)` | `false` | bool | 刚越界尚未收回时标 `Sweep?` |
| `Stage 1 Reclaim Window (Bars)` | `3` | `1–10` | 从扫损极值算起的最大收回根数 |
| `Stage 2: Confirm SH via Opposite iBMS` | `true` | bool | 允许通过反向内部结构确认 SH |
| `SH -> iBMS Max Window (Bars)` | `15` | `3–50` | 从首次扫损算起的最大 iBMS 等待根数 |
| `Internal BMS Pivot Len (for SH Confirm)` | `2` | `1–10` | 内部 `iBMS` 的摆动确认长度 |
| `Min Sweep Distance (ATR Mult, 0=Any)` | `0.10` | `0–1.0` | 最小越界距离（过滤毫厘毛刺） |
| `SH Deduplication Cooldown (Bars)` | `5` | `0–30` | 同向 SH 最小间隔 K 线数 |
| `Show Latest SH Stop-Loss (SL) Reference` | `true` | bool | 显示最近一次 SH 的止损参考线 |
| `Max SH / Sweep Labels` | `40` | `10–300` | 标签与短线各自保留上限 |
| `Show Near-Term Liquidity & SH Radar` | `true` | bool | 右下角 5 行雷达面板 |
| `Enable Dynamic Alert() Messages` | `true` | bool | 启用动态 `alert()` 消息 |

---

## 4. 提醒事件清单（`alertcondition`）

1. `Bearish SH / Turtle Soup Short`：HTF 关键位或流动性池确认空头 SH / TSS
2. `Bullish SH / Turtle Soup Long`：HTF 关键位或流动性池确认多头 SH / TSL
