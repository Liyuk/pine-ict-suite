# `pine-ict-suite` Wiki

> **版本**：`v1.0.0` · **语言**：Pine Script v6 · **架构**：5 个职责解耦、口径统一、严格防重绘的 TradingView 叠加指标套装

本 Wiki 系统梳理了 `pine-ict-suite` 的**理论溯源（原书蒸馏 + 个人实战调整）**、**5 指标模块化架构**、**核心算法与状态机**、**完整参数手册**以及**导入与实盘验收流程**。

---

## 阅读路径推荐

| 你当前想做什么 | 推荐阅读顺序 |
| :--- | :--- |
| **第一次上手导入 TradingView** | [快速上手指南](guides/quick-start.md) → [实盘验收与排错清单](guides/verification-checklist.md) |
| **理解“原书理论 vs 代码里的个人改造”** | [原书理论蒸馏与个人理解调整](theory/source-book-and-adaptations.md) → [整体架构与防重绘设计](architecture/overview.md) |
| **深挖某个指标的算法细节与参数** | 直接进入下方对应指标的 Wiki 文档（含 Mermaid 状态机图与全量参数表） |
| **后续修改代码、对齐 TradingView 版本** | [本地 Git 与 TradingView 版本同步工作流](guides/workflow-and-release.md) |

---

## 完整目录

### 1. 理论溯源与个人调整
- [原书理论蒸馏与个人理解调整](theory/source-book-and-adaptations.md) — 对《Market Structure And Powerful Setups》（WADE_FX_SETUPS, 153 页）第 1–8 章的逐章蒸馏，以及代码层面的个人实战改造对照。
- 原书参考：*Market Structure And Powerful Setups: Forex Market Price Action*（WADE_FX_SETUPS，153 页，本地可按需在 `references/` 存放副本，已被 `.gitignore` 排除）。

### 2. 架构与技术设计
- [整体架构与防重绘设计](architecture/overview.md) — 5 指标解耦原因、500 对象额度分配、面板布局矩阵、有界对象回收（GC）与防重绘铁律。
- [原始技术设计方案（归档与演进说明）](architecture/technical-design.md) — 从早期 4 指标方案演进到 `v1.0.0` 5 指标套装的完整技术规范。

### 3. 五个指标算法与参数手册
- [01 · Structure, OB, RTO & OTE](indicators/01-structure-ob-ote.md) — Swing/Internal 结构、SMS 失败摆动、位移与 FVG 过滤 OB、超大 OB 自动精炼、Pending OB、首次 RTO、50%+OTE 与 LRB/LRS、HTF 方向与 OB 投射。
- [02 · Liquidity, Key Levels & Stop Hunt](indicators/02-liquidity-sh.md) — PDH/PDL/PWH/PWL/PMH/PML/D.O/HOD/LOD/HOTW、EQH/EQL 与 Old High/Low、两阶段 Stop Hunt（Stage 1 实时收回 `TS` + Stage 2 反向 iBMS `SH+iBMS`）、质量过滤、SL 参考线与流动性雷达。
- [03 · AMD (Accumulation, Manipulation, Distribution)](indicators/03-amd.md) — 脱离时段限制的全周期独立 AMD 状态机（紧致横盘 `A` → 扫边界诱导 `M` → 反向结构确认派发 `D✓`）。
- [04 · SMT Divergence](indicators/04-smt-divergence.md) — 跨品种摆动点时间窗口对齐、同向/反向相关性配置与防误配置提示。
- [05 · Sessions & Killzones (Intraday)](indicators/05-sessions.md) — `≤1H` 日内周期专用亚洲盘（02:00–08:00）、伦敦开盘（09:00–12:00）、纽约开盘（14:00–17:00）与亚洲高低点延伸。

### 4. 使用、运维与发布
- [快速上手指南](guides/quick-start.md) — 导入步骤、4H/日内推荐看盘模板、不同品种配置参考。
- [实盘验收与排错清单](guides/verification-checklist.md) — 编译核验、Bar Replay 防重绘自检、原书案例对标检查与常见异常排查。
- [本地 Git 与 TradingView 版本同步工作流](guides/workflow-and-release.md) — 以本地 Git 为唯一真相源的分支、Tag 与 `CHANGELOG.md` 同步规范。
