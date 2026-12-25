# 07: `:core:ssh` 传输层、TOFU、`RouteRacer`、`Admission`、`step-ca`、mDNS 与 Tailscale FD 拨号

**What to build:** 在 `:core:ssh` 以 Metro `@ContributesBinding` 实现 `:engine:protocol` 定义的 SSH、SFTP、端口转发、TOFU、mDNS、Banner 探测与 Tailscale Overlay 拨号 SPI，完整落地多路由竞速、信道准入预算、`step-ca` 临时 TLS 固定与免 VPN `libtailscale.so` 零拷贝 FD 移交。

**PRD Mapping:** `WP-1.2` · `Phase 1` · `Track-Protocol/SSH` · Design: `N/A`

**Owner paths (strict write scope):** `:core:ssh/`（除 `helper/` 子包，归 Ticket `30`；`overlay/` 中 ZeroTier/EasyTier 归 Ticket `32`）

**Frozen inputs / contracts:** **CF-1 门禁**、Ticket `03` 锁定的 `libtailscale.so`、Ticket `06` `SshNativeSession` UniFFI API

**Test seam(s):** `SshTransport` / `OverlayDialer` / `HostKeyVerifier` / `StepCaClient` 针对 Fake `SshNativeSession` + MockWebServer TLS 的单测与 Turbine 并发测试
- **Catches:** TOFU 指纹变更绕过、400ms LAN 偏置竞态、POSIX(18)/Windows(9) 信道越界、`step-ca` 302 重定向泄 OTT/OIDC Token、`SSH-2.0-Tailscale` 横幅漏检、Attach 256/128 KiB 背压死锁。
- **Misses:** 真实 Tailscale 控制面 OIDC 浏览器跳转与真实弱网漫游。

**Blocked by:** `03` 预编译原生制品锁定（`libghostty-vt` + `libtailscale`）与 Spike #3/#5, `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）, `06` `russh-ffi` 生产级 SSH 核与 Tokio `AsyncFd` 零拷贝 POSIX FD 桥接

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] TOFU（`HostKeyVerifier`）：严格认证前校验，按 Host UUID 共享多路由信任；指纹变更强制阻断返回显式错误，绝不静默覆盖。
- [ ] `RouteRacer`：多路由并发竞速时 LAN 直连享 `400ms` 先发优势，复用 `HostRouteLease`，LAN 恢复后支持自动回迁。
- [ ] `SshChannelAdmission`：严守优先级 `interactive > normal > background` 与配额（POSIX 总上限 `18`：转发 `8` / 事件 `1` / 普通 Exec `4` / Attach `5`；Windows 总上限 `9` / 后台 `8`）；Attach 输出 `64 KiB` 合批 + `256/128 KiB` 水位背压。
- [ ] `step-ca`：临时 OkHttp `X509TrustManager` 支持 `.pinnedRoot(allowSystemTrust = false)` 与 `.bootstrapRootForHashVerification`，并强制 `followRedirects(false)` 防止 Token 泄露。
- [ ] 实现 `SshBannerProber` 识别 `SSH-2.0-Tailscale` 横幅（不变量 #4）及基于 Android `NsdManager` 的 `MdnsDiscoverer`（`_ssh._tcp`）。
- [ ] 集成预编译 `libtailscale.so`（`-buildmode=c-shared`），拨号返回非阻塞 POSIX `socketpair` `Int fd` 直接移交 `russh-ffi`，通过模拟器 FD 移交冒烟。
- [ ] 封装 30s 空闲超时复用 SFTP 客户端与本地回环 `PortForwarder`。
- [ ] DoD gate passes: `./gradlew :core:ssh:testDebugUnitTest` + 模拟器 Tailscale FD 移交冒烟全绿。

## Non-Goals & Guardrails

- ZeroTier `libzt.so` 与 LGPL-3.0 `libeasytier.so` 归 Ticket `32`。
- Host Helper 安装与 9 状态机归 Ticket `30`。
- 不触碰 `:core:ui`、`:core:terminal` 或 `:feature:*`。
