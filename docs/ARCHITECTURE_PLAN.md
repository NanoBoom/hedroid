# Hedroid — 2026 原生 Android 架构重构与全功能复刻方案（v2 定稿版）

> **文档状态**：**v2 定稿版**（已通过第一性原理 + 需求对齐 + 技术实证三方审查修订，待指令启动 Phase 0）
> **更新日期**：2026-12-25
> **目标仓库**：`NanoBoom/hedroid`
> **参考原项目**：`NanoBoom/heeler-android`（分析基线 commit：`109d714c5`）
> **版本核验基线**：2026 年 12 月最新稳定版工具链与生态组件

---

## 一、已拍板的核心架构决策（v2 全量锁定）

| 编号 | 决策项 | 选定方案 | 核心收益与工程约束 |
| :--- | :--- | :--- | :--- |
| **1A** | **SSH 底层实现路线** | **Rust `russh` + Mozilla UniFFI + Gobley**（隔离于 `:native:russh-ffi` 与 `:core:ssh`） | 原生支持 `direct-streamlocal@openssh.com`（Unix Socket 转发）、后量子混合 KEX（`mlkem768x25519-sha256`）、`rsa-sha2-512` 防降级、零 JCA/BouncyCastle/Conscrypt 冲突；**v1 双向禁用 SSH 压缩（`compression = [NONE]`）**（上游 `russh` 无非对称 `COMP_SC`/`COMP_CS` 字段且存在历史解压 DoS / rekey 缺陷）；若 Gobley `0.3.7` 不兼容 AGP `9.5.3`，自动降级为 `cargo-ndk` + `uniffi-bindgen` 轻量 Gradle `Exec` 任务。 |
| **2A** | **终端引擎首发路线** | **`libghostty-vt` v1.1（MIT）** 预编译版本化制品 + 极薄 JNI + 自定义 Compose `Canvas` | 彻底消除 Termux GPLv3 协议传染；完整支持 Kitty Keyboard Protocol 与现代 TUI；120Hz `Choreographer` 合批与 CJK 1:1 自然宽高比居中；杜绝 `SurfaceView` 与 IME/Haze Z-order 冲突；同时作为 Tier-2 块刷 CLI 的无头网格快照源，**不再手写第二套 VT 解析器**。 |
| **3A** | **远程后端交付顺序** | Day 1 在纯 Kotlin `:engine:protocol` `SessionBackend` SPI 下隔离全部 4 个后端；**Phase 1–3 完成 `herdr-core` 端到端闭环**，**Phase 4 补齐 `herdr-tui` / `tmux` / `Rex`** | 聚焦主路径打磨至 ChatGPT/Claude/Gemini 级流畅度，避免多后端并行拖慢关键体验闭环，同时保持零返工扩展性。 |
| **4** | **实施节奏** | **本阶段仅修订落盘 v2 方案文档**，不生成任何 Gradle / Kotlin / Rust / 原生脚手架代码 | 待审阅确认并明确指令后再启动 Phase 0（含 Day-1 5 项实测 Spike）。 |
| **5** | **`minSdk` 基线** | **`minSdk = 29`（Android 10+）** | 彻底满足 Android Bionic 原生动态库 ELF TLS（`__tls_get_addr`）要求，根除 `libghostty-vt` v1.1 在 API 26–28 的 `dlopen` 崩溃风险。 |
| **6** | **FCM 推送与远端兼容** | **双分发 APNs + FCM Relay**（配合 hex 编码不透明路由 Token） | 100% 通过原项目未修改 Host Plugin / Host Helper 的 `^[0-9a-f]{16,1024}$` Token 正则与 `env ∈ {"production","sandbox"}` 校验，**零改动兼容存量主机且不破坏同主机并存的 iOS 设备**。 |

---

## 二、原项目深度诊断与重构动机（含 v1 审查纠偏）

对原仓库 `heeler-android`（HEAD `109d714c5`）的源码分析表明，它本质上是 **iOS Swift 6.2 应用（`HeelerKit`）通过 JNI 桥接到 Android** 的混合架构（`JNIBridge.swift` / `HeelerBridge.swift` / `SnapshotFeed.swift` / `AppState.kt`）。直接沿用面临 6 个结构性瓶颈：

| 维度 | 原 `heeler-android` 现状痛点 | Hedroid v2 纯 Kotlin + 极薄原生核收益 |
| :--- | :--- | :--- |
| **包体积与编译效率** | Debug APK 高达 **~149 MB**（仅静态链接 Swift stdlib + ICU 的 `libheelerandroid.so` 即占 **95 MB**，`libtailscale.so` 16.8 MB，`libc++_shared.so` 9 MB）；修改 `HeelerPlatformCompat` 触发 6-target Swift 交叉编译。 | 主仓库**仅保留 Kotlin + Rust**，其余原生库以 SHA-256 锁定预编译制品引入；Release `arm64-v8a` 分包基础预算 `<= 25 MB`；增量编译秒级响应。 |
| **架构耦合与主线程阻塞** | 无 DI、无 `ViewModel`，全局单例 `object AppState` + 巨型文件（`ChatTimeline.kt` 1,099 行、`Model.kt` 877+ 行、`UsageScreen.kt` 631 行、`BridgeUsage.swift` 1,508 行）；非 `chat` 类大快照在主线程同步 `JSONObject` 解析；高频终端输出缺帧合批。 | **13 个高内聚深度模块** + 纯 Kotlin 引擎层反向定义 SPI + **Metro 编译期 DI** + **Nav3 `ViewModel` 作用域**；全部 JSON/Markdown/Diff/归约运算均卸载至后台调度器。 |
| **终端开源协议风险** | vendored Termux `:terminal-emulator` / `:terminal-view`（**GPLv3 强传染协议**），缺少 Kitty Keyboard 等现代 TUI 协议支持。 | 切换至 **`libghostty-vt` v1.1（MIT）** 预编译制品 + 自定义 `Canvas`，零 GPL 风险并与 iOS Ghostty 对齐。 |
| **Android 端功能缺口** | 桥接层硬拦截 `herdr-tui`/`tmux`/`Rex`（仅支持 `herdr-core`）；缺失 **Git Changes/Diff、Host Files、Port Preview、GitHub、Resume、Hand Off、Artifacts、Background Work/Swarm、多媒体 Composer、语音输入、QR 配对、SSH 证书、ZeroTier/EasyTier/tailcat、后台保活/Live Updates/Widgets/FCM 推送、What's New**。 | 基于三大可扩展 SPI（`SessionBackend`、`ChatAgentAdapter`、`OverlayDialer`）**100% 复刻原 iOS 全量 12+ 功能域**。 |
| **后台断连与平台暗坑** | `GraceGranter` 切后台 15s 即断连（无 `ForegroundService`）；`corelibs-foundation` 存在 3 处英语兜底、`step-ca` 证书固定受阻；本地 Relay 监听依赖 Apple `NWListener`。 | 原生 `specialUse` 前台服务 + **Android 16/17 Live Updates** + **双分发 APNs+FCM 加密推送** + 原生 `LocaleManager` / Tink / OkHttp 临时 `X509TrustManager` / POSIX Socket 隧道。 |
| **流式 Chat 体验上限** | 自研轻量解析 + 缺少对齐顶级 AI 移动应用的完整交互体系。 | 引入 **`mikepenz/multiplatform-markdown-renderer:0.46.0`**（原生 `StreamingMarkdownState` + 单调桥接层），全面对齐 ChatGPT / Claude / Gemini 移动端。 |

