# 29: Resume Conversation（含完整历史预览）与 Hand Off

**What to build:** 在 `:feature:workspace/{resume,handoff}/` 实现历史会话恢复页（`16`：修复顶栏双行换行、主机切换、实时搜索、全部可恢复适配器筛选、目录分组与懒加载标题、运行中会话绿标直跳、**完整只读历史预览页** + 一键恢复）与 **Hand Off** 跨代理交接 Sheet（`Take Over` / `Second Opinion`，严格只预填不自动发送）。

**PRD Mapping:** `WP-3.5` · `Phase 3` · `Track-UI/Workspace` · Design: `docs/design/16-resume-conversation.png`

**Owner paths (strict write scope):** `:feature:workspace/src/main/kotlin/.../{resume,handoff}/` 与对应单测/Roborazzi 快照

**Frozen inputs / contracts:** **CF-3 门禁**（`ResumeCatalogClient`、`ComposerReferenceBus`）、`docs/PRD_EXECUTION_PLAN.md` §4.1（`16` 纠偏项）

**Test seam(s):** `ResumeViewModel` + `HandOffCoordinator` 对 Fake `ResumeCatalogClient` + `ComposerReferenceBus` + Roborazzi `16`
- **Catches:** Hand Off 误自动发送消息（必须只预填）、运行中会话未直跳 `Open in Agent`、懒加载标题并发竞态、顶栏标题与 Host 胶囊双行换行、Windows 主机露出不支持的恢复项。
- **Misses:** 远端海量历史目录扫描真实延迟。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Resume 页面纠偏（`16`）**：修正顶栏 `Resume Conversation` 与 Host 选择器胶囊双行换行问题（锁定单行 + 省略号）；Windows 主机按 4 适配器子集门控（不变量 #7）。
- [ ] **完整恢复流程**：实时搜索、枚举全部支持恢复的原生适配器筛选胶囊、按目录分组（懒加载标题骨架屏）、运行中会话绿色 `Open in Agent` 直跳、折叠 2 轮摘要 + 点击进入**完整只读历史预览页**（支撑 48 轮等长会话审查）+ `▶ Resume Session`（含目录被删/CLI 缺失报错处理）。
- [ ] **Hand Off Sheet**：支持 `Take Over` 与 `Second Opinion` 两种模式；严格通过 `ComposerReferenceBus` **只预填目标 Agent Composer，绝不自动发送**。
- [ ] DoD gate passes: `./gradlew :feature:workspace:testDebugUnitTest`（`resume/`、`handoff/`）+ Roborazzi `16` 全绿。

## Non-Goals & Guardrails

- 严禁修改 `:feature:workspace/{agents,terminals}/`。
- 不实现自动发送 Hand Off。
