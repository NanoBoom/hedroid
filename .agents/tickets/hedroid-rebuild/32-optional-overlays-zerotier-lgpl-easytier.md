# 32: 可选预编译 Overlay：ZeroTier（`libzt.so`）与 LGPL-3.0 隔离 EasyTier（`libeasytier.so`）

**What to build:** 在 `:core:ssh/overlay/` 接入可选预编译 ZeroTier `libzt.so`（含 `libc++_shared.so`）与严格 **LGPL-3.0 隔离**的 EasyTier `libeasytier.so`（按需动态库，严禁静态合入 `librussh_ffi.so`、严禁挤爆 25 MB 基础包），统一返回非阻塞 POSIX `socketpair` FD 直传 Tokio `AsyncFd`，并在 Hosts UI 与开源许可页补齐徽标与 LGPL §4(e) 声明。

**PRD Mapping:** `WP-4.2` · `Phase 4` · `Track-Protocol/SSH + Track-Native` · Design: `docs/design/08-hosts-tab.png`, `docs/design/09-host-detail-helper.png`

**Owner paths (strict write scope):** `:core:ssh/src/main/kotlin/.../overlay/{zerotier,easytier}/`, `gradle/native-artifacts.lock.json`（可选制品追加）, `:feature:settings/` 开源许可声明条

**Frozen inputs / contracts:** **CF-4 门禁**、Ticket `07` `OverlayDialer` 接口、`docs/ARCHITECTURE_PLAN.md` §3.1 LGPL-3.0 红线

**Test seam(s):** `OverlayDialer` POSIX FD 移交单测 + CI ELF/LGPL/包体门禁脚本
- **Catches:** EasyTier（LGPL-3.0）被误静态链接入 `librussh_ffi.so`、`libc++_shared.so` 版本冲突、可选原生库挤爆 `<= 25 MB` 基础 APK、`< 16 KB` ELF 对齐违例、缺失 LGPL §4(e) 可替换声明。
- **Misses:** 复杂企业对称型 NAT 真实穿透成功率。

**Blocked by:** `07` `:core:ssh` 传输层、TOFU、`RouteRacer`、`Admission`、`step-ca`、mDNS 与 Tailscale FD 拨号, `25` Git Changes、Unified & Side-by-Side Diff 与 Commit History, `26` Host Files SFTP 浏览与 500 MB 引用计数缓存预览, `27` Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）, `28` Background Work、Artifacts 与 Swarm 3 标签浮层, `29` Resume Conversation（含完整历史预览）与 Hand Off, `30` 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] `libzt.so` 与 `libeasytier.so` 均通过 SHA-256 锁定且 `readelf -l Align >= 0x4000`。
- [ ] **LGPL-3.0 隔离红线（不变量 #10）**：CI 自动化校验 `libeasytier.so` 保持独立动态库分发，**严禁与 `librussh_ffi.so` 静态合并**；`About & Licenses` 明确提供 LGPL-3.0 §4(e) 可替换动态库声明与源码获取方式。
- [ ] 两个 Overlay 均统一返回非阻塞 POSIX `AF_UNIX` `socketpair` `Int fd` 直接移交 `russh-ffi` Tokio `AsyncFd`（零 JVM 数据面拷贝）。
- [ ] 按需动态分发隔离，CI `apkanalyzer` 确认 Release `arm64-v8a` **基础包仍 `<= 25 MB`**。
- [ ] 启用 Hosts（`08`/`09`）中的 `ZeroTier` / `EasyTier` 路由芯片与 `Overlay Networks` 设置开关。
- [ ] DoD gate passes: `./gradlew :core:ssh:testDebugUnitTest verify16KbAlignment` + CI LGPL 隔离与 `<= 25 MB` 基础包校验全绿。

## Non-Goals & Guardrails

- 不在主仓库内引入 EasyTier/ZeroTier 编译工具链。
- 不破坏现有 `libtailscale.so` 拨号逻辑。
