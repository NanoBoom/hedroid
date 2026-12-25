# 13: Chat 流核心（`PerChatStreamReducer`/`PreSendGate`）+ 3 大主力适配器 + 21 种 Blocked 模型

**What to build:** 在纯 Kotlin `:engine:chat` 实现流式归约核心、Tier-1 `.observe` 唤醒、严格 `PreSendGate` 与 `DeliveryCheck`，交付 3 大主力适配器（`Claude Code`、`Codex`、`Agy`）及对应的 **21 种 `BlockedDialogKind` 模型**（含 12 种 `DialogOptionRole` 与 `GenericDialogExcerpt` 兜底），默认绑定 `NoOpTerminalGridSnapshotSource` 解耦终端阶段。

**PRD Mapping:** `WP-2A.2` · `Phase 2A` · `Track-Engine` · Design: `N/A`

**Owner paths (strict write scope):** `:engine:chat/src/main/kotlin/.../{core,adapters/core3,blocked}/` 与对应单元测试/回放 Fixture

**Frozen inputs / contracts:** **CF-2 门禁**、`docs/PRD_EXECUTION_PLAN.md` §2（`C-11`、`C-13`）、§5.1（`claude-code-hooks-v1.json`）、§5.3

**Test seam(s):** `ChatStreamRegistry` 驱动录制 JSONL + Turbine 虚拟时钟 `.observe` 150ms 唤醒流
- **Catches:** 重复 `seq`、pending→committed 交接白闪/双消息、`PreSendGate` 误清空非空远程输入框、发送断连误重发（违背 Never Send Twice）、Antigravity/Claude/Codex 审批选项误解析。
- **Misses:** 上游 CLI 未来未发布的 JSONL 字段变化与 Tier-2 无头网格快照提取（归 Ticket `18`）。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **`PerChatStreamReducer`**：`seq` 严格去重，pending→committed 原子交接零白闪；完整覆盖全部 **12 类 `ChatRow.Content`** 与 **10 态 `ChatPendingEcho`**（含 `outcomeUnknown`）。
- [ ] **`TranscriptFollower`**：Tier-1 `.observe` 活动 `150ms` 防抖唤醒 `poll()`（消除 1–2s 轮询延迟）。
- [ ] **`PreSendGate` 与 `DeliveryCheck`**：`activity == .blocked` 恒返 `.holdBlocked`；仅 `InputBoxState.empty` 返 `.send`，其余 7 态返 `.hold` 且永不清空草稿；3s 首判 / 4s 确认 `.notDelivered`；`ClaudeImagePaste` 等输入框离开 `.empty`（最长 `1500ms` / 每 `50ms`）。
- [ ] 交付 `Claude Code`（JSONL tail 4 MiB / `pastedImageEcho` / `promotesBackgroundWorkToWorking` + 通过 `claude-code-hooks-v1.json`）、`Codex`（`wantsFirstLine`）、`Agy`（`promotesBackgroundWorkToWorking`）3 大主力适配器；绑定 `NoOpTerminalGridSnapshotSource`（C-11）。
- [ ] 交付 **21 种 `BlockedDialogKind` 模型**：`Claude`（9：`claudeBash`/`claudeFileEdit`/`claudeFileCreate`/`claudeFileRead`/`claudeFetch`/`claudePlan`/`claudeQuestion`/`claudeQuestionReview`/`claudeWorkspaceTrust`）、`Codex`（7）、`Agy`（5），含 12 种 `DialogOptionRole` 与 `GenericDialogExcerpt` 兜底。
- [ ] 严格执行 `Never Send Twice`（不变量 #2），持久化 `outcomeUnknown` 至 `PendingSendLog`。
- [ ] DoD gate passes: `./gradlew :engine:chat:test`（3 适配器回放 + 21 Blocked + 虚拟时钟测试）100% 绿。

## Non-Goals & Guardrails

- 剩余 7 适配器与剩余 20 种 Blocked 模型归 Ticket `21`。
- Tier-2 无头 `libghostty-vt` 草稿提取器归 Ticket `18`。
- `:engine:chat` 保持纯 Kotlin JVM，零 Android SDK 依赖。
