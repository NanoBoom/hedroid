# 36: Macrobenchmark、Baseline Profiles 与 §9.1 全量 GA NFR/SLO 验收门禁

**What to build:** 在 `:benchmark/` 与 `scripts/ci/` 完成真机 ARM64 全量性能基准测试、Baseline Profile 生成与打包（`profileinstaller:1.4.1`）、R8 Full Mode Release 瘦身与全部 **7 行 §9.1 定量 NFR/SLO 发版门禁**验收（启动、120Hz 流式帧时、离线冷开、25 MB 体积、250 MB 内存与 0 泄漏、60 分钟后台功耗、安全/16 KB/LGPL CI 审计）。

**PRD Mapping:** `WP-4.6` · `Phase 4` · `Track-Verify` · Design: `N/A`

**Owner paths (strict write scope):** `:benchmark/`, `scripts/ci/`, `:app/src/main/baseline-prof.txt`（仅生成物）

**Frozen inputs / contracts:** 全部前置工作包（`16`/`18`/`20`/`22`/`23`/`31`–`35`）均已完成并合入 `main`、`docs/PRD_EXECUTION_PLAN.md` §9.1 & §9.2

**Test seam(s):** 中端 ARM64 真机 Macrobenchmark + `apkanalyzer` + LeakCanary + `dumpsys meminfo` + 60 分钟 `dumpsys batterystats` + CI 安全/ABI 审计脚本
- **Catches:** `TTID > 450 ms` / `TTFD > 650 ms`、120Hz `p95 > 8.3 ms` / `p99 > 12 ms` / 掉帧 `>= 1%` / 历史项非 0 重组、Release Split APK `> 25 MB`、`PSS > 250 MB` / Native `> 96 MB` / 50 次切换泄漏、后台 `>= 1.5%/h` / 持续 wakelock、R8 混淆误删动态资源或反射类、`Align < 0x4000`、LGPL 静态合并。
- **Misses:** 极小众长尾 OEM 定制 ROM 的偶发兼容性问题。

**Blocked by:** `16` 用户态 `"Try Demo"`（`@DemoScope`）与 Phase 2A 日常可用 E2E 门禁, `18` Tier-2 无头网格快照草稿提取器（`Claude`/`Codex`/`Agy`）, `20` Terminals 标签页、New Terminal 向导与侧边缩略图抽屉, `22` 多模态 Composer（64/8 MiB）、Skills、Snippets、`/` & `!` 与全 41 种 Blocked UI, `23` Voice ASR 引擎（端侧 + 6 云端 + 火山引擎 Doubao 2.0 WS→WAV 降级）, `31` 剩余 3 后端（`HerdrTui` NDJSON v17–22、`Tmux -C`、`Rex` WS）, `32` 可选预编译 Overlay：ZeroTier（`libzt.so`）与 LGPL-3.0 隔离 EasyTier（`libeasytier.so`）, `33` GitHub Tab（`gh` CLI）与 Usage Dashboard（Vico 3.4 + 按主机限额）, `34` 双分发 APNs+FCM Push Relay、`HERDR-ACTIVITY:1` Live Updates 与 Glance Widgets, `35` 30 套 JSON 终端配色、`zh-Hant`/`ja` i18n、What's New 与按需 `sherpa-onnx`

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **冷启动**：Baseline Profile 生效，真机 `TTID <= 450 ms`，`TTFD（缓存 Console）<= 650 ms`。
- [ ] **120Hz 流式渲染**：200 条历史 + 300 字素/s + 代码块/表格场景下，`p95 <= 8.3 ms`、`p99 <= 12 ms`、掉帧 `< 1%`、历史项 **0 次重组**。
- [ ] **离线冷开**：200 条消息 Saved Chat 文件缓存可读首帧 `<= 150 ms`。
- [ ] **安装包体积**：Release `arm64-v8a` Split APK 基础包 **`<= 25 MB`**（R8 Full Mode + 优化资源压缩生效，含 `keep.xml` 校验）。
- [ ] **内存与泄漏**：5 并发 1 万行终端 + 2 流式聊天下 `PSS <= 250 MB`、Native Heap `<= 96 MB`、50 次 Chat↔Terminal 切换 **0 泄漏**。
- [ ] **后台功耗**：`specialUse` FGS + 2 空闲主机息屏 60 分钟浸泡测试：**`< 1.5%/h`**、CPU 唤醒 `< 3%`、**0 持续 partial wakelock**。
- [ ] **安全与 ABI 红线**：全 Release `.so` `readelf -l Align >= 0x4000`、`allowBackup="false"`、24 规则脱敏测试全绿、`libeasytier.so` 独立动态库、`sherpa-onnx` 不在基础包。
- [ ] DoD gate passes: 全量 §9.1 指标报告归档 + Release R8 Full Mode 冒烟通过（GA 签收）。

## Non-Goals & Guardrails

- `:benchmark/` 为纯验证模块，严禁在本票擅自改动生产代码逻辑（发现性能/内存/体积越线须开回对应 WP 修复后重跑）。
