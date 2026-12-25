# 06: `russh-ffi` 生产级 SSH 核与 Tokio `AsyncFd` 零拷贝 POSIX FD 桥接

**What to build:** 将 `:native:russh-ffi` 从冒烟升级为生产级 SSH 传输内核，支持完整现代加密算法（双向禁用压缩 `NONE`）、全套认证方式、ProxyJump 嵌套隧道、Unix Socket 转发、池化 SFTP，以及通过 Tokio `AsyncFd` 零拷贝接管非阻塞 POSIX `AF_UNIX` `socketpair` FD（SSH 数据面零 JVM 拷贝）。

**PRD Mapping:** `WP-1.1` · `Phase 1` · `Track-Native` · Design: `N/A`

**Owner paths (strict write scope):** `:native:russh-ffi/`（Rust `src/`、UniFFI 契约、Cargo 测试与双 ABI 构建配置）

**Frozen inputs / contracts:** **CF-1 门禁**、Ticket `02` 锁定的构建路径（Gobley 或 `cargo-ndk`）、`docs/ARCHITECTURE_PLAN.md` 决策 1A / §5.2

**Test seam(s):** UniFFI `SshNativeSession` 针对本地 Rust / OpenSSH Mock Server 的集成测试
- **Catches:** SHA-1（`ssh-rsa`）降级漏洞、SSH 压缩被意外开启、ProxyJump 释放顺序错误引发死锁/FD 泄漏、`socketpair` 所有权重复关闭、认证前未回调 Host Key 校验。
- **Misses:** 运营商移动网络 NAT 超时丢包、真实 `libtailscale.so` 协调服务端交互。

**Blocked by:** `02` `russh-ffi` 交叉编译与 Gobley vs `cargo-ndk` 选型（Spike #2）, `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 算法协商强制优先 `mlkem768x25519-sha256`（若 `pq-kex` 关闭则 `curve25519-sha256`）与 `ecdh-sha2-nistp*`，强制 `rsa-sha2-512` 并**拒绝 SHA-1 降级**；双向断言 **`compression = [NONE]`**。
- [ ] 支持 Ed25519（zeroized 内存种子签名）、可选硬件不可导出 ECDSA P-256 回调签名、SSH 证书、RSA-SHA512、密码及 `keyboard-interactive` 2FA（含跳板机，115s 超时）。
- [ ] 严格在认证发送前触发 Host Key 校验回调，供 `:core:ssh` 强制执行 TOFU。
- [ ] 实现 ProxyJump `direct-tcpip` 嵌套会话，关闭时严格按 `target → forward → jump` 逆序释放。
- [ ] 实现 `direct-streamlocal@openssh.com`（Unix Socket 转发）、`direct-tcpip` 本地端口转发与 30s 空闲超时复用的 SFTP 会话通道。
- [ ] 实现 Tokio `AsyncFd`（`UnixStream::from_std`）零拷贝接管外部传入的非阻塞 POSIX `AF_UNIX` `socketpair` `Int fd`，证明 SSH 数据面无 JVM 字节数组往返拷贝。
- [ ] `arm64-v8a` / `x86_64` 双架构产物通过 `readelf -l Align >= 0x4000`。
- [ ] DoD gate passes: `cargo test` + 双 ABI UniFFI 集成测试 + `./gradlew verify16KbAlignment` 全绿。

## Non-Goals & Guardrails

- TOFU 持久化存储、`RouteRacer` 多路由竞速、`SshChannelAdmission`、`step-ca` TLS 与 `libtailscale.so` 生命周期归 Ticket `07`。
- 不触碰 Kotlin UI、`:engine:*` 或 `:core:data`。