> **v1 审查关键纠偏**：避免“第二系统综合征”。v2 将原 42+ 模块官僚拆分收敛为 **13 个深度模块**、修正了 `:domain → :core` 编译期依赖倒置、将非 Rust 原生工具链移出主仓库（5 → 2）、并彻底修正了 `StreamingMarkdownState` 与 `MarkdownTailRemender` / `replace` 的语义冲突及 `libghostty-vt` 的 `minSdk 29` 约束。

---

## 三、2026 最新 Android 技术栈、原生制品策略与版本基线

> 以下版本均按 **2026 年 12 月** 实际发布状态核验，可直接作为 `gradle/libs.versions.toml` 基准。

### 3.1 工具链、SDK 与原生制品出仓策略

| 组件 | 锁定版本 / 策略 | 说明与注意事项 |
| :--- | :--- | :--- |
| **Kotlin** | **`2.5.0`** | 稳定支持 Name-Based Destructuring、Kotlin/Wasm 等；若使用 Context Parameters 需在 Phase 0 核验编译器 opt-in 标志。 |
| **Compose Compiler Plugin** | **`2.5.0`** | `org.jetbrains.kotlin.plugin.compose`，与 Kotlin 严格同版本。 |
| **Android Gradle Plugin (AGP)** | **`9.5.3`** | Built-in Kotlin 默认开启：**标准 Android 模块不再应用 `org.jetbrains.kotlin.android`**；`build-logic` 使用裸 `CommonExtension`；R8 Full Mode 与优化资源压缩默认开启（动态 `getIdentifier` 资源需 `keep.xml`）。**注意**：AGP 9.5 默认 Built-in KGP 为 `2.2.10`，覆盖至 Kotlin `2.5.0` + KSP `2.3.15` 须在 **Phase 0 Spike #1** 实测确认。 |
| **Gradle** | **`9.6.0`** | 与 AGP 9.5.x 配套最低版本。 |
| **Android Studio** | **Rabbit 3 (`2026.2.3`)** | 当前稳定 IDE。 |
| **KSP** | **`2.3.15`** | 解耦版本线，仅服务于 Room 3 等处理器（DI 采用 Metro 无 KSP 耗时）。 |
| **SDK 级别** | `compileSdk = 37` (`minorApiLevel = 1`), `targetSdk = 36`（或 `37`）, **`minSdk = 29`** | 满足 Compose BOM `2026.12.00`、`multiplatform-markdown-renderer:0.46.0`、Google Play API 36 要求及 `libghostty-vt` v1.1 的 Bionic ELF TLS（`__tls_get_addr`）API 29 底线。 |
| **仓内唯一原生编译** | **Rust stable + `cargo-ndk` + Gobley `0.3.7` + Mozilla UniFFI** | 仅用于 `:native:russh-ffi`（`arm64-v8a` / `x86_64`），强制 `-C link-arg=-Wl,-z,max-page-size=16384`。**备选方案**：若 Gobley `0.3.7` 与 AGP `9.5.3` Built-in Kotlin 冲突，立即切换为 `:build-logic` 轻量 `cargo-ndk` + `uniffi-bindgen` Gradle `Exec` 任务。 |
| **预编译原生制品（出仓管理）** | SHA-256 锁定独立版本化 AAR/Tarball（参考 iOS `heeler-overlay-natives` 模式） | 1. **`libghostty-vt` v1.1（MIT）**：独立 Zig + NDK sysroot CI 构建（`lib.link_z_max_page_size = 16384`）；<br>2. **`libtailscale.so`（含 tailcat）**：**沿用原项目 `-buildmode=c-shared`（弃用 `gomobile`！）**，保留关键 Android 沙箱 `getifaddrs` 补丁与 `heeler_tailscale_disable_log_upload`；<br>3. **Phase 4 可选动态制品**：ZeroTier `libzt.so`（含 `libc++_shared.so`）与 **EasyTier `libeasytier.so`（LGPL-3.0 协议！）**。<br>**主仓库日常开发仅需 JDK + Android SDK + Rust。** |
| **LGPL-3.0 隔离红线** | `libeasytier.so` 严格独立动态库分发 | 严禁与 `librussh_ffi.so` 静态合并；按 LGPL-3.0 §4(e) 提供可替换动态库声明与对应源码获取说明；按需作为可选动态模块引入，避免拉高基础包体积与内存 RSS。 |

### 3.2 UI、导航、状态管理与依赖注入

| 领域 | 选型与坐标 | 说明 |
| :--- | :--- | :--- |
| **Compose BOM** | `androidx.compose:compose-bom:2026.12.00` | 包含 Compose UI / Runtime / Foundation **`1.13.1`**、**Material 3 `1.5.0`（Expressive 稳定）**、Material 3 Adaptive **`1.3.0`**。内置 Strong Skipping、Pausable Composition、`LazyLayoutCacheWindow`、`BasicTextField(TextFieldState)`、`WavyProgressIndicators`。 |
| **Navigation 3** | `androidx.navigation3:navigation3-{runtime,ui}:1.2.2` | 搭配 `androidx.lifecycle:lifecycle-viewmodel-navigation3:2.11.1`、`androidx.compose.material3.adaptive:adaptive-navigation3:1.3.0`；配合 `androidx.window` **`FoldingFeature`** 支持折叠屏铰链与悬停姿态。 |
| **Liquid Glass** | `dev.chrisbanes.haze:haze:2.3.0`、`haze-blur:2.3.0`、`haze-blur-material3:2.3.0`、`haze-glass:2.3.0`、`haze-glass-material3:2.3.0` | API 33+ 基于 AGSL `RuntimeShader` 折射玻璃，低版本平滑降级；**克制用于悬浮 Composer / 胶囊 / Sheet，不照搬 iOS `LargeTitle`/`FloatingTabBar`**。 |
| **依赖注入** | **Metro `1.6.1`**（`dev.zacsweers.metro:1.6.1`、`runtime:1.6.1`） | 官方支持 Kotlin `2.5.0`；FIR/IR 编译器插件零 KSP 耗时；支持 `@ContributesBinding` 与 `@DemoScope` 一键切换演示图。 |
| **状态与集合** | `androidx.lifecycle:lifecycle-viewmodel-compose:2.11.1` + `org.jetbrains.kotlinx:kotlinx-collections-immutable:0.5.2` | 纯 UDF + `ViewModel` + `StateFlow`（不强上 `molecule-runtime`，仅按实际复杂度评估）。 |

### 3.3 Markdown、网络、存储、安全、平台组件与测试

