# 31: 剩余 3 后端（`HerdrTui` NDJSON v17–22、`Tmux -C`、`Rex` WS）

**What to build:** 在 `:engine:protocol/backends/` 实现剩余 3 大远程后端协议适配器（`HerdrTuiBackend`、`TmuxBackend`、`RexBackend`），与 `HerdrCoreBackend` 共用同一套 `SessionBackendContractTest` 契约矩阵且**业务 UI 层零修改**，同时解锁 Host Detail（`09`）中的全部 4 个后端开关。

**PRD Mapping:** `WP-4.1` · `Phase 4` · `Track-Protocol` · Design: `docs/design/09-host-detail-helper.png`

**Owner paths (strict write scope):** `:engine:protocol/src/main/kotlin/.../backends/{herdr_tui,tmux,rex}/` 与对应回放 Fixture/契约测试

**Frozen inputs / contracts:** **CF-4 门禁**、`docs/PRD_EXECUTION_PLAN.md` §5.1（`tmux-input-v1.json`、`tmux-heeler-status-v1.json`）、§5.2 四大后端边界表

**Test seam(s):** 四后端共享 `SessionBackendContractTest` + 协议回放 Fixture + `tmux-*.json` 全量向量
- **Catches:** `HerdrTui` v17 兼容降级报错、隐藏未 detach（`takeOver=true`）、`tmux -C` `%output` 反转义或 `.observe` 忘发 `ignore-size` 改坏共享窗口、`Rex` `reconnect_token` 死循环或 rev `20`/`22` 能力门控漏判。
- **Misses:** 远端不同 Linux 发行版上老旧 `tmux` 版本的边缘行为。

**Blocked by:** `25` Git Changes、Unified & Side-by-Side Diff 与 Commit History, `26` Host Files SFTP 浏览与 500 MB 引用计数缓存预览, `27` Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）, `28` Background Work、Artifacts 与 Swarm 3 标签浮层, `29` Resume Conversation（含完整历史预览）与 Hand Off, `30` 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **`HerdrTuiBackend`**：NDJSON v22（向下兼容 v17），~65 个 RPC、22 全局 + 2 Pane + `pane.output_matched` 事件、`session.snapshot`，严格遵循 `takeOver = true`（隐藏即 detach）。
- [ ] **`TmuxBackend`**：`tmux -CC` 控制模式 + `@heeler-status` 钩子 + `.observe` 立即发 `refresh-client -f ignore-size`；**100% 通过 `tmux-input-v1.json` 与 `tmux-heeler-status-v1.json`**。
- [ ] **`RexBackend`**：WebSocket `/api/control`（`rex.control.v1` rev `12..24`，hello `<= 511B`、`reconnect_token` 协商）+ 独立数据 WS + 显式 `own_block`/`disown_block`；按 rev `>= 20`（`closeTab`）/ `>= 22`（`movesPanes`）门控能力。
- [ ] 全部 4 个后端通过统一的 `SessionBackendContractTest` 契约矩阵测试，`:feature:*` 业务 UI 零修改即可运行。
- [ ] 解锁 Host Detail（`09`）中的 `Herdr TUI` / `Tmux` / `Rex` 开关。
- [ ] DoD gate passes: `./gradlew :engine:protocol:test`（4 后端契约矩阵 + `tmux-*.json`）100% 绿。

## Non-Goals & Guardrails

- `:engine:protocol` 保持纯 Kotlin JVM，零 Android SDK 依赖。
- 不修改现有 `HerdrCoreBackend` 线协议行为。
