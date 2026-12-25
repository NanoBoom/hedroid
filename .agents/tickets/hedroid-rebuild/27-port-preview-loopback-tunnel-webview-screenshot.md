# 27: Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）

**What to build:** 在 `:feature:agent/preview/` 实现远程监听端口发现与本地 POSIX 回环 SSH 隧道 WebView 预览器（`14`）：保证顶栏 `>= 48dp` 触控目标与地址栏可读空间、桌面/移动视口切换激活态、断线重连 Haze 遮罩、类型化错误恢复引导、手动输入端口，以及网页截图剥离 EXIF 后经 `restoreComposerThen` 直发 Agent。

**PRD Mapping:** `WP-3.3` · `Phase 3` · `Track-UI/Agent-Preview` · Design: `docs/design/14-port-preview.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../preview/` 与对应单测/集成测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-3 门禁**（`PortForwarder`、`ComposerReferenceBus`）、`docs/PRD_EXECUTION_PLAN.md` §4.1（`14` 纠偏项）

**Test seam(s):** `PortPreviewViewModel` 对 Fake `PortForwarder` + 本地 HTTP 测试服务 + Roborazzi `14`
- **Catches:** 页面销毁后漏释放回环隧道端口（消耗 8 转发上限）、WebView 地址栏与历史状态失步、顶栏触控区 `< 48dp` 或过度截断、Direct Input 下发截图未调 `restoreComposerThen`、截图泄漏 EXIF。
- **Misses:** 复杂 WebGL / 大型 SPA 网页渲染性能。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **端口发现**：展示 `In Agent Dir` / `Other` 监听端口胶囊，补齐 **`+ Custom Port` 手动输入与重扫按钮**及零端口空态。
- [ ] **顶栏可用性纠偏（`14`）**：保证所有按钮触控目标 **`>= 48dp`**，优化布局避免 `localhost:5173` 被严重截断；桌面/移动视口切换图标具备明确激活态。
- [ ] **隧道韧性与错误引导**：实现 **断线重连 Haze 遮罩** 与类型化错误页面（`ECONNREFUSED`、8 转发信道预算耗尽、HTTP 5xx、本地 HTTPS 证书警告）；关闭页面 100% 释放回环隧道。
- [ ] **`Send Screenshot to Agent` & `Copy URL`**：截取 WebView 位图、剥离 EXIF，若目标 Agent 当前处于 `DirectInput` 模式则自动触发 `restoreComposerThen` 切回 Composer 并通过 `ComposerReferenceBus` 暂存附件。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest`（`preview/`）+ 回环隧道测试 + Roborazzi `14` 全绿。

## Non-Goals & Guardrails

- 严禁修改 `:feature:agent/{chat,composer,terminal,panels,files}/`。
- 不修改 `:core:ssh` 端口转发底层实现。