| 领域 | 选型与坐标 | 说明 |
| :--- | :--- | :--- |
| **流式 Markdown** | `com.mikepenz:multiplatform-markdown-renderer:{core,m3,coil3,code}:0.46.0` | 原生 `StreamingMarkdownState`（**严格只追加 `append`/`reset`/`finish`**）；`-code` 集成 **`dev.snipme:highlights:1.2.0`** 纯 Kotlin 语法高亮。 |
| **HTTP / WS / 序列化** | `io.ktor:ktor-client-{core,okhttp,content-negotiation,sse}:3.6.3`、`ktor-serialization-kotlinx-json:3.6.3` | `kotlinx-serialization-json:1.13.0`、`kotlinx-coroutines-core:1.12.0`；OkHttp 引擎同时支撑 `step-ca` 临时 `X509TrustManager` 与 `followRedirects(false)`。 |
| **图片加载** | `io.coil-kt.coil3:{coil-compose,coil-network-okhttp}:3.7.0` | 与 Markdown `-coil3` 共享缓存池。 |
| **本地数据库与缓存** | `androidx.room3:room3-{runtime,compiler}:3.0.3`（KSP）+ `androidx.sqlite:sqlite-bundled:2.7.1` | **Room 3 强约束**：仅支持 `suspend`/`Flow` DAO（无阻塞式 DAO）；**仅存元数据与 `@Fts5` 全文搜索索引**，大文档走 App 私有文件缓存，规避 Android 2 MB `CursorWindow` `SQLiteBlobTooBigException`。 |
| **配置与安全存储** | `androidx.datastore:datastore{,-preferences,-tink}:1.3.0` + `com.google.crypto.tink:tink-android:1.24.0` + `androidx.biometric:biometric-compose:1.4.0` | 弃用 `EncryptedSharedPreferences`。Hardware/StrongBox Keystore 保护 Tink Master KEK。 |
| **图表 / Diff / 扫码** | **Vico `3.4.0`**（`compose`/`compose-m3`/`compose-glance`）、`io.github.java-diff-utils:java-diff-utils:4.18`、**QR 双轨**：GMS 可用时走 `play-services-code-scanner:16.1.0`，**无 GMS（中国大陆/OriginOS 等）自动降级至 CameraX `1.7.0` + 内置 ML Kit `17.3.0` / ZXing** | 保障国内与无 GMS 设备扫码零阻断。 |
| **语音输入** | 系统 `SpeechRecognizer.createOnDeviceSpeechRecognizer` + 6 大云端 ASR + 可选按需下载 `sherpa-onnx` | 含隐私授权闸门、2 分钟上限、失败重试缓存与火山引擎二进制 WS 降级机制。 |
| **后台与桌面组件** | `androidx.work:work-runtime-ktx:2.12.0`、`androidx.glance:glance-appwidget:1.2.0`、`androidx.media3:media3-{exoplayer,session}:1.12.x`、`specialUse` FGS + Android 16/17 `NotificationCompat.ProgressStyle` | 避开 `dataSync` 6 小时硬杀限制。 |
| **质量、性能与测试** | `androidx.benchmark:benchmark-macro-junit4:1.5.0`、`androidx.baselineprofile`、`androidx.profileinstaller:profileinstaller:1.4.1`、Spotless `8.12.0` + Ktlint `1.8.0`、JUnit 5 `5.14.5`、Turbine `1.2.1`、**Roborazzi `1.82.0` + Robolectric `4.17+ / 4.18+`** | Phase 0 实测 Robolectric 对 `compileSdk 37.1` 的支持（必要时 `@Config(sdk = [36])`）。 |

---

## 四、高内聚低耦合深度模块架构（13 模块，严格遵循依赖倒置）

采用 John Ousterhout 的 **Deep Modules（深模块）** 与 Occam 精简原则：
- **彻底修复 v1 的编译级 DAG 倒置**：所有底层 SPI 接口（`SshTransport`、`SftpClient`、`OverlayDialer`、`TerminalGridSnapshotSource`、`TranscriptCacheStore`）统一定义在**纯 Kotlin JVM `:engine:*` 层**；Android `:core:*` 模块**反向依赖并实现这些 SPI**，通过 Metro `@ContributesBinding` 在 `:app` 装配。
- **彻底删除 12 个浅薄的 `:feature:*:api` 模块**：全仓从 42+ 模块收敛为 **13 个高内聚深度模块**（`NavKey` 路由契约集中维护于 `:core:ui` 的单一轻量包内），降低约 70% Gradle 配置与编译开销。

```mermaid
flowchart TB
    subgraph BuildLogic["构建层 :build-logic"]
        BL["3-4 个 AGP 9 约定插件\n+ readelf 16KB ELF 对齐门禁"]
    end

    subgraph AppShell["应用壳层 :app"]
        APP[":app\nMetro AppGraph / Nav3 NavDisplay\nNavigationSuiteScaffold / FoldingFeature\nspecialUse FGS / FCM Service / Glance"]
    end

    subgraph Features["5 个高内聚业务模块 (无 api/impl 官僚拆分)"]
        FW[":feature:workspace\nConsole / Agents / NewAgent\nHandOff / Resume"]
        FA[":feature:agent\nChat / Composer / DirectInput\nArtifacts / Swarm / BgWork\nTerminal Shell / HostFiles / PortPreview"]
        FC[":feature:code\nGit Changes / Diff / History\nGitHub PR & Issue"]
        FH[":feature:hosts\nHosts / QR Pairing / 3-Step Wizard\nHost Detail / Onboarding / HostHelper"]
        FS[":feature:settings\nSettings / Usage / WhatsNew / Diagnostics"]
    end

    subgraph Core["Android 深度基础层 (实现 engine SPI)"]
        CSSH[":core:ssh\n实现 SshTransport/Sftp/OverlayDialer\nTOFU / RouteRacer / Admission / NsdManager\nstep-ca OkHttp TLS Pinner"]
        CTERM[":core:terminal\n预编译 libghostty-vt v1.1 JNI\nVSync Canvas / CJK 1:1 / ExtraKeys\n实现 TerminalGridSnapshotSource"]
        CUI[":core:ui\nM3 Expressive / Haze 2.3\nmultiplatform-markdown-renderer 0.46\n统一 Serializable NavKey 路由契约"]
        CDATA[":core:data\nRoom3 (元数据+FTS5) + 私有文件缓存\nTink DataStore / HERDR-NOTIFY & ACTIVITY\nVoice ASR SPI / 24规则脱敏器"]
    end

    subgraph Engine["纯 Kotlin JVM 深度引擎层 (零 Android SDK, 零向 core 依赖)"]
        EC[":engine:chat\n10 大 ChatAgentAdapter / TranscriptFollower\nPerChatStreamReducer / 34 BlockedDialog\nPreSendGate / Tier-2 快照桥接"]
        EP[":engine:protocol\n核心模型 / HostCapabilities / 全部基础 SPI\nSessionBackend + HerdrCore\n(Phase 4: HerdrTui / Tmux / Rex)"]
    end

    subgraph Native["原生层 (仓内仅编译 Rust)"]
        NR[":native:russh-ffi\nRust russh + UniFFI + Gobley\nTokio AsyncFd 零拷贝接管 POSIX FD"]
    end

    APP --> FW & FA & FC & FH & FS
    APP --> CSSH & CTERM & CUI & CDATA
    FW & FA & FC & FH & FS --> CUI & CDATA & EC & EP
    FA --> CTERM
    CSSH --> EP & NR
    CTERM --> EC & EP
    CDATA --> EC & EP
    EC --> EP
```

### 4.1 生命周期分层
- **进程级 `@SingleIn(AppScope::class)`**：`ConnectionManager`、`HostSessionPool`、`TerminalSessionRegistry`、`ChatStreamRegistry`、`OverlayRuntime`（挂载至 `specialUse` FGS）。旋转屏幕、切换语言、Activity 重建不断连。
- **界面级 Nav3 `ViewModel`**：仅订阅当前 `(hostUuid, paneId)` 切片 `StateFlow` 并映射为不可变 UI 模型；**杜绝使用易失效的进程内自增 `Int` ID 作为导航键**（保障 OS 进程被杀 `lmkd` 后可安全恢复路由）。
- **测试隔离 `@DemoScope`**：在 **Phase 2A** 即引入进程本地 Metro `@DemoScope` 演示图，直接服务于用户 `Try Demo`、Compose UI 测试与 Roborazzi 截图基准。

---

## 五、核心技术攻关方案（v2 修正版）

### 5.1 流式打字机 Markdown 与对齐 ChatGPT / Claude / Gemini 的 120Hz Chat UX

基于技术实证，**`StreamingMarkdownState`（`0.46.0`）是严格只追加（`append` / `reset` / `finish`）API**，且原项目 `LiveDraftExtractor` 仅覆盖 **3/10 个 Agent（Claude/Codex/Agy）** 并会发射非单调 `op: "replace"`。v2 彻底消除 AST 污染与重复 VT 解析器：

