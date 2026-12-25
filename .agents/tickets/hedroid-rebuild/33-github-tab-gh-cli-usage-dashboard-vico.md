# 33: GitHub Tab（`gh` CLI）与 Usage Dashboard（Vico 3.4 + 按主机限额）

**What to build:** 在 `:feature:code/github/` 实现零 OAuth 的远程 `gh` CLI GitHub Tab（根列表 + Issue Detail + PR Detail `12` 及全部写操作确认），在 `:feature:settings/usage/` 实现 Usage Dashboard（`11`：Vico `3.4.0` 图表 + 30 天热力图 + 严格按主机/账号隔离限额，**Claude Code 默认关闭并附免责声明**）。

**PRD Mapping:** `WP-4.3` · `Phase 4` · `Track-UI/Code + Track-UI/Settings` · Design: `docs/design/11-usage-dashboard.png`, `docs/design/12-github-pr-detail.png`

**Owner paths (strict write scope):** `:feature:code/src/main/kotlin/.../github/`, `:feature:settings/src/main/kotlin/.../usage/` 与对应测试/Roborazzi 快照

**Frozen inputs / contracts:** **CF-4 门禁**（`GitHubCliClient`、`UsageCollector`）、`usage-v1.json`、`pricing.json`、`docs/PRD_EXECUTION_PLAN.md` §4.1（`11`/`12` 纠偏项）、不变量 #6 / #7

**Test seam(s):** `GitHubViewModel` + `UsageViewModel` + `usage-v1.json` + Roborazzi `11`/`12`
- **Catches:** **Usage Limits 误跨主机求和（违背不变量 #6）**、**Claude Code Limits 默认开启或缺失 `get_usage`/钥匙串免责声明**、未计价 Token 未披露、PR Detail `Diff` 列换行与评论代码溢出、`gh` 未登录死路、Windows 主机误露 Usage 入口。
- **Misses:** 真实 GitHub GraphQL API 速率限制突发波动。

**Blocked by:** `25` Git Changes、Unified & Side-by-Side Diff 与 Commit History, `26` Host Files SFTP 浏览与 500 MB 引用计数缓存预览, `27` Port Preview（回环 SSH 隧道 WebView + 截图直发 Agent）, `28` Background Work、Artifacts 与 Swarm 3 标签浮层, `29` Resume Conversation（含完整历史预览）与 Hand Off, `30` 随包 `HostHelper`（74 文件 `helper.zlib` + SHA-256 + 9 状态机 + 3 目录树预览，CF-4）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **GitHub Tab 根页与 Issue Detail**：零 OAuth 经远程 `gh` CLI 读取 PR/Issue；筛选栏、速率限制倒计时、`gh` 缺失/未登录终端直开引导、Room 3 离线缓存横幅。
- [ ] **PR Detail（`12` 纠偏）**：**修复 `Diff` 列异常换行及评论内联代码横向溢出（补横滑 + 复制）**；支持 Checks/Diff 钻取、折叠已解决评论、内联媒体（Coil 3）、`Send to Agent...` 及 **Comment / Approve / Merge（策略选择）/ Close 写操作确认弹窗**。
- [ ] **Usage Dashboard（`11` 纠偏，不变量 #6）**：All Hosts vs 单 Host、`Est. Cost | Tokens`、`Today/7d/30d`（**提高 `7 Days` 选中态对比度**）、Hero + Billing Reset Day + **未计价 Token 披露**、Vico `3.4.0` 柱状图 + 30 天热力图、多账号后缀与多账号目录发现引导、离线缓存横幅。
- [ ] **Usage Limits 强约束**：**Claude Code 默认关闭**（附非官方 `get_usage` 声明与 macOS 钥匙串说明），Codex/Agy 默认开启（`--no-codex-limits` / `--no-agy-limits`），**严格 per-Host / per-Account 绝不跨主机求和**；Windows 主机隐藏 Usage（不变量 #7）；100% 通过 `usage-v1.json`。
- [ ] DoD gate passes: `./gradlew :feature:code:testDebugUnitTest :feature:settings:testDebugUnitTest` + Roborazzi `11`/`12` 全绿。

## Non-Goals & Guardrails

- 严禁修改 `:feature:code/git/` 或 `:feature:settings/{root,diagnostics}/`。
- 不实现 GitHub OAuth 登录流。
