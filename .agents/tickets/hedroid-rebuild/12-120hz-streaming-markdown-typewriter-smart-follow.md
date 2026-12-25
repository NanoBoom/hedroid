# 12: 120Hz 流式 Markdown 引擎、`TypewriterPacer`、代码高亮与 `SmartFollowLatch`

**What to build:** 在 `:core:ui/markdown/` 构建对齐 ChatGPT / Claude / Gemini 移动端的 120Hz 流式打字机 Markdown 引擎：单调桥接层（绝对隔离假围栏）、增量字素偏移表、顶层块拆分 `LazyColumn`、后台异步代码高亮、GFM 滚动表格、`reverseLayout = false` + `SmartFollowLatch` + 非 IME 视口置顶 Spacer 与节流触觉反馈。

**PRD Mapping:** `WP-2A.1` · `Phase 2A (可前移至 Phase 1 并行!)` · `Track-UI/Core` · Design: `docs/design/01-agent-chat-streaming.png`

**Owner paths (strict write scope):** `:core:ui/src/main/kotlin/.../markdown/` 与对应单测/Compose UI 测试

**Frozen inputs / contracts:** **CF-0 门禁**（Ticket `04` Spike #4 结论）、`multiplatform-markdown-renderer:0.46.0`、`dev.snipme:highlights:1.2.0`

**Test seam(s):** `MonotonicStreamBridge` 压测单测 + Compose UI 重组计数与滚动/选区测试
- **Catches:** `MarkdownTailRemender` 假围栏污染 `stableAst`、每帧 `0..N` `BreakIterator` 全串重扫、历史已完成消息重组、`imeNestedScroll` 拖拽收键盘时置顶 Prompt 瞬移、`available.y > 0` 极性反转、`MarkdownAnnotator` 吞掉长按 `Select Text` 手势。
- **Misses:** 中端真机真实 120Hz GPU `FrameTimingMetric`（归 Ticket `36` Macrobenchmark）。

**Blocked by:** `04` 流式 Markdown Spike #4、Stitch Token/字体、`HedroidNavKey` 与 i18n 管线（CF-0）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **`MonotonicStreamBridge`**：基于 `commonPrefix` 判定——单调追加仅调 `StreamingMarkdownState.append(suffix)`，回缩/`replace`/`rowId` 变更调 `reset()` + `append(fullVisible)`；**严禁向 `append()` 注入虚拟闭合围栏**；仅当 Spike #4 结论需要时，在 `unstableAstTail` 只读渲染副本上启用无副作用 `TailRemender`。
- [ ] **`TypewriterPacer`**：维护追加式增量 `BreakIterator` 字素偏移表（严禁 `0..N` 每帧重扫），配合 `withFrameNanos` 自适应追赶。
- [ ] **顶层块拆分 + 120Hz 渐隐**：活跃回复拆为稳定已完结顶层块 Item + 仅 1 个轻量活动尾块 Item；布局更新节流 `30–60Hz`，`DrawScope` 尾部 6 字素 Alpha 渐隐跑满 `120Hz`；**历史已完成消息 0 次重组**。
- [ ] 代码块使用 `dev.snipme:highlights:1.2.0` 异步 `Dispatchers.Default` 高亮（`80ms`/换行节流 + `128` LRU），带语言徽标、`Copy/Copied` 动画与横向滚动；GFM 表格横向滚动 + 等宽最小列宽整行显露防抖动。
- [ ] `MarkdownAnnotator` 识别主机文件路径、`localhost:port`、图片路径与引用角标，且通过 Compose UI 测试证明**不拦截 `SelectionContainer` 长按全文选择**。
- [ ] 锁定 **`reverseLayout = false`** + `SmartFollowLatch`（下滑 `available.y > 0` 当帧解绑，回底重锁 + 悬浮 `↓` 胶囊）+ 单次测量基于非 IME 视口高度的动态尾部 Spacer（收起键盘不瞬移）。
- [ ] 流式触觉 `PRIMITIVE_LOW_TICK`（强度 `0.3f`、`45–65ms` 节流、支持开关，API 29 降级 `EFFECT_TICK`）。
- [ ] DoD gate passes: `./gradlew :core:ui:testDebugUnitTest`（单调/replace 压测 + 历史 0 重组 + 选区共存测试）全绿。

## Non-Goals & Guardrails

- 零依赖 SSH 或 `:engine:chat`，可紧随 `CF-0` 立即与 Phase 1 并行。
- 严禁触碰 `:feature:agent` 业务页面（由 Ticket `15` 集成）。