```mermaid
flowchart LR
    T1["Tier-1 (全 10 适配器通用)\n.observe 150ms 唤醒 poll()\n或未来结构化 Markdown 流"] --> BRIDGE
    T2["Tier-2 (仅块刷 CLI: Claude/Codex/Agy)\n无头 libghostty-vt 网格快照\n(零重复 VT 解析器 / .uncertain 退避)"] --> PRENDER["纯文本/ANSI 样式流式层\n(不假装成原始 Markdown\n不经 TailRemender)"]

    T1 --> REDUCER["PerChatStreamReducer\nseq 去重 + pending 到 committed\n原子交接 / 0 白闪"]
    T2 --> REDUCER
    REDUCER --> PACER["TypewriterPacer\n增量字素偏移表 (禁 0..N 重扫)\nwithFrameNanos 自适应追赶"]
    PACER --> BRIDGE["Monotonic Stream Bridge\ncommonPrefix 判定:\n单调走 append / replace 走 reset+append"]
    BRIDGE --> SMS["StreamingMarkdownState 0.46\n仅喂原始单调文本\n(stableAst 永不被假围栏污染)"]
    SMS --> TAIL["渲染层无副作用变换\nunstableAstTail 临时副本\n(按 Spike #4 决定是否启用 TailRemender)"]
    TAIL --> UI["顶层块拆分 LazyColumn (30-60Hz 布局)\n+ DrawScope 120Hz Alpha 渐隐\n+ 45ms 节流 PRIMITIVE_LOW_TICK"]
```

**核心工程细则：**
1. **双层流式 SPI（不再假装 PTY 刮屏是 Markdown）**：
   - **Tier-1（全 10 适配器通用）**：`.observe` 活动 150ms 防抖唤醒 `poll()`（消除 1–2s 轮询延迟），接收权威 JSONL / 增量 Markdown 流（`Grok`、`OpenCode`、`Amp` 等已支持增量落盘的代理直接受益），并天然兼容未来 `herdr-core` 直接输出的结构化 token 流。
   - **Tier-2（仅块刷 CLI 可选：`Claude Code`、`Codex`、`Agy`）**：直接复用 `:core:terminal` 的 **无头 `libghostty-vt` 网格快照 SPI**（删除重复的 Kotlin `MiniStyledScreen`！），提取锚定草稿（滚动不变 FNV-1a 段 ID + 450ms `.uncertain` 宽限 + 350ms 防回缩护栏），**以纯文本/ANSI 样式呈现**，异常或 `.uncertain` 时自动退避至 M3 Expressive `WavyProgressIndicator`，交接至权威 JSONL 时（`handoffOverlapScore >= 0.75`）执行原子替换。
2. **Monotonic Stream Bridge + `TailRemender` 绝对隔离红线**：
   - **严禁将 `MarkdownTailRemender` 生成的虚拟闭合围栏（如 `\n\`\`\``）传入 `StreamingMarkdownState.append()`**——这会把假围栏永久冻结进 `stableAst`，污染后续代码行。
   - 仅将未修改的原始文本送入 `StreamingMarkdownState`；遇到 `replace` / 回缩 / `rowId` 变化时，由 Bridge 计算 `commonPrefix`：单调追加调 `append(suffix)`，非单调调 `reset()` + `append(fullVisible)`（或按 `(rowId, rewriteEpoch)` 重建状态）。
   - `MarkdownTailRemender` **仅在 Phase 0 Spike #4 证实 `0.46.0` 原生无法优雅渲染未闭合围栏时**，作为渲染态 `unstableAstTail` 临时副本的无副作用变换启用。
3. **严守 120Hz（8.33ms）帧预算**：
   - **增量字素偏移表**：维护追加式 `BreakIterator` 偏移表，严禁每帧对 `0..N` 全串重新扫描。
   - **活跃回复顶层块拆分**：将当前正在流式增长的回复按已完结顶层块（段落 / 代码块 / 表格 / 引用）拆为稳定 `LazyColumn` Item + **仅 1 个轻量活动尾块 Item**，将单帧 `StaticLayout` 重排成本锁定在约 1 个段落以内；历史已完成消息保持整条 Item（完整支持跨段 `SelectionContainer` 与长按 `Select Text` 全文选择弹窗）；文本布局刷新节流至 **30–60Hz**，Draw 阶段尾部 6 字素 Alpha 渐隐动画跑满 **120Hz**。
   - 代码块（`-code` + `dev.snipme:highlights:1.2.0`）：后台 `Dispatchers.Default` 异步高亮 + 80ms/换行节流 + 128 条 LRU 缓存；自定义工具栏（语言徽标、复制/已复制动画、横向滚动）。
   - GFM 表格：包裹横向滚动 + 等宽最小列宽，流式期整行显露防列宽左右抖动。
   - `MarkdownAnnotator`：识别主机文件路径、`<localhost:port>`、图片路径与引用角标（并发手势须通过 Compose UI 选区测试，不拦截长按选择）。
4. **滚动极性锁定、IME、Thinking 与触觉**：
   - **锁定 `reverseLayout = false`**（彻底消除 `onPreScroll` 中 `available.y > 0` 符号歧义！）。
   - **发送置顶视口（Claude/ChatGPT 默认体验）**：单次自定义测量/布局 pass 基于**非 IME 视口高度** + IME inset 计算动态尾部 `Spacer`，确保 `imeNestedScroll` 拖拽收起键盘时置顶 Prompt **绝不瞬移**；平滑处理草稿→权威 JSONL 交接的高度差。
   - **`SmartFollowLatch`**：用户手指下滑回看历史（`available.y > 0`）当帧立刻解绑自动跟随；回到底部阈值自动重锁，悬浮“↓ 回到底部”胶囊。
   - **Composer 与键盘**：`BasicTextField` + `TextFieldState`（1–6 行自适应）；`enableEdgeToEdge()` + `Modifier.imePadding()` + `Modifier.imeNestedScroll()` + `PredictiveBackHandler`；`AnimatedContent` 平滑变形 **Voice / Send (↑) / Stop (■)**。
   - **Thinking 折叠时间线**：独立 100ms 计时子 Composable + M3 Expressive `WavyProgressIndicator`，正文吐字后自动折叠。
   - **触觉节流**：流式期 `PRIMITIVE_LOW_TICK`（强度 `0.3f`，45–65ms 节流，支持开关），API 29 降级 `EFFECT_TICK`。
5. **Agent Detail 互斥挂载与双输入模式（`AgentInputMode`）**：
   - **Chat ↔ Terminal 互斥挂载**：特指**单个 Agent 详情 Pane 内部**绝不同时挂载 Chat 与 PTY 视图（避免焦点/IME 竞争，保留终端 `LastFrameCover`）；在平板/折叠屏 `ListDetailSceneStrategy` 下，左侧 Agents/Console 列表与右侧活跃 Agent 详情可正常并排显示。
   - **`AgentInputMode (Composer | DirectInput)`** 状态机（对齐原 ADR 0016）：Terminal 表面默认 **Composer**（草稿编排），一键切换 **Direct Input**（直通 PTY 按键 + 持久化快捷栏 + Agent 切换条）；切换时**强制取消活跃语音录音**；在 Direct Input 下点“添加图片/文件”触发 `restoreComposerThen` 自动切回 Composer 挂载附件。

### 5.2 Rust `russh` SSH 核、零拷贝 POSIX FD Overlay 与四大后端协议

