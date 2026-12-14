# 01 · Structure, OB, RTO & OTE

- **源码文件**：[`indicators/01_ICT_Structure_OB_OTE.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/01_ICT_Structure_OB_OTE.pine)
- **TradingView 指标名**：`ICT/SMC 1/5: Structure, OB, RTO & OTE`（简称 `ICT Structure+OB`）
- **适用周期**：全周期常驻（`4H / 1H / 15m / 5m`）
- **状态面板位置**：右上角（`position.top_right`，2×9）

---

## 1. 定位与核心职责

本指标是整个套件的结构骨架，负责回答 4 个核心问题：
1. **当前大/小周期结构偏向是什么？**（Swing 结构、Internal 结构、HTF 自动投射）
2. **趋势是否出现失败摆动反转信号？**（SMS 候选 → `BMS + SMS✓`）
3. **机构订单块（OB）与首次回踩（RTO）在哪里？**（含位移过滤、超大 OB 自动精炼、Pending 前瞻 OB）
4. **当前价格处于溢价/折价区还是 OTE 黄金回撤区？**（50%、0.62–0.79、0.705、LRB/LRS）

---

## 2. 核心算法与状态机

### 2.1 Swing & Internal 双层结构状态机

- **无条件 Pivot 计算**（消除分支跳过导致的时序错位）：
  - Swing Pivot：`ta.pivothigh(high, swingLeft, swingRight)`（默认 `5 / 5`）
  - Internal Pivot：`ta.pivothigh(high, intLeft, intRight)`（默认 `2 / 2`）
- **突破确认**（仅在 `barstate.isconfirmed` 收盘执行）：
  - 默认 `breakMode = "Close"`：收盘价 `close > swingLastH` 触发看涨突破，`close < swingLastL` 触发看跌突破（可切 `Wick` 影线突破，标签自动带 `(W)` 后缀）。
  - 标签风格支持 `BOS / CHoCH`（默认，顺向为 `BOS`、逆向为 `CHoCH`）或原书风格 `BMS`；内部结构带 `i` 前缀（如 `iBOS`、`iCHoCH`、`iBMS`）。
- **SMS 失败摆动两态合并**（需开启 `showSms`，默认 `false`）：
  - 上升趋势（`swingTrend == 1`）中出现未破前高的已确认 Swing High → 在失败高点标 `SMS?`（看跌候选）；随后收盘跌破前 Swing Low 时，合并标为 `CHoCH + SMS✓`（或 `BMS + SMS✓`），**不要求第二次重复突破**。

### 2.2 Order Block 创建、位移过滤、精炼与生命周期

```mermaid
flowchart TD
    A["Swing BMS 收盘确认"] --> B{"位移/FVG 检查<br/>(requireDispOb=true)"}
    B -- "未满足 ≥1.1×ATR 实体且无 FVG" --> Z["跳过，不创建 OB"]
    B -- "满足" --> C["从 originPivotBar 附近回溯<br/>(否则回溯 obLookback=10 根)<br/>找最后一根反向 K 线"]
    C --> D["按 obZoneMode 计算上下沿<br/>(Body Only / Open-Extreme / Full)"]
    D --> E{"高度 > 1.5×ATR?<br/>(refineLargeOb=true)"}
    E -- "是" --> F["自动砍半取近端 50%<br/>(多头取下半 / 空头取上半)"]
    E -- "否" --> G["保持原始区间"]
    F --> H["创建 OB [Fresh] + 50% 中线"]
    G --> H
    H --> I{"后续 K 线收盘"}
    I -- "穿过远端边界" --> J["OB [Inval] (默认删除隐藏)"]
    I -- "首次触及区间" --> K["升级 OB [RTO]<br/>锚定首次 RTO 标签与提醒"]
```

- **位移硬过滤（`f_hasDisplacement`）**：在 `originPivotBar` 至当前 bar 之间（限制 `3..25` 根内），必须存在至少一根满足以下任一条件的 K 线：
  - 同向大实体：`close - open >= atr14 * 1.1`（空头 `open - close >= atr14 * 1.1`）；
  - 或同向 FVG 缺口：多头 `low[j] > high[j+2]`，空头 `high[j] < low[j+2]`。
- **Pending OB（前瞻候选 OB，个人扩展）**：
  - 在尚未完成 Swing BMS、但刚收盘出现 `≥ 1.1×ATR` 强劲位移 K 线且其前 1–5 根内的反向 K 线创出近 10 根极值（`lowest10` / `highest10`）时，提前绘制虚线 `Bull OB? [Pending]` / `Bear OB? [Pending]`。
  - 当正式 BMS 确认（转正由正式 OB 接管）、价格收盘跌破/突破其远端、或超过 `pendingExpiry`（默认 30 根）未突破时自动清理。
- **距离与年龄裁剪**：超出 `20×ATR` 距离的 OB 临时隐藏图形（不丢失状态，价格回来时重绘）；超过 `250` 根的旧 OB 自动淘汰。

### 2.3 50% + OTE 与 LRB / LRS 状态机

- 每次 Swing BMS 确认时，以**被突破前的波段起点**（`swingLastL` / `swingLastH`）与当前推进极值初始化 OTE 腿（此时标注 `(Dyn)` 动态）；当同向新的 Swing Pivot 确认时锁定终点（去掉 `(Dyn)`）。
- 计算回撤位：`50%`（平衡位，区分 `PREMIUM (Sell)` 与 `DISCOUNT (Buy)`）及 `0.62–0.79` OTE 区间（突出 `0.705` 虚线）。
- **LRB / LRS 两态**：价格回撤进入 `0.62–0.79` 区间 → 标 `LRB?` / `LRS?`；随后在同一腿内出现同向内部结构 `iBMS` → 升级为 `LRB✓` / `LRS✓` 并触发提醒。

### 2.4 HTF 偏向与 OB 自动投射（零重绘）

- 开启 `useAutoHtf`（默认）时自动映射：
  - 当前图 `≤15m` → 投射 `1H (60)`
  - `≤1H` → `4H (240)`
  - `≤4H` → `1D (D)`
  - `≤1D` → `1W (W)`，否则 `1M (M)`
- `f_htfState()` 内部返回 `[hTrend[1], hObTop[1], hObBot[1]]` 配合 `lookahead=barmerge.lookahead_on`，确保只读取已收盘的高周期状态；当最近 HTF OB 中心距当前价 `≤ 25×ATR` 时在主图绘制虚线 `HTF (xx) Bull/Bear OB`。

---

## 3. 完整参数配置表（对照 `v1.0.0` 源码）

### 组 1：`1. Market Structure (BMS / SMS)`
| 参数名 | 默认值 | 可选/范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `Show Swing Structure` | `true` | bool | 显示 Swing 摆动结构线与突破标签 |
| `Swing Pivot Left / Right` | `5 / 5` | `1–50` | Swing 摆动点左右确认 K 线数 |
| `Show Internal Structure` | `false` | bool | 显示内部小结构（开启后会画 `iBOS/iCHoCH`） |
| `Internal Pivot Left / Right` | `2 / 2` | `1–20` | Internal 摆动点左右确认 K 线数 |
| `Break Label Style` | `"BOS / CHoCH"` | `"BOS / CHoCH"`, `"BMS"` | 标签命名风格 |
| `Break Confirmation` | `"Close"` | `"Close"`, `"Wick"` | 结构突破以收盘还是影线确认 |
| `Show SMS (Failure Swing)` | `false` | bool | 显示失败摆动 `SMS?` 与 `SMS✓` |
| `Show Realtime Unconfirmed Candidate` | `true` | bool | 盘中未收盘时显示淡色 `BMS (Live)` |
| `Max Structure Lines/Labels` | `80` | `10–300` | 结构线与标签各自保留上限 |

### 组 2：`2. Order Blocks & RTO`
| 参数名 | 默认值 | 可选/范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `Show Order Blocks` | `true` | bool | 开启 OB 检测与生命周期管理 |
| `OB Search Lookback (Bars)` | `10` | `2–30` | 兜底回溯寻找反向 K 线的最大根数 |
| `OB Zone Definition` | `"Body Only"` | `"Full Candle"`, `"Open to Extreme (PDF)"`, `"Body Only"` | OB 区间取法 |
| `Require Displacement (ATR/FVG) for OB` | `true` | bool | 要求推进段有 `≥1.1×ATR` 实体或 FVG |
| `Auto-Refine Oversized OB (>1.5×ATR)` | `true` | bool | 宽度超 `1.5×ATR` 时自动取近端 50% |
| `Show Pending (Candidate) OB Before BOS` | `true` | bool | 位移发生但未破结构时提前画虚线 Pending OB |
| `Pending OB Max Bars Before Expiry` | `30` | `5–100` | Pending OB 最长存活 K 线数 |
| `Show OB 50% Midline` | `true` | bool | 显示 OB 50% 中线 |
| `OB Invalidation Mode` | `"Close"` | `"Close"`, `"Wick"` | OB 失效判定方式 |
| `Hide Invalidated OBs` | `true` | bool | 失效后删除隐藏（`false` 则变灰保留） |
| `Max Active OBs per Side` | `1` | `1–15` | 多/空每侧最多保留的活跃 OB 数量 |
| `Max Visible OB Distance (ATR, 0=Off)` | `20.0` | `0–200` | 超出当前价多少倍 ATR 时隐藏图形 |
| `Max Active OB Age (Bars, 0=Off)` | `250` | `0–5000` | OB 最大存活 K 线数 |
| `Show First RTO Label` | `true` | bool | 首次回踩时标 `RTO (周期)` |

### 组 3–5：`OTE & LRB/LRS` / `HTF Projection` / `Visuals & Alerts`
| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `Show 50% & OTE (0.62 / 0.705 / 0.79)` | `true` | 绘制当前结构腿的 50% 线与 OTE 区间 |
| `Show LRB / LRS Candidates & Confirmations` | `true` | 标记 `LRB?/LRS?` 与 `LRB✓/LRS✓` |
| `Filter LRB/LRS by Swing Trend` | `true` | 仅在顺应 Swing 趋势时标记 LRB/LRS |
| `Enable HTF Bias & Last OB Projection` | `true` | 开启 HTF 偏向与最近 OB 投射 |
| `Auto-Select HTF by Chart Timeframe` | `true` | 自动选择匹配的高周期 |
| `Manual HTF Timeframe` | `"240"` | 手动模式下的高周期（默认 4H） |
| `HTF Pivot Length` | `5` | HTF 内部摆动点长度 |
| `Show Status Panel` | `true` | 右上角 9 行状态面板 |
| `Enable Dynamic Alert() Messages` | `true` | 触发内置动态 `alert()` 消息 |

---

## 4. 提醒事件清单（`alertcondition`）

1. `Bullish Swing BMS` / `Bearish Swing BMS`
2. `Bullish SMS + BMS` / `Bearish SMS + BMS`
3. `Bullish OB First RTO` / `Bearish OB First RTO`
4. `LRB Confirmed` / `LRS Confirmed`
