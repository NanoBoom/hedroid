# 11: `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）

**What to build:** 在 `:app` 落地 `specialUse` 前台保活服务（冻结 `ForegroundNotificationContentProvider` 插件口供 Phase 4 Live Updates 无侵入接入）、OS `lmkd` 进程死亡无损恢复、Deep Link（`heeler://agent?...`）与全局 2FA/TOFU 弹窗宿主，并完成 Phase 1 真实 `herdr-core` 主机直连 + Tailscale 5 分钟后台保活集成冒烟（达成 **CF-2 门禁**）。

**PRD Mapping:** `WP-1.6` · `Phase 1 (CF-2)` · `Track-Platform` · Design: `N/A`

**Owner paths (strict write scope):** `:app/src/main/kotlin/.../{service,nav,dialogs}/`, `:app/src/main/AndroidManifest.xml`（仅 FGS 与 Deep Link 声明）、`:engine:chat/spi/` 协同冻结（经 `CF-2` 评审）

**Frozen inputs / contracts:** **CF-1 门禁**、`docs/PRD_EXECUTION_PLAN.md` §2（`C-12`）、§6（`CF-2`）

**Test seam(s):** `ForegroundNotificationContentProvider` SPI 单测 + `am kill` 进程死亡恢复仪器测试 + Deep Link 测试 + 真机 5 分钟后台保活冒烟
- **Catches:** Android 14+ `ForegroundServiceStartNotAllowedException` 未捕获崩溃、`lmkd` 杀进程后丢失 Nav3 路由或 `Outcome Unknown` 状态、全局 2FA 115s 超时未清理、后台切回断连。
- **Misses:** 国产定制 ROM 极限省电策略（将在 `Settings` 中加白名单引导，见 Ticket `24`）。

**Blocked by:** `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 声明 `foregroundServiceType="specialUse"`（附 Play Console 审核属性依据），启动路径显式捕获 `ForegroundServiceStartNotAllowedException` 并安全降级；冻结 `ForegroundNotificationContentProvider` SPI 供 Ticket `34` 接入。
- [ ] 进程死亡（`am kill` / `lmkd`）恢复验证：Nav3 通过稳定 `(HostId, PaneId)` 恢复路由，Composer 草稿与 `PendingSendLog`（`Outcome Unknown`）无损恢复。
- [ ] 支持 `heeler://agent?...` Deep Link 准确跳转目标会话并处理离线/不存在主机兜底。
- [ ] 实现全局 `keyboard-interactive` 2FA 弹窗（含跳板机场景，115s 倒计时取消）与全局 TOFU 首次信任/指纹变更强阻断弹窗。
- [ ] 完成 **CF-2 联合冻结检查**：`:engine:chat/spi/`（12 行类型 / 41 Blocked 基类 / `FakeChatStreamRegistry`）、`:feature:agent/AgentDetailSlot.kt` 编译通过。
- [ ] 依赖就绪后（与 Ticket `07`/`08`/`09`/`10` 联调）在真实 `herdr-core` 主机完成直连 + Tailscale 连接及切后台 5 分钟不断连冒烟。
- [ ] DoD gate passes: `./gradlew :app:testDebugUnitTest` + `am kill` 恢复仪器测试 + `:engine:chat:test`（**CF-2 门禁全绿**）。

## Non-Goals & Guardrails

- Android 16/17 `NotificationCompat.ProgressStyle` 与双分发 FCM Relay 归 Ticket `34`。
- 不实现业务页面内部 UI。
