# Hedroid — 多阶段可并行重构可执行 PRD（v1.0 执行基线）

> **文档状态**：**Executable PRD v1.0**（基于 4 路只读调研子 Agent 对架构文档、17 页 Stitch 设计稿与 `heeler-android` 原仓库契约的交叉审计汇总，待审阅或指令启动 Phase 0）
> **更新日期**：2026-12-25
> **目标仓库**：`NanoBoom/hedroid`
> **参考原仓库**：`NanoBoom/heeler-android`（分析基线 commit：`109d714c5`）
> **上游架构基线**：[ARCHITECTURE_PLAN.md](./ARCHITECTURE_PLAN.md)（v2 定稿版，保持原样不变）
> **UI 设计基线**：[design/README.md](./design/README.md)（Google Stitch Project `13005991027118553916` / Design System `assets/f22383434bb54853ba64ee7324a02fb8`）

---

## 一、文档定位、目标基线与执行边界

### 1.1 文档目标
本文档将 [ARCHITECTURE_PLAN.md](./ARCHITECTURE_PLAN.md)（v2 架构方案）与 [17 页 Stitch 移动端设计稿](./design/README.md) 转化为**零猜测、无接口悬空、文件写权互斥、可直接并行派发**的执行级 PRD，用于驱动人类多研发小组或并行 AI Coding Agent（`dev__builder` / `dev__critic` / `dev__verifier`）按波次（Wave）完成 Hedroid 从 0 到 GA 的全功能原生 Android 重构。

### 1.2 执行边界（严格遵守）
- **当前阶段仅落盘文档**：本轮不生成任何 Gradle / Kotlin / Rust / XML / 原生脚手架代码（决策 4）。
- **不改写上游架构基准**：[ARCHITECTURE_PLAN.md](./ARCHITECTURE_PLAN.md) 保持已提交的 v2 状态；本次审计发现的全部架构冲突与原仓事实纠偏统一锁定在本文档第二节。
- **不自动提交或推送**：未经明确指令，不执行 `git commit` / `git push`。
- **密钥与安全红线**：`.env` 与 `.agents/plugins/stitch/mcp_config.json` 严格 gitignore，任何文档、测试、日志不得引用或回显其内容。

### 1.3 已拍板的核心架构决策（沿用 v2，全量锁定）

| 编号 | 决策项 | 锁定方案 | 关键约束 |
| :--- | :--- | :--- | :--- |
| **1A** | **SSH 底层内核** | Rust `russh` + Mozilla UniFFI + Gobley `0.3.7`（`:native:russh-ffi`） | **v1 双向禁用压缩（`compression = [NONE]`）**；若 Gobley `0.3.7` 与 AGP `9.5.3` Built-in Kotlin 冲突，立即切换为 `:build-logic` `cargo-ndk` + `uniffi-bindgen` Gradle `Exec` 任务。 |
| **2A** | **终端引擎** | 预编译 SHA-256 锁定 **`libghostty-vt` v1.1（MIT）** + 极薄 JNI + Compose `Canvas` | 零 Termux GPLv3 传染；禁用 `SurfaceView`；同一引擎兼作 Tier-2 块刷 CLI 无头网格快照源。 |
| **3A** | **远程后端顺序** | Day 1 抽象 `SessionBackend` SPI；**Phase 1–3 闭环 `herdr-core`**，**Phase 4 补齐 `herdr-tui` / `tmux` / `Rex`** | 主路径体验打磨优先，零返工扩展。 |
| **4** | **实施节奏** | 先落盘可执行 PRD，收到指令后再启动 Phase 0（含 5 项 Day-1 Spike） | 禁止提前写业务脚手架。 |
| **5** | **`minSdk` 基线** | **`minSdk = 29`（Android 10+）** | 满足 Bionic ELF TLS（`__tls_get_addr`），根除 `libghostty-vt` v1.1 API 26–28 `dlopen` 崩溃。 |
| **6** | **推送与远端兼容** | **双分发 APNs + FCM Relay** + hex 编码不透明路由 Token | 兼容未修改 Host Plugin/Helper 的 `^[0-9a-f]{16,1024}$` 正则与 `env ∈ {"production","sandbox"}`，零破坏并存 iOS 设备。 |

---

## 二、架构一致性审计与 14 项终裁决策（PRD 纠偏基线）

综合并行架构审查与原仓库源码核验，本文档对 [ARCHITECTURE_PLAN.md](./ARCHITECTURE_PLAN.md) 与 [design/README.md](./design/README.md) 中的 **12 项架构/设计冲突（`C-01`–`C-12`）** 及 **2 项原仓库事实纠偏（`C-13`–`C-14`）** 作出终裁。执行期间一律以本表为准：

| ID | 级别 | 发现的冲突 / 事实偏差 | 终裁决策与根治方案 |
| :--- | :--- | :--- | :--- |
| **C-01** | **P0** | **模块命名与计数不一致**：架构图写 `:feature:workspace`，Phase 2A 路线图误写 `:feature:console`；宣称“13 模块”但 Mermaid 含 `:build-logic` 共 14 框，且遗漏 §8 必需的 `:benchmark` 模块。 | 永久锁定规范名 **`:feature:workspace`**（禁用 `:feature:console`）。规范拓扑 = **13 个产品子工程**（`:app` + 5 `:feature:*` + 4 `:core:*` + 2 `:engine:*` + `:native:russh-ffi`）+ **1 个复合构建（`build-logic`）** + **1 个测试专属子工程（`:benchmark`）**。 |
| **C-02** | **P0** | **Terminals 标签页归属悬空与缩略图耦合**：`06-terminals-tab.png`、New Terminal 向导与侧边缩略图抽屉未被 `:feature:workspace` 或 `:feature:agent` 明确认领，且 `:feature:workspace` 不依赖 `:core:terminal`。 | 将 **Terminals 标签页 + New Terminal 向导 + 缩略图抽屉** 明确划归 **`:feature:workspace/terminals/`**。在 `:core:ui`（或 `:engine:protocol`）定义轻量 `TerminalThumbnailStore` 契约，由 `:core:terminal` 实现，避免 `:feature:workspace` 产生 JNI 依赖。 |
| **C-03** | **P0** | **缺失基础 SPI 与多余编译边**：`:feature:hosts` 需要 mDNS/TOFU/Banner/Helper、`:feature:agent` 需要 PortPreview 隧道，但两者不依赖 `:core:ssh`；同时 `CTERM --> :engine:chat` 与 `Features --> :core:data` 会导致不必要串联与全量重编。 | 将**全部**纯 Kotlin 基础设施 SPI 下沉至 **`:engine:protocol`**（`SshTransport`、`SftpClient`、`PortForwarder`、`MdnsDiscoverer`、`HostKeyVerifier`、`SshBannerProber`、`OverlayDialer`、`OverlayController`、`HostHelperInstaller`、`TerminalGridSnapshotSource`、`HostRepository`、`SettingsRepository`、`TranscriptCacheStore`、`HostFileCacheStore`、`SnippetStore`、`VoiceAsrEngine`、`DiagnosticLogStore`、`PendingSendLog`）；删除 `CTERM --> :engine:chat`（仅保留 `CTERM --> :engine:protocol`）；删除 `Features --> :core:data` 编译边，全部 `:core:ssh` / `:core:terminal` / `:core:data` 作为 **Metro `@ContributesBinding` 实现叶节点**在 `:app` 装配。 |
| **C-04** | **P0** | **SDK 与工具链悬念未决**：`targetSdk = 36 (或 37)`、Context Parameters、`molecule-runtime` 均未锁定。 | Phase 0–3 锁定 **`compileSdk = 37 (minorApiLevel = 1)`、`targetSdk = 36`、`minSdk = 29`**（Android 17 `SEMANTIC_STYLE_*` 用运行时 API-37 守卫；Phase 4 GA 再评估升 `targetSdk = 37`）。**禁用实验性 Context Parameters，禁用 `molecule-runtime`**（纯 UDF `ViewModel` + `StateFlow`）。 |
| **C-05** | **P0** | **Phase 0 缺失预编译原生制品拉取任务**：Spike #3/#5 依赖 `libghostty-vt` 与 `libtailscale.so`，但路线图未显式安排制品锁定与验签工作包。 | 新增 **WP-0.3**（`gradle/native-artifacts.lock.json` + SHA-256 验签 + `readelf -l` 16 KB ELF 门禁），作为 Spike #3/#5 及 Phase 1/2B 前置依赖。 |
| **C-06** | **P0** | **25 MB 基础包预算冲突 + QR 取景框冲突**：基础原生库（`russh-ffi <=4MB` + `ghostty-vt <=2.5MB` + `libtailscale <=12MB` = 18.5MB）叠加 `sqlite-bundled`（~1.8MB）+ 内置 ML Kit `17.3.0`（~4–5MB）+ 字体（~2MB）+ DEX（~3MB）会飙至 **~29–30 MB**；且 `play-services-code-scanner` 会拉起外部 Google Activity，**无法承载 `10-qr-pairing.png` 的内嵌取景框 + 底部 mDNS/Paste/Manual 玻璃卡片**。 | **GMS 与非 GMS 统一采用 CameraX `1.7.0` + 纯 Kotlin/Java ZXing `core`（~550 KB）**，移除内置 ML Kit 与外部扫码 Activity 分裂路径，一举解决包体积超标与内嵌 UI 冲突；`Geist` / `JetBrains Mono` 使用可变 TTF（Variable Font）；从 **Spike #5** 起即在 CI 持续追踪 `apkanalyzer` 预算。 |
| **C-07** | **P1** | **`@DemoScope` 排期过晚（Phase 2A）**：拖到 Phase 2A 会导致 Phase 1 的 Hosts/UI/Markdown/Terminal 被 Rust SSH 与真实 `herdr-core` 卡死。 | 将 **Metro `@DemoScope` + `FakeSessionBackend` + 确定性 Fixture 前移至 Phase 0（`WP-0.5` / `CF-1`）**；用户可见的 `"Try Demo"` 入口仍在 Phase 2A（`WP-2A.5`）对外开放。 |
| **C-08** | **P1** | **集中式 `NavKey` 合并冲突热点**：5 个业务模块共享 `:core:ui` 的 `NavKey` 定义，并发迭代极易冲突并引发 5 模块重编。 | 在 **CF-0** 一次性冻结覆盖全 17 页与模态页的 `@Serializable HedroidNavKey` 密封层次（`:core:ui/navigation/HedroidNavKey.kt`），键类型强制使用稳定值类型（`HostId(uuid)`、`PaneId`、`SessionId`），严禁进程内自增 `Int`。 |
| **C-09** | **P1** | **视觉 Token 与顶层导航不一致**：`ARCHITECTURE_PLAN.md` 未写入 Stitch 的 `Hedroid Dark` 色板与 `Geist` 字体；`Usage` / `GitHub` 顶层入口位置模糊；Stitch 设计稿底部栏仅 4 Tab（无 `GitHub`）且 `Settings` 在右上角。 | 锁定 **`Hedroid Dark`（`#0B0D10` / `#141820` / `#6366F1` + Emerald/Amber/Rose + `Geist` + `JetBrains Mono`）** 为默认主题（Dynamic Color 在 Settings 可选开启）。锁定 `NavigationSuiteScaffold`：**`Settings` 位置永不瞬移**（Compact 固定右上角 `⚙`，Medium/Expanded 固定 Rail/Drawer 底部）；Compact 底部栏为 **3 个常驻核心 Tab（`Agents`、`Terminals`、`Hosts`）+ 可独立开关的 `Usage` / `GitHub`（上限 5 项，符合 M3 规范）**；`Hosts` 图标在存在 Helper 更新时显示角标。 |
| **C-10** | **P1** | **`:feature:agent` 跨 4 阶段并发写冲突热点**：Chat、Composer、Terminal、Panels、Files、Preview 全挤在一个模块。 | 在 `:feature:agent` 内严格划分为 **6 个互不相交的子包**（`chat/`、`composer/`、`terminal/`、`panels/`、`files/`、`preview/`），通过 `CF-2` 冻结的 `AgentDetailSlot` 契约解耦。 |
| **C-11** | **P1** | **Phase 2A 与 2B 的 Tier-2 依赖环**：Phase 2A 交付 `Claude`/`Codex`/`Agy` 时，`:core:terminal`（`libghostty-vt`）要到 Phase 2B 才就绪。 | Phase 2A 绑定 `NoOpTerminalGridSnapshotSource`，3 个主力适配器先跑 **Tier-1 `.observe` 150ms 唤醒 + `WavyProgressIndicator`**；Phase 2B 无缝热替换为 `:core:terminal` 的真实 `libghostty-vt` 无头快照实现，`:engine:chat` 主干零修改。 |
| **C-12** | **P2** | **语音组件与 FGS 扩展缝缺位**：端侧 `SpeechRecognizer`、`sherpa-onnx` 未分配阶段；Phase 1 FGS 需为 Phase 4 Live Updates 预留插件口。 | 系统 `SpeechRecognizer` + 6 云端 ASR（含火山引擎 WS→WAV 降级）落 **Phase 2C**；按需下载 `sherpa-onnx` 落 **Phase 4**；Phase 1 `WP-1.6` 冻结 `ForegroundNotificationContentProvider` SPI，供 Phase 4 `WP-4.4` 零侵入接入 `HERDR-ACTIVITY:1` Live Updates。 |
| **C-13** | **P0** | **【原仓事实纠偏】`BlockedDialogKind` 实为 41 种（非 34 种）**：核验 `heeler-android` `BlockedDialog.swift`，在加入 `devin`（4）与 `droid`（7）后共 **41** 个 `CaseIterable` 枚举项（`pi`/`amp` 返回 `.none`），含 12 种 `DialogOptionRole` 与 `GenericDialogExcerpt` 兜底。 | 全文锁定 **41 种 `BlockedDialogKind`**：Phase 2A 先交付 `Claude`（9）+ `Codex`（7）+ `Agy`（5）共 **21 种**；Phase 2C 补齐剩余 **20 种**（`Droid` 7 + `Grok` 4 + `Devin` 4 + `OMP` 3 + `OpenCode` 2）。 |
| **C-14** | **P1** | **【原仓事实纠偏】`HostHelper` 为 9 枚举状态 / 74 文件；i18n 源为 4,982 键**：核验 `HostHelper.swift`（8 个 POSIX/生命周期态 + `unsupportedPlatform` 共 9 case）、`plugin/helper/manifest.json`（`0.5.25`，**74 个文件**，3 组折叠目录树）；4 个 `.xcstrings` 共 **4,982 键**（对比 Android 现有 318 键）。 | 严格按 9 状态机、74 文件 SHA-256 manifest 与 3 目录树预览实现 `HostHelper`；i18n 迁移脚本以全量 4,982 `.xcstrings` 键为源（Phase 0 落 `en` + `zh-Hans`，Phase 4 落 `zh-Hant` + `ja`）。 |

