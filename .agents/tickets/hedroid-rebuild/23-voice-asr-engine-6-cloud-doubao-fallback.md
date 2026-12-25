# 23: Voice ASR 引擎（端侧 + 6 云端 + 火山引擎 Doubao 2.0 WS→WAV 降级）

**What to build:** 在 `:core:data/voice/` 实现完整语音输入引擎：系统端侧 `SpeechRecognizer.createOnDeviceSpeechRecognizer` + 6 大云端 ASR 厂商（含火山引擎 Doubao 2.0 精确 4B 二进制 WS 协议与断连自动降级 `bigmodel_nostream` WAV 批处理）、域名级隐私授权闸门、2 分钟上限、失败重试缓存与内置/蓝牙麦克风切换。

**PRD Mapping:** `WP-2C.3` · `Phase 2C` · `Track-Engine/Data` · Design: `N/A`

**Owner paths (strict write scope):** `:core:data/src/main/kotlin/.../voice/`（除 `sherpa/` 归 Ticket `35`）与对应 MockWebServer 单测

**Frozen inputs / contracts:** **CF-2 门禁**、`docs/PRD_EXECUTION_PLAN.md` §2（`C-12`）、§5.5（6 云端 ASR 与 Doubao 2.0 帧规格）

**Test seam(s):** `VoiceAsrEngine` 对 MockWebServer HTTP/WS 的协议与故障注入测试
- **Catches:** 未经用户授权直接向目标域名上传音频、火山引擎 4B 帧头/末帧负序号（`-seq`）编码错误、热词超 100 字未截断、WS 断连丢弃已录音频未降级批处理、报错 `45000002` 未映射 `.emptyTranscript`、ElevenLabs 付费 `keyterms` 未受控。
- **Misses:** 真实嘈杂环境声学 WER 与蓝牙 SCO 设备切换硬件延迟。

**Blocked by:** `08` `HerdrCoreBackend` Gen-1 二进制协议与 `HostCapabilities`, `09` 混合存储（Room 3 + FTS5 + 私有文件缓存）、Tink 与 24 规则脱敏器, `11` `specialUse` FGS、`lmkd` 进程死亡恢复、Deep Link 与全局 2FA 宿主（CF-2）

**Status:** ready-for-agent

## Acceptance Criteria

- [ ] **隐私授权闸门**：首次向新云端域名发送音频前触发授权契约（`Send Recordings to <host>?`），记录已授权域名列表；支持内置/蓝牙麦克风切换。
- [ ] 支持端侧 `SpeechRecognizer.createOnDeviceSpeechRecognizer` 及全部 **6 大云端厂商**：`openai`（`gpt-transcribe`）、`deepinfra`（`Qwen/Qwen3-ASR-1.7B`）、`elevenlabs`（`scribe_v3`，付费 `keyterms` 独立开关 + 字符/数量校验）、`siliconflow-cn`（`Qwen/Qwen3-ASR-1.7B`）、`volcengine`（`volc.seedasr.sauc.duration`）、`custom`（仅 `https://` 无凭据/query/fragment）。
- [ ] 支持共享 Keywords/Prompt（`Vocabulary:` 行同步至 deepinfra/siliconflow-cn/custom）。
- [ ] **火山引擎 Doubao 2.0 精确契约**：4B 帧头 `[0x11, (kind<<4)|flags, ser<<4, 0x00]` + 大端 `Int32 seq`（末帧 `flags=0b0011` 且 **`-seq`**）+ `UInt32 len`；16kHz/16-bit/单声道 **`6400B / 200ms`** 分片；`bigmodel_async` 热词 `<= 100` 字；错误 `45000002 → .emptyTranscript`；握手/流收尾 `10s`、批处理 `90s`。
- [ ] **Stream → Batch 无损降级**：流式录制同步留存本地 WAV，若 `finish()` 抛非 `.emptyTranscript` 错误且时长达标，自动使用捕获的 `fallback` 实例上传 `bigmodel_nostream`。
- [ ] 强制 `2 分钟` 单次上限与失败重试缓存（保留未成功上传录音供重试）。
- [ ] DoD gate passes: `./gradlew :core:data:testDebugUnitTest`（Voice ASR + Doubao 二进制帧与降级测试）100% 绿。

## Non-Goals & Guardrails

- 按需下载的离线 `sherpa-onnx` 包归 Ticket `35`（严禁打入基础包）。
- 严禁触碰 `:feature:agent` 或 UI 层。