#### SSH 传输核（`:native:russh-ffi` + `:core:ssh`）
- **加密与算法策略**：优先后量子混合 KEX `mlkem768x25519-sha256`（Spike #2 验证 `aws-lc-rs` 交叉编译），兼容 `curve25519-sha256`、`ecdh-sha2-nistp*`；强制 `rsa-sha2-512` 拒绝 SHA-1 降级；**v1 双向禁用压缩（`compression = [NONE]`）**（`herdr-core` 本身已是紧凑二进制帧，彻底规避上游 `russh` 对称压缩限制与解压 DoS）。
- **认证与 `step-ca` TLS 固定**：Ed25519 设备密钥（见 §5.4 诚实安全边界）、可选硬件不可导出 ECDSA P-256 SSH Key、SSH 证书、RSA-SHA512、密码认证；支持 `keyboard-interactive` 2FA（含跳板机，115s 超时）。`step-ca` 请求在 `:core:ssh` 使用临时 OkHttp `X509TrustManager`（支持 `.pinnedRoot(allowSystemTrust = false)` 与 `.bootstrapRootForHashVerification`），并**强制 `followRedirects(false)`** 防止 OTT/OIDC Token 泄露。
- **TOFU、ProxyJump 与 `RouteRacer`**：严格认证前完成 Host Key 校验（按 Host UUID 共享多路由信任，指纹变更强阻断）；ProxyJump `direct-tcpip` 嵌套会话按 target→forward→jump 逆序释放；多路由竞速（LAN 直连享 400ms 先发优势），`HostRouteLease` 复用，LAN 恢复自动回迁。
- **信道准入（`SshChannelAdmission`）与池化 SFTP**：严守 OpenSSH `MaxSessions=10` 约束（`interactive > normal > background`；转发 8 / 事件 1 / 普通 Exec 4 / Attach 5，总上限 18；Windows 降为 9/8）；Attach 输出 64 KiB 合批 + 256/128 KiB 水位背压；复用 30s 空闲超时 SFTP 通道。
- **零拷贝 POSIX FD 桥接（废除 JVM 数据面拷贝）**：
  - 所有预编译原生 Overlay（`libtailscale.so` `-buildmode=c-shared`、`libzt.so` + pump、`libeasytier.so`）**统一返回非阻塞 POSIX `AF_UNIX` `socketpair` 文件描述符（`Int fd`）**。
  - Kotlin 仅在建连瞬间将 `fd` 所有权移交 `russh-ffi`，Rust 侧通过 Tokio `AsyncFd`（`UnixStream::from_std`）直接驱动——**SSH 数据面零 JVM 介入、零双倍 FFI 拷贝**。

#### 四大后端协议对照

| 后端（`ServerKind`） | 交付阶段 | SSH 信道 | 线协议与事件模型 | 终端 Attach |
| :--- | :--- | :--- | :--- | :--- |
| **`herdrCore`** | **Phase 1–3（首发闭环）** | 单条 `direct-streamlocal`（POSIX）或 exec（Windows）复用 | Generation-1 JSON-RPC 2.0 + **9 字节小端帧头** `[channel:u32][kind:u8][len:u32]`（上限 16 MiB）+ **256 KiB 信用流控** + Channel 0 RPC + `events.subscribe` + OSC 7501 状态 | 同链路复用 channel，支持 `resize`/`focus` 与 `.observe` 只读实时流 |
| **`herdrTUI`** | Phase 4 | `direct-streamlocal`（Windows bridge exec） | **NDJSON v22**（兼容下限 v17），~65 个 RPC + 26 类 `events.subscribe` + `session.snapshot` | 独立 PTY exec |
| **`tmux`** | Phase 4 | Exec 通道 | **`tmux -C` 控制模式** + `@heeler-status` 钩子 | 分组会话 `%output` / `send-keys` |
| **`rex`** | Phase 4 | `direct-streamlocal` / Windows stdio bridge | **WebSocket `rex.control.v1`**（`/api/control`，`reconnect_token` 协商）+ SFTP/exec 辅助 | 每终端独立 WS 数据通道 |

### 5.3 `libghostty-vt` v1.1 120Hz 终端引擎
- **`minSdk = 29`** 彻底消除 Android Bionic 动态库 `__tls_get_addr` 崩溃；`arm64-v8a` / `x86_64` 强制 16 KB ELF 对齐。
- 后台 IO/Native 线程解析 VT 流，经 `Choreographer` 合批驱动自定义 Compose `Canvas`（读取帧版本号 `MutableIntState`，零行级/字符级重组）；禁用 `SurfaceView`。
- **一库两用**：同一 `libghostty-vt` 引擎同时服务于前景终端渲染与 Tier-2 无头网格快照提取（`TerminalGridSnapshotSource`）。
- **CJK 1:1 自然宽高比居中**：仅当实测字形宽度超出目标列宽（`+0.01f`）时做横向 `scaleX` 压缩；~1.0em CJK 在 2 列宽等宽单元格内 1:1 居中，背景/光标/下划线跨格连续；`Typeface.CustomFallbackBuilder` 捆绑 `JetBrains Mono` / `IBM Plex Mono` + CJK 等宽回退链。
- **输入与无障碍**：自定义 `BaseInputConnection`（保留中文/语音组合态、抑制激进纠错）、`imePadding` 动态 `SIGWINCH`、Extra Keys 与 4 标签 `TerminalKeysKeyboard`、双指缩放、粘贴审核、`PasswordFill`、以及显式 **`TerminalCanvas` Semantics + `LiveRegionMode`**（解决原项目 `uiautomator`/TalkBack 读取失败问题）。

### 5.4 混合存储、诚实安全模型、进程死亡恢复、双分发推送与后台保活
- **混合存储架构（规避 Android 2 MB `CursorWindow` `SQLiteBlobTooBigException`）**：
  - **App 私有文件缓存**（绝不将大转录塞入 Room 行内）：
    - **Chat 转录缓存**：上限 **300 MB** / 低水位 **270 MB** / TTL **30 天** / 单文档上限 **16 MB**；按 `head` + `tailAnchor` + `adapterRevision` + **`localization`** + **`trustedHostKey`** 校验失效，含 `retainHosts`/`removeHost` 竞态墓碑保护；POSIX 后台预读生成离线 **`Saved`** 徽标（排除 OpenCode/Amp/Devin 与 Windows）。
    - **Host 文件缓存**：上限 **500 MB** / 低水位 **450 MB** / TTL **7 天**，按 `size-mtime` 版本化 + `openers` 引用计数淘汰。
  - **Room 3（`3.0.3` + `sqlite-bundled`）**：**仅存储结构化元数据、`@Fts5` 全文搜索索引、离线 GitHub/Usage 快照元数据与待发队列**（全部 DAO 强制 `suspend` / `Flow`）。
- **诚实 Ed25519 安全边界**：Android Keystore 在 API 29–36 不普遍支持原生 Ed25519 硬件签名；真实架构为 **Hardware/StrongBox Keystore 保护 Tink Master KEK → 运行时解密 Ed25519 种子至 zeroized 内存供 Rust `russh` 签名**（同时提供可选硬件不可导出 **ECDSA P-256** SSH Key 模式）。
- **OS 进程死亡（`lmkd`）与备份防变砖**：
  - 强制配置 `allowBackup="false"` 与 `dataExtractionRules` 排除 Tink 密钥库与 Overlay 状态目录（防止自动备份跨设备恢复导致永久 `Hosts Unavailable`）。
  - 所有 Nav3 `NavKey` 使用稳定 `(hostUuid, paneId)`；持久化 Composer 草稿与 **`Never Send Twice`（`Outcome Unknown`）** 日志，保障跳转到浏览器完成 OIDC/Tailscale 登录后遭遇 `lmkd` 也能无损恢复。
