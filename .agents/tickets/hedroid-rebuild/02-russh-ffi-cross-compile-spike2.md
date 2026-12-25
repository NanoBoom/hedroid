# 02: `russh-ffi` 交叉编译与 Gobley vs `cargo-ndk` 选型（Spike #2）

**What to build:** 在 `:native:russh-ffi` 完成 Rust `russh` + Mozilla UniFFI + Gobley `0.3.7` 针对 `arm64-v8a` 与 `x86_64` 的最小交叉编译冒烟（Phase 0 Spike #2），验证后量子 `aws-lc-rs`/`kex-mlkem` 编译与 16 KB ELF 页对齐，并锁定 Gobley 或 `cargo-ndk` + `uniffi-bindgen` 兜底方案。

**PRD Mapping:** `WP-0.2` · `Phase 0` · `Track-Native` · Design: `N/A`

**Owner paths (strict write scope):** `:native:russh-ffi/`（`Cargo.toml`、`Cargo.lock`、`src/`、`build.gradle.kts` 及兜底脚本）

**Frozen inputs / contracts:** `docs/ARCHITECTURE_PLAN.md` 决策 1A、`docs/PRD_EXECUTION_PLAN.md` §9.3 触发器 #1 / #4

**Test seam(s):** UniFFI 生成的 Kotlin 冒烟接口调用双架构 `librussh_ffi.so` + `readelf -l` 门禁
- **Catches:** Gobley `0.3.7` 与 AGP `9.5.3` Built-in Kotlin 冲突、`aws-lc-rs`/`kex-mlkem` NDK CMake 编译失败、`< 0x4000` ELF 页对齐违例、UniFFI 绑定签名错误。
- **Misses:** 真实 OpenSSH 握手、TOFU 校验、ProxyJump 与 SFTP 并发稳定性。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 成功产出 `arm64-v8a` 与 `x86_64` 两个 ABI 的 `librussh_ffi.so`，构建参数强制包含 `-C link-arg=-Wl,-z,max-page-size=16384`。
- [ ] 对两个 ABI 的 `.so` 执行 `readelf -l` 校验，所有 `LOAD` 段满足 `Align >= 0x4000`。
- [ ] 若 Gobley `0.3.7` 与 AGP `9.5.3` 冲突，立即放弃 Gobley，切换为轻量 `cargo-ndk` + `uniffi-bindgen` Gradle `Exec` 任务（`<= 120` 行）并记录决策。
- [ ] 验证 `aws-lc-rs` / `kex-mlkem` 在双 ABI 的交叉编译；若失败则将其置于默认关闭的 Cargo feature `pq-kex` 下，先以 `curve25519-sha256` + `rsa-sha2-512` 跑通（Trigger #4）。
- [ ] 显式锁定 `russh` 压缩配置为双向禁用（`compression = [NONE]`）。
- [ ] 提供最小 UniFFI Kotlin 冒烟单测/模拟器测试，验证 `System.loadLibrary("russh_ffi")` 及基础往返调用通过。
- [ ] DoD gate passes: `cargo check --workspace` 与双 ABI 构建 + `readelf -l` 16 KB 检查 + Kotlin UniFFI 冒烟全绿。

## Non-Goals & Guardrails

- 本票不包含生产级 SSH 认证、ProxyJump、SFTP 或 Tokio `AsyncFd` FD 移交（归 Ticket `06`）。
- 严禁触碰 Kotlin UI、`:engine:*`、`:core:data` 或 `gradle/libs.versions.toml`。
- 严禁静态链入 LGPL-3.0 的 EasyTier。