---

## 三、修正版 13+2 模块架构与并行文件写所有权矩阵

### 3.1 依赖倒置 DAG（严格零环、无跨层脏依赖）

```mermaid
flowchart TB
    subgraph Build["构建层 (Included Build)"]
        BL["build-logic\nAGP 9 约定插件 + 16KB ELF 门禁\n+ 制品 SHA-256 验签"]
    end

    subgraph Verify["压测与验证模块 (Test-Only)"]
        BM[":benchmark\nMacrobenchmark / Baseline Profiles\nSLO 自动验收"]
    end

    subgraph AppShell["应用壳层"]
        APP[":app\nMetro AppGraph / DemoAppGraph\nNav3 NavDisplay / NavigationSuiteScaffold\nspecialUse FGS / FCM / Glance"]
    end

    subgraph Features["5 个高内聚业务模块 (无 api/impl 拆分)"]
        FW[":feature:workspace\nagents/ terminals/ resume/ handoff/"]
        FA[":feature:agent (6 互斥子包)\nchat/ composer/ terminal/\npanels/ files/ preview/"]
        FC[":feature:code\ngit/ github/"]
        FH[":feature:hosts\nlist/ pairing/ wizard/ detail/ helper/"]
        FS[":feature:settings\nroot/ usage/ whatsnew/ diagnostics/"]
    end

    subgraph Core["4 个 Android 深度实现叶节点 (Metro @ContributesBinding)"]
        CSSH[":core:ssh\nSSH / SFTP / PortForward / mDNS\nTOFU / RouteRacer / Admission\nstep-ca TLS / Overlay / Helper"]
        CTERM[":core:terminal\n预编译 libghostty-vt v1.1 JNI\nCanvas / CJK 1:1 / IME / Kitty\nSemantics / JSON 配色"]
        CUI[":core:ui\nHedroid Dark Token / Fonts\nHedroidNavKey / 共享组件\nStreamingMarkdown / TerminalThumbnailStore"]
        CDATA[":core:data\nRoom3 (元数据+FTS5) + 私有文件缓存\nTink / Voice ASR / 24规则脱敏\nHERDR-NOTIFY & ACTIVITY 加解密"]
    end

    subgraph Engine["2 个纯 Kotlin JVM 引擎层 (零 Android SDK)"]
        EC[":engine:chat\n10 适配器 / PerChatStreamReducer\n41 Blocked / PreSendGate\nTier-2 无头网格草稿提取"]
        EP[":engine:protocol\n核心模型 / HostCapabilities / 全基础 SPI\nHerdrCore (+ Phase 4: Tui/Tmux/Rex)\nFakeSessionBackend + 20 份测试向量"]
    end

    subgraph Native["原生层 (仓内仅编译 Rust)"]
        NR[":native:russh-ffi\nRust russh + UniFFI + Gobley/cargo-ndk\nTokio AsyncFd 零拷贝接管 POSIX FD"]
    end

    APP --> FW & FA & FC & FH & FS
    APP --> CSSH & CTERM & CUI & CDATA
    FW & FA & FC & FH & FS --> CUI & EC & EP
    CSSH --> EP & NR
    CTERM --> EP & CUI
    CDATA --> EP & EC
    EC --> EP
    BM -.-> APP
```

> **关键瘦身点**：相较 v2 初版 Mermaid 图，移除了 `CTERM --> :engine:chat` 与全部 `Features --> :core:data` 边；业务模块仅依赖 `:core:ui` + `:engine:chat` + `:engine:protocol`，任意数据库/SSH/终端实现变更**不触发 5 个业务模块级联重编**。

### 3.2 8 轨互斥文件写所有权矩阵（零合并冲突并发）

| 并行轨道 | 独占写权限路径 | 只读依赖 | 严禁触碰 |
| :--- | :--- | :--- | :--- |
| **Track-Platform / Build** | `build-logic/`、`gradle/`、`settings.gradle.kts`、`:app/`（`di/`、`nav/`、`service/`、`push/`、`glance/`、`AndroidManifest.xml`） | 全仓（仅 Metro 装配） | 业务 UI 内部、Rust、引擎逻辑 |
| **Track-Native** | `:native:russh-ffi/`、`native-artifacts/` 构建与验签脚本 | `gradle/libs.versions.toml` | Kotlin UI、`:engine:*`、`:core:data` |
| **Track-Protocol / SSH** | `:engine:protocol/`、`:core:ssh/` | `:native:russh-ffi` UniFFI API | `:core:ui`、`:core:terminal`、`:feature:*` |
| **Track-Engine / Data** | `:engine:chat/`、`:core:data/` | `:engine:protocol` SPI | `:core:ui`、`:core:terminal`、`:core:ssh`、`:feature:*` |
| **Track-Terminal** | `:core:terminal/`、`:feature:agent/src/.../terminal/` | `:engine:protocol` SPI、`:core:ui` Token | `:feature:agent/{chat,composer,panels,files,preview}/`、`:engine:chat` |
| **Track-UI / Core** | `:core:ui/`（Token、字体、`HedroidNavKey`、`markdown/`、`components/`、`res/values*/strings_*.xml`） | `:engine:protocol` 模型 | `:core:ssh`、`:core:data`、`:feature:*` |
| **Track-UI / Features** *(8 子轨可完全并行)* | • **F-Workspace**: `:feature:workspace/{agents,terminals,resume,handoff}/`<br>• **F-Agent-Chat**: `:feature:agent/{chat,composer}/`<br>• **F-Agent-Panels**: `:feature:agent/panels/`<br>• **F-Agent-Files**: `:feature:agent/files/`<br>• **F-Agent-Preview**: `:feature:agent/preview/`<br>• **F-Code**: `:feature:code/{git,github}/`<br>• **F-Hosts**: `:feature:hosts/{list,pairing,wizard,detail,helper}/`<br>• **F-Settings**: `:feature:settings/{root,usage,whatsnew,diagnostics}/` | `:core:ui`、`:engine:protocol`、`:engine:chat` | 彼此子包、`:core:ssh`、`:core:data`、`:native:*` |
| **Track-Verify** | `:benchmark/`、`scripts/ci/`、Roborazzi 黄金基线（`src/test/snapshots/`）、E2E 测试 | 全仓只读 | 生产代码 |

### 3.3 4 个跨轨道共享文件防冲突铁律
1. **`gradle/libs.versions.toml` 与 `settings.gradle.kts`**：仅限 **Track-Platform** 在 `CF` 门禁窗口统一修改。
2. **`:core:ui/.../HedroidNavKey.kt`**：在 **CF-0** 一次性冻结全 17 页与模态页键，后续仅允许在 `CF` 门禁做增量追加。
3. **`:app/.../AppGraph.kt`**：**业务模块零改动**。每个实现模块与页面通过 **Metro `@ContributesBinding` / `@ContributesIntoSet`**（多绑定 `NavEntryProvider` 集合）自注册，彻底消灭中央路由注册表合并冲突。
4. **国际化资源 `strings.xml`**：按域拆分为 `strings_common.xml`、`strings_workspace.xml`、`strings_agent.xml`、`strings_code.xml`、`strings_hosts.xml`、`strings_settings.xml`（或下沉至各模块自带 `res/values*/strings.xml`），并全局开启 `HardcodedText` Lint 报错。

---

## 四、全应用 17 页 Stitch 设计稿工程规格、共享组件库与缺失二级页清单

统一视觉 Token（来自 `assets/f22383434bb54853ba64ee7324a02fb8`）：`#0B0D10` 画布、`#141820` 卡片、`1px` 细边线、`#6366F1` Indigo 主色、Emerald（运行/健康/新增）/ Amber（阻塞/警告/离线）/ Rose（危险/删除）语义色、`Geist`（可变 TTF，标题/正文）+ `JetBrains Mono`（可变 TTF，标签/代码）、`ROUND_FULL` 胶囊与 Expressive 大圆角。

### 4.1 全 17 页功能映射、交互状态与设计缺口纠偏矩阵

