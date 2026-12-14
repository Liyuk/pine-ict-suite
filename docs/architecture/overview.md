# 整体架构与防重绘设计

## 1. 为什么拆成 5 个独立指标，而不是 1 个全能脚本？

TradingView 对单个 Pine Script 指标有硬性资源限制：
- **绘图对象上限**：每个脚本最多 `max_lines_count=500`、`max_boxes_count=500`、`max_labels_count=500`。单脚本塞入所有概念时，多周期运行很快就会触发对象上限、导致旧标注或当前标注被静默吞掉。
- **周期适用性冲突**：`05_ICT_Sessions.pine` 只在 `≤1H` 日内周期有意义（在 4H/日线上画亚盘/伦敦盘会严重失真），而 `01`、`02`、`03`、`04` 需要全周期通用。
- **按需挂载与性能隔离**：看 4H 大方向时不需要开 `05`；不看跨品种背离时可以关掉 `04`，减少一次 `request.security()` 请求。

因此，套件采用 **5 指标职责解耦 + 数据口径统一** 的 Monorepo 架构：每个指标独享 500 线 / 500 框 / 500 标签额度。

---

## 2. 面板布局矩阵（UI 互不遮挡设计）

| 指标 | 状态面板位置 | 面板行数 | 说明 |
| :--- | :--- | :--- | :--- |
| `01_ICT_Structure_OB_OTE.pine` | `position.top_right`（右上角） | 2×9 | HTF 偏向、Swing/Internal Bias、50% 溢价/折价区、SMS、Pending OB、Active OB、OTE/LRB 状态 |
| `02_ICT_Liquidity_SH.pine` | `position.bottom_right`（右下角） | 2×5 | 近端流动性与 SH 雷达（Stage 1 TS、Stage 2 SH+SL、最近 BSL、最近 SSL） |
| `03_ICT_AMD.pine` | `position.bottom_right`（右下角） | 2×4 | 当前周期 AMD 阶段、A 区间宽度、最近一次 `D✓` |
| `04_ICT_SMT_Divergence.pine` | `position.bottom_left`（左下角） | 2×4 | 相关性模式、对比标的、数据状态、最近一次 SMT |
| `05_ICT_Sessions.pine` | `position.top_center`（顶部居中） | 2×3 | **默认关闭**（`showTable=false`）；时区、当前活跃时段、亚盘波幅 |

> [!NOTE]
> **右下角面板提醒**：在 `v1.0.0` 中，`02`（流动性雷达）与 `03`（AMD 状态面板）均位于 `position.bottom_right`。若同时挂载 `02` 与 `03` 且都开启状态面板，后加载的面板会遮挡先加载的面板；建议日常只保留其中一个面板开启（例如 4H 看结构/流动性时开 `02` 雷达、做 AMD 专场时开 `03` 面板）。

---

## 3. 防重绘（Non-Repainting）铁律

套件在所有 5 个脚本中贯彻了统一的防重绘约束：

1. **已确认事件一律锁在 `barstate.isconfirmed`**：
   - Swing/Internal 摆动点使用对称的 `ta.pivothigh(high, left, right)` / `ta.pivotlow(low, left, right)`，必须等待右侧 `right` 根 K 线全部收盘才确认，锚点画在真实摆动 K 线上，并在 tooltip 中标注确认 bar。
   - BMS/BOS/CHoCH、OB 创建/触及/失效、SH Stage 1/Stage 2、AMD 阶段转换、SMT 摆动匹配全部在 `barstate.isconfirmed` 内执行。
2. **盘中实时状态显式区分**：
   - `01` 在当前未收盘 K 线突破结构时，仅显示淡色 `BMS (Live)`（每根新 bar 自动清理重建），绝不与已确认 `BMS` 混淆。
   - `02` 的 `HOD/LOD`、`HOTW/LOTW` 在标签中明确标注 `(Dyn)`。
3. **跨周期请求（`request.security`）零未来函数**：
   - `01` 的 HTF 偏向与 OB 投射：在 `f_htfState()` 内部先取 `[hTrend[1], hObTop[1], hObBot[1]]`（已收盘的高周期状态），再配合 `lookahead=barmerge.lookahead_on`，确保只读取**已完成**的高周期 K 线，盘中绝不跳变。
   - `02` 的 `PDH/PDL`、`PWH/PWL`、`PMH/PML`：请求 `[high[1], low[1]]` + `lookahead=barmerge.lookahead_on`，严格对应上一已完成日/周/月极值。
   - `04` 的对比标的请求：使用 `lookahead=barmerge.lookahead_off`，并在 `barstate.isconfirmed` 后比较已确认摆动点。
4. **周期保护（`isValidTf`）**：
   - `05` 通过 `timeframe.in_seconds(timeframe.period) <= 3600` 强制限制仅在 `≤1H` 周期绘图；高于 1H 时自动停止画箱体，并在面板提示 `Use ≤1H Chart`。

---

## 4. 有界对象回收（Bounded Object GC）

所有动态创建的 `line`、`box`、`label` 均受固定容量队列（FIFO）与条件清理约束，防止长历史图表中撞到 500 上限：
- `01`：`structLines` / `structLabels` 上限 `maxStructObjs`（默认 80）；`bullObs` / `bearObs` 每侧上限 `maxObPerSide`（默认 1，最大 15），并叠加距离过滤（`20×ATR`）与年龄淘汰（`250` 根）。
- `02`：`bslPool` / `sslPool` 每侧上限 `maxActiveLevels`（默认 6）；`shLbls` / `shLines` 上限 `maxShLabels`（默认 40）；HTF 关键位使用单实例 `var` 句柄原地更新，永不泄漏。
- `03`：按 `maxAmdCycles × 4`（默认 `3 × 4 = 12`）上限回收框/线/标签。
- `04`：`smtLines` / `smtLabels` 上限 `maxSmtObjs`（默认 40）；摆动历史数组上限 20 条。
- `05`：按 `maxSessDays × 4`（默认 `10 × 4 = 40`）上限回收时段箱体与延伸线。

---

## 5. 明确边界（非目标）

- 本套件**不读取**真实订单簿、银行仓位或真实止损分布；`BSL/SSL`、`OB` 均为基于价格结构与波动率的客观几何推定区域。
- 本套件**不自动下单**、不计算账户仓位、不输出买卖指令；所有提醒（`alert` / `alertcondition`）均为条件通知。
- 本套件**不接入**外部经济日历 API；高影响新闻窗口需结合外部日历人工留意。
