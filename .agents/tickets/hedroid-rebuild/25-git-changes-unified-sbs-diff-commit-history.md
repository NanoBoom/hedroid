# 25: Git Changes、Unified & Side-by-Side Diff 与 Commit History

**What to build:** 在 `:feature:code/git/` 实现完整的 Git 代码审查工作流（`07`）：`Changes / History` 分段、仓库摘要头、Staged/Unstaged/Untracked 分组（含可展开目录与部分暂存圆点）、后台 `java-diff-utils:4.18` Unified 与 Side-by-Side Diff（词级高亮、`Load More`、锚点保持）、Commit History & Detail，以及行选区一键通过 `ComposerReferenceBus` 插入 Agent 消息。

**PRD Mapping:** `WP-3.1` · `Phase 3` · `Track-UI/Code` · Design: `docs/design/07-git-changes-diff.png`

**Owner paths (strict write scope):** `:feature:code/src/main/kotlin/.../git/` 与对应单测/Roborazzi 快照

**Frozen inputs / contracts:** **CF-3 门禁**（`GitRepositoryClient`、`ComposerReferenceBus`）、`docs/PRD_EXECUTION_PLAN.md` §4.1（`07` 纠偏项）、不变量 #7

**Test seam(s):** 后台 `java-diff-utils:4.18` 计算 + `GitChangesScreen` 对 Fake `GitRepositoryClient` + `ComposerReferenceBus` + Roborazzi `07`
- **Catches:** 主线程计算大 Diff 卡顿、`Load More` 分页滚动锚点漂移、未跟踪新增文件误标 `A`（应为 `U`/`?`）、部分暂存圆点丢失、Windows 主机误露 Changes 入口。
- **Misses:** 超大 monorepo 远端 `git status` 超时阈值实测。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **仓库摘要头**：展示 `Worktree` 标记、变更总数、分支 `ahead/behind`、最新提交，及未提交/超时/截断警告提示。
- [ ] **分组与徽标修正（`07` 纠偏）**：完整支持 **Staged / Unstaged / Untracked（可展开目录）** 与 **部分暂存圆点**；修正设计稿语义错误——未跟踪新增文件标 **`U` / `?`**，`A` 仅用于 Staged 新增。
- [ ] **Unified & Side-by-Side Diff**：`java-diff-utils:4.18` 运行于 `Dispatchers.Default`；支持词级高亮、双行号槽、模式切换锚点保持、`Load More` 分页及工作区变更实时重载提示。
- [ ] **Commit History & Detail**：完整支持提交列表与单次提交详情 Diff 查看。
- [ ] **跨模块引用**：支持点击/拖拽选择文件或行范围，底部 Haze 胶囊动态更新并通过 `ComposerReferenceBus` 一键加入 Agent Composer。
- [ ] **Windows 能力门控（不变量 #7）**：原生 Windows 主机隐藏/禁用 Changes 入口。
- [ ] DoD gate passes: `./gradlew :feature:code:testDebugUnitTest`（`git/`）+ Roborazzi `07` 全绿。

## Non-Goals & Guardrails

- GitHub PR/Issue 归 Ticket `33`；严禁触碰 `:feature:code/github/`。
- 严禁触碰 `:core:ssh` 或 `:core:data`。
