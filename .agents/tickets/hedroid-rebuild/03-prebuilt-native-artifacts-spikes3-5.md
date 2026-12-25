# 03: 预编译原生制品锁定（`libghostty-vt` + `libtailscale`）与 Spike #3/#5

**What to build:** 建立预编译原生制品 SHA-256 锁定与验签管线（`gradle/native-artifacts.lock.json`）及 `build-logic` 的 `verify16KbAlignment` 自动门禁，完成预编译 `libghostty-vt` v1.1（MIT）与 `libtailscale.so`（`-buildmode=c-shared`）的 API 29 `dlopen` 实测（Spike #3）和并发内存/包体基线探针（Spike #5）。

**PRD Mapping:** `WP-0.3` · `Phase 0` · `Track-Native` · Design: `N/A`

**Owner paths (strict write scope):** `gradle/native-artifacts.lock.json`, `native-artifacts/` 拉取与校验脚本, `build-logic/` 中 `verify16KbAlignment` 任务

**Frozen inputs / contracts:** `docs/ARCHITECTURE_PLAN.md` 决策 2A/5、`docs/PRD_EXECUTION_PLAN.md` §2（`C-05`、`C-06`）、§9.1 `<= 25 MB` 预算表

**Test seam(s):** API 29 模拟器 `System.loadLibrary` + `readelf -l` 16 KB 门禁 + 并发 PSS/RSS 与 `apkanalyzer` 探测
- **Catches:** Bionic API 29 `__tls_get_addr` 未解析符号崩溃、`< 16 KB` ELF 对齐、SHA-256 制品篡改、基础包超 `25 MB` 或空闲 RSS 接近 `250 MB`。
- **Misses:** 持续 120Hz 渲染帧耗时、真实 Tailscale OIDC 登录与 CJK 复杂排版细节。

**Blocked by:** `01` 工具链、`build-logic` 与 13+2 模块骨架（Spike #1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] `gradle/native-artifacts.lock.json` 记录 `libghostty-vt` v1.1（MIT，独立 Zig+NDK 构建）与 `libtailscale.so`（**保留原项目 `-buildmode=c-shared` Android `getifaddrs` 补丁与 `heeler_tailscale_disable_log_upload`，禁用 `gomobile`**）的版本与双 ABI SHA-256。
- [ ] `build-logic` 注册 `verify16KbAlignment` 任务，自动对所有预编译 `.so` 校验 `readelf -l Align >= 0x4000`。
- [ ] Spike #3：API 29（Android 10）模拟器/真机上 `dlopen("libghostty_vt.so")` 与 `libtailscale.so` 零未解析 `__tls_get_addr` 报错，并完成基础 CJK 宽字符渲染冒烟。
- [ ] Spike #5：记录 `ART + librussh_ffi.so + libghostty_vt.so + libtailscale.so` 同进程并发驻留的空闲 PSS/RSS 基线（目标远低于 `250 MB`）。
- [ ] 接入 CI/本地 `apkanalyzer` 基础包体探测报告，对比 §9.1 分解预算（`libtailscale <= 12 MB`、`librussh_ffi <= 4 MB`、`libghostty_vt <= 2.5 MB`、总包 `<= 25 MB`）。
- [ ] DoD gate passes: `./gradlew verify16KbAlignment` + API 29 `dlopen` 冒烟 + Spike #3/#5 基线报告归档。

## Non-Goals & Guardrails

- 不在主仓库内引入 Zig 或 Go 编译工具链（仅消费预编译 SHA-256 锁定制品）。
- 不在本票实现完整终端 Canvas（归 Ticket `17`）或 Tailscale 拨号器（归 Ticket `07`）。
- 不触碰业务模块源码。
