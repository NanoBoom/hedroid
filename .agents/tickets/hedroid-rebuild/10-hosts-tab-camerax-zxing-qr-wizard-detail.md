# 10: Hosts 列表、CameraX+ZXing 配对（v1/v2/v3）、3 步向导与 Host Detail

**What to build:** 在 `:feature:hosts/{list,pairing,wizard,detail}/` 实现主机管理全流程（Screens `08`/`09`/`10`），**统一采用 CameraX `1.7.0` + 纯 Kotlin/Java ZXing `core`（~550 KB）** 实现内嵌扫码取景与底部 mDNS/粘贴/手动玻璃卡片（C-06 终裁，兼容无 GMS 且压控 25 MB），并覆盖 3 步手动添加向导与 Host Detail。

**PRD Mapping:** `WP-1.5` · `Phase 1` · `Track-UI/Hosts` · Design: `docs/design/08-hosts-tab.png`, `docs/design/09-host-detail-helper.png`, `docs/design/10-qr-pairing.png`

**Owner paths (strict write scope):** `:feature:hosts/src/main/kotlin/.../{list,pairing,wizard,detail}/` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-1 门禁**、`FakeSessionBackend`、`pairing-code-v{1,2,3}.json`、`docs/PRD_EXECUTION_PLAN.md` §2（`C-06`）、§4.1（`08`/`09`/`10` 纠偏项）

**Test seam(s):** Compose UI + ViewModel 对 `FakeSessionBackend` + `MdnsDiscoverer`/`SshBannerProber` Fake + `pairing-code-v{1,2,3}.json` + Roborazzi `08`/`09`/`10`
- **Catches:** QR v2 `sock > 96B` 越界、exit `126`/`127` 恢复缺失、运行 launcher 前漏掉强制确认、`SSH-2.0-Tailscale` 横幅漏告警、无相机权限时底部入口失效、Windows 主机误显示 Helper/QR 引导、非破坏性 `catalogUnreadable` 误覆写。
- **Misses:** 实体相机弱光对焦体验与真实局域网 mDNS 广播延迟。

**Blocked by:** `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Hosts 列表（`08`）**：健康分组（CONNECTED / OFFLINE / 错误）、拖拽排序（`⇅`）、活跃/备用路由延迟芯片、CPU/RAM 进度条、批量 Helper 更新横幅、**底部导航 `Hosts` 图标更新角标**、空态、TOFU 变更强阻断、**非破坏性 `catalogUnreadable` 恢复卡（不变量 #5）**。
- [ ] **QR 配对（`10`，C-06 终裁）**：统一使用 **CameraX `1.7.0` + ZXing `core`** 内嵌取景框（移除 `play-services-code-scanner` 与内置 ML Kit），底部 Haze 卡片含 mDNS 发现（**修复 `Tap...` 截断**）、`Paste Pairing Code`、`Add Host Manually`、`Setup Guide`；拒绝相机权限后后 3 项仍完全可用。
- [ ] **配对协议 100% 向量达标**：通过 `pairing-code-v1.json`、`pairing-code-v2.json`（含 `sock <= 96B`、**运行 launcher 前强制确认弹窗**、exit `126`/`127` 恢复引导）、`pairing-code-v3.json`；配对阶段检测 `SSH-2.0-Tailscale` 横幅弹窗告警（不变量 #4）；Setup Guide 明确注明 Windows 不支持 QR 配对。
- [ ] **3 步手动添加向导 + Setup Guide**：支持 mDNS 发现、多路由 / ProxyJump、认证与预检及类型化失败恢复。
- [ ] **Host Detail（`09`）**：Multi-Route / Saved Machines / ProxyJump 编辑、Server 开关（**Phase 1–3 仅开放 `herdr-core`，其余 3 项门控禁用提示 Phase 4**）、TOFU 指纹与**显式 Host Key 更换入口**、SSH 认证/`step-ca`/ECDSA P-256 状态、Windows 主机自动隐藏 `HOST HELPER` 卡片。
- [ ] 通过 Roborazzi `08`/`09`/`10` 黄金基准（含空态与无相机权限态）。
- [ ] DoD gate passes: `./gradlew :feature:hosts:testDebugUnitTest`（配对向量 100% 绿）+ Roborazzi 全绿。

## Non-Goals & Guardrails

- `HostHelper` 9 状态机安装与 74 文件 3 目录树预览归 Ticket `30`。
- ZeroTier / EasyTier 路由芯片归 Ticket `32`（预留样式枚举即可）。
- 严禁触碰 `:core:ssh` 或 `AppGraph.kt`。