| 序号 / 设计图 | Screen ID | 归属模块 / 子包 | 阶段 / WP | 核心可见控件与必需交互态 | 审计发现的设计缺口与强制纠偏 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[01 Agent Chat](./design/01-agent-chat-streaming.png)** | `5fa846be2c524d0eadc18bc4812435d9` | `:feature:agent/chat/` & `composer/` + `:core:ui/markdown/` | Phase 2A (`WP-2A.4`) | 返回、标题/分支/模型、`Chat\|Terminal` 切换、`⋮`；用户气泡、可折叠 Thinking/Tool 时间线（`Thought for 6.4s`）、代码卡（语言/文件名/`Copy`）、GFM 表格、尾光标；Haze 状态胶囊（`Working`/`acceptEdits`/`+42 -18`）、Composer（`+`/输入/语音/`Stop □`⇄`Send ↑`）、底部 Agent 切换条；需含 `SmartFollowLatch`、`↓ 回到底部`、`Outcome Unknown`、离线 `Saved` 只读条、长按全文选择。 | • 明确底部切换条切换的是会话 Pane 还是 Harness，并在 IME 弹出时自动隐藏。<br>• `⋮` / 顶栏必须补齐 **Swarm/BgWork/Artifacts (`15`)、Host Files (`13`)、Port Preview (`14`)、会话切换器、Pinned Prompt Band** 入口。<br>• Composer 必须使用 `BasicTextField(TextFieldState)` 支持 1–6 行自适应。<br>• **文案红线**：设计稿示意文案提到 `TailRemender` 写入 `stableAst`，实际严禁将假围栏送入 `StreamingMarkdownState.append()`。 |
| **[02 Agents Console](./design/02-agents-console.png)** | `45f1061758294b93be37aafbcd9997df` | `:feature:workspace/agents/` | Phase 2A (`WP-2A.3`) | 标题、搜索、`+ New Agent`、右上角固定 `⚙`；筛选胶囊（`All`/`Blocked`/`Working`/`Done`）；5 态卡片（Blocked 琥珀左条+`Review`、Working `WavyProgressIndicator`+路由延迟胶囊、Working 分支胶囊、Done+Pinned、Offline）；左滑 Pin / 右滑 Close；空态（扫码/手动/引导/Try Demo）、全离线态、筛选空态。 | • 补齐 **Flat / By Host / By Workspace（嵌套 Linked Worktree）** 三视图切换、**Resume (`16`)** 入口、**Hand Off** 触发、**Host Issues** 浮标及 **Agent List Fields 3 级配置**渲染。<br>• 离线行必须显式展示 **`Saved` 徽标**（不只斜线云图标）。<br>• `GitHub` 入口按 **C-09** 通过 Settings 开关挂载到 `NavigationSuiteScaffold`。 |
| **[03 Blocked Approval](./design/03-blocked-approval.png)** | `1e9f009c385b4230b46820ffa27ec1ba` | `:feature:agent/composer/` + `:engine:chat/blocked/` | Phase 2A (`WP-2A.4`) / 2C (`WP-2C.2`) | 半透明遮罩 + Haze 决策 Sheet：琥珀盾标 + 操作类型/路径、内联 Unified Diff 卡片（双行号）、50/50 `Approve` / `Decline`、默认折叠的 `More Options`（权限升级防误触）、附言输入、`Open in Terminal`、`Esc`。 | • 补齐 **`PreSendGate` 冲突拦截横幅**（远程输入框有未发草稿时禁直接发键）。<br>• 仅画了 `Edit File`，PRD 锁定按 **C-13** 实现全部 **41 种 `BlockedDialogKind`** 模板（Bash/多页问答/Plan/Spec/Trust/`GenericDialogExcerpt`）。 |
| **[04 Native Terminal](./design/04-native-terminal.png)** | `75a8bc1229f4424eb096416585b6d8a8` | `:feature:agent/terminal/` + `:core:terminal/` | Phase 2B (`WP-2B.3`) | 返回、标题、延迟胶囊、`Chat\|Terminal` 切换；纯黑 `#0B0D10` Canvas（ASCII+CJK 1:1 居中）；悬浮 Haze Extra Keys（`Esc`/`Tab`/`⇧Tab`/`Ctrl`/`Alt`/方向/`↵`）；底栏（`Composer` 切换、粘贴、4 标签键盘、设置）；支持 `LastFrameCover`、双指缩放、粘贴审核、`PasswordFill`、点击 `localhost` 开 `14`、TalkBack Semantics。 | • **必须补充 `AgentInputMode.Composer` 默认态**（Agent 终端默认是 Composer 编排，一键切 `Direct Input`）及 `Direct Input` 下的 **Agent Switcher Bar**；切模式强制取消录音，点添加附件触发 `restoreComposerThen`。<br>• 副标题条 `libghostty-vt · aarch64` 应改为动态尺寸约束提示或输入时自动隐藏。<br>• 明确右上角 `Direct Input` 状态胶囊是否也可点击切换。 |
| **[05 New Agent Wizard](./design/05-new-agent-wizard.png)** | `1e82feb530f74b8599b695244be159c8` | `:feature:workspace/agents/` | Phase 2A (`WP-2A.3`) | `✕`/`New Agent`/`Launch`；5 组卡片：`HOST & SERVER`、`WORKSPACE`（含 `Browse Remote...`）、`Git Worktree`（开关/随机分支🎲/Base ref）、`CODING AGENT HARNESS`（芯片+`Launch Preset`）、`INITIAL PROMPT`；断连禁用 `Launch`、长 Prompt 暂存进度、非 Git 报错。 | • 补齐全部 **10 大原生 Harness**（设计稿仅画 5 个，缺 `OMP`/`Grok`/`Droid`/`Devin`/`Amp`），按主机已探测动态展示。<br>• 增加 **Herdr Templates** 选择。<br>• **Windows 门控**：选中原生 Windows 主机时隐藏 `Git Worktree` 卡片。 |
| **[06 Terminals Tab](./design/06-terminals-tab.png)** | `a84d843b8aa84ead852386ad19ed8fa3` | `:feature:workspace/terminals/` | Phase 2B (`WP-2B.4`) | 标题/搜索/`+ New`/`⚙`；`By Workspace \| By Host`；Host 筛选胶囊；分组卡片（运行中命令动态胶囊、延迟、会话数、`+ New Terminal`）；滑删关闭、空/离线态。 | • 明确归属 **`:feature:workspace/terminals/`**（**C-02**），补齐侧边终端缩略图抽屉（`TerminalThumbnailStore`）与 New Terminal 向导。<br>• `✎` 重命名按钮按后端能力门控（主要针对 `Rex` / 支持命名后端）。<br>• 统一卡片行与底部 `+ New Terminal` 布局（修正 Card 2 缺失）。 |
| **[07 Git Changes & Diff](./design/07-git-changes-diff.png)** | `c1e08a65ee9943d883d84d8ae24506af` | `:feature:code/git/` | Phase 3 (`WP-3.1`) | 返回/分支/分屏切换图标；`Changes \| History`；仓库头（`Worktree`/`ahead`/`behind`/增删/最新提交）；文件列表；Unified Diff 卡片；底部悬浮 Haze `Add file/line reference to Agent`；支持行选区、实时重载提示。 | • 补齐 **Staged / Untracked（可展开目录）** 分组、**部分暂存圆点**、**词级高亮**、**`Load More`**、**Side-by-Side Diff**、**Commit History & Detail**。<br>• **修正语义错误**：`Unstaged` 中的新增未跟踪文件应标 `U`/`?` 而非 `A`（`A` 仅用于 Staged）。<br>• **Windows 门控**：Windows 主机隐藏 Changes 入口。 |
| **[08 Hosts Tab](./design/08-hosts-tab.png)** | `ae61d27740eb4023b0c8fd02f34a72e6` | `:feature:hosts/list/` | Phase 1 (`WP-1.5`) | 标题/拖拽排序`⇅`/`QR Pair`/`+ Add`/`⚙`；批量 Helper 更新横幅；`CONNECTED`/`OFFLINE` 分组（活跃/备用路由芯片、后端徽标、CPU/RAM 进度条、`Retry`）；空态、TOFU 变更强阻断、`catalogUnreadable` 非破坏恢复卡。 | • **底部导航 `Hosts` 图标须补充 Helper 更新角标**（设计稿遗漏）。<br>• 补齐 **Phase 4 路由徽标**（`ZeroTier` / `EasyTier` / `ProxyJump`）及 **3 步手动添加向导** / **Setup Guide** 子页面。 |
| **[09 Host Detail & Helper](./design/09-host-detail-helper.png)** | `4e44f01c44ec4c97ba7edeb0883ecaa8` | `:feature:hosts/detail/` & `helper/` | Phase 1 (`WP-1.5`) / Phase 3 (`WP-3.6`) | 返回/名/`Reconnect`/`⋮`；4 张卡片：`MULTI-ROUTE STATUS`、`SERVERS`（开关+`Scan Again`）、`HOST HELPER`（状态胶囊/`Files This Writes`/`Repair`/`Update`）、`SECURITY`（TOFU 指纹/复制公钥）。 | • 补齐 **Saved Machines、Multi-Route/ProxyJump 编辑、Host Key 显式更换、SSH 认证/`step-ca`/ECDSA P-256、每主机 `Agent List Fields`**。<br>• **阶段门控**：Phase 1–3 仅开放 `herdr-core` 开关，`herdr-tui`/`tmux`/`Rex` 在 Phase 4 解锁。<br>• **Windows 门控**：隐藏 `HOST HELPER` 卡片；Helper 按 **C-14** 实现 **9 状态机 + 74 文件 3 目录树预览**。 |
| **[10 QR Pairing](./design/10-qr-pairing.png)** | `9f39d3bab3234b85ac4710b9f7606285` | `:feature:hosts/pairing/` | Phase 1 (`WP-1.5`) | `✕`/`Scan to Pair`/闪光灯；全屏取景框（Indigo 四角框）；`npx heeler-pair@latest` 指引；底部玻璃卡片（mDNS 在线发现/`Paste Pairing Code`/`Add Host Manually`/`Setup Guide`）；相机权限拒止仍可用后 3 项。 | • **C-06 终裁**：放弃外部 GMS Activity，统一使用 **CameraX `1.7.0` + ZXing `core`** 内嵌取景，兼容无 GMS 且压控 25 MB。<br>• 补齐 **v2 运行 launcher 前强制确认、exit `126`/`127` 恢复、`SSH-2.0-Tailscale` 横幅拦截弹窗、TOFU 确认弹窗**。<br>• 修复 mDNS 文本截断，并在 Setup Guide 注明 Windows 不支持 QR 配对。 |
| **[11 Usage Dashboard](./design/11-usage-dashboard.png)** | `f380869f999b485091cfb557ee575dc1` | `:feature:settings/usage/` | Phase 4 (`WP-4.3`) | `Usage`/主机筛选/`⚙`；`Est. Cost\|Tokens`、`Today`/`7d`/`30d`；Hero 卡（重置日+未计价 Token 说明）；横向 `Host Limits`（按主机隔离）；Vico 3.4 柱状图 + 30 天热力图；离线缓存横幅。 | • **补齐 Claude Code Limits 默认关闭开关 + 非官方 `get_usage` 声明与 macOS 钥匙串说明**（严禁默认开启，严禁跨主机求和）。<br>• 补齐多账号后缀与多账号目录发现引导。<br>• 提高 `7 Days` 选中态对比度。 |
| **[12 GitHub PR Detail](./design/12-github-pr-detail.png)** | `933e509bcd7e4894b46099dd0a9e4f5e` | `:feature:code/github/` | Phase 4 (`WP-4.3`) | 仓库/PR#/`via host`/`⋮`；`Open` 徽标、分支、3 列概览（`Checks`/`Review`/`Diff`）；Markdown 描述；Reviewer 评论与内嵌代码、折叠已解决评论；底栏评论按钮 + `Send to Agent...`。 | • 补齐 **GitHub Tab 根列表页（PR/Issue + 筛选 + 速率倒计时 + `gh` 缺失/未登录终端引导）** 与 **Issue Detail 页**。<br>• 补齐 **Approve / Merge（策略选择）/ Close** 写操作与确认弹窗。<br>• 修复 `Diff` 列异常换行及评论内代码横向溢出（加横向滚动+复制）。 |
| **[13 Host Files & Preview](./design/13-host-files-preview.png)** | `fc393872f51e41b1b4afe285addcd83f` | `:feature:agent/files/` | Phase 3 (`WP-3.2`) | 返回/主机路径/搜索/排序与隐藏文件；面包屑+`Agent Directory` 快捷跳；只读 SFTP 列表（最近变更绿点）；代码预览；底栏 `Add Path to Message` + `Share`；500 MB 引用计数缓存。 | • **`Source \| Rendered` 仅在可渲染格式（如 Markdown）显示**，不在 `.kt` 上出现。<br>• 手机紧凑屏拆分列表与全屏预览路由（平板/折叠屏走 `ListDetailSceneStrategy` 双栏）。<br>• 补齐 **图片（20 MiB 上限缩放）/音视频（`Media3`）/二进制超限/离线缓存徽标**。 |
| **[14 Port Preview](./design/14-port-preview.png)** | `1efe25d05f4140f7aebff04e7e8cec15` | `:feature:agent/preview/` | Phase 3 (`WP-3.3`) | `✕`/前进/后退/刷新/地址栏/桌面&移动切换；监听端口胶囊；回环 SSH 隧道 WebView；底栏 Haze `Send Screenshot to Agent` + `Copy URL`。 | • **优化顶栏触控目标 `>= 48dp`**（避免地址栏被严重截断），为桌面/移动图标加明确激活态。<br>• 补齐 **断线重连 Haze 遮罩、类型化错误引导（`ECONNREFUSED`/8 转发上限/5xx/HTTPS 证书）与手动输入端口**。<br>• 截图直发前若 Agent 处于 `DirectInput` 则自动调用 `restoreComposerThen`。 |
| **[15 Swarm / Artifacts Sheet](./design/15-swarm-artifacts-sheet.png)** | `242d575602a44f24a981091b2bab2061` | `:feature:agent/panels/` | Phase 3 (`WP-3.4`) | Haze 背景模糊底板 + Modal Sheet：3 标签（`Swarm` / `Background` / `Artifacts`）；Swarm 统计胶囊与 tag 筛选；Worker 卡片跳只读子会话转录；`Dismiss`。 | • 补齐 **`Background`（1s 计时/子会话/Droid 停止）** 与 **`Artifacts`（全屏预览/复制/分享）** 两页及子会话转录详情页。<br>• 明确 **`Steps`** 锚定于 Chat 内联折叠时间线（不混入 3-tab Sheet）。<br>• 修复 `0 Stall...` 芯片裁切（改为可横向滑动渐变或简短标签）。 |
| **[16 Resume Conversation](./design/16-resume-conversation.png)** | `cf61eee458fb4d00aed017ee251a3d15` | `:feature:workspace/resume/` | Phase 3 (`WP-3.5`) | 返回/标题/Host 选择器；搜索；Program 筛选胶囊；按目录分组（运行中绿标直跳 `Open in Agent`；折叠/展开 2 轮摘要 + `▶ Resume Session`）；懒加载标题与骨架屏。 | • 点击摘要卡片必须可打开**完整只读历史预览页**（支撑 48 轮等长会话审查）。<br>• 修正顶栏标题与 Host 胶囊双行换行（锁定单行省略号）。<br>• Program 筛选条动态枚举全部支持恢复的原生适配器。 |
| **[17 Settings Root](./design/17-settings-root.png)** | `e5dfd457a5e54d9a8e5b7f487e6580a4` | `:feature:settings/root/` | Phase 2C (`WP-2C.4`) | 返回/`Settings`/`⋮`；`What's New` 横幅；4 分组（Appearance & Experience、AI & Input、Connections & Security、System），含动态副标题与 `Usage & GitHub Tabs` 开关；`biometric-compose` 敏感锁。 | • **修复 `Usage & GitHub Tabs` 右侧 Switch 裁切及文案截断**；将开关拆分为独立 `Usage Tab` 与 `GitHub Tab`（对齐 **C-09**）。<br>• **补齐遗漏入口**：`Snippets Catalog`、`Chat & Terminal`（触觉/默认输入模式/字号）、**国产 ROM 电池白名单引导**、`Demo Mode` 切换。<br>• `SSH Identity` 必须诚实披露 Keystore/StrongBox Tink KEK + 内存 zeroized Ed25519 边界及可选硬件 ECDSA P-256；Phase 4 功能做阶段门控显示。 |

