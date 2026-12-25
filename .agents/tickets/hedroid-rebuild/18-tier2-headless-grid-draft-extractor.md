# 18: Tier-2 无头网格快照草稿提取器（`Claude`/`Codex`/`Agy`）

**What to build:** 在 `:engine:chat/tier2/` 将 Ticket `13` 的 `NoOpTerminalGridSnapshotSource` 热替换为 Ticket `17` 的真实无头 `libghostty-vt` 网格快照实现（零重复 Kotlin VT 解析器），仅为 `Claude`、`Codex`、`Agy` 三个块刷 CLI 提取滚动不变锚定草稿，并以纯文本/ANSI 流式层呈现，交接至权威 JSONL 时执行原子替换。

**PRD Mapping:** `WP-2B.2` · `Phase 2B` · `Track-Engine` · Design: `N/A`

**Owner paths (strict write scope):** `:engine:chat/src/main/kotlin/.../tier2/` 与 Metro 绑定切换、对应回放单测

**Frozen inputs / contracts:** Ticket `13` `:engine:chat` 核心、Ticket `17` `TerminalGridSnapshotSource`、`docs/ARCHITECTURE_PLAN.md` §5.1

**Test seam(s):** 真实无头 `libghostty-vt` 回放录制 VT 字节流 → `Tier2DraftExtractor` → 权威 JSONL 交接套件
- **Catches:** 滚动导致 FNV-1a `segmentID` 漂移抖动、alternate-screen 下误提取垃圾文本、`.uncertain` 缺 450ms 宽限闪烁、350ms 防回缩失效、重叠度 `<0.75` 提前交接丢字、误将刮屏草稿路由进 `StreamingMarkdownState`。
- **Misses:** 用户自定义花哨 CLI 提示符主题引起的边界误判。

**Blocked by:** `13` Chat 流核心（`PerChatStreamReducer`/`PreSendGate`）+ 3 大主力适配器 + 21 种 Blocked 模型, `17` `:core:terminal` `libghostty-vt` v1.1 JNI、120Hz Canvas、CJK 1:1、Kitty 与 TalkBack Semantics

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **零重复 VT 解析器**：完全复用 `:core:terminal` 的 `libghostty-vt` 无头网格快照，仓库内不出现第二套 `MiniStyledScreen` / VT 解析器。
- [ ] 仅对 `claude`、`codex`、`agy` 启用；检测 `isAlternateScreen == true` 时立即跳过并返回 `.uncertain`。
- [ ] 实现滚动不变 **FNV-1a `segmentID`**（基于 `(toolBoundaryCount, normalizedBoundaryRow)`）、**`450ms` `.uncertain` 宽限期**（异常时平滑退避至 `WavyProgressIndicator`）与 **`350ms` 防回缩护栏**。
- [ ] 与权威 JSONL 交接时按 **`handoffOverlapScore >= 0.75`** 执行原子替换，零重复气泡与白闪。
- [ ] **绝对隔离红线**：Tier-2 提取文本仅送纯文本/ANSI 样式流式层呈现，**严禁冒充原始 Markdown 送入 `StreamingMarkdownState` 或经 `TailRemender`**。
- [ ] DoD gate passes: `./gradlew :engine:chat:test`（Tier-2 VT→JSONL 交接套件 + 0 Markdown AST 泄漏断言）100% 绿。

## Non-Goals & Guardrails

- 严禁为其他 7 个已支持增量落盘的适配器启用 Tier-2 刮屏。
- 不修改 `:core:terminal` 渲染管线。
