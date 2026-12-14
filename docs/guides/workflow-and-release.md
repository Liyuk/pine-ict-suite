# 本地 Git 与 TradingView 版本同步工作流

因为 TradingView Pine Editor 目前没有原生的双向 Git CLI 同步，本仓库遵循社区验证的 **“本地 Git 为唯一真相源（Source of Truth）→ 手动同步到 TradingView → Tag 对齐”** 流程。

---

## 1. 分支与版本规则

- **`main` 分支**：永远对应你 TradingView 图表上**正在使用且已通过验证**的稳定版本。不要直接把未经编译测试的半成品留在 `main`。
- **迭代分支**（如 `feat/ob-mitigation-pct`、`fix/sh-cooldown`）：调参数、改过滤条件或修 Bug 时新建分支操作。
- **头部版本号与 Tag 对齐**：每个 `.pine` 文件第 2 行固定维护：
  ```pinescript
  // Suite: pine-ict-suite | Version: v1.0.0 | Module: 1/5
  ```
  每次发布新版本时，同步更新：
  1. 对应 `.pine` 文件头部的 `Version`；
  2. 根目录 [`CHANGELOG.md`](https://github.com/Liyuk/pine-ict-suite/blob/main/CHANGELOG.md)；
  3. 受影响指标的 Wiki 文档（如参数默认值或状态机变化）；
  4. 粘贴到 TradingView 编译并过 Bar Replay 后，在本地打带注解的 Git Tag（如 `git tag -a v1.1.0 -m "..."`）。

---

## 2. 日常迭代标准 SOP

1. 在本地新建分支：`git checkout -b fix/xxx`
2. 修改 `indicators/*.pine` 与对应 `docs/`。
3. 复制修改后的 `.pine` 源码，粘贴进 TradingView Pine Editor，点击 **Save** 并运行编译 + **Bar Replay** 核验。
4. 验证通过后，在本地提交并合并回 `main`：
   ```bash
   git add indicators/ docs/ CHANGELOG.md
   git commit -m "fix(02): refine SH reclaim window handling"
   git checkout main && git merge --no-ff fix/xxx
   git tag -a v1.0.1 -m "Release v1.0.1: ..."
   ```
5. 若仅是临时调盘中参数（如把 `maxObPerSide` 从 `1` 改为 `3`），直接在 TradingView 图表设置面板里调整即可，**无需改动源码**。
