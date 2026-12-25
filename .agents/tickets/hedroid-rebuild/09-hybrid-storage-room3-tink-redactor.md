# 09: 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器

**What to build:** 在 `:core:data` 实现规避 Android 2 MB `CursorWindow` 的混合存储架构（Room 3 元数据与 `@Fts5` + App 私有文件缓存 300 MB / 500 MB）、诚实 Tink/Keystore 安全存储、`PendingSendLog`（`Outcome Unknown`）及 500 条环形 `DiagnosticsRingBuffer` + 24 规则 `SSHDiagnosticRedactor`。

**PRD Mapping:** `WP-1.4` · `Phase 1` · `Track-Engine/Data` · Design: `N/A`

**Owner paths (strict write scope):** `:core:data/`（除 `voice/` 归 Ticket `23`/`35`、`push/` 归 Ticket `34`）

**Frozen inputs / contracts:** **CF-1 门禁**、`docs/ARCHITECTURE_PLAN.md` §5.4、`docs/PRD_EXECUTION_PLAN.md` §5.5（24 规则脱敏）、不变量 #2 / #9

**Test seam(s):** `HostRepository`、`TranscriptCacheStore`、`HostFileCacheStore`、`PendingSendLog`、`DiagnosticLogStore` 单测与模拟器 Room 3 FTS5 仪器测试
- **Catches:** Room 行内误存 >2MB 转录引发 `SQLiteBlobTooBigException`、缓存淘汰与 `retainHosts`/`removeHost` 墓碑竞态、打开中文件被误淘汰、Tink 备份泄密、Token/私钥/IP/路径脱敏漏网。
- **Misses:** 个别机型 StrongBox HAL 底层固件缺陷。

**Blocked by:** `05` 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **Room 3（`3.0.3` + `sqlite-bundled:2.7.1`）**：全部 DAO 强制 `suspend` / `Flow`（无阻塞式 DAO）；仅存结构化元数据、`@Fts5` 全文搜索索引、离线快照元数据与 `PendingSendLog`。
- [ ] **Chat 转录私有文件缓存**：上限 `300 MB` / 低水位 `270 MB` / TTL `30 天` / 单文档 `16 MB`；按 `head + tailAnchor + adapterRevision + localization + trustedHostKey` 校验失效，含 `retainHosts`/`removeHost` 竞态墓碑保护。
- [ ] **Host 文件私有缓存**：上限 `500 MB` / 低水位 `450 MB` / TTL `7 天`，按 `size-mtime` 版本化 + `openers` 引用计数保护（打开中禁淘汰）。
- [ ] **诚实安全边界（不变量 #9）**：`DataStore-Tink:1.3.0` + `Tink:1.24.0` 由 Hardware/StrongBox Keystore 保护 Master KEK，运行时将 Ed25519 种子解密至 zeroized 内存（预留可选硬件不可导出 ECDSA P-256）；弃用 `EncryptedSharedPreferences`；`dataExtractionRules` 排除 Tink 与 Overlay 目录。
- [ ] **持久化 `PendingSendLog`**：支撑发送断连标为 `Outcome Unknown` 后经 OS `lmkd` 杀进程仍可恢复警示（不变量 #2）。
- [ ] **`DiagnosticsRingBuffer`（500 条）+ `SSHDiagnosticRedactor` 全 24 条规则**（9 大类：命令预算、PEM/OpenSSH 公钥、URL、SSH 端点/Overlay/Socket、Auth/KV 秘钥、GitHub/Tailscale/OpenAI/Anthropic/JWT Token、`user@host`、IPv4/IPv6、POSIX/Windows 路径），单条截断 `2048` / JSON `16384`；全量脱敏语料测试零漏网。
- [ ] DoD gate passes: `./gradlew :core:data:testDebugUnitTest` + 模拟器 Room 3 FTS5 测试 + `allowBackup="false"` 校验全绿。

## Non-Goals & Guardrails

- 语音 ASR（归 Ticket `23`）与双分发推送信封加解密（归 Ticket `34`）不在本票范围。
- 严禁向 Room 表中直接写入大段转录或文件 BLOB。