### 4.2 `:core:ui` 共享组件库（12 个跨页面核心原语）
1. `HedroidNavigationScaffold`（`NavigationSuiteScaffold` + `FoldingFeature` + 固定 `Settings` + `Hosts` 更新角标）
2. `StatusOrb` & `HealthBadge`（Emerald / Amber / Rose / Muted 8dp 呼吸/静态指示）
3. `RouteLatencyPill`（`LAN 4ms · In Use` / `Tailscale 18ms` / Phase 4 `ZeroTier` / `EasyTier` / `ProxyJump`）
4. `DiffStatBadge`（等宽紧凑 `+N` Emerald / `-M` Rose）
5. `SegmentedPillToggle`（`Chat|Terminal`、`By Workspace|By Host`、`Changes|History`、`Source|Rendered`）
6. `FilterChipBar`（横滑/换行胶囊，含计数角标与状态点）
7. `HazeFloatingContainer`（`Haze 2.3` API 33+ AGSL 折射玻璃，低版本平滑降级，1px 边线）
8. `CodeBlockCard` & `DiffHunkCard`（`#0F1218` 底、`JetBrains Mono`、`@@` 头、双行号槽、横滑、Copy 反馈）
9. `HedroidSectionCard`（`#141820` 卡片、1px 细边线、大写 Overline 头、内部分割线）
10. `WavyProgressIndicator` & `MetricProgressBar`（M3 Expressive 正弦波 + 线性 CPU/RAM 条）
11. `GitBranchChip` & `ToolCallChip`（等宽圆角图标芯片，含 `+N -M`）
12. `PrimaryPillButton` & `OutlinedPillButton`（`ROUND_FULL`，Indigo / Amber / Rose-Outline / Neutral）

