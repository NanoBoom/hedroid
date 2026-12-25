# 22: 多模态 Composer（64/8 MiB）、Skills、Snippets、`/` & `!` 与全 41 种 Blocked UI

**What to build:** 在 `:feature:agent/composer/` 交付完整多模态输入体验（图片/视频/连拍 ≤10、EXIF 与原文件名剥离、Windows 保留名清洗、64 MiB POSIX `.part` 与 8 MiB Windows `terminal.put` 双上限暂存）、`/` Skills 补全、Snippets 速插（含 `catalogUnreadable` 非破坏保护）、`!` 命令模式以及全 **41 种 Blocked 卡片 UI 模板**。

**PRD Mapping:** `WP-2C.2` · `Phase 2C` · `Track-UI/Agent-Composer` · Design: `docs/design/01-agent-chat-streaming.png`, `docs/design/03-blocked-approval.png`

**Owner paths (strict write scope):** `:feature:agent/src/main/kotlin/.../composer/` 与对应单测/Compose UI 测试

**Frozen inputs / contracts:** Ticket `15` 基础 Composer、Ticket `21` 全 10 适配器与 41 Blocked 模型、`docs/ARCHITECTURE_PLAN.md` §6.1 #3

**Test seam(s):** 附件暂存/清洗管线单测 + Skills/Snippets 测试 + 全 41 种 Blocked Compose UI 测试
- **Catches:** EXIF 或原始文件名泄漏、Windows 保留设备名（`CON`/`PRN`/`AUX`/`NUL`/`COM1-9`/`LPT1-9`）上传失败、超 64/8 MiB 未拦截、未走原子 `.part` 校验重命名、Snippets 目录不可读时误覆写原文件、任一 Blocked 类型漏配 UI 模板。
- **Misses:** 个别 OEM 系统相册/相机返回异常 Uri 权限。

**Blocked by:** `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开, `21` 剩余 7 个 Chat 适配器与剩余 20 种 Blocked 模型（总计 41 种）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **附件暂存完整契约**：支持图片 + **视频**、连拍 **`<= 10` 张**（不写入系统相册）；强制**剥离 EXIF 与原始文件名**；强制清洗 Windows 保留设备名；严格区分 **64 MiB POSIX SFTP 原子 `.part` + 字节校验重命名** 与 **8 MiB Windows `terminal.put`**；图片预览上限 `20 MiB`。
- [ ] **`/` Skills 补全**：经 Marker 帧 SSH 探测（`4 KiB` 头 / `64 KiB` 读取上限），按主机能力门控（Windows 隐藏）。
- [ ] **Snippets 速插**：全局有序目录，遇 `catalogUnreadable` 时仅展示恢复提示，**严禁覆写原文件（不变量 #5）**。
- [ ] 支持 `!` Shell 命令模式输入与明确视觉标识。
- [ ] 完成全部 **41 种 `BlockedDialogKind`** 的 UI 渲染模板（Trust / Permission / 多页 Q&A Wizard / Plan & Spec / Turn & Fork / `GenericDialogExcerpt` 兜底），权限/规则升级统一折叠在 `More Options`（不变量 #3）。
- [ ] DoD gate passes: `./gradlew :feature:agent:testDebugUnitTest`（暂存/清洗/Skills/Snippets/41 Blocked UI）100% 绿。

## Non-Goals & Guardrails

- 语音 ASR 后端引擎归 Ticket `23`。
- 严禁触碰 `:feature:agent/{terminal,files,preview,panels}/`。
