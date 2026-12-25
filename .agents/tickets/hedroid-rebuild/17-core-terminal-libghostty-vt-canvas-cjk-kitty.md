# 17: `:core:terminal` `libghostty-vt` v1.1 JNI、120Hz Canvas、CJK 1:1、Kitty 与 TalkBack Semantics

**What to build:** 在 `:core:terminal` 构建零 GPL 传染的极薄 JNI 封装（驱动预编译 `libghostty-vt` v1.1），以自定义 Compose `Canvas` + `Choreographer` 合批实现 120Hz 终端渲染、CJK 1:1 自然宽高比居中、Kitty 键盘协议、无障碍 Semantics、真实 `TerminalGridSnapshotSource`（供 Ticket `18`）与 `TerminalThumbnailStore`（供 Ticket `20`），以及 JSON ANSI 配色加载器。

**PRD Mapping:** `WP-2B.1` · `Phase 2B (可前移至 Phase 1/2A 并行!)` · `Track-Terminal` · Design: `docs/design/04-native-terminal.png`

**Owner paths (strict write scope):** `:core:terminal/`（C/JNI 桥接、Kotlin 渲染、IME、Extra Keys、Semantics、JSON 配色加载器）

**Frozen inputs / contracts:** **CF-1 门禁**、Ticket `03` 锁定的 `libghostty-vt` v1.1、`docs/ARCHITECTURE_PLAN.md` 决策 2A / §5.3

**Test seam(s):** JNI VT 字节流喂入 → `TerminalGridSnapshotSource` + `TerminalCanvas` Compose/Roborazzi/API 29&36 仪器测试
- **Catches:** CJK 双列宽字形裁切/偏移、误用 `SurfaceView` 导致 Haze/IME Z-order 撕裂、dispose 时原生句柄泄漏、Kitty 按键编码错误、TalkBack 无障碍树为空、API 29 `dlopen` 回归。
- **Misses:** 真实物理 120Hz 屏幕 VSync 抖动与超大规模 Vim/Tmux 真机延迟（Ticket `36` 压测）。

**Blocked by:** `03` 预编译原生制品锁定（`libghostty-vt` + `libtailscale`）与 Spike #3/#5, `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 后台 IO/Native 线程解析 VT 流，经 `Choreographer` 合批更新帧版本号 `MutableIntState` 驱动 Compose `Canvas`（**零行级/字符级重组，禁用 `SurfaceView`**）。
- [ ] **CJK 1:1 自然宽高比居中**：仅当实测字形宽度 `> 目标列宽 + 0.01f` 时执行横向 `scaleX` 压缩；背景/光标/下划线跨格连续；`Typeface.CustomFallbackBuilder` 绑定 `JetBrains Mono` + CJK 等宽回退链。
- [ ] 完整支持 Kitty Keyboard Protocol、自定义 `BaseInputConnection`（保留中文/语音组合态、抑制激进纠错）、`imePadding` 动态 `SIGWINCH`、双指缩放字号、文本选区复制、Extra Keys 与 **4 标签 `TerminalKeysKeyboard`**。
- [ ] 实现 **`TerminalGridSnapshotSource`**（无头网格快照提取，一库两用）与 **`TerminalThumbnailStore`**（`LastFrameCover` 缩略图发布）。
- [ ] 显式暴露 `TerminalCanvas` TalkBack `Semantics` + `LiveRegionMode`（解决原项目 `uiautomator`/TalkBack 读取失败）。
- [ ] 提供数据驱动 JSON ANSI 配色加载器（默认内嵌基础暗色配色，支持 Ticket `35` 扩展至 30 套）。
- [ ] DoD gate passes: `./gradlew :core:terminal:testDebugUnitTest` + API 29/36 CJK/Kitty 仪器测试 + `verify16KbAlignment` 全绿。

## Non-Goals & Guardrails

- 零依赖 `:engine:chat` 与 SSH，可紧随 `CF-1` 与 Phase 1/2A 并行。
- 30 套完整 JSON 配色资产归 Ticket `35`；Agent 终端壳层与 `AgentInputMode` 归 Ticket `19`。
