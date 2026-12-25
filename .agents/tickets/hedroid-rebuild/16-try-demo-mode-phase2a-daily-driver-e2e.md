# 16: 用户态 `"Try Demo"`（`@DemoScope`）与 Phase 2A 日常可用 E2E 门禁

**What to build:** 对外开放用户可一键体验的 **`"Try Demo"`** 入口（首次引导、Agents Console 空态与 Settings 切换），由 Metro `@DemoScope` + 逼真流式/审批/离线演示剧本驱动，并完成 Phase 2A 全链路 E2E 自动化测试与真实 `herdr-core` 主机 Daily-Driver MVP 真机签收。

**PRD Mapping:** `WP-2A.5` · `Phase 2A` · `Track-Platform + Track-Verify` · Design: `docs/design/02-agents-console.png`

**Owner paths (strict write scope):** `:app/src/main/kotlin/.../demo/`, `:benchmark/`（早期冒烟）, `:app/src/androidTest/`

**Frozen inputs / contracts:** Ticket `05` `@DemoScope`、Ticket `07`/`10`/`13`/`14`/`15` 集成就绪

**Test seam(s):** 端到端 Demo Mode UI 测试旅程（启动 → Try Demo → Console → 流式 Chat → 审批 Blocked → 离线重开）+ 真实 `herdr-core` 真机 dogfood 清单
- **Catches:** 真实图与 Demo 图 Metro 绑定差异、导航死胡同、Demo 数据污染真实 HostRepository/Cache、日常 MVP 断连重连崩溃。
- **Misses:** 原生终端 TUI 交互（归 Phase 2B）与多后端协议（归 Phase 4）。

**Blocked by:** `07` `:core:ssh` 传输层、TOFU、`RouteRacer`、`Admission`、`step-ca`、mDNS 与 Tailscale FD 拨号, `10` Hosts 列表、CameraX+ZXing 配对（v1/v2/v3）、3 步向导与 Host Detail, `13` Chat 流核心（`PerChatStreamReducer`/`PreSendGate`）+ 3 大主力适配器 + 21 种 Blocked 模型, `14` Agents Console 三视图、New Agent 向导与 3 级列表字段解析, `15` Agent Detail Chat 视图、21 种核心 Blocked 卡片、纯文本 Composer 与离线 `Saved` 冷开

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] 首次启动引导、Agents Console 空态及 Settings（或 `⋮` 溢出菜单）提供清晰的 `"Try Demo"` 进入/退出切换，严格隔离于 `@DemoScope`，退出后不污染任何真实主机、密钥或缓存数据。
- [ ] Demo 剧本覆盖：Blocked 审批（含 diff）、Working 流式 Markdown（代码/表格/Thinking）、Done/Pinned、Offline `Saved` 会话，驱动核心 UI 测试稳定可复现。
- [ ] Connected E2E 测试跑通完整主旅程：`Launch → Try Demo → Agents Console → Streaming Chat → Approve Blocked → Offline Reopen`。
- [ ] 完成真实 `herdr-core` 主机 Daily-Driver dogfood 冒烟验收清单（直连/Tailscale 联通、发消息、流式渲染、审批、后台保活重连、离线打开）。
- [ ] DoD gate passes: `:app:connectedDemoDebugAndroidTest` + 真实 `herdr-core` dogfood 清单签收。

## Non-Goals & Guardrails

- 不在本票实现完整 Macrobenchmark / Baseline Profile / 60 分钟功耗压测（归 Ticket `36`）。
- 严禁修改业务模块内部核心逻辑（发现阻塞缺陷须回派对应 WP 修复）。
