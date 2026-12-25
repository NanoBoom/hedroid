# 30: 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**What to build:** 在 `:core:ssh/helper/` 与 `:feature:hosts/helper/` 落地随包 `HostHelper`（`0.5.25`，Node `>= 20`，**74 文件 `helper.zlib` + SHA-256 `manifest.json`**）、完整的 **9 枚举态 `HostHelperStatus` 健康机**（C-14）、Linux `systemd` / macOS `launchd` 探测与自愈、**3 组折叠目录树“将写入的文件”安装前预览**以及 `HeelerPluginFeature`（9 功能 `0.4.0–0.14.0`）版本矩阵（达成 **CF-4 门禁**）。

**PRD Mapping:** `WP-3.6` · `Phase 3 (CF-4)` · `Track-UI/Hosts + Track-Protocol/SSH` · Design: `docs/design/09-host-detail-helper.png`

**Owner paths (strict write scope):** `:core:ssh/src/main/kotlin/.../helper/`, `:feature:hosts/src/main/kotlin/.../helper/`, 随包 `helper.zlib` 与 `manifest.json` 资产

**Frozen inputs / contracts:** **CF-3 门禁**、`docs/PRD_EXECUTION_PLAN.md` §2（`C-14`）、§5.4、§6（`CF-4`）

**Test seam(s):** `HostHelperInstaller` 9 状态机单测 + SHA-256 篡改拒装测试 + 3 目录树预览 UI 测试 + 真实主机安装/修复 E2E
- **Catches:** `helper.zlib` 哈希篡改仍被安装、高版本 `newer` Helper 被低版本 App 降级覆盖、未展示“将写入的文件”即覆写远端、`launchd` 缺少 `>10s` 双次同 PID 验证或漏 `113` 自愈 bootstrap、`systemd linger` 离线误判、Windows 主机误露安装按钮。
- **Misses:** 非标准/冷门 Linux init 发行版。

**Blocked by:** `07` `:core:ssh` 传输层、TOFU、`RouteRacer`、`Admission`、`step-ca`、mDNS 与 Tailscale FD 拨号, `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 随包集成 `helper.zlib`（`0.5.25`）与 **74 文件 SHA-256 `manifest.json`**；任何文件哈希不匹配立即拒装并报告 `damaged`。
- [ ] **9 状态 `HostHelperStatus` 健康机（C-14）**：完整覆盖 `notInstalled`、`installed(version, updateAvailable)`、`newer`（**禁止降级覆盖**）、`damaged`、`nodeMissing(tooOld?)`、`lingerOff`、`serviceNodeGone`、`serviceFailed(health?)`、`unsupportedPlatform(nativeWindows | other | noSystemd)`。
- [ ] **双平台健康探测**：Linux `systemd` 检查 `activeState ∈ {"active","activating","reloading"}`；macOS `launchd` 强制间隔 **`>10s` 双次 `launchctl print` 同 `pid` 且 `running`**，exit `113` 触发静默 `launchctl bootstrap`。
- [ ] **安装前 3 目录树预览（`Files This Writes`）**：按 `Helper`、`systemd Unit / LaunchAgent`、`Pi & Oh My Pi` 3 组可折叠目录树（路径 `~` 缩写）展示将写入的全部文件与安全路径守卫（禁 `..`）。
- [ ] 实现 **`HeelerPluginFeature` 9 功能（`0.4.0`–`0.14.0`）** 兼容提示矩阵，并在原生 Windows 主机完全收敛隐藏（不变量 #7）。
- [ ] 完成 **CF-4 联合冻结检查**（`GitHubCliClient`/`UsageCollector`/`PushRelayClient`/`LiveUpdatePayload` + 3 后端回放 Fixture + `TerminalPaletteSchema`）。
- [ ] DoD gate passes: `./gradlew :core:ssh:testDebugUnitTest :feature:hosts:testDebugUnitTest` + 真实主机安装/修复 E2E 全绿（**CF-4 门禁解锁 Phase 4**）。

## Non-Goals & Guardrails

- 严禁修改 `:feature:hosts/{list,pairing,wizard,detail}/`（仅挂接 Helper 状态卡片/预览路由）。
- 不修改远端 `heeler-android/plugin/helper` 源码。