### 4.3 无独立 Stitch 图但 PRD 必交付的二级/模态页面清单
- **`:app`**：平板/折叠屏 `ListDetailSceneStrategy` 双栏壳层与铰链悬停态、首次启动 Onboarding（Try Demo / 扫码 / 手动 / 引导）、全局 `keyboard-interactive` 2FA 弹窗（115s 倒计时，含跳板机）、全局 TOFU 首信/变更强阻断弹窗、前台当前 Agent 静默顶栏横幅、Android 16/17 Live Updates（`ProgressStyle` / `SEMANTIC_STYLE_*`）、Glance Usage/Limits 桌面小组件。
- **`:feature:workspace`**：空态/全离线/筛选空态/Demo 横幅、Host Issues 浮标 Sheet、Hand Off Sheet（`Take Over` / `Second Opinion` 只预填不自发）、远程目录选择器、Launch Presets & Herdr Templates 选择器、Resume 完整历史只读预览页、New Terminal 向导、Rex Workspace 重命名弹窗、侧边终端缩略图抽屉。
- **`:feature:agent`**：会话切换与歧义候选 Picker、41 种 Blocked 模板（含折叠 `More Options` 与 `PreSendGate` 冲突横幅）、`Outcome Unknown` 断连恢复条、附件选择与暂存托盘（图/视频/连拍 ≤10/64 MiB & 8 MiB/EXIF 剥离）、`/` Skills 补全与 Snippets 速插、`/`!` 命令态、语音录制 Sheet（2 分钟上限/重试缓存/麦克风切换）+ **域名级语音隐私授权弹窗（`Send Recordings to <host>?`）**、Background Work / Artifacts / 子会话转录页、4 标签 `TerminalKeysKeyboard`、多行粘贴审核弹窗、`PasswordFill`、终端尺寸约束提示条、全屏 `Select Text` 弹窗、Host Files 多格式全屏预览（图/音视频/Markdown/二进制）、Port Preview 断线遮罩/错误引导/自定义端口 Sheet。
- **`:feature:code`**：GitHub 根列表页（PR/Issue/筛选/速率倒计时/`gh` 引导/离线横幅）、Issue Detail、PR 写操作确认弹窗、Side-by-Side Diff 视图、Commit History 列表与 Commit Detail。
- **`:feature:hosts`**：3 步手动添加主机向导（mDNS/多路由/ProxyJump/认证/预检与丰富失败恢复）、粘贴配对码弹窗、v2 launcher 强制确认与 exit `126`/`127` 恢复、Tailscale SSH 横幅警告、Host Helper **3 文件夹“将写入的文件”预览**与 9 状态健康页、`HeelerPluginFeature`（9 功能）版本矩阵、批量更新弹窗、多路由/Saved Machines/Host Key 更换、非破坏性 `catalogUnreadable` 恢复卡、Setup Guide。
- **`:feature:settings`**：What's New 轮播（尊重 `Reduce Motion`）、Theme & Colors（Dynamic Color + 4–6 UI 主题 + 30 JSON 终端配色）、Agent List Fields 3 级编辑器、Language（`LocaleManager`）、Agents & Accounts（多账号发现 + Claude 限额开关与免责）、Snippets 全局有序管理器（含 `catalogUnreadable`）、Voice Input（6 云端+端侧+关键词/Prompt+ElevenLabs 付费开关+Custom 字段+授权域名列表+麦克风）、Overlay Networks、SSH Identity（诚实 KEK 披露 + 可选硬件 ECDSA P-256 + `step-ca`）、Notifications & Live Updates（+ 国产 ROM 电池白名单向导 + 无 GMS 降级说明）、Storage & Caches、Diagnostics & Logs（500 条 + `ApplicationExitInfo` + 24 规则脱敏导出）、About & Licenses（含 MIT `libghostty-vt` 与 LGPL-3.0 `libeasytier.so` 可替换声明）、Usage 重置日/未计价说明弹窗。

---

## 五、原仓库核心协议、适配器、安全与测试向量硬契约

> 本节全部字段、枚举、正则与计数均核验自 `/Users/fanlz/Projects/NanoBoom/heeler-android` 源码，实现时零猜测。

### 5.1 20 份 `plugin/test-vectors/*.json` 直接导入清单

| 文件名 | 规模 / 用例数 | 验证内容 | 导入阶段 |
| :--- | :--- | :--- | :--- |
| `plugin-version-v1.json` | 448 B | 随包 `herdr-tui` 插件版本锁定（`0.14.0`） | Phase 0 (`WP-0.5`) |
| `host-helper-version-v1.json` | 455 B | 随包 Host Helper 版本锁定（`0.5.25`） | Phase 0 (`WP-0.5`) |
| `push-token-v1.json` | `accepted`(5) / `rejected`(7) | Relay 与注册推送 Token 正则校验 | Phase 0/4 |
| `notification-payload-v1.json` | `valid`(8) / `invalid`(18) | `HERDR-NOTIFY:1` AES-256-GCM 封包/解包 | Phase 0/4 |
| `live-activity-content-v1.json` | `valid`(10) / `invalid`(8) | `HERDR-ACTIVITY:1` AES-256-GCM 封包/解包 | Phase 0/4 |
| `herdr-core-frames-v1.json` | `hello`(3)/`frames`(10)/`exchanges`(3)/`errors`(4)/`events`(19)/`eventFrames`(2) | POSIX `herdr-core` 9B 帧、RPC 与事件 | Phase 1 (`WP-1.3`) |
| `herdr-core-frames-windows-v1.json` | `hello`(3)/`exchanges`(2)/`frames`(10)/`errors`(2)/`events`(12)/`eventFrames`(2) | 原生 Windows `herdr-core connect` 帧 | Phase 1 (`WP-1.3`) |
| `herdr-core-agent-rule-v1.json` | `apps`(8) / `cases`(172) | `HerdrCoreAgentRule` 代理分类与 OSC 7501 | Phase 1 (`WP-1.3`) |
| `herdr-core-session-names-v1.json` | `cases`(29) | `HC_SESSION` 规范化与拒绝规则 | Phase 1 (`WP-1.3`) |
| `herdr-core-turn-end-v1.json` | `doneReporters`(7) / `cases`(38) | 逐设备 turn-end 与 `Done` 推导 | Phase 1/2A |
| `herdr-core-seen-mark-v1.json` | `files`(3)/`unreadable`(4)/`done`(9) | Seen-mark SFTP 文件与 `Done` 清除 | Phase 1/2A |
| `pairing-code-v1.json` | `valid`(4) / `invalid`(17) | Pairing Code v1 | Phase 1 (`WP-1.5`) |
| `pairing-code-v2.json` | `valid`(6) / `invalid`(15) | Pairing Code v2（`sock` / `herdr` 端点） | Phase 1 (`WP-1.5`) |
| `pairing-code-v3.json` | `valid`(5) / `invalid`(10) | Pairing Code v3（纯机器码 `heeler-pair`） | Phase 1 (`WP-1.5`) |
| `notification-session-v1.json` | `names`(19)/`derivation`(21)/`delivery`(8) | Session 级通知注册匹配规则 | Phase 1/4 |
| `tmux-input-v1.json` | `keys`(71)/`runs`(36)/`literal`(36)/`pastes`(32)/`oneShot`(10) | `tmux` 按键/扩展键/粘贴编码 | Phase 4 (`WP-4.1`) |
| `tmux-heeler-status-v1.json` | `doneReporters`(7)/`values`(6)/`writes`(12)/`reads`(15) | `@heeler-status` 与 OSC 7501 续接 | Phase 4 (`WP-4.1`) |
| `claude-code-hooks-v1.json` | `commands`(2) / `entries`(10) | Claude Code `settings.json` hook 注入 | Phase 2A (`WP-2A.2`) |
| `sidebar-layout-v1.json` | `valid`(25) / `invalid`(52) | `sidebar.json` 3 级列表字段校验 | Phase 2A (`WP-2A.3`) |
| `usage-v1.json` | `scan`(5) / `programs`(5) | Usage 快照与计价 schema | Phase 4 (`WP-4.3`) |

> 同步复用参考脚本与表：`plugin/helper/shared/usage/pricing.json`、`android/testhost/usage-fixture.py`、`scripts/test-tmux-ssh-fixture.py`、`scripts/testdata/gate-2f50170.log`。

### 5.2 `herdr-core` 线协议与四大后端边界对比
- **Pre-frame 握手**（单行 JSON-RPC 2.0，上限 `1 MiB`）：
  - 客户端发送：`{"jsonrpc":"2.0","id":"hello","method":"hello","params":{"generation":1,"framed":true}}\n`（**禁止**含 `"core"` 字段）。
  - 服务端须返回 `generation: 1`、`framed: true`、非空 `core.id`、`version` 及含 `{"framed","attach","events","status"}` 的 `features`，否则抛 `HerdrCoreUpdateRequired`（`error.data.kind ∈ {"needs_framed","unknown_method","unsupported_generation"}` 亦触发）。
- **9 字节小端帧头**：`[channel:u32 LE][kind:u8][length:u32 LE]`（`channel 0` 为 RPC；`>0` 为复用流，上限 `64` 未认领通道；`length <= 16 MiB`，超限永久毒化解码器）。
  - `kind`：`0=data`、`1=credit`（exact 4B `u32 LE`）、`2=close`（0B）、`3=resize`（4B: `cols:u16 LE + rows:u16 LE`, 均 `>=1`）、`4=focus`（1B: `1/0`）、`5=facts`（JSON `display`: `fg/bg/cursor/cell:[w,h]`）。
- **信用流控**：初始 `initialCredit = 256 KiB`；读入 `DATA` 减扣，`< 0` 立即断链；`events.subscribe` 读后即还，`terminal.attach` 仅在 UI 消费后归还（`50ms` 批量或 `< 128 KiB` 立即刷出）。
- **Channel 0 核心 RPC**：`server.status`、`events.subscribe`、`terminal.{attach,run,get,read,label,interrupt,kill,put}`（`run` 超时 20s / 模板 50s；`read` 支持 `screen|history|stitched`；`put` 为 Windows 专用单次链路）、`templates.list`、`doc.get`、`file.write`。写操作帧一旦写入发送端，超时/断链即抛 `coreMutationOutcomeUnknown` **绝不重试**；本地拒绝含 `"/"` 或空的联邦地址。
- **`events.subscribe` 事件流**：初始返回 `HerdrCoreSnapshot { seq, terminals, channel }`；按单调 `seq > cursor.sequence` 去重；通知 `method` 为 `"heartbeat"` / `"missed"`（全量重置）/ `"event"`；**13 种线协议事件**：`created`、`restarted`、`size`、`title`、`foreground`、`status`、`turn`、`labels`、`keep`、`lost`、`finished`、`removed`、`doc`（非致命 `.unknown`，256 容量溢出转 `.dropped` 触发重同步）。
- **OSC 7501 状态映射**：`idle`/`done → .idle`（`Done` 由逐设备 `HerdrCoreTurnState` + seen-mark 追踪）、`working → .working`、`blocked → .blocked`、`error → .error`；**特例规范化**：`app == "antigravity"` 且 `state == "blocked"`、`kind ∈ {"permission", nil}`、`msg == "Approve plan"` → 归一化为 `"done"`。
  - **8 个 `reportedApps`**：`claude-code→claude`、`codex→codex`、`droid→droid`、`opencode→opencode`、`pi→pi`、`omp→omp`、`grok-build→grok`、`antigravity→agy`。
  - **7 个 `doneReporters`**（`idle` 不结束 turn）：`claude-code`、`codex`、`pi`、`omp`、`grok-build`、`droid`、`antigravity`。
- **`.observe` 只读语义**：`herdr-core` 在 `terminal.attach` 设 `"observe": true`（仅 `!surfaceHasHistory` 时拉 `history: 10000`）；`tmux` 立即发送 `refresh-client -f ignore-size` 防改变共享窗口尺寸。

| 维度 | `herdr-core` (Phase 1–3) | `herdr-tui` (Phase 4) | `tmux` (Phase 4) | `rex` (Phase 4) |
| :--- | :--- | :--- | :--- | :--- |
| **传输协议** | 9B 二进制帧 + JSON-RPC 2.0（Unix Socket / Win exec） | 每连接一请求 NDJSON v17–22（无 `jsonrpc`）+ 独立事件流 | `tmux -CC` 控制模式 exec | WS `/api/control`（`rex.control.v1`, rev `12..24`, hello `<=511B`）+ 数据 WS |
| **Resize / 接管** | 多端共存（`takeOver=false`, `retainsHiddenTerminals=true`） | 单端尺寸锁（`takeOver=true`, 隐藏即 detach） | 隐藏/observe 发 `ignore-size` | 单流 + 显式 `own_block`/`disown_block` |
| **主机配套组件** | Host Helper（POSIX） | Heeler Plugin `0.4.0–0.14.0`（POSIX） | Host Helper + `@heeler-status` + Claude hooks | Host Helper `>=0.5.14`（POSIX） |

### 5.3 10 大 `ChatAgentAdapter`、12 行类型、41 种 `BlockedDialogKind` 与状态机

| # | `ChatProgram` | Windows 支持 | Tier-2 网格草稿 | 关键适配器标记 |
| :-: | :--- | :-: | :-: | :--- |
| 1 | `claude` | **是** | **是** | JSONL tail (`4 MiB`), `pastedImageEcho`, `promotesBackgroundWorkToWorking` |
| 2 | `codex` | 否 | **是** | JSONL tail (`4 MiB`), `wantsFirstLine` (`session_meta`) |
| 3 | `pi` | **是** | 否 | `wantsFirstLine`, `joinsCachedHistory=false`, `echoesByEntry=true` |
| 4 | `omp` | **是** | 否 | 复用 `PiTranscriptReducer(.omp)` |
| 5 | `grok` | **是** | 否 | `mayRefillInputBoxAfterSend=true`（Ctrl+S 草稿恢复） |
| 6 | `opencode` | 否 | 否 | SQLite 记录源, `joinsCachedHistory=false`, `echoesByEntry=true` |
| 7 | `agy` | 否 | **是** | `promotesBackgroundWorkToWorking=true` |
| 8 | `amp` | 否 | 否 | `joinsCachedHistory=false`, `echoesByEntry=true`（需 `offersAmpPlugin`） |
| 9 | `droid` | 否 | 否 | `wantsFirstLine`, `joinsCachedHistory=false`, `pinsComposerToSession=true` |
| 10 | `devin` | 否 | 否 | `joinsCachedHistory=false`, `pinsComposerToSession=true` |

> **Tier-2 无头网格提取（仅 `claude`/`codex`/`agy`）**：基于 `:core:terminal` 的 `libghostty-vt` 快照（alt-screen 跳过并返 `.uncertain`），滚动不变 FNV-1a `segmentID`，450ms `.uncertain` 宽限，350ms 防回缩，交接重叠度 `handoffOverlapScore >= 0.75`；**严禁冒充原始 Markdown 送入 `StreamingMarkdownState`**。

- **12 种 `ChatRow.Content` 行类型**：`user`、`assistant`、`reasoning`、`tool`、`plan`、`questions`、`notice`、`divider`、`pending`（10 态：`sending` / `sent` / `queued` / `unconfirmed` / `outcomeUnknown` / `failed` / `notDelivered` / `discarded` / `refused` / `misdirected`）、`olderHistory`、`turnHeader`、`toolGroup`。
- **41 种 `BlockedDialogKind`（C-13 纠偏锁定；`pi`/`amp` 为 `.none`）**：
  - **Workspace Trust (5)**：`claudeWorkspaceTrust`、`codexWorkspaceTrust`、`agyWorkspaceTrust`、`devinWorkspaceTrust`、`droidWorkspaceTrust`
  - **Tool / File / Net Permission (16)**：`claudeBash`、`claudeFileEdit`、`claudeFileCreate`、`claudeFileRead`、`claudeFetch`、`codexExec`、`codexPatch`、`codexNetwork`、`ompApproval`、`grokPermission`、`openCodePermission`、`agyCommand`、`agyFileEdit`、`agyFileCreate`、`devinPermission`、`droidPermission`
  - **Questions & Review (13)**：`claudeQuestion`、`claudeQuestionReview`、`codexQuestion`、`codexAsyncCollapsed`、`codexAsyncQuestion`、`ompQuestion`、`ompQuestionReview`、`grokQuestion`、`openCodeQuestion`、`agyQuestion`、`devinQuestion`、`droidQuestion`、`droidQuestionReview`
  - **Plans & Specs (5)**：`claudePlan`、`devinPlan`、`droidSpec`、`droidSpecAutonomy`、`droidSpecFeedback`
  - **Turn Control / Fork (2)**：`grokCancelTurn`、`grokFork`
  - 含 **12 种 `DialogOptionRole`**（`approve`、`approvePersistent`、`approveModeSwitch`、`decline`、`answer`、`otherText`、`chat`、`next`、`submit`、`cancel`、`trust`、`exitProgram`）与未识别对话框兜底 `GenericDialogExcerpt`。
- **`PreSendGate` / `DeliveryCheck` / `AgentInputMode`**：
  - `activity == .blocked` 恒返回 `.holdBlocked`；仅 `InputBoxState.empty` 返回 `.send`；其余 7 态（`text`、`shellMode`、`disabled`、`overlay`、`dialog`、`noComposer`、`unknown`）返回 `.hold`（永不清空非空输入框）。
  - `DeliveryCheck`：3s 首判 / 4s 确认 `.notDelivered`；`ClaudeImagePaste` 等输入框离开 `.empty`（最长 `1500ms`，每 `50ms` 轮询）。
  - `AgentInputMode`：`composer`（默认）| `direct`（持久化 key `"agent-input-mode"`）；切入 `direct`、离开 Agent 或被 Blocked 卡替代时强制取消活跃录音。

### 5.4 `HostHelper`、`HeelerPluginFeature`（9 功能）与 `HostCapabilities`
- **9 个 `HeelerPluginFeature`（`herdr-tui` POSIX，随包 `0.14.0`）**：`sidebarFields` (`0.4.0`)、`liveActivityUpdates` (`0.4.0`)、`liveActivityRows` (`0.5.0`)、`sessionScopedNotifications` (`0.6.0`)、`usage` (`0.7.0`)、`claudeAccounts` (`0.8.0`)、`codexAccounts` (`0.9.0`)、`antigravityUsage` (`0.10.0`)、`dailyUsageBreakdowns` (`0.11.0`)。
- **`HostHelper`（随包 `0.5.25`，Node `>= 20`，74 文件 `manifest.json`）**：
  - **9 个 `HostHelperStatus` 枚举态（C-14）**：`notInstalled`、`installed(version, updateAvailable)`、`newer(version)`（禁降级覆盖）、`damaged`、`nodeMissing(tooOld?)`、`lingerOff`、`serviceNodeGone`、`serviceFailed(health?)`、`unsupportedPlatform(nativeWindows | other | noSystemd)`。
  - **健康探测**：Linux `systemd` 看 `activeState ∈ {"active","activating","reloading"}`；macOS `launchd` 须间隔 `>10s` 双次 `launchctl print` 同 `pid` 处于 `running`（exit `113` 触发静默 `launchctl bootstrap`）。
  - **3 组安装预览目录树**：`Helper`（`<dataHome>/heeler/host-helper/app/*` + `installed.json`）、`systemd Unit / LaunchAgent`、`Pi & Oh My Pi`（`~/.pi/agent/extensions/heeler-session.js` 与 `~/.omp/...`）。
- **`HostCapabilities` 门控要点（POSIX vs 原生 Windows `herdr-core`）**：Windows 禁 `worktrees`、`offersConversationSwitch`、`hostScripts`（Changes/Skills）、QR 配对、Host Helper、通知与 Usage；附件上限 **64 MiB POSIX（SFTP `.part` 原子重命名）/ 8 MiB Windows（`terminal.put` + 保留设备名清洗）**；Chat 适配器 **10 vs 4（`claude, grok, pi, omp`）**；SSH 信道总预算 **18 vs 9（后台 8）**。

### 5.5 安全、24 规则脱敏、双分发推送、语音 ASR 与 i18n 源表
- **`SSHDiagnosticRedactor`（500 条环形缓冲，单条截断 `2048` / JSON `16384`）**：9 类共 **24 条规则**：命令预算泄漏（1）、PEM/OpenSSH 公钥（2）、URL（1）、SSH 端点/Overlay/Socket（4）、Auth Header 与 KV 秘钥（2）、GitHub/Tailscale/OpenAI/Anthropic/JWT Token（5）、`user@host`（1，排除 `@openssh.com`）、IPv4/IPv6（4）、POSIX/Windows 路径（4）。
- **双独立 AAD 密封信封（`{"v":1,"kid":"<b64url>","n":"<b64url>","ct":"<b64url>"}`，AES-256-GCM，12B nonce + 16B tag）**：
  - `HERDR-NOTIFY:1`：必填 `pane`、`kind`、`status`、`ts`；可选 `project`/`title`/`tab`/`directory`。
  - `HERDR-ACTIVITY:1`：`{ v:1, host, agents[<=5] }`（含 `pane`/`kind`/`status`/`name?`/`workspace?`/`title?`/`rows?`）。
  - **双分发 Relay（`POST /push`）**：Token 正则 `/^[0-9a-f]{16,1024}$/`，`env ∈ {"production","sandbox"}`；请求上限 `8192B`、APNs 载荷上限 `4096B`；限流 `120/min/IP`、`60/min/token`；Live Activity 校验 `counts`（0..999）与 `stale_date > timestamp`；`410`/`UNREGISTERED` 触发远端 Token 自动清理；默认 notification session 为 `""`（严禁 `"default"`）。
- **Voice ASR（端侧 `SpeechRecognizer` + 6 云端，按域名弹窗授权，2 分钟上限 + 重试缓存）**：
  - `openai`（`gpt-transcribe`）、`deepinfra`（`Qwen/Qwen3-ASR-1.7B`）、`elevenlabs`（`scribe_v3`，付费 `keyterms` 开关）、`siliconflow-cn`（`Qwen/Qwen3-ASR-1.7B`）、`volcengine`（`volc.seedasr.sauc.duration`）、`custom`（用户 `https://` URL）。
  - **火山引擎 Doubao 2.0 二进制 WS 帧**：4B 帧头 `[0x11, (kind<<4)|flags, ser<<4, 0x00]` + 大端 `Int32 seq`（末帧 `flags=0b0011` 且 **`-seq`**）+ `UInt32 len` + payload；16kHz/16-bit/单声道，**6400B / 200ms** 分片；`bigmodel_async` 热词 `<=100` 字（报错 `45000002` 映射 `.emptyTranscript`）；断连且时长达标时自动拿留存 WAV 降级上传 `bigmodel_nostream`（握手/流收尾 10s，批处理 90s）。
- **i18n 迁移源库存（合计 4,982 iOS 键 vs 318 Android 键）**：
  - `Sources/Heeler/Resources/Localizable.xcstrings`：**4,873 键**（`zh-Hans` 4,832 / `ja` 4,219 / `zh-Hant` 4,219）
  - `Sources/HeelerWidgets/Resources/Localizable.xcstrings`：**95 键**
  - `Sources/HeelerNotificationService/Resources/Localizable.xcstrings`：**9 键**
  - `Sources/Heeler/Resources/InfoPlist.xcstrings`：**5 键**
  - 一次性脚本转换 `%@`/`%lld` 占位符并清洗 *iPhone / Keychain / Dynamic Island / Universal Clipboard*；Phase 0 落 `en` + `zh-Hans` + `HardcodedText` Lint；Phase 4 补齐 `zh-Hant` + `ja`。

---

## 六、五道接口冻结门禁（Contract Freeze Gates）

每个并行波次**必须**在其前置 `CF` 门禁合入 `main` 且机械验证全绿后方可扇出（Fan-out）。

| 门禁 | 触发时机 | 冻结的文件 / 契约 / 测试向量 | 解锁的并行轨道 | 机械验证命令 |
| :--- | :--- | :--- | :--- | :--- |
| **CF-0** *(工具链与壳层)* | `WP-0.1`–`0.4` 完成 | • `gradle/libs.versions.toml`、`settings.gradle.kts`、`gradle/native-artifacts.lock.json`<br>• `build-logic/` 约定插件 + `verify16KbAlignment`<br>• `:core:ui/theme/HedroidTokens.kt` + 可变 TTF<br>• `:core:ui/navigation/HedroidNavKey.kt` & `HedroidTopLevelDestination.kt`（17 页 + 稳定 ID）<br>• 分域 `strings_*.xml`（`en`/`zh-Hans`）+ `HardcodedText` Lint | `WP-0.5` 及早期 UI 组件脚手架 | `./gradlew assembleDebug lintDebug spotlessCheck verify16KbAlignment` |
| **CF-1** *(核心 SPI 与 `@DemoScope`)* | Phase 0 结束 (`WP-0.5`) | • `:engine:protocol/{spi,store,model}/` 全量基础设施接口与模型<br>• `:engine:protocol/testFixtures/FakeSessionBackend.kt` + 导入的 **20 份 `plugin/test-vectors/*.json`**<br>• `:app/di/DemoScope.kt` + `DemoAppGraph.kt` | **Phase 1 全部 5 轨** + **前移 `WP-2A.1`（Markdown）与 `WP-2B.1`（终端 Canvas）** | `:app:compileDemoDebugKotlin` + `:engine:protocol:test` |
| **CF-2** *(Chat、Slot 与终端契约)* | Phase 1 结束 (`WP-1.3/1.4/1.6`) | • `:engine:chat/spi/`（`ChatAgentAdapter`、`ChatRow` 12 类、`BlockedDialogModel` 41 类、`PreSendGateResult`、`ComposerAttachment`）+ `FakeChatStreamRegistry` & Fixture<br>• `:core:ui/markdown/StreamingMarkdownHost.kt` & `:core:ui/terminal/TerminalThumbnailStore.kt`<br>• `:feature:agent/AgentDetailSlot.kt`（6 子包隔离契约）<br>• `:app/service/ForegroundNotificationContentProvider.kt` | **Phase 2A / 2B / 2C** 各并行轨道 | `:engine:chat:test` + `:feature:agent:compileDebugKotlin` + Roborazzi 壳层基准 |
| **CF-3** *(高阶研发流契约)* | Phase 2A+2B 完成 (`WP-2A.4/2B.3/2C.4`) | • `:engine:protocol/spi/`：`GitRepositoryClient`、`HostHelperClient`、`ResumeCatalogClient`、`ComposerReferenceBus`（跨模块一键插入引用/截图/Hand Off）<br>• `:engine:chat/spi/`：`ArtifactModel`、`BackgroundWorkModel`、`SwarmModel` + Fixture<br>• 随包 `helper.zlib` + `manifest.json`（74 文件 SHA-256） | **Phase 3 全部 6 轨**（`WP-3.1`–`3.6`） | 6 个 Phase 3 模块对 Fake 编译全绿 + `ComposerReferenceBus` 单测通过 |
| **CF-4** *(多后端与生态契约)* | Phase 3 结束 (`WP-3.1`–`3.6`) | • `:engine:protocol/spi/`：`GitHubCliClient`、`UsageCollector`、`PushRelayClient`、`LiveUpdatePayload`<br>• `HerdrTui` / `Tmux -C` / `Rex` 回放 Fixture<br>• `:core:terminal/palettes/TerminalPaletteSchema.kt` | **Phase 4 全部 5 并行轨**（`WP-4.1`–`4.5`） | 协议回放 Fixture + AAD 向量单测 + LGPL 动态库 Lint 全绿 |

---

## 七、多阶段可并行执行工作包 DAG（Phase 0 → Phase 4，共 36 个 WP）

### 7.1 关键路径与 `@DemoScope` 前移并行加速图

```mermaid
flowchart LR
    P0["WP-0.1 + WP-0.2\n(Spike #1/#2)"] --> CF1["CF-1\n(全 SPI + @DemoScope)"]
    CF1 --> W11["WP-1.1\nrussh-ffi"]
    W11 --> W12["WP-1.2\n:core:ssh"]
    W12 --> P1G["Phase 1 真机联调\n+ CF-2"]
    P1G --> W2A2["WP-2A.2\nChat 核心 + 3 适配器"]
    W2A2 --> W2B2["WP-2B.2\nTier-2 无头草稿"]
    W2B2 --> W2C1["WP-2C.1\n7 适配器 + 20 Blocked"]
    W2C1 --> W2C2["WP-2C.2\n多模态 Composer"]
    W2C2 --> CF3["CF-3 / Phase 3\n6 轨并行"]
    CF3 --> CF4["CF-4 / Phase 4\n5 轨并行"]
    CF4 --> GA["WP-4.6\nGA NFR/SLO 门禁"]

    CF1 -.->|"Day-1 解耦并行\n(预计缩短总工期 ~40%)"| PAR["WP-1.3 HerdrCore\nWP-1.4 Data/Room3/Tink\nWP-1.5 Hosts UI + ZXing\nWP-2A.1 120Hz Markdown (前移!)\nWP-2B.1 libghostty-vt Canvas (前移!)"]
```

### 7.2 Phase 0：地基、5 项必过 Spike 与契约冻结（`CF-0` → `CF-1`）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-0.1** | Platform | **工具链、`build-logic` 与 13+2 模块骨架（Spike #1）** — `build-logic/`、`gradle/`、`settings.gradle.kts` | 无 | `WP-0.2`、`WP-0.3` | Gradle 约定插件 + Room3 KSP + Metro + Haze + Robolectric `4.18`（`compileSdk 37.1`）。*捕获*：AGP 9.5/KGP 2.5/KSP/Metro 冲突、`allowBackup` 漂移。*漏检*：真机运行时。 | `./gradlew assembleDebug testDebugUnitTest spotlessCheck lintDebug` 全绿；记录 Spike #1 结论。 |
| **WP-0.2** | Native | **`russh-ffi` 交叉编译与 Gobley vs `cargo-ndk` 选型（Spike #2）** — `:native:russh-ffi` | 无 | `WP-0.1`、`WP-0.3` | UniFFI Kotlin 调用 `librussh_ffi.so`（`arm64-v8a`、`x86_64`）含 `aws-lc-rs`/`mlkem`。*捕获*：NDK 链接、16KB 对齐、Gobley+AGP9 崩溃。*漏检*：真实 SSH 握手。 | 双架构编译产出；`readelf -l` `Align >= 0x4000`；模拟器 JNI 冒烟通过。 |
| **WP-0.3** | Native | **预编译原生制品锁定（`libghostty-vt` + `libtailscale`）与 Spike #3/#5** — `gradle/native-artifacts.lock.json`、`build-logic/` | `WP-0.1` 最小骨架 | `WP-0.2`、`WP-0.4` | API 29 模拟器 `System.loadLibrary` + 并发 PSS/RSS 与 `apkanalyzer` 探测。*捕获*：`__tls_get_addr` 崩溃、ELF <16KB、包体 >25MB / RSS >250MB。*漏检*：长时 120Hz 压力。 | SHA-256 验签 + 16KB 门禁全过；API 29 `dlopen` 零报错；归档 RSS 与体积基线。 |
| **WP-0.4** | UI/Core | **流式 Markdown Spike #4、Stitch Token/字体、`HedroidNavKey` 与 i18n 管线** — `:core:ui` | `WP-0.1` | `WP-0.2`、`WP-0.3` | `StreamingMarkdownState 0.46` 未闭合围栏与 `reset()+append()` 实测 + `HedroidNavKey` 序列化往返 + `HardcodedText` Lint。*捕获*：假围栏污染 AST、不可序列化路由、iOS 占位符残留。*漏检*：真实代理 JSONL 突发。 | Spike #4 锁定 `TailRemender` 开关；4,982 键迁移出 `en`+`zh-Hans`；Roborazzi Token 冒烟通过（**CF-0 门禁**）。 |
| **WP-0.5** | Platform + Protocol | **冻结基础设施 SPI、`FakeSessionBackend`、`@DemoScope` 与自适应壳层（CF-1）** — `:engine:protocol`、`:app` | **CF-0** | 无（短暂汇合） | `AppGraph` + `DemoAppGraph` Metro 编译 + `NavigationSuiteScaffold`（`FoldingFeature`）Roborazzi + 20 份测试向量加载器。*捕获*：DI 环、`Settings` 瞬移、向量路径缺失。*漏检*：真实 SSH I/O。 | `:app:assembleDemoDebug`、`:engine:protocol:test`、Roborazzi 三形态壳层基准全绿（**CF-1 门禁**）。 |

### 7.3 Phase 1：SSH 内核、Overlay、混合存储、`herdr-core` 与 Hosts（5 轨并行）

> `WP-2A.1`（120Hz Markdown）与 `WP-2B.1`（`libghostty-vt` Canvas）零依赖 SSH，可在 **CF-1** 后立即**提前并行启动**。

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-1.1** | Native | **`russh-ffi` 生产级 SSH 核与 Tokio `AsyncFd` 零拷贝 POSIX FD 桥接** — `:native:russh-ffi` | `CF-1`、`WP-0.2` | `WP-1.3`–`1.6` | UniFFI `SshNativeSession` 对本地 Mock OpenSSH（Ed25519 zeroized、ECDSA P-256、RSA-SHA512、证书、2FA、ProxyJump、`direct-streamlocal`、SFTP、`socketpair` FD 移交）。*捕获*：SHA-1 降级、压缩开启、FD 泄漏。*漏检*：弱网运营商 NAT。 | `cargo test` + 双架构 UniFFI 集成测试绿；断言 `compression = [NONE]`；16KB 门禁过。 |
| **WP-1.2** | Protocol/SSH | **`:core:ssh` 传输层、TOFU、`RouteRacer`、`Admission`、`step-ca`、mDNS 与 Tailscale FD 拨号** — `:core:ssh` | `WP-1.1`、`CF-1` | `WP-1.3`–`1.6` | `SshTransport` / `OverlayDialer` / `HostKeyVerifier` / `StepCaClient` 对 Fake Native + MockWebServer TLS。*捕获*：TOFU 绕过、400ms LAN 偏置竞态、18/9 信道越界、`step-ca` 重定向泄 Token、Tailscale 横幅漏检。*漏检*：真实 Tailscale 控制面。 | `:core:ssh:testDebugUnitTest` + Turbine 并发测试绿；`libtailscale.so`（`-buildmode=c-shared`）FD 移交冒烟过。 |
| **WP-1.3** | Protocol | **`HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`** — `:engine:protocol` | `CF-1` | `WP-1.1`–`1.2`、`WP-1.4`–`1.6` | `SessionBackend` 挂内存字节管道 Fake + `herdr-core-*-v1.json` 全部向量。*捕获*：9B 帧/16 MiB 越界、256 KiB 信用死锁、RPC 关联错误、OSC 7501 误判、Windows 能力泄漏。*漏检*：远端守护进程怪癖。 | `:engine:protocol:test`（含分片帧模糊/属性测试）100% 绿。 |
| **WP-1.4** | Engine/Data | **混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器** — `:core:data` | `CF-1` | `WP-1.1`–`1.3`、`WP-1.5`–`1.6` | `HostRepository`、`TranscriptCacheStore`（300/270 MB, 16 MB 单文档, 墓碑）、`HostFileCacheStore`（500/450 MB 引用计数）、`PendingSendLog`、`DiagnosticLogStore`（24 规则）。*捕获*：>2MB `CursorWindow`、淘汰竞态、备份泄密、脱敏漏网。*漏检*：厂商 StrongBox HAL 缺陷。 | `:core:data:testDebugUnitTest` + 真机/模拟器 Room3 FTS5 + 24 规则语料 + `allowBackup="false"` 校验全绿。 |
| **WP-1.5** | UI/Hosts | **Hosts 列表、CameraX+ZXing 配对（v1/v2/v3）、3 步向导与 Host Detail** — `:feature:hosts`（`08`/`09`/`10`） | `CF-1` | `WP-1.1`–`1.4`、`WP-1.6` | Compose UI + ViewModel 对 `FakeSessionBackend` + `pairing-code-v{1,2,3}.json`。*捕获*：v2 `sock>96B`/exit 126-127/缺少启动前确认、Tailscale SSH 警告绕过、ZXing 异常。*漏检*：实体相机对焦。 | `:feature:hosts:testDebugUnitTest`（配对向量 100%）+ Roborazzi `08`/`09`/`10` 全绿。 |
| **WP-1.6** | Platform | **`specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主** — `:app` | `CF-1` | `WP-1.1`–`1.5` | `ForegroundNotificationContentProvider` SPI + 重建/`SavedStateHandle` + `heeler://agent?...`。*捕获*：`ForegroundServiceStartNotAllowedException`、杀进程后丢路由或丢 `Outcome Unknown`、115s 2FA 超时。*漏检*：OEM 激进后台查杀。 | `:app:testDebugUnitTest` + `am kill` 恢复测试 + 真机直连/Tailscale 5 分钟后台保活冒烟过（**CF-2 门禁**）。 |

### 7.4 Phase 2A：日常可用 MVP（Daily Driver）与 `@DemoScope`（5 轨并行）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-2A.1** | UI/Core | **120Hz 流式 Markdown 引擎、`TypewriterPacer`、高亮与 `SmartFollowLatch`** — `:core:ui/markdown/` | `CF-0` *(可前移)* | `WP-1.*`、`WP-2A.2`–`2A.5`、`WP-2B.1` | `MonotonicStreamBridge` 单测 + Compose UI 重组/滚动测试（`reverseLayout=false`、`SelectionContainer`+`MarkdownAnnotator` 共存）。*捕获*：假围栏污染、O(N²) 字素扫描、历史项重组、键盘收起瞬移。*漏检*：真机 GPU 帧时（`WP-4.6` 验）。 | `:core:ui:testDebugUnitTest`（单调/replace 压测 + 历史 0 次重组 + 非 IME Spacer）全绿。 |
| **WP-2A.2** | Engine | **Chat 核心（`PerChatStreamReducer`/`PreSendGate`）与 3 大主力适配器（`Claude`/`Codex`/`Agy`）+ 21 种 Blocked 模型** — `:engine:chat` | `CF-2` | `WP-2A.1`、`WP-2A.3`–`2A.4`、`WP-2B.1` | `ChatStreamRegistry` + 虚拟时钟 `.observe` 150ms 流（绑定 `NoOpTerminalGridSnapshotSource`）+ `claude-code-hooks-v1.json`。*捕获*：`seq` 重复、pending→committed 白闪、`PreSendGate` 漏拦、二次发送。*漏检*：上游 CLI 未知格式变更。 | `:engine:chat:test`（3 适配器回放 + 21 Blocked + Turbine 虚拟时钟）100% 绿。 |
| **WP-2A.3** | UI/Workspace | **Agents Console 三视图、New Agent 向导与 3 级列表字段解析** — `:feature:workspace/agents/`（`02`/`05`） | `CF-2` | `WP-2A.1`–`2A.2`、`WP-2A.4`、`WP-2B.1` | ViewModel + Compose UI 对 `FakeSessionBackend` + `sidebar-layout-v1.json`。*捕获*：3 级非合并覆盖错、`$name` 解析退化、Worktree 嵌套错、Windows 泄漏。*漏检*：远端目录真实延迟。 | `:feature:workspace:testDebugUnitTest` + Roborazzi `02`/`05` 全绿。 |
| **WP-2A.4** | UI/Agent-Chat | **Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开** — `:feature:agent/{chat,composer}/`（`01`/`03`） | `CF-2`、`WP-2A.1` | `WP-2A.2`–`2A.3`、`WP-2B.1` | `AgentChatScreen` + `AgentDetailSlot` 对 `FakeChatStreamRegistry` + 200 条离线缓存 Fixture。*捕获*：`More Options` 未默认折叠、Thinking 计时器泄漏、`imeNestedScroll` 遮挡、冷开超 150ms。*漏检*：第三方输入法怪癖。 | `:feature:agent:testDebugUnitTest` + Roborazzi `01`/`03` + 200 条离线冷开 `<=150 ms` 过。 |
| **WP-2A.5** | Platform + Verify | **用户态 `"Try Demo"`（`@DemoScope`）与 Phase 2A 日常可用 E2E 门禁** — `:app`、`:benchmark` | `WP-2A.2`–`2A.4` | `WP-2B.1` | 端到端演示旅程（启动→Try Demo→Console→流式 Chat→审批→离线重开）+ 真实 `herdr-core` dogfood 冒烟。*捕获*：真实图与 Demo 图绑定差异、导航死胡同。*漏检*：终端与 TUI 交互。 | Demo E2E 自动化绿 + 真机日常 MVP 清单签收。 |

### 7.5 Phase 2B：原生 `libghostty-vt` 终端、Direct Input 与 Tier-2 无头快照（4 轨并行）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-2B.1** | Terminal | **`:core:terminal` `libghostty-vt` v1.1 JNI、120Hz Canvas、CJK 1:1、Kitty 与 TalkBack Semantics** — `:core:terminal` | `CF-1`、`WP-0.3` *(可前移)* | `WP-2A.*`、`WP-2B.4`、`WP-2C.1`、`WP-2C.3` | JNI VT 喂流 → `TerminalGridSnapshotSource` + `TerminalCanvas` Compose/Roborazzi 测试（CJK 1:1、宽字符、Kitty、`BaseInputConnection`、TalkBack、JSON 配色加载）。*捕获*：CJK 裁切/错位、`SurfaceView` 残留、原生句柄泄漏、无障碍空树。*漏检*：物理 120Hz 抖动。 | `:core:terminal:testDebugUnitTest` + API 29/36 CJK/Kitty 仪器测试 + 16KB 门禁过。 |
| **WP-2B.2** | Engine | **Tier-2 无头网格快照草稿提取器（`Claude`/`Codex`/`Agy`）** — `:engine:chat/tier2/` | `WP-2A.2`、`WP-2B.1` | `WP-2B.3`–`2B.4`、`WP-2C.1`、`WP-2C.3` | 真实无头 `libghostty-vt` 回放 VT 字节流 → `Tier2DraftExtractor`。*捕获*：滚动 FNV-1a ID 抖动、450ms `.uncertain` 闪烁、350ms 回缩、`<0.75` 提前交接、误喂 `StreamingMarkdownState`。*漏检*：用户自定义 CLI 主题干扰。 | `:engine:chat:test` Tier-2 VT→JSONL 交接套件（0 Markdown AST 泄漏）100% 绿。 |
| **WP-2B.3** | UI/Agent-Terminal | **Agent 终端视图、`AgentInputMode (Composer\|DirectInput)` 与互斥挂载** — `:feature:agent/terminal/`（`04`） | `CF-2`、`WP-2B.1` | `WP-2B.2`、`WP-2B.4`、`WP-2C.1`、`WP-2C.3` | `AgentDetailHost` 50 次 Chat↔Terminal 切换 + `AgentInputMode` + `restoreComposerThen` + 粘贴审核。*捕获*：双挂载、切模式未取消录音、缺 `LastFrameCover`、内存泄漏。*漏检*：冷门输入法行为。 | `:feature:agent:testDebugUnitTest` + Roborazzi `04` + 50 次切换 LeakCanary 0 泄漏。 |
| **WP-2B.4** | UI/Workspace | **Terminals 标签页、New Terminal 向导与侧边缩略图抽屉** — `:feature:workspace/terminals/`（`06`） | `CF-2`、`WP-2B.1` | `WP-2B.2`–`2B.3`、`WP-2C.*` | ViewModel + Compose UI 对 `FakeSessionBackend` + `TerminalThumbnailStore`。*捕获*：运行胶囊陈旧、启动代理未自动晋升、缩略图位图泄漏。*漏检*：真实 PTY resize 竞态。 | `:feature:workspace:testDebugUnitTest` + Roborazzi `06` 全绿。 |

### 7.6 Phase 2C：全 10 适配器、41 种 Blocked、多模态 Composer 与语音 ASR（4 轨并行）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-2C.1** | Engine | **剩余 7 适配器（`Pi`/`OMP`/`Grok`/`Droid`/`OpenCode`/`Devin`/`Amp`）与剩余 20 种 Blocked（总 41）** — `:engine:chat/{adapters,blocked}/` | `WP-2A.2` | `WP-2B.*`、`WP-2C.3`–`2C.4` | 全 10 适配器回放 + 23 `SupportedAgentKind` + OpenCode SQLite + Windows 4 子集门控 + **41 种 Blocked** 全量 Fixture。*捕获*：误识别、Windows 崩溃、多页问答状态错。*漏检*：上游 CLI 版本漂移。 | `:engine:chat:test`（10 适配器 + 41 Blocked）100% 绿。 |
| **WP-2C.2** | UI/Agent-Composer | **多模态 Composer（64/8 MiB）、Skills、Snippets、`/` & `!` 与全 41 种 Blocked UI** — `:feature:agent/composer/` | `WP-2A.4`、`WP-2C.1` | `WP-2C.3`–`2C.4`、`WP-3.1`–`3.6` | 暂存管线单测（EXIF/文件名剥离、`CON..LPT9` 清洗、64 MiB `.part` vs 8 MiB `terminal.put`、连拍 ≤10、20 MiB 预览）+ Skills（4/64 KiB）+ Snippets（`catalogUnreadable` 非破坏）+ 41 Blocked UI 测试。*捕获*：EXIF 泄漏、Windows 非法名、误覆写目录。*漏检*：OEM 系统相册兼容。 | `:feature:agent:testDebugUnitTest`（暂存/清洗/Skills/Snippets/41 Blocked）全绿。 |
| **WP-2C.3** | Data | **Voice ASR 引擎（端侧 + 6 云端 + 火山引擎 Doubao 2.0 WS→WAV 降级）** — `:core:data/voice/` | `CF-2` | `WP-2B.*`、`WP-2C.1`–`2C.2`、`WP-2C.4` | `VoiceAsrEngine` 对 MockWebServer WS/HTTP（域名授权闸门、4B `0x11` 帧、6400B/200ms、100 字热词、`45000002`、断连转 `bigmodel_nostream` WAV、2 分钟上限）。*捕获*：未授权上传、二进制帧错、断连丢录音。*漏检*：真实声学 WER / 蓝牙 SCO。 | `:core:data:testDebugUnitTest` Voice ASR + Doubao 降级测试 100% 绿。 |
| **WP-2C.4** | UI/Settings | **Settings 根页、主题切换、语音隐私配置与脱敏诊断导出** — `:feature:settings/{root,diagnostics}/`（`17`） | `CF-2` | `WP-2B.*`、`WP-2C.1`–`2C.3` | `SettingsScreen` + `DiagnosticsExporter` 对 `SettingsRepository` + `DiagnosticLogStore` Fake。*捕获*：硬编码文本、导出未脱敏、切主题丢状态。*漏检*：OEM 分享面板怪癖。 | `:feature:settings:testDebugUnitTest` + Roborazzi `17` 全绿（**CF-3 门禁**）。 |

### 7.7 Phase 3：高阶研发工作流与 `HostHelper`（6 轨并行）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-3.1** | UI/Code | **Git Changes、Unified & Side-by-Side Diff 与 Commit History** — `:feature:code/git/`（`07`） | `CF-3` | `WP-3.2`–`3.6` | 后台 `java-diff-utils:4.18` + `GitChangesScreen` 对 Fake `GitRepositoryClient` + `ComposerReferenceBus`。*捕获*：主线程 Diff 卡顿、`Load More` 锚点漂移、部分暂存圆点错、Windows 泄漏。*漏检*：超大单仓超时调优。 | `:feature:code:testDebugUnitTest` + Roborazzi `07` 全绿。 |
| **WP-3.2** | UI/Agent-Files | **Host Files SFTP 浏览与 500 MB 引用计数缓存预览** — `:feature:agent/files/`（`13`） | `CF-3` | `WP-3.1`、`WP-3.3`–`3.6` | `HostFilesViewModel` 对 Fake `SftpClient` + `HostFileCacheStore`（`size-mtime`、`openers` 引用计数、Code/MD/图/音视频）。*捕获*：打开中误淘汰、符号链接死循环、路径注入。*漏检*：硬件解码差异。 | `:feature:agent:testDebugUnitTest`（`files/`）+ Roborazzi `13` 全绿。 |
| **WP-3.3** | UI/Agent-Preview | **Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）** — `:feature:agent/preview/`（`14`） | `CF-3` | `WP-3.1`–`3.2`、`WP-3.4`–`3.6` | `PortPreviewViewModel` 对 Fake `PortForwarder` + 本地 HTTP 测试服务（断线遮罩、类型化错误、截图→`ComposerReferenceBus`）。*捕获*：关闭漏释放回环端口、地址栏失步。*漏检*：复杂 SPA 渲染。 | `:feature:agent:testDebugUnitTest`（`preview/`）+ Roborazzi `14` + 回环隧道测试绿。 |
| **WP-3.4** | UI/Agent-Panels | **Background Work、Artifacts 与 Swarm 3 标签浮层** — `:feature:agent/panels/`（`15`） | `CF-3` | `WP-3.1`–`3.3`、`WP-3.5`–`3.6` | `AgentPanelsSheet` 对 Fake `Artifact`/`BackgroundWork`/`Swarm` 模型（1s 计时、子会话跳转、Droid 停止）。*捕获*：1s 协程泄漏、失效子会话 NavKey。*漏检*：多代理真实延迟。 | `:feature:agent:testDebugUnitTest`（`panels/`）+ Roborazzi `15` 全绿。 |
| **WP-3.5** | UI/Workspace | **Resume Conversation（含完整历史预览）与 Hand Off** — `:feature:workspace/{resume,handoff}/`（`16`） | `CF-3` | `WP-3.1`–`3.4`、`WP-3.6` | `ResumeViewModel` + `HandOffCoordinator` 对 Fake `ResumeCatalogClient` + `ComposerReferenceBus`。*捕获*：Hand Off 误自动发送、运行中会话未直跳、懒加载标题竞态。*漏检*：海量历史扫描耗时。 | `:feature:workspace:testDebugUnitTest`（`resume/`、`handoff/`）+ Roborazzi `16` 全绿。 |
| **WP-3.6** | UI/Hosts + SSH | **随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览）** — `:feature:hosts/helper/`、`:core:ssh/helper/` | `CF-3`、`WP-1.2` | `WP-3.1`–`3.5` | `HostHelperInstaller` 9 状态机测试 + SHA-256 篡改拒装 + 3 目录树安装前预览 + `HeelerPluginFeature` 9 功能矩阵 + Windows 门控。*捕获*：损坏包安装、无预览覆写、`launchd`/`systemd` 误判。*漏检*：冷门 Linux init。 | `:core:ssh:testDebugUnitTest` + `:feature:hosts:testDebugUnitTest` + 真机安装修复 E2E 过（**CF-4 门禁**）。 |

### 7.8 Phase 4：全后端、生态、双分发推送与 GA 发版（6 轨/收尾）

| WP | 轨道 | 标题与负责模块 | 前置阻塞 | 可并行 WP | 核心公开测试接缝（捕获 / 漏检） | 可执行 DoD 门禁 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP-4.1** | Protocol | **剩余 3 后端（`HerdrTui` NDJSON v17–22、`Tmux -C`、`Rex` WS `rex.control.v1`）** — `:engine:protocol/backends/` | `CF-4` | `WP-4.2`–`4.5` | 共用 `SessionBackendContractTest` 覆盖全部 4 后端 + `tmux-*.json` 向量。*捕获*：v17 降级报错、`%output` 反转义错、Rex `reconnect_token` 死循环。*漏检*：远端守护版本漂移。 | `:engine:protocol:test`（4 后端契约矩阵）100% 绿，业务 UI 零改动。 |
| **WP-4.2** | Protocol/SSH + Native | **可选预编译 Overlay：ZeroTier（`libzt.so`）与 LGPL-3.0 隔离 EasyTier（`libeasytier.so`）** — `:core:ssh/overlay/` | `CF-4`、`WP-1.2` | `WP-4.1`、`WP-4.3`–`4.5` | `OverlayDialer` FD 移交测试 + CI ELF/LGPL 门禁（严禁静态合并入 `librussh_ffi.so`，附 §4(e) 声明）。*捕获*：LGPL 污染、`libc++_shared.so` 冲突、基础包膨胀。*漏检*：复杂 NAT 穿透。 | `:core:ssh:testDebugUnitTest` + LGPL/16KB 门禁 + 基础包 `<=25 MB` 过。 |
| **WP-4.3** | UI/Code + Settings | **GitHub Tab（`gh` CLI）与 Usage Dashboard（Vico 3.4 + 按主机限额）** — `:feature:code/github/`、`:feature:settings/usage/`（`11`/`12`） | `CF-4` | `WP-4.1`–`4.2`、`WP-4.4`–`4.5` | `GitHubViewModel`（零 OAuth/限速倒计时/Send to Agent）+ `UsageViewModel`（Claude 默认关+免责、Codex/Agy 默认开、禁跨主机求和、未计价披露）+ `usage-v1.json`。*捕获*：限额误求和、Claude 默认开、`gh` 未登录死路。*漏检*：真实 GraphQL 限流。 | `:feature:code:testDebugUnitTest` + `:feature:settings:testDebugUnitTest` + Roborazzi `11`/`12` 全绿。 |
| **WP-4.4** | Platform + Data | **双分发 APNs+FCM Relay、`HERDR-ACTIVITY:1` Live Updates 与 Glance Widgets** — `:core:data/push/`、`:app/{push,glance}/` | `CF-4`、`WP-1.6` | `WP-4.1`–`4.3`、`WP-4.5` | 向量单测（双 AAD、`push-token-v1.json`、`env`、默认会话 `""` 禁 `"default"`、`413` 降级、`410` 清理）+ `ProgressStyle`/Glance 快照测试。*捕获*：AAD 串用、正则拒收、`"default"` 漏洞、无 GMS 崩溃。*漏检*：FCM 真机送达延迟。 | `:core:data:testDebugUnitTest` + `:app:testDebugUnitTest` + 本地 Wrangler Mock Relay 对未改 `plugin/helper` 冒烟过。 |
| **WP-4.5** | UI/Settings + Terminal + Data | **30 套 JSON 终端配色、`zh-Hant`/`ja` i18n、What's New 与按需 `sherpa-onnx`** — `:core:terminal/palettes/`、`:core:ui/res/`、`:feature:settings/whatsnew/`、`:core:data/voice/sherpa/` | `CF-4` | `WP-4.1`–`4.4` | 30 套 JSON schema 校验、4 语种占位符一致性、What's New `Reduce Motion` 海报降级、`sherpa-onnx` 按需清单校验。*捕获*：非法配色、翻译漏参数、`sherpa-onnx` 误打入基础包。*漏检*：文案润色。 | 配色/i18n/What's New 测试全绿；`apkanalyzer` 确认基础包无 `sherpa-onnx`。 |
| **WP-4.6** | Verify | **Macrobenchmark、Baseline Profiles 与 §9.1 全量 GA NFR/SLO 压测验收** — `:benchmark/`、`scripts/ci/` | `WP-4.1`–`4.5` | 无（GA 关口） | 真机 ARM64 `StartupTimingMetric`/`FrameTimingMetric`、`apkanalyzer`、LeakCanary 50 次切换、`dumpsys meminfo`、60 分钟 `batterystats`、CI 安全/ABI 审计。*捕获*：任意 SLO 越线。*漏检*：长尾 OEM ROM。 | **§9.1 全部 7 行指标在目标 ARM64 真机达标 + R8 Full Mode Release 冒烟通过。** |

---

## 八、并行研发与多 Agent 执行协议（Swarm / `dev__builder` 协作手册）

### 8.1 单波次（Wave）标准闭环
1. **门禁冻结**：Coordinator 在 `main` 合入当前 `CF` 门禁并跑通对应机械检查命令。
2. **并行扇出**：按 §3.2 文件写所有权矩阵，为同波次无依赖 WP 各自创建隔离工作区（`workspace: "share"` 或独立 git worktree）并行派发。
3. **WP 内部三段式闭环**：
   - **`dev__builder`**：严格按 WP 指定的 **Public Test Seam** 执行红-绿-重构垂直切片 TDD，绝不越权修改矩阵外路径。
   - **`dev__critic`**：只读盲审正确性、极简复杂度与工程不变量（§9.2）合规性。
   - **`dev__verifier`**：独立补齐边界/对抗/Fixture/Roborazzi 测试，确认全部 DoD 命令退出码为 `0`。
4. **波次合入与升级**：Coordinator 汇总合入 `main`，执行一次全仓检查（`./gradlew assembleDebug testDebugUnitTest spotlessCheck lintDebug verify16KbAlignment`）绿灯后解锁下一道 `CF` 门禁。

### 8.2 可直接复制的 WP 派发模板

```markdown
WP_ID: <e.g. WP-1.3>
OWNER_PATHS: <strict write scope from PRD §3.2>
FROZEN_INPUTS: <CF gate tag + exact SPI / test-vector files>
PUBLIC_TEST_SEAM: <exact seam from PRD §7 table>
NON_GOALS: <anything belonging to other WPs / never touch shared files>
DOD_COMMAND: <exact Gradle/Cargo/script command that must exit 0>
```

---

## 九、定量 NFR/SLO 发版门禁、10 条不变量测试绑定与风险回退触发器

### 9.1 定量 NFR/SLO 门禁与 `<= 25 MB` 基础包分解预算

| 指标维度 | 基准场景 | 强制阈值 | 校验工具 / WP |
| :--- | :--- | :--- | :--- |
| **冷启动** | 中端 ARM64 真机 + Baseline Profile | `TTID <= 450 ms`，`TTFD（缓存 Console）<= 650 ms` | Macrobenchmark (`WP-4.6`) |
| **120Hz 流式渲染** | 200 条历史 + 300 字素/s + 代码块/表格 | `p95 <= 8.3 ms`，`p99 <= 12 ms`，掉帧 `< 1%`，历史项 **0 次重组** | Macrobenchmark + 重组计数 (`WP-2A.1` / `WP-4.6`) |
| **离线冷开** | 200 条消息 Saved Chat（文件缓存） | `<= 150 ms` 可读首帧 | Instrumented Benchmark (`WP-2A.4`) |
| **安装包体积** | Release `arm64-v8a` Split APK | 基础包 **`<= 25 MB`** | CI `apkanalyzer`（**自 `WP-0.3` 起持续追踪**） |
| **内存上限** | 5 并发 1 万行终端 + 2 流式聊天 | `PSS <= 250 MB`，Native Heap `<= 96 MB`，50 次切换 **0 泄漏** | LeakCanary + `dumpsys meminfo` (`WP-2B.3` / `WP-4.6`) |
| **后台功耗** | `specialUse` FGS，2 空闲主机息屏 60 min | **`< 1.5%/h`**，CPU 唤醒 `< 3%`，**0 持续 partial wakelock** | `dumpsys batterystats` (`WP-4.6`) |
| **安全与 ABI 红线** | 全 Release `.so` + 清单 + 诊断导出 | `readelf -l Align >= 0x4000`、`allowBackup="false"`、24 规则脱敏全绿、`libeasytier.so` 独立动态库 | CI 自动脚本 (`WP-0.3` / `WP-1.4` / `WP-4.2`) |

> **`<= 25 MB` 基础包分解预算（`arm64-v8a`，经 C-06 移除内置 ML Kit 修正）**：`libtailscale.so <= 12.0 MB` + `librussh_ffi.so <= 4.0 MB` + `libghostty_vt.so <= 2.5 MB` + `sqlite-bundled <= 1.8 MB` + 可变字体（`Geist`+`JetBrains Mono`）`<= 1.2 MB` + ZXing `core` `~0.55 MB` + DEX/资源 `~2.5 MB` ≈ **`24.55 MB`**（`sherpa-onnx` 与 `libeasytier.so` 严禁进入基础包）。

### 9.2 10 条不可妥协工程不变量 → 自动化测试绑定

| # | 不变量 | 强制验证 WP / 测试 |
| :-: | :--- | :--- |
| 1 | 单 Pane 内绝不双挂载 Chat 与 Terminal（保留 `LastFrameCover`） | `WP-2B.3` 50 次切换测试 |
| 2 | Never Send Twice（断连标 `Outcome Unknown` 绝不自动重发） | `WP-1.3`、`WP-2A.2`、`WP-1.6` |
| 3 | Blocked 权限升级默认折叠；远程有草稿时 `PreSendGate` 必拦截 | `WP-2A.2`、`WP-2A.4`、`WP-2C.2` |
| 4 | 配对前必检 `SSH-2.0-Tailscale` 横幅防挂死 | `WP-1.2`、`WP-1.5` |
| 5 | 主机/Snippets 目录不可读时禁覆写原文件 | `WP-1.5`、`WP-2C.2` |
| 6 | Usage Limits 禁跨主机求和，Claude 限额默认关+免责 | `WP-4.3` |
| 7 | Windows `HostCapabilities` 严格门控 | `WP-1.3`、`WP-2A.3`、`WP-2C.1`、`WP-3.1`、`WP-3.6` |
| 8 | 通知默认 session 为 `""`（禁 `"default"`），双独立 AAD，`410` 清理 | `WP-4.4` |
| 9 | 诚实 Tink/Keystore KEK 边界 + `allowBackup="false"` 排除密钥与 Overlay | `WP-1.4`、`WP-2C.4` |
| 10 | 全 `.so` `readelf -l Align >= 0x4000` + EasyTier LGPL-3.0 独立动态库 | `WP-0.2`、`WP-0.3`、`WP-4.2` |

### 9.3 8 项高风险瓶颈与预批准回退触发器

| # | 风险 / 瓶颈 | 检测门禁 | 触发条件 | 预批准回退 / 降级动作 | 爆炸半径 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | Gobley `0.3.7` × AGP `9.5.3` 冲突 | `WP-0.2` | AGP 9 Built-in Kotlin 致同步/构建失败 | 立即移除 Gobley，切为 `:build-logic` `cargo-ndk` + `uniffi-bindgen` `Exec` 任务（`<=120` 行） | 零影响 Rust / `:core:ssh` |
| **2** | AGP `9.5.3` × Kotlin `2.5.0` / KSP / Metro | `WP-0.1` | FIR/IR 崩溃或拒绝 Kotlin `2.5.0` 覆盖 | 在 `CF-0` 前锁定 AGP `9.5.3` 最高全绿四元组版本 | 限于 `build-logic` / TOML |
| **3** | Robolectric 不兼容 `compileSdk 37.1` | `WP-0.1` | `UnsupportedOperationException` / 资源加载错 | 在 `build-logic` 测试插件全局设 `@Config(sdk = [36])`，保留 `compileSdk = 37 (minor 1)` | 零生产影响 |
| **4** | `aws-lc-rs` / `kex-mlkem` NDK 编不过 | `WP-0.2` | `arm64-v8a`/`x86_64` CMake 编译失败 | Phase 1 先以 `curve25519-sha256` + `rsa-sha2-512` 交付，后量子置于 Cargo feature `pq-kex` | 限于 `:native:russh-ffi` |
| **5** | `StreamingMarkdownState 0.46` 白闪或围栏错 | `WP-0.4` | Spike #4 肉眼白闪或未闭合代码块渲染异常 | 在渲染态 `unstableAstTail` 临时副本启只读 `TailRemender`（**禁写 `append()`**），或按 `(rowId, rewriteEpoch)` 键重建 | 限于 `:core:ui/markdown/` |
| **6** | 基础 APK `> 25 MB` 或 RSS `> 250 MB` | `WP-0.3` / `WP-4.6` | `apkanalyzer` 或 `dumpsys meminfo` 越线 | 审查 `libtailscale.so` `-s -w` 裁剪与冗余反射表；若 API 29 FTS5 校验通过，评估 Room 切换平台 SQLite 省 1.8 MB | 限于打包与原生制品 |
| **7** | `libghostty-vt` v1.1 API 29 或 CJK 回归 | `WP-0.3` / `WP-2B.1` | `__tls_get_addr` 报错或宽字符错位 | 在独立制品 CI 修正 Zig/NDK sysroot 参数或宽字符表并重锁 SHA-256，达标后再过 `CF-1` | 限于预编译制品 |
| **8** | 双分发 Relay 缺真机 Host Plugin 联调条件 | `WP-4.4` | 无法直接验证线上 APNs/FCM 共存 | 用本地 Cloudflare Wrangler Mock Relay 对未修改 `heeler-android/plugin/helper` 实测正则、双 AAD 与 iOS 共存 | 零破坏线上用户 |
