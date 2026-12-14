# 03 · AMD (Accumulation, Manipulation, Distribution)

- **源码文件**：[`indicators/03_ICT_AMD.pine`](https://github.com/Liyuk/pine-ict-suite/blob/main/indicators/03_ICT_AMD.pine)（由原 `03_ICT_Sessions_AMD.pine` 演进独立）
- **TradingView 指标名**：`ICT/SMC 3/5: AMD (Accumulation, Manipulation, Distribution)`（简称 `ICT AMD`）
- **适用周期**：全周期通用（`4H / 1H / 15m / 5m` 均可独立运行）
- **状态面板位置**：右下角（`position.bottom_right`，2×4）

---

## 1. 定位与设计动机

原书第 5.4 节（p.72）明确指出：**吸筹（A）通常发生在亚盘，但并不局限于亚盘**。早期方案将 AMD 强绑定在 `≤1H` 时段上，导致 4H/日线级别无法看到 AMD 结构，且低周期受限于 `request.security_lower_tf()` 历史深度。

因此在 `v1.0.0` 中，我们将 AMD 彻底解耦为**纯价格行为 + ATR 归一化的全周期 3 阶段视觉状态机**，而把固定时钟的亚盘/伦敦/纽约箱体交给 `05_ICT_Sessions.pine`。

---

## 2. 核心算法与 6 态状态机

```mermaid
stateDiagram-v2
    [*] --> Scanning_0: "amdState = 0"
    Scanning_0 --> Accum_1: "连续 minAccumBars(6) 根极差<br/>≤ maxRangeAtr(2.6)×ATR<br/>画青色 A · Accum 箱体"
    Accum_1 --> Manip_Bull_2: "仅下破 accumL - sweepBuf<br/>(可选 requireReclaim)<br/>画橙色 M · Manip 箱体"
    Accum_1 --> Manip_Bear_N2: "仅上破 accumH + sweepBuf<br/>画橙色 M · Manip 箱体"
    Accum_1 --> Scanning_0: "同根双向扫破"
    Manip_Bull_2 --> Dist_Bull_3: "(distBullBms 且 close > accumL)<br/>或 close > accumH<br/>画绿色 D✓ · Bull Dist"
    Manip_Bull_2 --> Scanning_0: "下破超 1.8×A波幅 或 超时 >20 根"
    Manip_Bear_N2 --> Dist_Bear_N3: "(distBearBms 且 close < accumH)<br/>或 close < accumL<br/>画红色 D✓ · Bear Dist"
    Manip_Bear_N2 --> Scanning_0: "上破超 1.8×A波幅 或 超时 >20 根"
    Dist_Bull_3 --> Scanning_0: "追踪满 distTrackBars(12) 根 或 出现反向 BMS"
    Dist_Bear_N3 --> Scanning_0: "追踪满 distTrackBars(12) 根 或 出现反向 BMS"
```

### 关键细节说明
1. **A 阶段（Accumulation）**：只要出现连续 `minAccumBars`（默认 6 根）K 线的最高-最低波幅 `<= 2.6 × ATR(14)`，即锁定为青色 `A · Accum` 箱体；只要价格未突破上下边界，箱体向右自动延伸（`extendAccum=true`）。
2. **M 阶段（Manipulation）**：价格至少越过 `A` 边界 `0.05 × ATR(14)`；默认 `requireReclaim=false`（允许在边界外停留几根 K 线吸筹诱空/诱多，不强制单根收回），随极值动态拉伸橙色 `M · Manip` 箱体。
3. **M 失效保护**：若顺着 M 方向直接暴走超过 `1.8 × A区间宽度`（`invalRangeMult`），或超过 `20` 根 K 线（`maxManipBars`）仍未能反转确认 D，则判定为真突破而非假诱导，状态机直接归零重新扫描。
4. **D✓ 阶段（Distribution）**：出现反向 `distPivotLen`（默认 3）结构突破且收盘回到 A 边界内侧，或直接实体收盘突破 A 的另一侧边界时，确认 `D✓ Bull` / `D✓ Bear`，并持续追踪 `12` 根 K 线（`distTrackBars`）展示派发释放区间。

---

## 3. 完整参数配置表（对照 `v1.0.0` 源码）

| 参数组 | 参数名 | 默认值 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `1. Accumulation (A)` | `Min Consolidation Bars (A)` | `6` | `4–40` | 识别窄幅盘整的最小连续 K 线数 |
| `1. Accumulation (A)` | `Max Range Width (ATR(14) Mult)` | `2.6` | `0.5–6.0` | 盘整最大允许波幅（ATR 倍数） |
| `1. Accumulation (A)` | `Extend A Box While Price Stays Inside` | `true` | bool | 价格留在箱体内时向右延伸 |
| `1. Accumulation (A)` | `Show A High / Low Boundary Lines` | `true` | bool | 显示 A 上下沿点线 |
| `1. Accumulation (A)` | `Max Historical AMD Cycles` | `3` | `1–50` | 保留历史 AMD 周期数（对象上限 `×4`） |
| `2. Manipulation & Distribution` | `Min Sweep Distance Beyond A (ATR Mult)` | `0.05` | `0–1.0` | 触发 M 的最小越界缓冲 |
| `2. Manipulation & Distribution` | `Require Close Back Inside A for M` | `false` | bool | 是否强制要求收盘回到 A 内才标 M |
| `2. Manipulation & Distribution` | `Max Bars From M to D✓ Confirmation` | `20` | `5–80` | M 到 D✓ 确认的最大等待根数 |
| `2. Manipulation & Distribution` | `Invalidate M if Breakout Exceeds (× A Range)` | `1.8` | `0.8–5.0` | M 方向突破超出 A 波幅倍数即判失效 |
| `2. Manipulation & Distribution` | `Distribution (D✓) BMS Pivot Length` | `3` | `1–10` | 确认 D✓ 的摆动结构左右长度 |
| `2. Manipulation & Distribution` | `Distribution (D) Visual Tracking Bars` | `12` | `4–40` | D✓ 绿/红框向右追踪的最大 K 线数 |
| `2. Manipulation & Distribution` | `Show A / M / D✓ Labels` | `true` | bool | 显示阶段标签 |
| `3. Visuals & Alerts` | `Show AMD Status Panel` | `true` | bool | 右下角 4 行状态面板 |
| `3. Visuals & Alerts` | `Enable Dynamic Alert() Messages` | `true` | bool | 启用动态 `alert()` 消息 |

---

## 4. 提醒事件清单（`alertcondition`）

1. `AMD [M] Bullish Manipulation`（下扫 A 低点）
2. `AMD [M] Bearish Manipulation`（上扫 A 高点）
3. `AMD [D✓] Bullish Distribution`（确认向上派发）
4. `AMD [D✓] Bearish Distribution`（确认向下派发）
