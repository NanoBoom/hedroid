# 14: Agents Console 三视图、New Agent 向导与 3 级列表字段解析

**What to build:** 在 `:feature:workspace/agents/` 实现 Agents Console 首页（`02`：三视图分组、筛选搜索、滑操作、离线 `Saved` 徽标、3 级 `Agent List Fields` 解析器）与 New Agent & Git Worktree 向导（`05`：动态多 Harness、远程目录浏览、随机分支 Worktree、Launch Presets & Herdr Templates 与 Windows 门控）。

**PRD Mapping:** `WP-2A.3` · `Phase 2A` · `Track-UI/Workspace` · Design: `docs/design/02-agents-console.png`, `docs/design/05-new-agent-wizard.png`

**Owner paths (strict write scope):** `:feature:workspace/src/main/kotlin/.../agents/` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-2 门禁**、`FakeSessionBackend`、`sidebar-layout-v1.json`、`docs/PRD_EXECUTION_PLAN.md` §4.1（`02`/`05` 纠偏项）

**Test seam(s):** `AgentsConsoleViewModel` + Compose UI 对 `FakeSessionBackend` + `sidebar-layout-v1.json` + Roborazzi `02`/`05`
- **Catches:** 3 级非合并 `Agent List Fields` 覆盖错位、`$name` Token 解析退化、Linked Worktree 嵌套错乱、Windows 主机误显示 `Git Worktree` 卡片、离线行缺 `Saved` 徽标。
- **Misses:** 真实 SSH 远端目录浏览延迟。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Agents Console（`02`）**：补齐 **Flat / By Host / By Workspace（嵌套 Linked Worktree）** 三视图切换、状态筛选胶囊（`All`/`Blocked`/`Working`/`Done`）、搜索、左滑 Pin / 右滑 Close、`WavyProgressIndicator`、路由延迟胶囊、**显式离线 `Saved` 徽标**、`Review` 直达审批、**Host Issues 浮标**及 **Resume (`16`) / Hand Off** 入口。
- [ ] **3 类空态**：无主机空态（扫码/手动/引导/Try Demo）、全离线态、筛选空态。
- [ ] **Agent List Fields 3 级非合并解析器**：优先级 `per-Host 用户配置 → 插件 sidebar.json → 默认`，支持 `$name` Token 与回写同步，100% 通过 `sidebar-layout-v1.json`（valid 25 / invalid 52）。
- [ ] **New Agent 向导（`05`）**：断连禁用 `Launch`；远程目录浏览器；`Git Worktree` 开关（含🎲随机分支与 Base ref，**选中原生 Windows 主机时自动隐藏**，不变量 #7）；动态枚举主机已探测 Harness（支持最多全 10 种，不只 5 种）；`Launch Presets` + **Herdr Templates**；长初始 Prompt 远程暂存进度与非 Git/分支冲突报错。
- [ ] 通过 Roborazzi `02`/`05` 黄金基准。
- [ ] DoD gate passes: `./gradlew :feature:workspace:testDebugUnitTest` + Roborazzi `02`/`05` 全绿。

## Non-Goals & Guardrails

- Terminals 标签页归 Ticket `20`；Resume 与 Hand Off 完整页面归 Ticket `29`。
- 严禁依赖 `:core:terminal` 或 `:core:data`。
