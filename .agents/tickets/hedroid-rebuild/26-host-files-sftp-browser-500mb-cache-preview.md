# 26: Host Files SFTP 浏览与 500 MB 引用计数缓存预览

**What to build:** 在 `:feature:agent/files/` 实现只读 SFTP 远端文件浏览器与多格式预览器（`13`）：排序/隐藏文件/`~` 与 `Agent Directory` 快捷跳/最近变更绿点/搜索，手机紧凑屏拆分列表与全屏预览路由（平板/折叠屏走双栏），限制 `Source | Rendered` 仅在可渲染格式出现，接入 500 MB `size-mtime` + `openers` 引用计数缓存。

**PRD Mapping:** `WP-3.2` · `Phase 3` · `Track-UI/Agent-Files` · Design: `docs/design/13-host-files-preview.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../files/` 与对应单测/Roborazzi 快照

**Frozen inputs / contracts:** **CF-3 门禁**（`SftpClient`、`HostFileCacheStore`、`ComposerReferenceBus`）、`docs/PRD_EXECUTION_PLAN.md` §4.1（`13` 纠偏项）

**Test seam(s):** `HostFilesViewModel` + `HostFilesScreen` 对 Fake `SftpClient` + `HostFileCacheStore` + Roborazzi `13`
- **Catches:** 预览打开中文件被缓存淘汰、符号链接死循环、`~` 跳转路径注入、在 `.kt` 代码文件上误展示 `Rendered` 切换、超 20 MiB 图片 OOM。
- **Misses:** 各机型 `Media3` 硬解码器兼容性。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `19` Agent 终端视图、`AgentInputMode (Composer|DirectInput)` 与互斥挂载, `24` Settings 根页、主题切换、语音隐私配置与脱敏诊断导出（CF-3 准备）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **只读 SFTP 浏览**：支持排序、隐藏 dotfiles 开关、面包屑、`~` 与 `Agent Directory` 快捷跳、搜索、最近变更绿点、`EACCES`/空目录/符号链接安全处理。
- [ ] **响应式布局纠偏（`13`）**：紧凑手机屏将目录列表与文件预览拆为独立路由（避免上下堆叠局促）；平板/折叠屏使用 `ListDetailSceneStrategy` 双栏并排。
- [ ] **多格式预览与 `Source | Rendered` 纠偏**：**`Source | Rendered` 仅在 Markdown 等可渲染格式显示**（禁止在 `.kt` 等纯代码上显示）；支持代码/文本（横向滚动+行号+复制）、Markdown 渲染、图片（Coil 3 缩放，`20 MiB` 上限警告）、音视频（`Media3`）、二进制/超限兜底。
- [ ] **500 MB 离线缓存**：接入 `size-mtime` 版本化与 `openers` 引用计数缓存，显示离线已缓存徽标及未缓存离线错误。
- [ ] 支持 `Add Path to Message`（经 `ComposerReferenceBus`）与系统 `Share`。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest`（`files/`）+ Roborazzi `13` 全绿。

## Non-Goals & Guardrails

- 严禁修改 `:feature:agent/{chat,composer,terminal,panels,preview}/`。
- 不实现远端文件写/编辑功能（严格只读 SFTP）。
