# 08: `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`

**What to build:** 在纯 Kotlin `:engine:protocol` 实现完整 `HerdrCoreBackend`（Generation-1 JSON-RPC 2.0 + 9 字节二进制帧 + 256 KiB 信用流控 + 13 事件 + OSC 7501 状态机 + `.observe` 只读语义）及精确的 POSIX / 原生 Windows `HostCapabilities` 与 `HeelerPluginFeature`（9 功能）能力门控模型。

**PRD Mapping:** `WP-1.3` · `Phase 1` · `Track-Protocol` · Design: `N/A`

**Owner paths (strict write scope):** `:engine:protocol/src/main/kotlin/.../backends/herdr_core/`, `:engine:protocol/src/main/kotlin/.../capabilities/`, 对应单元测试

**Frozen inputs / contracts:** **CF-1 门禁**、`docs/PRD_EXECUTION_PLAN.md` §5.1（6 份 `herdr-core-*-v1.json`）、§5.2、§5.4

**Test seam(s):** `SessionBackend` 挂内存字节管道 `SshTransport` Fake + 6 份 `herdr-core-*-v1.json` 向量与分片模糊/属性测试
- **Catches:** Pre-frame `hello` 误带 `"core"` 字段、9B 小端帧解析或 `>16 MiB` 未毒化解码器、256 KiB 信用泄漏/死锁、写操作超时误重试、OSC 7501 `Approve plan` 未归一化、Windows 能力位泄漏。
- **Misses:** 真实远端 `herdr-core` 守护进程的异常退出与 OS 调度抖动。

**Blocked by:** `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] Pre-frame 握手严格发送 `{"jsonrpc":"2.0","id":"hello","method":"hello","params":{"generation":1,"framed":true}}\n`（**禁止含 `"core"` 字段**，单行上限 `1 MiB`），校验 `features` 必含 `{"framed","attach","events","status"}`，否则抛 `HerdrCoreUpdateRequired`。
- [ ] 9 字节小端帧头 `[channel:u32][kind:u8][len:u32]` 支持 `kind` `0..5`（`data`/`credit`/`close`/`resize`/`focus`/`facts`），上限 `64` 未认领通道与 `16 MiB` 载荷（超限永久毒化解码器）。
- [ ] 信用流控初始 `256 KiB`，读 `DATA` 减扣 `<0` 断链；`events.subscribe` 读后即还，`terminal.attach` 仅在 UI 消费后还（`50ms` 批量或 `<128 KiB` 立即刷出）。
- [ ] Channel 0 实现 `server.status`、`events.subscribe`、`terminal.{attach,run,get,read,label,interrupt,kill,put}`、`templates.list`、`doc.get`、`file.write`；写操作帧一旦交予发送端，超时/断链抛出 `coreMutationOutcomeUnknown` **绝不重试**（不变量 #2）；本地拒绝空或含 `"/"` 的联邦地址。
- [ ] `events.subscribe` 支持单调 `seq` 去重、`heartbeat`/`missed`（全量重置）及全部 **13 类事件**（256 缓冲溢出转 `.dropped`）。
- [ ] 实现 OSC 7501（8 `reportedApps`、7 `doneReporters`、Antigravity `blocked`+`"Approve plan"` 归一化为 `"done"`）、`.observe`（`history: 10000` 仅当 `!surfaceHasHistory`）及 `HostCapabilities` POSIX vs Windows 门控（不变量 #7）。
- [ ] 100% 通过 `herdr-core-frames-v1.json`、`herdr-core-frames-windows-v1.json`、`herdr-core-agent-rule-v1.json`（172 例）、`herdr-core-session-names-v1.json`、`herdr-core-turn-end-v1.json`、`herdr-core-seen-mark-v1.json`。
- [ ] DoD gate passes: `./gradlew :engine:protocol:test` 全绿（含分片帧模糊/属性测试）。

## Non-Goals & Guardrails

- `herdr-tui` / `tmux` / `Rex` 三大后端归 Ticket `31`（决策 3A）。
- `:engine:protocol` 保持纯 Kotlin JVM，零 Android SDK 依赖。
