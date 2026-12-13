# 更新日志

本文件格式遵循 Keep a Changelog，版本号遵循语义化版本。

## [Unreleased]

### Fixed / 修复

- **DSH version ceiling removed** — `engines.dsh` stopped at `<0.3.0-0`, so DSH 0.3.0-rc.1 refused to load the plugin before any code ran. The upper bound is gone: the range is now a floor only (`>=0.2.0-rc.2`), and the same goes for the seven `@deepseek-ai/dsh-client-*` peer ranges. A new shell is a candidate rather than a refusal, and the four startup probes (`src/client/rail/probe.ts`) degrade the affected feature honestly if a future shell moves the markup this plugin reads.

- **去掉 DSH 版本上限** — `engines.dsh` 的上限停在 `<0.3.0-0`，导致 0.3.0-rc.1 在加载代码之前就拒绝启用插件。现在直接去掉上限，范围只保留下界（`>=0.2.0-rc.2`）；七个 `@deepseek-ai/dsh-client-*` peer 范围同理。新版本宿主是候选而非拒载，若将来宿主改了插件所读的 DOM 结构，四个启动自检（`src/client/rail/probe.ts`）会如实降级对应功能。

## [0.1.6] - 2026-11-11

### Added / 新增

- **Sidebar "More" entry** — the "More" button is now a regular row on the left rail: hide it, add it to a group, or reorder it just like any other entry.
- **Unmanaged-entry discovery** — the Panel list settings now show whether any sidebar entry is not managed yet, so nothing is left out.

- **侧栏「更多」入口** — 「更多」现在是左侧轨道上的一行，可以像其他入口一样隐藏、并入分组、拖动排序。
- **未纳管入口提示** — 「面板列表」设置里会显示是否还有侧栏入口未被纳入管理，不会遗漏。
