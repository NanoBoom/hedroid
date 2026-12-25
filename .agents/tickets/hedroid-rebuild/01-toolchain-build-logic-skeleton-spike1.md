# 01: 工具链、`build-logic` 与 13+2 模块骨架（Spike #1）

**What to build:** 建立 Hedroid 全部 **13+2 拓扑骨架**（13 个产品子工程 + 复合构建 `build-logic` + 测试专属 `:benchmark`）与 `gradle/libs.versions.toml` 基线，并用单模块冒烟实测验证 2026 年 12 月最新工具链兼容性（Phase 0 Spike #1）。

**PRD Mapping:** `WP-0.1` · `Phase 0` · `Track-Platform/Build` · Design: `N/A`

**Owner paths (strict write scope):** `build-logic/`, `gradle/libs.versions.toml`, `settings.gradle.kts`, `build.gradle.kts`, 各模块空壳 `build.gradle.kts` 及最小 `AndroidManifest.xml`

**Frozen inputs / contracts:** `docs/ARCHITECTURE_PLAN.md` §3、`docs/PRD_EXECUTION_PLAN.md` §2（`C-01`、`C-04`）、§3.1

**Test seam(s):** Gradle 约定插件 + Room 3 KSP + Metro + Haze + Robolectric `4.18`（`compileSdk 37.1`）构建与单测接缝
- **Catches:** AGP `9.5.3` Built-in Kotlin 与 Kotlin `2.5.0` / KSP `2.3.15` / Metro `1.6.1` FIR/IR 冲突、`org.jetbrains.kotlin.android` 误应用、`allowBackup` 配置漂移、Robolectric 对 `compileSdk 37.1` 的不兼容。
- **Misses:** 真机运行时性能、Rust 原生交叉编译与 `libghostty-vt` 动态库加载。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] `settings.gradle.kts` 包含 13 个产品子工程（`:app`、`:feature:workspace`、`:feature:agent`、`:feature:code`、`:feature:hosts`、`:feature:settings`、`:core:ssh`、`:core:terminal`、`:core:ui`、`:core:data`、`:engine:protocol`、`:engine:chat`、`:native:russh-ffi`）+ `includeBuild("build-logic")` + `:benchmark`；严格禁止出现 `:feature:console`。
- [ ] `build-logic` 使用裸 `CommonExtension`，标准 Android 模块**不应用** `org.jetbrains.kotlin.android`（AGP `9.5.3` Built-in Kotlin 默认开启）。
- [ ] 锁定 `compileSdk = 37 (minorApiLevel = 1)`、`targetSdk = 36`、`minSdk = 29`、Gradle `9.6.0`、Kotlin `2.5.0`、Compose Compiler `2.5.0`、Compose BOM `2026.12.00`、KSP `2.3.15`、Room 3 `3.0.3`、Metro `1.6.1`、Haze `2.3.0`、Roborazzi `1.82.0` + Robolectric `4.18`（若 `37.1` 不兼容则在测试约定插件中全局锁定 `@Config(sdk = [36])`）。
- [ ] 全局禁止实验性 Context Parameters 与 `molecule-runtime`；`:app` `AndroidManifest.xml` 显式声明 `allowBackup="false"` 并配置 `dataExtractionRules`。
- [ ] `:engine:protocol` 与 `:engine:chat` 保持纯 Kotlin JVM（零 Android SDK 依赖），`:core:terminal` 不依赖 `:engine:chat`，5 个 `:feature:*` 不依赖 `:core:data`。
- [ ] 记录 Spike #1 实测结论（含最终通过的四元组版本，若 AGP `9.5.3` 拒绝 Kotlin `2.5.0` 覆盖则回退到最高全绿版本）。
- [ ] DoD gate passes: `./gradlew assembleDebug testDebugUnitTest spotlessCheck lintDebug`

## Non-Goals & Guardrails

- 不编写业务 UI、SSH 协议或 Rust 实现（Rust 归 Ticket `02`，预编译制品归 Ticket `03`）。
- 不读取或引用 `.env` 与 `.agents/plugins/stitch/mcp_config.json`。
- 不触碰 `docs/ARCHITECTURE_PLAN.md` 与 `docs/PRD_EXECUTION_PLAN.md`。
