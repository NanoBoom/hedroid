# 20: Terminals 标签页、New Terminal 向导与侧边缩略图抽屉

**What to build:** 在 `:feature:workspace/terminals/` 实现 Terminals 标签页（`06`，按 **C-02** 归属）：`By Workspace / By Host` 分组、Host 筛选、统一卡片行与底部 schema、运行中命令动态胶囊、能力门控的 Workspace 重命名、New Terminal 向导、侧边缩略图抽屉（消费 `TerminalThumbnailStore` 零 JNI 依赖）与启动编码代理自动晋升 Agent Detail。

**PRD Mapping:** `WP-2B.4` · `Phase 2B` · `Track-UI/Workspace` · Design: `docs/design/06-terminals-tab.png`

**Owner paths (strict write scope):** `:feature:workspace/src/main/kotlin/.../terminals/` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-2 门禁**、Ticket `17` `TerminalThumbnailStore` 实现、`FakeSessionBackend`、`docs/PRD_EXECUTION_PLAN.md` §2（`C-02`）、§4.1（`06` 纠偏项）

**Test seam(s):** `TerminalsTabViewModel` + Compose UI 对 `FakeSessionBackend` + `TerminalThumbnailStore` + Roborazzi `06`
- **Catches:** `:feature:workspace` 误引 JNI `:core:terminal`、运行中命令胶囊陈旧、非支持后端（非 Rex）误展示重命名 `✎` 按钮、终端启动编码代理未自动晋升 Agent Detail、缩略图 Bitmap 持有泄漏。
- **Misses:** 真实 PTY resize 并发竞态。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）, `17` `:core:terminal` `libghostty-vt` v1.1 JNI、120Hz Canvas、CJK 1:1、Kitty 与 TalkBack Semantics

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **零 JNI 依赖**：`:feature:workspace` 仅通过 `:core:ui` 中的 `TerminalThumbnailStore` 契约渲染侧边缩略图抽屉。
- [ ] 支持 `By Workspace` / `By Host` 胶囊切换、Host 筛选胶囊、搜索、左滑关闭终端、空态与离线主机态。
- [ ] **统一卡片 schema**：修正设计稿 Card 2 缺失 `shell · ~/path` 前缀与底部 `+ New Terminal` 按钮的问题，所有分组卡片结构严格一致。
- [ ] **能力门控重命名**：`✎` Workspace 重命名按钮仅在后端支持 `renamesWorkspaces`（如 `Rex` / 具备能力的后端）时显示。
- [ ] 实现 **New Terminal 向导**与 **侧边终端缩略图抽屉**（显示 `LastFrameCover` 实时缩略图）。
- [ ] 独立 Shell 内检测到启动编码代理时自动晋升至 Agent Detail（`01`/`04`）。
- [ ] DoD gate passes: `./gradlew :feature:workspace:testDebugUnitTest`（`terminals/`）+ Roborazzi `06` 全绿。

## Non-Goals & Guardrails

- 不修改 `:core:terminal` 或 `:feature:workspace/agents/`。
- `Rex` 后端协议本身归 Ticket `31`。
