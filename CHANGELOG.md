# Changelog

All notable changes to `pine-ict-suite` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-12-14

### Added
- **5-Indicator Modular Pine Script v6 Suite** (`indicators/`):
  - `01_ICT_Structure_OB_OTE.pine`: Swing/Internal structure (`BOS/CHoCH` or `BMS`), two-stage `SMS? -> SMS✓` failure swing, Displacement/FVG-filtered Order Blocks, oversized OB auto-refinement (`>1.5×ATR`), forward-looking `Pending OB`, `Fresh -> RTO -> Inval` lifecycle, 50% + OTE (`0.62/0.705/0.79`), `LRB?/LRB✓` & `LRS?/LRS✓`, and non-repainting HTF bias/OB projection.
  - `02_ICT_Liquidity_SH.pine`: Confirmed `PDH/PDL`, `PWH/PWL`, `PMH/PML`, `D.O` and optional dynamic `HOD/LOD/HOTW/LOTW` with `autoHtfLayers`, ATR-normalized `EQH/EQL` & `Old High/Low` liquidity pools, two-stage Stop Hunt engine (`Stage 1 TS` reclaim + `Stage 2 SH+iBMS`), wick/volume quality filter, trend filter, `SH SL` reference line, and bottom-right Liquidity & SH Radar panel.
  - `03_ICT_AMD.pine`: Timeframe-independent 6-state visual AMD (`Accumulation -> Manipulation -> Distribution✓`) state machine for all timeframes.
  - `04_ICT_SMT_Divergence.pine`: Cross-symbol SMT divergence with `Positive`/`Inverse` correlation, pivot alignment window, and inverse-DXY misconfiguration warning.
  - `05_ICT_Sessions.pine`: Intraday (`<=1H` guarded) Asian (`02:00-08:00`), London Open (`09:00-12:00`), and New York Open (`14:00-17:00`) killzones with Asian High/Low extension.
- **Complete Wiki (`docs/`)**:
  - Theory distillation of *Market Structure And Powerful Setups* (WADE_FX_SETUPS, 153 pp.) and side-by-side personal engineering adaptations (`docs/theory/source-book-and-adaptations.md`).
  - Architecture & anti-repainting design (`docs/architecture/overview.md`) and migrated historical technical spec (`docs/architecture/technical-design.md`).
  - Deep-dive algorithm, state machine, parameter, and alert manuals for all 5 indicators (`docs/indicators/01–05`).
  - Quick Start, Verification Checklist, and Git-to-TradingView release workflow (`docs/guides/`).

### Changed
- Standardized all 5 `indicator(...)` display titles to `ICT/SMC 1/5` through `ICT/SMC 5/5` and added explicit `// Suite: pine-ict-suite | Version: v1.0.0 | Module: X/5` file headers.
- Renamed `03_ICT_Sessions_AMD.pine` to `03_ICT_AMD.pine` to reflect its session-independent all-timeframe AMD role.
