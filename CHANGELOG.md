# 更新日志

本文件格式遵循 Keep a Changelog，版本号遵循语义化版本。

## [Unreleased]

### Fixed / 修复

- **DSH 0.3 compatibility gate** — `engines.dsh` stopped at `<0.3.0-0`, so DSH 0.3.0-rc.1 refused to load the plugin before any code ran. The shell's rail markup (`nav._panelList` → `div._panelEntry` → `button._panelRow`) and the three slot names this plugin binds (`sidebar.panellist`, `sidebar.footer.action`, `sidebar.settings`) are unchanged in 0.3, so the ceiling moves to `<0.4.0-0` rather than being dropped.

- **DSH 0.3 版本闸门** — `engines.dsh` 的上限停在 `<0.3.0-0`，导致 0.3.0-rc.1 在加载代码之前就拒绝启用插件。0.3 的侧栏 DOM 结构（`nav._panelList` → `div._panelEntry` → `button._panelRow`）与插件绑定的三个槽位名（`sidebar.panellist`、`sidebar.footer.action`、`sidebar.settings`）均未变化，因此把上限放宽到 `<0.4.0-0`，而不是直接去掉上限。

## [0.1.6] - 2026-11-11

### Added / 新增

- **Sidebar "More" entry** — the "More" button is now a regular row on the left rail: hide it, add it to a group, or reorder it just like any other entry.
- **Unmanaged-entry discovery** — the Panel list settings now show whether any sidebar entry is not managed yet, so nothing is left out.

- **侧栏「更多」入口** — 「更多」现在是左侧轨道上的一行，可以像其他入口一样隐藏、并入分组、拖动排序。
- **未纳管入口提示** — 「面板列表」设置里会显示是否还有侧栏入口未被纳入管理，不会遗漏。