- **双分发 APNs + FCM 加密推送 Relay（决策 6 / 2A）**：
  - 自建/扩展无状态双分发 Relay（Cloudflare Worker 等），对外暴露与原 `heeler-apns` 兼容的 `/push` 接口；Android 客户端将 FCM 注册信息注册至 Relay 并换取 **hex 编码不透明路由 Token（匹配 `^[0-9a-f]{16,1024}$`）**，写入 Host `notifications.json` 时 `env` 填入兼容枚举值（`production`/`sandbox`）。**未修改的原版 Host Plugin / Host Helper 与同主机 iOS 设备 100% 共存零破坏。**
  - **双独立 AAD 信封**：提醒推送使用 **`HERDR-NOTIFY:1`**（AES-256-GCM）；Live Updates 实时更新使用独立 **`HERDR-ACTIVITY:1`**（含 `413` 预降级策略、`stale_date` 与 `counts` 明文元数据）。Relay 全程盲视明文，`410`/`UNREGISTERED` 自动触发失效 Token 清理。
  - **无 GMS 兜底**：中国大陆 / 无 GMS 设备退化为前台服务站内横幅 + 可选后期对接自建 SSE / UnifiedPush。
- **`specialUse` FGS 韧性与 Android 16/17 Live Updates**：
  - 声明 `foregroundServiceType="specialUse"` + Play Console 审核依据；显式捕获 `ForegroundServiceStartNotAllowedException`；提供 OriginOS / HyperOS / ColorOS 等国产 ROM 电池白名单引导与被杀后自动重连。
  - Android 16/17 使用 `NotificationCompat.ProgressStyle` + `setRequestPromotedOngoing(true)` + `POST_PROMOTED_NOTIFICATIONS`（Android 17 叠加 `SEMANTIC_STYLE_*` 与 `setShortCriticalText`），无自定义 `RemoteViews` 与 `setColorized(true)`；显示优先级最高 2 个 Agent（`Blocked > Pinned > Working > Done` + 溢出计数）。
- **Jetpack Glance 桌面小组件**：`glance-appwidget:1.2.0` + `vico:compose-glance:3.4.0` 复刻 Usage 与 Usage Limits 小组件，`WorkManager` 30 分钟周期约束（仅 Direct/Jump 路由）。

---

## 六、原生 Android 体验对齐、全量功能契约与工程不变量

### 6.1 全量 12+ 功能域复刻与原项目真实契约补齐

| # | 功能域 | Hedroid v2 原生 Android 方案与完整契约（不盲抄 iOS） |
| :--- | :--- | :--- |
| **1** | **App Shell 与自适应导航** | **废除 iOS 动态 5-Tab 隐藏 Settings 怪癖**。采用 M3 Expressive **`NavigationSuiteScaffold`** + **`FoldingFeature`** 铰链感知布局：固定顶层入口（`Agents`、`Terminals`、`Hosts`；`Usage`/`GitHub` 可置于抽屉或固定栏），**`Settings` 位置永不瞬移**；平板/折叠屏 `ListDetailSceneStrategy` 双栏记忆选中态；支持外接键盘快捷键、`heeler://agent?...` Deep Link、全局 2FA 弹窗、Hosts 更新角标与 Phase 2A `@DemoScope` Demo Mode。 |
| **2** | **Agents Console** | 空状态（扫码/手动/引导/Try Demo）、全离线视图、筛选空状态；Flat / By Host / By Workspace（嵌套 Linked Worktree）三视图；实时状态球、筛选、搜索、Host Issues 浮标；左滑 Pin、右滑 Close；**Agent List Fields 3 级非合并解析**（per-Host 用户配置 → 插件 `sidebar.json` → 默认，含 `$name` Token 与回写同步）；**New Agent 向导**（远程目录浏览、Worktree 随机分支、Launch Presets、Herdr Templates、长 Prompt 远程暂存）；**Hand Off**（Take Over / Second Opinion，只预填不自动发）。 |
| **3** | **Agent Detail：Chat & Composer** | **23 种可检测 `SupportedAgentKind` + 10 大原生 Chat 适配器**（Claude Code、Codex、Pi、OMP、Agy、Grok、Droid、OpenCode SQLite、Devin、Amp）；12 类消息行 + Turn/Tool Group 折叠 + **Pinned Prompt Band** + 悬浮跳转；**Artifacts**、**Steps**、**Background Work**（1s 计时、子会话、Droid 任务停止）、**Swarm** 三标签面板；会话切换与候选歧义选择；**34 种 Blocked 审批/多页提问卡片**；**附件暂存完整契约**：图片 + **视频**、**64 MiB POSIX SFTP / 8 MiB Windows `terminal.put` 上限**、**EXIF 与原文件名剥离**、**Windows 保留设备名清洗**（`CON`/`PRN`/`AUX`/`NUL`/`COM1-9`/`LPT1-9`）、连拍 ≤10 张不落系统相册、原子 `.part` 上传字节校验重命名、20 MiB 图片预览上限；**Skills**（Marker 帧 SSH 探测，4 KiB 头 / 64 KiB 读取上限）与 **Snippets**（全局有序目录 + 非破坏性 `catalogUnreadable` 保护）；`/` 补全与 `!` 命令模式；**`AgentInputMode (Composer | DirectInput)`**；Chat↔Terminal 互斥挂载。 |
| **4** | **Git Changes / Diff / History** | `Changes` / `History` 分段；仓库头（Worktree 标记、总数、分支 ahead/behind、最新提交、未提交/超时/截断提示）；Staged/Unstaged/Untracked 分组、部分暂存圆点、可展开未跟踪目录；Unified 与 Side-by-Side Diff（词级高亮、双行号、锚点保持、`Load More`、变更实时重载提示）；Commit History & Detail；一键添加文件/行引用到 Agent 消息。 |
| **5** | **Terminals & Shell** | By Workspace / By Host 视图、运行中命令动态胶囊、Rex Workspace 重命名、侧边终端缩略图抽屉；New Terminal 向导；`libghostty-vt` v1.1 Shell 终端（字号缩放、选区复制、LastFrameCover、尺寸约束提示、多行粘贴审核、PasswordFill、启动编码代理自动晋升 Agent Detail、`localhost` 链接直开 Port Preview、`TerminalKeysKeyboard` 4 标签页）。 |
| **6** | **Resume Conversation** | Host 切换、Program 筛选胶囊、实时搜索、按目录分组（懒加载标题、已运行会话绿标直跳）、历史预览页 + 一键拉起恢复。 |
| **7** | **GitHub Tab** | 零 OAuth 经远程 `gh` CLI 读取 PR & Issues；筛选栏、速率限制倒计时、缺失/未登录引导（直开终端）、离线缓存；详情页（Checks/Review/Diff、Markdown、内联媒体、折叠隐藏评论）；**Send to Agent** 与 Comment / Approve / Merge / Close。 |
| **8** | **Usage Tab** | All Hosts vs 单 Host 视图；Est. Cost / Tokens 切换、Today / 7d / 30d；Hero 卡片 + Reset Day + 未计价 Token 披露；**Usage Limits 默认策略**：**Claude Code 默认关闭**（附非官方 `get_usage` 声明与 macOS 钥匙串提示），**Codex 与 Agy 默认开启**（`--no-codex-limits` / `--no-agy-limits`），严格 per-Host / per-Account 不聚合；Vico 3.4 柱状图 + 30 天热力日历；多账号目录发现引导。 |
| **9** | **Hosts、Pairing 与 Helper** | 健康分组、拖拽排序、CPU/RAM 指标、批量更新卡；**QR 配对（双轨：GMS 扫码 + CameraX 无 GMS 兜底）**，兼容 **v1 / v2（`sock <= 96B`、exit 126/127、运行 launcher 前强制确认）/ v3 机器码**，复用原仓库 **`plugin/test-vectors/*.json`** 进单测；Tailscale SSH Banner 警报；3 步手动向导（mDNS、多路由/跳板机、TOFU、丰富失败恢复）；Host Detail（Server 开关、Saved Machines、Multi-Route、Host Key 更换）；**随包 `helper.zlib` + SHA-256 `manifest.json`**（安装前“将写入的文件”预览、**8 种健康状态机**、systemd linger / launchd）与 **`HeelerPluginFeature` 9 功能版本兼容矩阵（`0.4.0`–`0.14.0`）**；Setup Guide。 |
| **10** | **Host Files 与 Port Preview** | SFTP 只读目录浏览（排序、隐藏文件、快捷跳转、`~`、最近变更绿点、500 MB 离线缓存、Markdown/代码/图片/音视频预览、分享、添加路径到消息）；远程监听端口发现 + 本地 POSIX 回环 SSH 隧道 WebView（地址栏切换、桌面/移动模式、断线重连遮罩、类型化错误引导、**截图直发 Agent**）。 |
| **11** | **Settings、主题与 i18n** | **主题优先级修正**：Phase 0 交付 **M3 Expressive Dynamic Color + 4–6 套精选 UI 主题**；**30 套终端 ANSI 配色**改为 Phase 2B/4 **数据驱动 JSON 资产加载**。**i18n 前移至 Phase 0**：建立 `strings.xml` + **`HardcodedText` Lint 门禁** + 一次性迁移脚本转换 4,873 条 iOS `%@`/`%lld` 占位符并清洗 *iPhone / Keychain / Dynamic Island / Universal Clipboard* 等术语（Phase 0 先落 `en` + `zh-Hans`，Phase 4 补齐 `zh-Hant` + `ja`）。**Voice Input 契约**：按目标域名弹窗授权（`Send Recordings to <host>?`）、火山引擎 Doubao 2.0 **4 字节二进制 WS 帧（`0x11`、`bigmodel_async` 200ms/6400B 16kHz PCM、100 字热词上限，断连自动降级 `bigmodel_nostream` WAV 批处理）**、**2 分钟时长上限与失败重试缓存**、共享 Keywords/Prompt（`Vocabulary:` 注入与 ElevenLabs 付费开关）、Custom 高级字段、内置/蓝牙麦克风切换。**Diagnostics**：**24 规则 `SSHDiagnosticRedactor`** 环形缓冲（500 条）+ **`ApplicationExitInfo`** 替代 iOS `MetricKit` + 一键导出脱敏 JSON。 |
| **12** | **What's New、无障碍与系统生态** | 首次更新横向多媒体引导页（尊重 `Reduce Motion` 降级海报）；**TalkBack / 无障碍清单**（`TerminalCanvas` Semantics、`LiveRegionMode` 流式/阻塞播报、触控目标 `>= 48dp`）；Android 16/17 Live Updates；Glance Widgets；双分发 APNs+FCM 加密推送。 |

