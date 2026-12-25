# Hedroid 全应用 UI 设计稿索引（Google Stitch）

- **Stitch 项目在线预览**：https://stitch.withgoogle.com/projects/13005991027118553916
- **Project ID**：`13005991027118553916`
- **Design System ID**：`assets/f22383434bb54853ba64ee7324a02fb8`（Display Name: `Hedroid`）
- **生成模型**：`GEMINI_3_8_FLASH`（`MOBILE`）
- **覆盖范围**：全应用 **17 个核心页面**，统一复用同一套 Design System
- **设计语言基线**：Android 16/17 Material 3 Expressive + 克制 Liquid Glass（悬浮 Composer / Extra Keys / 底部决策卡片 / 隧道地址栏）+ 对齐 ChatGPT / Claude / Gemini 移动端流畅暗黑工程体验（无 iOS 导航/瞬移齿轮怪癖）

## 统一 Design System Token

| Token | 取值 |
| :--- | :--- |
| `colorMode` | `DARK`（`#0B0D10` 画布 / `#141820` 卡片 / 1px 细边线） |
| `customColor` | `#6366F1`（Indigo 主色，辅以 Emerald 运行态 / Amber 审批与警告 / Rose 危险语义色） |
| `headlineFont` / `bodyFont` | `GEIST` |
| `labelFont` / Code | `JETBRAINS_MONO` |
| `roundness` | `ROUND_FULL`（胶囊 / Expressive 柔和大圆角） |

---

## 全应用 17 页完整目录（按功能域分组）

### 1. Agents Console 与会话启动 / 恢复
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **02** | **Agents Console 首页** | 780×1768 | [02-agents-console.png](./02-agents-console.png) | `45f1061758294b93be37aafbcd9997df` | `projects/13005991027118553916/files/db152edf75e24bac8d01b4159d89822e` |
| **05** | **New Agent & Git Worktree 向导** | 780×2052 | [05-new-agent-wizard.png](./05-new-agent-wizard.png) | `1e82feb530f74b8599b695244be159c8` | `projects/13005991027118553916/files/a7cfc802e96f47cfa0ac2bf0e2445e67` |
| **16** | **Resume Conversation 与转录预览** | 780×1768 | [16-resume-conversation.png](./16-resume-conversation.png) | `cf61eee458fb4d00aed017ee251a3d15` | `projects/13005991027118553916/files/2a04fffd0fbd4d8281d7aa8abdd23b27` |

### 2. Agent Detail：流式 Chat、审批卡片与协同浮层
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **AI Coding Agent Chat（流式 Markdown 打字机）** | 780×2472 | [01-agent-chat-streaming.png](./01-agent-chat-streaming.png) | `5fa846be2c524d0eadc18bc4812435d9` | `projects/13005991027118553916/files/7a555d0d81844996a5069cfbad92688f` |
| **03** | **Approval Required（阻塞审批与 Diff 决策卡片）** | 780×1768 | [03-blocked-approval.png](./03-blocked-approval.png) | `1e9f009c385b4230b46820ffa27ec1ba` | `projects/13005991027118553916/files/93e087c5a50a4a718dd6f9cb99f1be0e` |
| **15** | **Swarm / Background Work / Artifacts 浮层** | 780×1768 | [15-swarm-artifacts-sheet.png](./15-swarm-artifacts-sheet.png) | `242d575602a44f24a981091b2bab2061` | `projects/13005991027118553916/files/676de91510864c2ca8d1ff038a5a744f` |

### 3. 原生终端（`libghostty-vt`）与 Shell 列表
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **04** | **Native Live Terminal（CJK 对齐 + Extra Keys）** | 780×1768 | [04-native-terminal.png](./04-native-terminal.png) | `75a8bc1229f4424eb096416585b6d8a8` | `projects/13005991027118553916/files/5223de4b7f624b3c9356237790772557` |
| **06** | **Terminals 标签页（By Workspace / By Host）** | 780×1768 | [06-terminals-tab.png](./06-terminals-tab.png) | `a84d843b8aa84ead852386ad19ed8fa3` | `projects/13005991027118553916/files/5cfb727c0e9c4c20a47041c8332632c8` |

### 4. 代码审查、文件浏览、端口预览与 GitHub
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **07** | **Git Changes & Unified File Diff Viewer** | 780×1768 | [07-git-changes-diff.png](./07-git-changes-diff.png) | `c1e08a65ee9943d883d84d8ae24506af` | `projects/13005991027118553916/files/1be28884415748e99a2c5ea675fc1d5f` |
| **12** | **GitHub PR Detail（`gh` CLI + Send to Agent）** | 780×2504 | [12-github-pr-detail.png](./12-github-pr-detail.png) | `933e509bcd7e4894b46099dd0a9e4f5e` | `projects/13005991027118553916/files/46e7bf96685e41cfbdb3ebc3c5115f1c` |
| **13** | **Host Files SFTP 浏览与代码预览** | 780×2052 | [13-host-files-preview.png](./13-host-files-preview.png) | `fc393872f51e41b1b4afe285addcd83f` | `projects/13005991027118553916/files/c99c64f144a54d4a81e2a2e0573249ce` |
| **14** | **Port Preview（SSH 隧道 WebView + 截图发送）** | 780×1768 | [14-port-preview.png](./14-port-preview.png) | `1efe25d05f4140f7aebff04e7e8cec15` | `projects/13005991027118553916/files/f1a9ab8f66ce40a2abdc0b5f8574e9a4` |

### 5. Hosts、QR 配对与 Host Helper 运维
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **08** | **Hosts 标签页（多路由 / Tailscale / 指标）** | 780×1768 | [08-hosts-tab.png](./08-hosts-tab.png) | `ae61d27740eb4023b0c8fd02f34a72e6` | `projects/13005991027118553916/files/df165cf1e6ad43ee80de5f58eeab929f` |
| **09** | **Host Detail（预检 / 多路由 / Host Helper）** | 780×2136 | [09-host-detail-helper.png](./09-host-detail-helper.png) | `4e44f01c44ec4c97ba7edeb0883ecaa8` | `projects/13005991027118553916/files/17c730bbe70040d48721db6246714578` |
| **10** | **QR Scan to Pair（mDNS 本地发现兜底）** | 780×1768 | [10-qr-pairing.png](./10-qr-pairing.png) | `9f39d3bab3234b85ac4710b9f7606285` | `projects/13005991027118553916/files/67158e5596614cf1a97912da56fef4ad` |

### 6. 用量仪表盘与系统设置
| 序号 | 页面名称 | 尺寸 | 本地预览图 | Screen ID | HTML File ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **11** | **Usage Dashboard & Per-Host Rate Limits** | 780×1938 | [11-usage-dashboard.png](./11-usage-dashboard.png) | `f380869f999b485091cfb557ee575dc1` | `projects/13005991027118553916/files/999358095bc84ff584e01b9282b41c08` |
| **17** | **Settings（全量 M3 Expressive 分组设置）** | 780×2548 | [17-settings-root.png](./17-settings-root.png) | `e5dfd457a5e54d9a8e5b7f487e6580a4` | `projects/13005991027118553916/files/b913d09e9c0e45e2ae3776e568de4f3d` |
