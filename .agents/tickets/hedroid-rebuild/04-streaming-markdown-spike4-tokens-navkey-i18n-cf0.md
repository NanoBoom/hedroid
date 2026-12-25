# 04: 流式 Markdown Spike #4、Stitch Token/字体、`HedroidNavKey` 与 i18n 管线（CF-0）

**What to build:** 在 `:core:ui` 完成流式 Markdown `0.46.0` 实测（Spike #4），固化 Stitch `Hedroid Dark` 设计 Token 与可变字体，一次性冻结覆盖全部 17 页与模态页的 `@Serializable HedroidNavKey` 及固定 `Settings` 的顶层导航契约，并建立 4,982 键 iOS `.xcstrings` 迁移脚本与 `en`/`zh-Hans` 分域资源管线（达成 **CF-0 门禁**）。

**PRD Mapping:** `WP-0.4` · `Phase 0 (CF-0)` · `Track-UI/Core` · Design: `docs/design/README.md`

**Owner paths (strict write scope):** `:core:ui/`（`theme/`、`navigation/`、`components/` 骨架、`res/font/`、`res/values*/strings_*.xml`）、`scripts/i18n/`（一次性迁移脚本）

**Frozen inputs / contracts:** `docs/design/README.md`（Design System `assets/f22383434bb54853ba64ee7324a02fb8`）、`docs/PRD_EXECUTION_PLAN.md` §2（`C-06`、`C-08`、`C-09`、`C-14`）、§5.5 i18n 源表

**Test seam(s):** `StreamingMarkdownState 0.46` 围栏与 `reset()+append()` 基准测试 + `HedroidNavKey` Kotlinx Serialization 往返 + `HardcodedText` Lint + Roborazzi Token 冒烟
- **Catches:** 虚拟闭合围栏污染 `stableAst`、非单调 `reset()` 白闪、不可序列化路由键或进程内自增 `Int` ID、iOS 占位符（`%@`/`%lld`）或苹果术语残留、硬编码 UI 字符串。
- **Misses:** 真实 Agent JSONL 突发流式压力与真机 120Hz GPU 帧时。

**Blocked by:** `01` 工具链、`build-logic` 与 13+2 模块骨架（Spike #1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Spike #4**：实测 `multiplatform-markdown-renderer:0.46.0` `StreamingMarkdownState` 未闭合围栏与 `reset()+append()` 行为，归档帧耗时与是否启用只读 `unstableAstTail` `TailRemender` 的结论（**严禁将假围栏传给 `append()`**）。
- [ ] `:core:ui/theme/HedroidTokens.kt` 固化 `Hedroid Dark` 精确 Token（`#0B0D10` 画布、`#141820` 卡片、`1px` 边线、`#6366F1` Indigo 主色、Emerald/Amber/Rose 语义色、`ROUND_FULL`）并内置**可变 TTF** `Geist` 与 `JetBrains Mono`（控制 `<= 1.2 MB`）。
- [ ] 冻结 `:core:ui/navigation/HedroidNavKey.kt`（全 17 页与模态页 `@Serializable` 密封层次，键强制使用稳定值类型 `HostId(uuid)`/`PaneId`/`SessionId`，严禁 `Int`）与 `HedroidTopLevelDestination.kt`（Compact 右上角固定 `Settings` + Rail/Drawer 底部固定；底栏 3 常驻 `Agents`/`Terminals`/`Hosts` + 可独立开关 `Usage`/`GitHub`，上限 5 项）。
- [ ] 运行一次性迁移脚本从 `heeler-android` 全部 4 个 `.xcstrings`（共 **4,982 键**）转换生成分域 `strings_{common,workspace,agent,code,hosts,settings}.xml`（Phase 0 落 `en` + `zh-Hans`），完成 `%@`/`%lld` 转义及 *iPhone/Keychain/Dynamic Island/Universal Clipboard* 术语清洗。
- [ ] 全局开启 `HardcodedText` Lint Error 检查并验证零遗留硬编码。
- [ ] 实现 PRD §4.2 的 12 个共享 UI 组件基础原语（`StatusOrb`、`RouteLatencyPill`、`DiffStatBadge`、`SegmentedPillToggle`、`FilterChipBar`、`HazeFloatingContainer`、`HedroidSectionCard`、`WavyProgressIndicator`、`PrimaryPillButton` 等）并通过 Roborazzi 暗黑 Token 冒烟。
- [ ] DoD gate passes: `./gradlew assembleDebug lintDebug spotlessCheck :core:ui:testDebugUnitTest verify16KbAlignment`（**CF-0 门禁全绿**）

## Non-Goals & Guardrails

- 完整 `TypewriterPacer` / 顶层块拆分 / `SmartFollowLatch` 归 Ticket `12`。
- `zh-Hant` 与 `ja` 语种补齐归 Ticket `35`。
- 禁止修改 `gradle/libs.versions.toml` 或业务模块。