### 6.2 POSIX 与原生 Windows `HostCapabilities` 能力门控表

| 能力项 | POSIX（macOS / Linux） | 原生 Windows（`herdr-core`） |
| :--- | :--- | :--- |
| **附件暂存上限** | **64 MiB**（SFTP 原子 `.part`） | **8 MiB**（`terminal.put` + 保留设备名清洗） |
| **原生 Chat 适配器** | 全 10 个适配器 | 4 个子集适配器 |
| **QR 配对 / Host Helper / 通知 / Usage** | 支持 | 暂不支持（UI 依据能力位优雅收敛） |
| **Worktrees / Changes / Skills / 后台预读** | 支持 | 暂不支持（不展示错误报错） |
| **SSH 信道总预算** | `18`（attach 5 / ordinary 4 / fwd 8 / events 1） | `9`（后台 `8`） |

### 6.3 10 条不可妥协的工程不变量

1. **Pane 内绝不双挂载 Chat 与 Terminal**，保留终端 `LastFrameCover`；平板双栏仅并排 Console 列表与活跃 Agent。
2. **Never Send Twice**：发送中途断连标为 `Outcome Unknown` 并持久化日志，**绝不自动重发**。
3. **Blocked 卡片防误触**：点击即发键无撤回，权限/规则修改默认折叠于 `More Options`；远程输入框有草稿时 `PreSendGate` 必须拦截。
4. **Tailscale SSH Banner 拦截预警**：配对阶段先检测 `SSH-2.0-Tailscale`，防止 `tailscaled` 挂死。
5. **非破坏性目录保护**：Host 目录或 Snippets 目录不可读时展示恢复提示，**严禁覆写原始文件**。
6. **Usage Limits 绝不跨主机求和**，未计价 Token 须显式披露，Claude 限额默认关闭并展示免责声明。
7. **Windows 能力矩阵门控**：严格按 §6.2 收敛入口。
8. **Notification Session 隔离与失效清理**：默认会话必须为 `""`（严禁 `"default"`）；重连自动清理远端失效 Token；当前可见 Agent 静默顶栏横幅 + 服务端 5s 防抖；双独立 AAD（`HERDR-NOTIFY:1` / `HERDR-ACTIVITY:1`）。
9. **诚实密钥保护与防备份变砖**：Keystore/StrongBox 保护 Tink Master KEK（Ed25519 种子解密至 zeroized Rust 内存；可选不可导出硬件 ECDSA P-256）；强制 `allowBackup="false"` 与 `dataExtractionRules` 排除密钥与 Overlay 状态目录。
10. **16 KB ELF 页对齐与 LGPL 隔离**：CI 对所有 `.so` 强制校验 `readelf -l` `Align >= 0x4000`；EasyTier（LGPL-3.0）严格保持独立动态 `.so`。

---

## 七、Phase 0 Day-1 必过 Spike 与重切分阶段路线图

### 7.1 Phase 0 Day-1 五项强制技术 Spike（未全绿不铺开业务模块）

| Spike | 验证内容 | 通过标准 / 备选方案 |
| :--- | :--- | :--- |
| **Spike #1** | 单模块验证 `AGP 9.5.3` + `Gradle 9.6.0` + `Kotlin 2.5.0` + `KSP 2.3.15`（Room `3.0.3`）+ `Metro 1.6.1` + `Haze 2.3.0` + `Roborazzi 1.82.0` / `Robolectric 4.18`（`compileSdk 37.1`） | 空壳构建、KSP/Metro 编译、单测与截图测试全绿；若 Robolectric 未支持 `37.1` 则锁 `@Config(sdk = [36])`；若 AGP 9.5 拒绝 Kotlin 2.5 则对齐匹配版本。 |
| **Spike #2** | `Gobley 0.3.7` × `AGP 9.5.3` Built-in Kotlin + `russh`（`aws-lc-rs` / `kex-mlkem`）双架构（`arm64-v8a` / `x86_64`）交叉编译 | 产出 `.so` 且 `readelf -l Align >= 0x4000`；若 Gobley 滞后 AGP 9，**立即切换为 `:build-logic` `cargo-ndk` + `uniffi-bindgen` `Exec` 任务**。 |
| **Spike #3** | 预编译 `libghostty-vt` v1.1 在 `minSdk = 29` 模拟器/真机 `dlopen` + 16 KB 对齐 + 基础 CJK `Canvas` 渲染 | 零未解析 `__tls_get_addr` 符号，`arm64-v8a` 16 KB 对齐验证通过，CJK 1:1 居中目视达标。 |
| **Spike #4** | `multiplatform-markdown-renderer:0.46.0` `StreamingMarkdownState` 未闭合围栏渲染与非单调 `reset()` + `append()` 行为实测 | 明确是否需要 `unstableAstTail` 渲染态 `TailRemender`，确认 `reset()` 无白闪；测得中端机 30–60Hz 更新帧耗时。 |
| **Spike #5** | 同进程并发驻留 RSS 实测（ART + `librussh_ffi.so` + `libghostty_vt.so` + `libtailscale.so`） | 空闲 PSS/RSS 远低于 250 MB 预算，记录基线数据供 CI 追踪。 |

