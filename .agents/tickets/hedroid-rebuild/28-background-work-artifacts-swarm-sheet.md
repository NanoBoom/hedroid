# 28: Background Work、Artifacts 与 Swarm 3 标签浮层

**What to build:** 在 `:feature:agent/panels/` 实现 Haze 背景模糊 3 标签协同浮层（`15`）：完整交付 `Swarm`（状态统计、tag 筛选、子会话只读转录页）、`Background Work`（1s 实时计时器、子会话跳转、Droid 任务停止确认）与 `Artifacts`（列表、全屏预览、复制/分享/在 Host Files 打开），修复芯片裁切并确认 `Steps` 锚定在 Chat 内联时间线。

**PRD Mapping:** `WP-3.4` · `Phase 3` · `Track-UI/Agent-Panels` · Design: `docs/design/15-swarm-artifacts-sheet.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../panels/` 与对应单测/Roborazzi 快照

**Frozen inputs / contracts:** **CF-3 门禁**（`ArtifactModel`、`BackgroundWorkModel`、`SwarmModel`）、`docs/PRD_EXECUTION_PLAN.md` §4.1（`15` 纠偏项）

**Test seam(s):** `AgentPanelsSheet` 对 Fake `Artifact`/`BackgroundWork`/`Swarm` 模型 + 虚拟时钟 1s 计时测试 + Roborazzi `15`
- **Catches:** Sheet 关闭后 1s 计时器协程泄漏、失效子会话 `NavKey`、Droid Stop 未二次确认误杀任务、`0 Stall...` 芯片右缘裁切、空态缺失。
- **Misses:** 真实多代理高并发 Swarm 状态延迟。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **3 标签完整实现**：Haze 遮罩 Modal Bottom Sheet 含 `Swarm`、`Background`、`Artifacts` 切换与 `Dismiss`；**`Steps` 保持在 Chat 内联折叠时间线，不混入此 Sheet**。
- [ ] **`Swarm` 标签页（纠偏 `0 Stall...` 裁切）**：状态芯片支持横滑渐变或简短标签不裁切；支持 tag 筛选与 Worker 卡片点击进入**只读子会话转录检视页**。
- [ ] **`Background Work` 标签页**：实现 1s 实时耗时计时器（关闭即取消协程）、子会话跳转、**Droid 任务 Stop 按钮及确认弹窗**。
- [ ] **`Artifacts` 标签页**：展示文件/diff/计划/图片产物，点击支持全屏预览、复制、分享与在 Host Files（Ticket `26`）打开。
- [ ] 3 个标签页均具备独立空态与加载态。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest`（`panels/`）+ Roborazzi `15` 全绿。

## Non-Goals & Guardrails

- 严禁修改 `:feature:agent/{chat,composer,terminal,files,preview}/`。
- 不修改 `:engine:chat` 底层模型。
