# 15: Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开

**What to build:** 在 `:feature:agent/{chat,composer}/` 冻结 `AgentDetailSlot` 并实现流式 Chat 详情页（`01`）、21 种核心 Blocked 审批弹窗（`03`）、自适应 1–6 行纯文本 Composer 以及 200 条消息 `<= 150 ms` 离线 `Saved` 冷开（排除 OpenCode/Amp/Devin 与 Windows）。

**PRD Mapping:** `WP-2A.4` · `Phase 2A` · `Track-UI/Agent-Chat` · Design: `docs/design/01-agent-chat-streaming.png`, `docs/design/03-blocked-approval.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../{AgentDetailSlot.kt,chat/,composer/}` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-2 门禁**、Ticket `12` `:core:ui/markdown/`、`FakeChatStreamRegistry`、`docs/PRD_EXECUTION_PLAN.md` §4.1（`01`/`03` 纠偏项）

**Test seam(s):** `AgentChatScreen` + `AgentDetailSlot` 对 `FakeChatStreamRegistry` + 200 条离线缓存 Fixture + Roborazzi `01`/`03`
- **Catches:** `More Options` 权限升级未默认折叠（误触）、`PreSendGate` 冲突未拦截、Thinking 计时器泄漏、`imeNestedScroll` 遮挡输入栏、主线程同步解析大缓存导致冷开 `> 150 ms`、IME 弹出时底部切换条遮挡视口。
- **Misses:** 第三方中文输入法特殊组合态行为（真机 dogfood 验证）。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）, `12` 120Hz 流式 Markdown 引擎、`TypewriterPacer`、代码高亮与 `SmartFollowLatch`

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Chat 详情页（`01`）**：集成 Ticket `12` 流式 Markdown 引擎；可折叠 Thinking / Tool / **`Steps` 内联时间线**（独立 100ms 计时器 + `WavyProgressIndicator`，正文吐字后自动折叠）；Pinned Prompt Band；`⋮`/顶栏补齐 Panels(`15`)/Files(`13`)/Preview(`14`)/会话切换器入口；状态胶囊（`Working`/`acceptEdits`/`+N -M` 可跳 Git Diff）；底部切换条在 IME 弹出时自动隐藏；`Outcome Unknown` 恢复提示条；长按全文 `Select Text` 弹窗。
- [ ] **纯文本 Composer**：`BasicTextField(TextFieldState)` 1–6 行自适应、`enableEdgeToEdge()` + `imePadding()` + `imeNestedScroll()`、`AnimatedContent` 平滑变形 `Voice / Send(↑) / Stop(■)`。
- [ ] **21 种核心 Blocked 卡片（`03`）**：Haze 决策 Sheet（内联 Unified Diff 双行号、`Approve`/`Decline`、**默认折叠 `More Options`**、`PreSendGate` 远程草稿冲突警告横幅、`Open in Terminal`、`Esc`、提交中禁用防二次点击）。
- [ ] **离线 `Saved` 冷开**：200 条消息文件缓存可读首帧 **`<= 150 ms`**（后台解析，不堵主线程），离线只读横幅明确；POSIX 后台预读严格排除 OpenCode / Amp / Devin 与 Windows。
- [ ] 冻结 `AgentDetailSlot` 契约，确保 Ticket `19`（`terminal/`）、`26`（`files/`）、`27`（`preview/`）、`28`（`panels/`）零冲突接入。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest` + Roborazzi `01`/`03` + 200 条离线冷开基准 `<= 150 ms` 全绿。

## Non-Goals & Guardrails

- 富媒体附件（64/8 MiB）、Skills、Snippets、`/` & `!` 与剩余 20 种 Blocked UI 归 Ticket `22`。
- 严禁在文案或代码中宣称 `TailRemender` 写入 `stableAst`。
