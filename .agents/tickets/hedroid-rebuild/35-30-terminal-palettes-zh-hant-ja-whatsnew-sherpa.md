# 35: 30 套 JSON 终端配色、`zh-Hant`/`ja` i18n、What's New 与按需 `sherpa-onnx`

**What to build:** 交付全量 **30 套数据驱动 JSON 终端 ANSI 配色**（含 Theme & Colors 实时预览）、从 4,982 条 iOS `.xcstrings` 补齐 **`zh-Hant` 与 `ja`**（含 4 语种占位符一致性 CI 校验）、首次更新 **What's New 多媒体轮播**（尊重 `Reduce Motion` 海报降级），以及严格排除出基础包的**按需下载离线 `sherpa-onnx` 语音包**。

**PRD Mapping:** `WP-4.5` · `Phase 4` · `Track-UI/Settings + Track-Terminal + Track-Engine/Data` · Design: `docs/design/17-settings-root.png`

**Owner paths (strict write scope):** `:core:terminal/src/main/assets/palettes/`, `:core:ui/src/main/res/values-{b+zh+Hant,ja}/`, `:feature:settings/src/main/kotlin/.../whatsnew/`, `:core:data/src/main/kotlin/.../voice/sherpa/`

**Frozen inputs / contracts:** **CF-4 门禁**（`TerminalPaletteSchema`）、Ticket `04` i18n 管线、Ticket `17` JSON 配色加载器、Ticket `23` `VoiceAsrEngine`

**Test seam(s):** 30 套配色 JSON schema 校验 + 4 语种格式符一致性校验 + What's New `Reduce Motion` 单测 + `apkanalyzer` 基础包零 `sherpa-onnx` 检查
- **Catches:** 非法 hex/缺失 ANSI 槽位的配色 JSON、翻译缺失或占位符 `%1$s`/`%2$d` 错位引发运行时 `IllegalFormatException`、忽略系统 `Reduce Motion`、`sherpa-onnx` 误打入基础 APK 撑爆 25 MB 预算。
- **Misses:** 小语种人工母语措辞润色。

**Blocked by:** `25` Git Changes、Unified & Side-by-Side Diff 与 Commit History, `26` Host Files SFTP 浏览与 500 MB 引用计数缓存预览, `27` Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）, `28` Background Work、Artifacts 与 Swarm 3 标签浮层, `29` Resume Conversation（含完整历史预览）与 Hand Off, `30` 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **30 套终端 ANSI JSON 配色**：全部通过 `TerminalPaletteSchema` 校验并在 Theme & Colors 提供实时终端色块预览；切换即时生效不重启终端会话。
- [ ] **`zh-Hant` 与 `ja` i18n**：完成 4,982 键对应语种落盘与术语清洗；CI 自动化校验 `en`/`zh-Hans`/`zh-Hant`/`ja` 键覆盖与全部格式化占位符严格一致。
- [ ] **What's New 轮播页**：首次版本更新展示横向多媒体引导页；开启系统 `Reduce Motion` 时自动降级为静态海报。
- [ ] **按需 `sherpa-onnx`**：实现下载清单校验（SHA-256）与挂载加载，`apkanalyzer` 断言 Release 基础 APK **零 `sherpa-onnx` 原生库或模型文件**。
- [ ] DoD gate passes: 配色 schema + 4 语种校验 + What's New Roborazzi + `apkanalyzer` 基础包隔离检查全绿。

## Non-Goals & Guardrails

- 严禁将 `sherpa-onnx` `.so` 或权重打入基础 APK。
- 严禁破坏已完成的 `en`/`zh-Hans` 键值。
