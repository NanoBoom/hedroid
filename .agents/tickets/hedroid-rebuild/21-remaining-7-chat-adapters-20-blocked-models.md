# 21: 剩余 7 个 Chat 适配器与剩余 20 种 Blocked 模型（总计 41 种）

**What to build:** 在 `:engine:chat/{adapters,blocked}/` 补齐剩余 **7 个原生 `ChatAgentAdapter`**（`Pi`、`OMP`、`Grok`、`Droid`、`OpenCode`、`Devin`、`Amp`）、全部 23 种可检测 `SupportedAgentKind` 与 Windows 4 适配器子集门控，以及剩余 **20 种 `BlockedDialogKind` 模型**，完整达成与原仓 `heeler-android` 的 **10 适配器 / 41 种 Blocked** 100% 协议对齐（C-13）。

**PRD Mapping:** `WP-2C.1` · `Phase 2C` · `Track-Engine` · Design: `N/A`

**Owner paths (strict write scope):** `:engine:chat/src/main/kotlin/.../{adapters/rest7,blocked/rest20}/` 与对应回放 Fixture/单测

**Frozen inputs / contracts:** Ticket `13` `:engine:chat` 核心、`docs/PRD_EXECUTION_PLAN.md` §2（`C-13`）、§5.3（10 适配器 & 41 Blocked 全表）

**Test seam(s):** 全 10 适配器录制回放测试套 + 23 `SupportedAgentKind` 识别表 + Windows 4 子集门控 + 全 **41 种 Blocked** Fixture 矩阵
- **Catches:** 适配器识别混淆（如 `Pi` vs `OMP`）、`Grok` Ctrl+S 草稿恢复误判 `.notDelivered`、`OpenCode` `/undo` 删行后缓存脏合并、Windows 主机误启用非子集适配器、多页 `OMP` `HtmlFormDialog` / `Droid` Spec 审批流转错误。
- **Misses:** 上游各家 CLI 未来版本格式变更。

**Blocked by:** `13` Chat 流核心（`PerChatStreamReducer`/`PreSendGate`）+ 3 大主力适配器 + 21 种 Blocked 模型

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 完整实现剩余 7 个适配器：`Pi`（`wantsFirstLine`、`joinsCachedHistory=false`、`echoesByEntry=true`）、`OMP`（复用 `PiTranscriptReducer(.omp)` + Pi/OMP 扩展安装钩子）、`Grok`（`mayRefillInputBoxAfterSend=true` 防误判 `.notDelivered`）、`Droid`（`pinsComposerToSession=true`）、`OpenCode`（SQLite 会话源、`joinsCachedHistory=false`）、`Devin`（`pinsComposerToSession=true`）、`Amp`（`offersAmpPlugin`）。
- [ ] 覆盖全部 **23 种可检测 `SupportedAgentKind`**，并强制实施 Windows **4 适配器子集门控**（`claude`、`grok`、`pi`、`omp`，不变量 #7）。
- [ ] 补齐剩余 **20 种 `BlockedDialogKind` 模型**：`Droid`（7：`droidWorkspaceTrust`/`droidPermission`/`droidQuestion`/`droidQuestionReview`/`droidSpec`/`droidSpecAutonomy`/`droidSpecFeedback`）、`Grok`（4）、`Devin`（4）、`OMP`（3，含 `HtmlFormDialog`）、`OpenCode`（2）；`Pi` / `Amp` 返回 `.none`。合计严格等于 **41 种（C-13）**。
- [ ] DoD gate passes: `./gradlew :engine:chat:test`（10 适配器 + 41 Blocked + Windows 子集门控）100% 绿。

## Non-Goals & Guardrails

- 严禁为这 7 个适配器开启 Tier-2 终端刮屏（仅 `claude`/`codex`/`agy` 使用）。
- 41 种 Blocked 的 Compose UI 模板归 Ticket `22`。
