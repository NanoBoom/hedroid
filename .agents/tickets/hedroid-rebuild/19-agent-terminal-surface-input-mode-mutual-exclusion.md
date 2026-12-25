# 19: Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载

**What to build:** 在 `:feature:agent/terminal/` 实现 Agent Detail 内部的原生终端表面（`04`）、严格单 Pane Chat↔Terminal 互斥挂载与 `LastFrameCover`、`AgentInputMode (Composer | DirectInput)` 状态机，以及多行粘贴审核、`PasswordFill`、尺寸约束提示与 `localhost:<port>` 直开 Port Preview。

**PRD Mapping:** `WP-2B.3` · `Phase 2B` · `Track-Terminal` · Design: `docs/design/04-native-terminal.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../terminal/` 与对应单测/仪器测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-2 门禁**、Ticket `15` `AgentDetailSlot`、Ticket `17` `:core:terminal`、`docs/PRD_EXECUTION_PLAN.md` §4.1（`04` 纠偏项）、不变量 #1

**Test seam(s):** `AgentDetailHost` 50 次 Chat↔Terminal 切换 + `AgentInputMode` 状态机测试 + Roborazzi `04` + LeakCanary 仪器测试
- **Catches:** 单 Pane 内双挂载 Chat 与 PTY（焦点/IME 冲突）、切模式未取消活跃录音、缺少 `LastFrameCover` 黑闪、连续切换产生原生句柄或内存泄漏、Direct Input 下误挂附件未切回 Composer。
- **Misses:** 极冷门第三方输入法特殊组合键。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）, `17` `:core:terminal` `libghostty-vt` v1.1 JNI、120Hz Canvas、CJK 1:1、Kitty 与 TalkBack Semantics

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **严格单 Pane 互斥挂载（不变量 #1）**：同一 Agent Detail Pane 内部绝不同时挂载 Chat 与 PTY 视图；切换时保留 `LastFrameCover` 过渡帧（平板双栏 `ListDetailSceneStrategy` 下仍允许 Console 列表与活跃 Agent 并排）。
- [ ] **`AgentInputMode (Composer | DirectInput)`**（持久化 key `"agent-input-mode"`）：Agent 终端默认 **`Composer`**；一键切换 **`DirectInput`** 显示 Extra Keys + 持久化 **Agent Switcher Bar**；明确顶栏模式胶囊点击语义；切入 `DirectInput` / 离开 Agent / 被 Blocked 替换时**强制取消活跃录音**；在 `DirectInput` 下点击添加附件触发 **`restoreComposerThen`** 自动切回 Composer 挂载。
- [ ] 副标题条 `libghostty-vt · aarch64` 替换为动态终端行列数/尺寸约束提示条，并在软键盘活跃输入时自动收敛。
- [ ] 支持多行粘贴审核弹窗、`PasswordFill` 凭证注入弹窗、点击 `localhost:<port>` 跳转 Port Preview（Ticket `27` 占位路由）。
- [ ] 通过 Roborazzi `04` 黄金基准（含 `Composer` 与 `DirectInput` 双态）与 **50 次 Chat↔Terminal 切换 LeakCanary 0 泄漏**仪器测试。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest`（`terminal/`）+ 50 次切换 LeakCanary 测试 + Roborazzi `04` 全绿。

## Non-Goals & Guardrails

- 严禁越权修改 `:feature:agent/{chat,composer,panels,files,preview}/`。
- Terminals 标签页归 Ticket `20`。