### 7.2 垂直切片阶段路线图（Phase 2 拆解为 2A / 2B / 2C）

| 阶段 | 核心里程碑与交付内容 | 可独立验收的 DoD |
| :--- | :--- | :--- |
| **Phase 0：地基与 5 项 Spike** | 通过 §7.1 全部 5 项 Spike；建立 13 模块骨架、`:build-logic`（含 16KB 门禁）、Metro、`NavigationSuiteScaffold` + `FoldingFeature` 壳层、M3 Expressive（Dynamic Color + 4–6 套 UI 主题）、`strings.xml` i18n 管线（`en` + `zh-Hans` + `HardcodedText` Lint + iOS 占位符迁移脚本）、导入 `plugin/test-vectors/*.json`。 | `./gradlew assembleDebug testDebugUnitTest spotlessCheck lintDebug` 全绿；16 KB 门禁通过；自适应壳层 Roborazzi 基准通过。 |
| **Phase 1：SSH + Overlay + `herdr-core` 联通** | `:native:russh-ffi`、`:core:ssh`（TOFU / `RouteRacer` / `ChannelAdmission` / SFTP / `step-ca` TLS 固定）、预编译 `libtailscale.so`（`-buildmode=c-shared` + POSIX FD 直传）+ Bonjour、`:engine:protocol`（`HerdrCoreBackend`）、`:core:data`（Room 3 元数据/FTS5 + Tink + 混合文件缓存）、`:feature:hosts`（列表 / QR v1-v2-v3 双轨扫码 / 3 步向导 / Host Detail）、`specialUse` FGS。 | 真机直连与 Tailscale 免 VPN 连接真实 `herdr-core` 主机；切后台 5 分钟不断连；TOFU 变更拦截、配对测试向量、进程被杀恢复与 `allowBackup="false"` 验收全过。 |
| **Phase 2A：日常可用 MVP（Daily Driver）** | `:feature:console`（Agents 三视图 + New Agent）、`:core:ui` Markdown 流式引擎（`StreamingMarkdownState` + Monotonic Bridge + 增量字素表 + 顶层块拆分）、**3 大主力适配器（`Claude Code`、`Codex`、`Agy`）**、Tier-1 `.observe` 唤醒、核心 Blocked Cards、`PreSendGate`、纯文本 Composer、离线 Saved Chats（300 MB 缓存）与 **`@DemoScope` Demo Mode**。 | **首版可日常使用真机 MVP**：端到端对话、审批、重连可用；满足 §8 120Hz 流式与离线冷开 SLO；Demo Mode 驱动核心 UI 测试全绿。 |
| **Phase 2B：原生终端与 Direct Input** | 预编译 `libghostty-vt` v1.1 + `:core:terminal`（Canvas + CJK 1:1 + IME + Kitty + Extra Keys + 4 标签键盘 + TalkBack Semantics）、`:feature:agent` 终端视图 + **`AgentInputMode (Composer | DirectInput)`** + Chat↔Terminal 互斥挂载 + **Tier-2 无头 `libghostty-vt` 网格快照草稿提取** + 终端 ANSI JSON 配色加载。 | CJK 排版单测与真机 TUI/Vim/Claude 终端通过；Direct Input 切换与 50 次 Chat↔Terminal 切换零泄漏测试通过。 |
| **Phase 2C：全适配器与多模态 Composer** | 补齐**剩余 7 个适配器**（`Pi`、`OMP`、`Grok`、`Droid`、`OpenCode`、`Devin`、`Amp`）及 Pi/OMP 扩展安装、全部 **34 种 Blocked Cards**、多模态 Composer（图片/视频/64 MiB POSIX & 8 MiB Windows 暂存、`/` Skills、Snippets、`!` 命令）、`:core:data` Voice ASR（授权弹窗 + 6 云端含火山引擎 WS 降级 + 2 分钟上限）。 | 全 10 适配器回放、34 种 Blocked Fixture、附件双上限暂存与火山引擎流式→批处理降级验收全绿。 |
| **Phase 3：高阶研发工作流 + `HostHelper`** | `:feature:code`（Git Changes / Unified & Side-by-Side Diff / History）、Host Files（500 MB 缓存）、Port Preview（本地回环隧道 WebView + 截图直发 Agent）、Artifacts / Background Work / Swarm、Resume Conversation、Hand Off、**随包 `HostHelper`（`helper.zlib` + SHA-256 + 8 状态健康机 + “将写入的文件”预览）**。 | 真实 Git 仓库 Diff/提交、大文件预览、`localhost` 隧道与截图直发、Host Helper 安装修复验收全过。 |
| **Phase 4：全后端 + 生态 + GA 发版** | `HerdrTuiBackend` / `TmuxBackend` / `RexBackend`、可选预编译 ZeroTier `libzt` & LGPL-3.0 隔离 EasyTier、`Usage`（Vico 3.4）、`GitHub`、**双分发 APNs+FCM Relay** + **`HERDR-ACTIVITY:1` Live Updates**、Glance Widgets、全 30 套 JSON 终端配色、`zh-Hant`/`ja` i18n、What's New、Baseline Profiles 与 Release 瘦身/功耗压测。 | 全部 4 大后端、12+ 功能域与 **§8 全部定量 NFR/SLO 门禁** 100% 达标。 |

---

## 八、定量非功能指标与发版验收门禁（NFR / SLO）

| 指标维度 | 基准场景 | 强制门禁阈值 | 验证方式 |
| :--- | :--- | :--- | :--- |
| **冷启动** | 中端 ARM64 真机 + Baseline Profile | `TTID <= 450 ms`，`TTFD（缓存 Console）<= 650 ms` | Macrobenchmark (`StartupTimingMetric`) |
| **120Hz 流式渲染** | 200 条历史 + 300 字素/s + 代码块/表格 | `p95 <= 8.3 ms`，`p99 <= 12 ms`，掉帧 `< 1%`，历史项 **0 次重组** | Macrobenchmark (`FrameTimingMetric`) + Recomposition 计数测试 |
| **离线冷开** | 200 条消息 Saved Chat（文件缓存） | `<= 150 ms` 可读首帧 | Instrumented Benchmark |
| **安装包体积** | Release `arm64-v8a` Split APK | 基础包 **`<= 25 MB`**（单库预算：`russh-ffi <= 4 MB`、`ghostty-vt <= 2.5 MB`、`libtailscale <= 12 MB`；`sherpa-onnx` 按需下载） | CI `apkanalyzer` 自动卡点 |
| **内存上限** | 5 并发 1 万行终端 + 2 流式聊天 | `PSS <= 250 MB`，Native Heap `<= 96 MB`，50 次 Chat↔Terminal 切换 **0 泄漏** | LeakCanary + `dumpsys meminfo` 压测 |
| **后台功耗** | `specialUse` FGS，2 空闲主机息屏 60 分钟 | **`< 1.5%/h`**，CPU 唤醒 `< 3%`，**0 持续 partial wakelock** | `dumpsys batterystats` 真机 60 分钟浸泡测试 |
| **安全与 ABI 红线** | 全 Release `.so` + 清单 + 诊断导出 | `readelf -l Align >= 0x4000`、`allowBackup="false"`、24 规则脱敏测试全绿、`libeasytier.so` 独立动态库 | CI 自动化校验脚本 |
