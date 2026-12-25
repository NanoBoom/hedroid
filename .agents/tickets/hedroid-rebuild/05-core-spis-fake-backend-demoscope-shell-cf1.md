# 05: 核心 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）

**What to build:** 在纯 Kotlin `:engine:protocol` 冻结全部基础设施 SPI 与领域模型、导入原仓全部 20 份 `plugin/test-vectors/*.json` 并实现 `FakeSessionBackend`；在 `:app` 装配 Metro `AppGraph` + `@DemoScope` `DemoAppGraph`（多绑定 `NavEntryProvider`）与 M3 Expressive `NavigationSuiteScaffold` + `FoldingFeature` 自适应壳层（达成 **CF-1 门禁**，解锁 Phase 1 全轨及前移轨道 `12`/`17`）。

**PRD Mapping:** `WP-0.5` · `Phase 0 (CF-1)` · `Track-Platform + Track-Protocol` · Design: `docs/design/README.md`

**Owner paths (strict write scope):** `:engine:protocol/{model,spi,store,testFixtures}/`、`:engine:protocol/src/test/resources/test-vectors/`、`:app/di/`、`:app/nav/`、`:core:ui/terminal/TerminalThumbnailStore.kt`

**Frozen inputs / contracts:** **CF-0 门禁**、`docs/PRD_EXECUTION_PLAN.md` §2（`C-02`、`C-03`、`C-07`）、§5.1（20 份测试向量）、§6（`CF-1`）

**Test seam(s):** `AppGraph`/`DemoAppGraph` Metro 编译 + `NavigationSuiteScaffold`（`FoldingFeature`）Roborazzi 三形态 + 20 份测试向量加载器单测
- **Catches:** DI 依赖环、跨模块 `NavEntryProvider` 绑定缺失、`Settings` 随视图切换瞬移、`plugin/test-vectors/*.json` 路径或解析错误、纯 JVM 模块误引 Android SDK。
- **Misses:** 真实 SSH I/O、`herdr-core` 二进制帧解析与 `libghostty-vt` 渲染。

**Blocked by:** `01` 工具链、`build-logic` 与 13+2 模块骨架（Spike #1）, `02` `russh-ffi` 交叉编译与 Gobley vs `cargo-ndk` 选型（Spike #2）, `03` 预编译原生制品锁定（`libghostty-vt` + `libtailscale`）与 Spike #3/#5, `04` 流式 Markdown Spike #4、Stitch Token/字体、`HedroidNavKey` 与 i18n 管线（CF-0）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 在 `:engine:protocol` 完整冻结基础设施 SPI：`SessionBackend`、`SshTransport`、`SftpClient`、`PortForwarder`、`OverlayDialer`、`OverlayController`、`HostKeyVerifier`、`MdnsDiscoverer`、`SshBannerProber`、`HostHelperInstaller`、`TerminalGridSnapshotSource`、`HostRepository`、`SettingsRepository`、`TranscriptCacheStore`、`HostFileCacheStore`、`SnippetStore`、`VoiceAsrEngine`、`DiagnosticLogStore`、`PendingSendLog`。
- [ ] 在 `:engine:protocol` 冻结核心值类型与模型：`HostId(uuid)`、`PaneId`、`SessionId`、`ServerKind`、`HostCapabilities`、`HeelerPluginFeature`、`PaneSummary`、`AgentStatus`；在 `:core:ui` 冻结轻量 `TerminalThumbnailStore`。
- [ ] 从 `heeler-android` 导入全部 **20 份 `plugin/test-vectors/*.json`**（含 `plugin-version-v1.json`=`0.14.0` 与 `host-helper-version-v1.json`=`0.5.25`）并编写全量加载校验单测。
- [ ] 提供完整内存态 `FakeSessionBackend` 与确定性 Fixture，支撑 Hosts/Console/Chat/Terminal 脱离真机并行开发。
- [ ] `:app` 采用 Metro `@ContributesBinding` / `@ContributesIntoSet`（`NavEntryProvider` 多绑定集合）构建 `AppGraph` 与 `@DemoScope` `DemoAppGraph`，确保后续新增业务页零改动 `AppGraph.kt`。
- [ ] `NavigationSuiteScaffold` + `FoldingFeature` + `ListDetailSceneStrategy` 固定 `Settings` 位置，并通过 Roborazzi Compact / Expanded / Tabletop 三形态黄金基准。
- [ ] DoD gate passes: `./gradlew :app:assembleDemoDebug :engine:protocol:test :app:testDebugUnitTest`（**CF-1 门禁全绿**）

## Non-Goals & Guardrails

- 用户可见的 `"Try Demo"` 按钮与完整演示剧本归 Ticket `16`；本票仅建立 `@DemoScope` 基础设施。
- `:engine:protocol` 严禁依赖任何 `:core:*` 或 Android SDK。
- 不实现真实 `HerdrCoreBackend` 线协议（归 Ticket `08`）。
