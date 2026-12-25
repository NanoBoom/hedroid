# 24: Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**What to build:** 在 `:feature:settings/{root,diagnostics}/` 实现固定入口的 Settings 根页（`17`）及其核心子页（Theme & Colors 4–6 套 UI 主题、Language `LocaleManager`、Snippets 管理、Chat & Terminal 偏好、Voice Input 配置、SSH Identity 诚实安全披露 + 生物识别门禁、国产 ROM 电池白名单引导、Storage & Caches 与 Diagnostics 24 规则脱敏导出），并准备 **CF-3 门禁**所需跨模块引用总线。

**PRD Mapping:** `WP-2C.4` · `Phase 2C (CF-3 Prep)` · `Track-UI/Settings` · Design: `docs/design/17-settings-root.png`

**Owner paths (strict write scope):** `:feature:settings/src/main/kotlin/.../{root,diagnostics}/` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-2 门禁**、Ticket `09` `DiagnosticLogStore`/`SettingsRepository`、`docs/PRD_EXECUTION_PLAN.md` §2（`C-09`）、§4.1（`17` 纠偏项）、§6（`CF-3`）

**Test seam(s):** `SettingsScreen` + `DiagnosticsExporter` 对 `SettingsRepository`/`DiagnosticLogStore` Fake + Roborazzi `17`
- **Catches:** `Usage & GitHub Tabs` 开关右侧裁切与文案截断、硬编码字符串、未脱敏的诊断日志导出、切换主题/语言丢状态、SSH Identity 虚构硬件 Ed25519 能力（违背不变量 #9）。
- **Misses:** 各 OEM 厂商系统电池设置页跳转差异。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **修复设计稿缺陷（`17`）**：消除开关右侧裁切与文案截断；将开关拆分为**独立的 `Usage Tab` 与 `GitHub Tab`**（实时更新 `NavigationSuiteScaffold`，`Settings` 永不瞬移，C-09）。
- [ ] **补齐 PRD 必有入口**：`Snippets Catalog`（含 `catalogUnreadable` 非破坏提示）、`Chat & Terminal`（流式 `PRIMITIVE_LOW_TICK` 触觉开关、默认 `AgentInputMode`、字号）、**国产 ROM（OriginOS/HyperOS/ColorOS）电池白名单引导**、`Demo Mode` 切换入口；对 Phase 4 功能行做清晰的阶段门控。
- [ ] **Theme & Colors / Language**：默认 `Hedroid Dark`，可选 Dynamic Color 与 `4–6` 套精选 UI 主题（预留 30 套 JSON 终端配色槽位给 Ticket `35`）；通过 `LocaleManager` 切换 `en` / `zh-Hans`。
- [ ] **SSH Identity（不变量 #9）**：诚实披露 Keystore/StrongBox 保护 Tink Master KEK + 内存 zeroized Ed25519 种子，提供可选硬件不可导出 ECDSA P-256 与 `step-ca` 证书入口，敏感操作经 `biometric-compose:1.4.0` 鉴权。
- [ ] **Storage & Caches / Diagnostics**：展示 Chat（300 MB）/ Files（500 MB）精确用量与清理；Diagnostics 展示 500 条环形缓冲 + **`ApplicationExitInfo`** 替代 `MetricKit` + 一键导出 **24 规则脱敏 JSON**（单测断言无 Token/私钥/IP 泄漏）。
- [ ] 配合协调者完成 **CF-3 接口冻结**（`GitRepositoryClient`/`HostHelperClient`/`ResumeCatalogClient`/`ComposerReferenceBus` 与 `helper.zlib` 74 文件 fixture 编译通过）。
- [ ] DoD gate passes: `./gradlew :feature:settings:testDebugUnitTest` + Roborazzi `17` 全绿（**解锁 Phase 3 六轨并行**）。

## Non-Goals & Guardrails

- Usage Dashboard 归 Ticket `33`；What's New 与 `zh-Hant`/`ja` 归 Ticket `35`。
- 严禁触碰 `:core:data` 或 `:core:ssh`。
