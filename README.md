# `pine-ict-suite`

[![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962ff?style=flat-square&logo=tradingview)](indicators/)
[![Release](https://img.shields.io/badge/Release-v1.0.0-089981?style=flat-square)](https://github.com/Liyuk/pine-ict-suite/releases/tag/v1.0.0)
[![Wiki](https://img.shields.io/badge/Wiki-GitHub%20Pages-009688?style=flat-square)](https://liyuk.github.io/pine-ict-suite/)
[![License: MIT](https://img.shields.io/badge/License-MIT-787b86?style=flat-square)](LICENSE)

> 一套基于 Pine Script v6 的 **5 指标解耦式 ICT/SMC 全盘面标注套件**，蒸馏自 *Market Structure And Powerful Setups*（WADE_FX_SETUPS）并融入跨市场量化过滤、防重绘状态机与个人实战改造。

- **在线 Wiki 预览**：**[https://liyuk.github.io/pine-ict-suite/](https://liyuk.github.io/pine-ict-suite/)**
- **当前发布版本**：[`v1.0.0`](https://github.com/Liyuk/pine-ict-suite/releases/tag/v1.0.0)（2026-12-14）
- **验证状态**：本地静态代码、防重绘结构与参数核验已完成；TradingView 云端编译与 Bar Replay 实盘图表验收待完成（`pending_verification`，见 [实盘验收清单](docs/guides/verification-checklist.md)）。

---

## 套件总览（5 个职责解耦指标）

每个指标独立编译并独享 TradingView `500` 线 / `500` 框 / `500` 标签额度，口径统一且严格基于收盘确认（`barstate.isconfirmed`）与高周期 `[1]` 防重绘。

| 模块 | 源码文件 | TradingView 指标名 | 适用周期 | 状态面板 | 详细文档 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [`indicators/01_ICT_Structure_OB_OTE.pine`](indicators/01_ICT_Structure_OB_OTE.pine) | `ICT/SMC 1/5: Structure, OB, RTO & OTE` | 全周期常驻 | 右上角 | [算法与参数 Wiki](docs/indicators/01-structure-ob-ote.md) |
| **02** | [`indicators/02_ICT_Liquidity_SH.pine`](indicators/02_ICT_Liquidity_SH.pine) | `ICT/SMC 2/5: Liquidity, Key Levels & Stop Hunt` | 全周期常驻 | 右下角（雷达） | [算法与参数 Wiki](docs/indicators/02-liquidity-sh.md) |
| **03** | [`indicators/03_ICT_AMD.pine`](indicators/03_ICT_AMD.pine) | `ICT/SMC 3/5: AMD (Accumulation, Manipulation, Distribution)` | 全周期通用 | 右下角 | [算法与参数 Wiki](docs/indicators/03-amd.md) |
| **04** | [`indicators/04_ICT_SMT_Divergence.pine`](indicators/04_ICT_SMT_Divergence.pine) | `ICT/SMC 4/5: SMT Divergence` | 全周期按需 | 左下角 | [算法与参数 Wiki](docs/indicators/04-smt-divergence.md) |
| **05** | [`indicators/05_ICT_Sessions.pine`](indicators/05_ICT_Sessions.pine) | `ICT/SMC 5/5: Sessions & Killzones (Intraday)` | 仅 `≤1H` 日内 | 顶部居中（默认关） | [算法与参数 Wiki](docs/indicators/05-sessions.md) |

---

## 理论溯源与个人改造亮点

本套件并非原书概念的简单机械复刻，而是在逐页蒸馏《Market Structure And Powerful Setups: Forex Market Price Action》（WADE_FX_SETUPS, 153 页）后，针对实盘噪音与跨市场适配做了多项关键工程改造：

1. **OB 位移/FVG 硬过滤 + 自动精炼 + Pending OB**：过滤无力假 OB；宽度 `> 1.5×ATR` 自动砍半取近端 50%；出现强位移但尚未破结构时提前画虚线 Pending OB。
2. **跨市场 ATR 归一化**：用 `ATR(14)` 比例替代原书外汇固定点数（如 EQH/EQL 容差 `0.15×ATR`、最小扫损 `0.10×ATR`），外汇、黄金、BTC、纳指即开即用。
3. **两阶段 Stop Hunt 引擎**：融合快速收回 `TS▲/TS▼`（Stage 1）与反向内部结构 `SH+iBMS`（Stage 2），叠加影线/放量质量过滤、趋势过滤与自动追踪/清除的 `SH SL` 参考线。
4. **全周期独立 AMD + 日内时段解耦**：`03` 脱离亚盘时钟限制，在 4H/1H/15m/5m 独立运行 `A → M → D✓` 状态机；`05` 专注 `≤1H` 亚盘/LO/NYO 箱体。
5. **新增 SMT 跨品种背离模块**：`04` 独立对比相关标的摆动高低点，并内置反向相关性（如对比 `DXY`）防误配提醒。

完整对照见：[原书理论蒸馏与个人理解调整](docs/theory/source-book-and-adaptations.md)。

---

## 快速开始

1. 在 TradingView **Pine Editor** 中依次新建 5 个脚本，复制粘贴 `indicators/` 下对应 `.pine` 源码（或从 [Releases](https://github.com/Liyuk/pine-ict-suite/releases/tag/v1.0.0) 直接下载），点击 **Save** 与 **Add to chart**。
2. 推荐挂载组合：
   - **4H / 日线看大方向**：`01` + `02` + `03`（按需加 `04`）
   - **15m / 5m 日内找入场**：`01` + `02` + `03` + `05`（按需加 `04`）
3. 详细导入步骤、不同品种参数速查与面板防重叠提示见 [快速上手指南](docs/guides/quick-start.md)。

---

## Wiki 导航

- [Wiki 总目录](docs/index.md) · [在线文档站](https://liyuk.github.io/pine-ict-suite/)
- [原书理论蒸馏与个人理解调整](docs/theory/source-book-and-adaptations.md)
- [整体架构与防重绘设计](docs/architecture/overview.md) · [原始技术设计方案](docs/architecture/technical-design.md)
- [快速上手指南](docs/guides/quick-start.md) · [实盘验收与排错清单](docs/guides/verification-checklist.md) · [本地 Git 与 TradingView 版本同步工作流](docs/guides/workflow-and-release.md)

---

## 参与贡献与开源协议

- 欢迎通过 [Issues](https://github.com/Liyuk/pine-ict-suite/issues) 反馈 Bug 或提出改进建议，提交 PR 前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 本项目基于 [MIT License](LICENSE) 开源。
- **研究边界与免责声明**：本套件仅基于客观价格结构与波动率条件进行可视化标注与条件提醒，不读取真实订单簿，不构成任何投资或买卖建议。
