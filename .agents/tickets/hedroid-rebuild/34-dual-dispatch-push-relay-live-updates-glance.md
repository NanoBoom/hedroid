# 34: 双分发 APNs+FCM Push Relay、`HERDR-ACTIVITY:1` Live Updates 与 Glance Widgets

**What to build:** 在 `:core:data/push/` 与 `:app/{push,glance}/` 实现与未修改原版 Host Plugin/Helper 100% 共存的**双分发 APNs+FCM 加密推送 Relay 客户端**（双独立 AAD、hex 路由 Token、`410` 自动清理、无 GMS 降级）、基于 Ticket `11` `ForegroundNotificationContentProvider` 插件口的 **Android 16/17 Live Updates**（`ProgressStyle` / API-37 `SEMANTIC_STYLE_*`），以及 **Jetpack Glance `1.2.0` + `vico:compose-glance:3.4.0` Usage 桌面小组件**。

**PRD Mapping:** `WP-4.4` · `Phase 4` · `Track-Platform + Track-Engine/Data` · Design: `N/A`

**Owner paths (strict write scope):** `:core:data/src/main/kotlin/.../push/`, `:app/src/main/kotlin/.../{push,glance}/`, `relay/` Mock 测试脚本（不改动上游原仓）

**Frozen inputs / contracts:** **CF-4 门禁**、Ticket `11` `ForegroundNotificationContentProvider`、4 份向量（`notification-payload-v1.json`、`live-activity-content-v1.json`、`push-token-v1.json`、`notification-session-v1.json`）、不变量 #8

**Test seam(s):** 4 份推送加密/正则向量单测 + 本地 Wrangler Mock Relay 对未修改 `heeler-android/plugin/helper` 冒烟 + `ProgressStyle`/Glance 快照测试
- **Catches:** `HERDR-NOTIFY:1` 与 `HERDR-ACTIVITY:1` AAD 串用、Token 不匹配 `^[0-9a-f]{16,1024}$` 被 Host Plugin 拒收、默认会话误填 `"default"`（必须 `""`）、`413` 未预降级、`410`/`UNREGISTERED` 未清理远端失效 Token、误用 `RemoteViews`/`setColorized(true)`、无 GMS 机型崩溃。
- **Misses:** 线上公网 FCM 端到端到达延迟（受厂商网络影响）。

**Blocked by:** `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）, `25` Git Changes、Unified & Side-by-Side Diff 与 Commit History, `26` Host Files SFTP 浏览与 500 MB 引用计数缓存预览, `27` Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）, `28` Background Work、Artifacts 与 Swarm 3 标签浮层, `29` Resume Conversation（含完整历史预览）与 Hand Off, `30` 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **`SealedEnvelopeCodec`（AES-256-GCM）**：双独立 AAD **`HERDR-NOTIFY:1`** 与 **`HERDR-ACTIVITY:1`**（`agents <= 5`），100% 通过 `notification-payload-v1.json`、`live-activity-content-v1.json`、`push-token-v1.json`、`notification-session-v1.json`。
- [ ] **双分发 Relay 兼容契约（决策 6 / 不变量 #8）**：FCM 注册换取 **hex 编码不透明路由 Token（`^[0-9a-f]{16,1024}$`）**，`env ∈ {"production","sandbox"}`；默认 notification session **必须为 `""`（严禁 `"default"`）**；含 `413` 预降级、服务端 5s 防抖、当前可见 Agent 静默顶栏横幅、重连自动清理 `410`/`UNREGISTERED`；无 GMS 机型优雅降级为前台服务站内横幅。
- [ ] **Android 16/17 Live Updates**：接入 `ForegroundNotificationContentProvider`，使用 `NotificationCompat.ProgressStyle` + `setRequestPromotedOngoing(true)` + `POST_PROMOTED_NOTIFICATIONS`（API 37 运行时守卫叠加 `SEMANTIC_STYLE_*` 与 `setShortCriticalText`）；**禁用自定义 `RemoteViews` 与 `setColorized(true)`**；显示优先级最高 2 个 Agent（`Blocked > Pinned > Working > Done` + 溢出计数）。
- [ ] **Glance Widgets**：基于 `glance-appwidget:1.2.0` + `vico:compose-glance:3.4.0` 复刻 Usage 与 Usage Limits 小组件，`WorkManager` 30 分钟周期约束（仅 Direct/Jump 路由）。
- [ ] 本地 Wrangler Mock Relay 验证未修改 `heeler-android/plugin/helper` 可同时正常投递 iOS APNs 与 Android FCM 模拟设备。
- [ ] DoD gate passes: `./gradlew :core:data:testDebugUnitTest :app:testDebugUnitTest` + Mock Relay 冒烟全绿。

## Non-Goals & Guardrails

- 绝不修改原仓库 `heeler-android/plugin/helper`；绝不向 Relay 暴露明文载荷。
