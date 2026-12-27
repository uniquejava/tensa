# M2 Max 上的 VoxCPM2 提速实测

2026-12-23 [工单 #1](https://github.com/uniquejava/tensa/issues/1) 验收通过并关闭 · 2026-12-27 更新至 v0.15.0

**保留 32×32 分块。** 在 15 步、非流式 Hi-Fi 中文合成中，生成 12 秒音频的服务端中位耗时从
16.804 秒降至 11.900 秒，节省 4.904 秒（29.18%）。三组共 15 对请求，每对的音频块数和样本数都相同，
PCM 逐字节一致。[32×32 内核](../../crates/ops/src/metal.rs#L308)在满足条件时自动启用，无需改变合成参数。

<a id="ticket"></a>

## 12 月 23 日的端到端验收

在 Mac Studio M2 Max（38 核 GPU、96 GB 统一内存）上，用同一份 `mlx-community/VoxCPM2-8bit`
快照 `d52725898a0675703f7f9ddc5a4d1a3cdbb99032` 对比两份 Release 构建。
两版均基于 `a75bcad`，编译选项和本地改动相同，只切换四组投影的分块方式。

| 输入 / 种子 | 服务端中位耗时（32×64 → 32×32） | 降幅 | 毫秒/块 | 音频时长 | 块数 | 样本数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 中文 / 42 | 16.804 → 11.900 秒 | 29.18% | 224.05 → 158.67 | 12.00 秒 | 75 | 576,000 |
| 中英混读 / 7 | 7.579 → 5.349 秒 | 29.42% | 222.91 → 157.32 | 5.44 秒 | 34 | 261,120 |
| 多句长文本 / 2026 | 24.983 → 17.845 秒 | 28.57% | 229.20 → 163.72 | 17.44 秒 | 109 | 837,120 |

每组两版各预热一次，再串行测五对，交替切换先后顺序。30 次正式请求全部命中提示音缓存，三组降幅均超过工单建议的 10% 门槛。
表中耗时取 `x-tensa-elapsed-ms`。中文请求从发出到收完 WAV 的中位耗时为 16.816 → 11.911 秒。

复测时先用基线版合成[公开参考句 `PROMPT_TTS`](../../benchmarks/run_metal_shootout.py#L24)（10 步、种子 42）。
把同一份 WAV 同时传给两版的 `refAudioBase64` 和 `promptAudioBase64`，原句作为 `promptText`。
两版均使用 15 步 CFM、CFG 2、温度 1、原速、原音高、48 kHz 单声道，开启 `CFG-Zero*`。
省略风格指令，以[保留续写上下文](../../models/voxcpm/crates/engine/src/core/model/voxcpm2.rs#L1929)。
逐对解码 WAV 并比较 PCM。[工单验收评论](https://github.com/uniquejava/tensa/issues/1#issuecomment-7995758758)保留了三段输入和每次计时。

流式对照中，两版各收到 12 段、176,640 个样本，拼接后的 PCM 完全一致。
[普通合成脚本](../../benchmarks/run_metal_shootout.py#L51)每版运行四次，吞吐从 1.12 倍实时提高到 1.59 倍。
脚本未固定种子，这组数据只用于比较吞吐。

## v0.15.0 升级后复核

本仓库在上游 [v0.15.0](https://github.com/tyrchen/tensa/releases/tag/v0.15.0) 的基础上保留了优化。[设备和尺寸筛选](../../models/voxcpm/crates/engine/src/metal_runtime/ops.rs#L23)
仅匹配 M2 Max、Metal 3 和四组 22 行投影。[线性层](../../models/voxcpm/crates/engine/src/metal_runtime/ops.rs#L123)
只对无偏置 BF16 权重调用 `linear_bf16_32x32`。其他形状、设备、带偏置或量化权重沿用默认路径。

- [分派范围测试](../../models/voxcpm/crates/engine/src/metal_runtime/ops.rs#L1205)和[输出逐位一致性及边界测试](../../crates/ops/src/metal.rs#L1690)通过。
  本机 Release 用 8-bit 快照、15 步合成了 3.04 秒的非静音 WAV（48 kHz、145,920 个样本）。
  本次只复核功能，未重跑上表的双版本计时，也未加载完整 BF16 检查点。
- [8-bit 仿射量化测试](../../models/voxcpm/crates/engine/tests/voxcpm_metal_e2e.rs#L595)在组大小为 32 时，`max_rel_bf16` 约为 0.06052，超过阈值 0.02。
  纯上游 v0.15.0 的结果相同。该用例使用 7 行输入和量化权重，未触发 22 行 BF16 优化。下次升级可按[上游同步指南](../guides/upstream-merge.md)复核。

## 初测时如何定位耗时

初测使用 Tensa 0.6.2 Release（代码参照 `9679a97`）和同一模型快照，固定一条 19.319 秒的本地中英参考音频及逐字稿。
这组数据用于定位耗时，参考音频与正式验收不同，不能跨表比较总耗时。

用临时 Rust 探针请求本机 [语音接口](../../crates/server-builtins/src/tts.rs#L585)，
首轮 15 步预热，随后按 8、10、15、15、10、8、10、8、15 步顺序运行。
全部命中提示音缓存。下表为三次测量的中位数，取服务端返回的
[耗时、音频长度和音频块数](../../crates/server-builtins/src/tts.rs#L1318)。

| CFM 步数 | 合成用时 | 音频时长 | 音频块数 | 每块用时 |
| --- | ---: | ---: | ---: | ---: |
| 15 | 10.405 秒 | 6.72 秒 | 42 | 247.74 毫秒 |
| 10 | 8.128 秒 | 7.20 秒 | 45 | 180.62 毫秒 |
| 8 | 6.512 秒 | 6.72 秒 | 42 | 155.05 毫秒 |

同一步数下的重复请求返回完全相同的 WAV。8 步与 15 步的输出块数相同，每增加一步，
每块平均多耗时约 13.2 毫秒。降低步数仅用于定位耗时，正式验收仍保留 15 步。
[作者脚本](../../benchmarks/run_metal_shootout.py#L51)使用默认 10 步英文普通合成，
本机四次合计 23.04 秒音频用时 20.453 秒，约 1.13 倍实时，可作为回归对照。

以下命令用于单次检查本地 Hi-Fi 音色。将 `VOICE_ID` 设为带续写音频和逐字稿、无默认风格指令的音色 ID。
若服务启用鉴权，先设置 `TENSA_API_KEY`。参考录音和输出均不进入版本库。

```sh
python3 - <<'PY'
import http.client, json, os
req = dict(model="voxcpm2-8bit", voice=os.environ["VOICE_ID"], seed=42,
           input="你听，雨停了。要不要出去走走？我知道附近有一家小店，咖啡特别好喝。",
           inferenceTimesteps=15, cfgValue=2, useCfgZeroStar=True, temperature=1, speed=1,
           pitchSemitones=0, stream=False, saveArtifact=False)
headers = {"Content-Type": "application/json"}
if key := os.getenv("TENSA_API_KEY"):
    headers["Authorization"] = "Bearer " + key
conn = http.client.HTTPConnection("127.0.0.1", 8420, timeout=90)
try:
    conn.request("POST", "/v1/audio/speech", json.dumps(req), headers)
    with conn.getresponse() as resp:
        if resp.status != 200:
            raise SystemExit(f"HTTP {resp.status}")
        resp.read()
        for name in ("x-tensa-elapsed-ms", "x-tensa-duration-ms",
                     "x-voxcpm-patches", "x-voxcpm-prompt-cache-hit"):
            print(name, resp.getheader(name))
finally:
    conn.close()
PY
```

## 两种分块的实测

[每个音频块的解码](../../models/voxcpm/crates/engine/src/core/model/voxcpm2.rs#L1438)
会重复执行 [CFM 迭代](../../models/voxcpm/crates/engine/src/core/model/metal_layers.rs#L2162)。
当前模型的块长为 4，CFG 打开时，[两路输入](../../models/voxcpm/crates/engine/src/core/model/metal_layers.rs#L2033)
合起来有 `2 × (2 + 1 + 4 + 4) = 22` 行。检查模型权重可见，这里的 12 层 DiT 投影使用 BF16。
[Metal 3 的默认分派](../../crates/ops/src/metal.rs#L432)对这些尺寸选择 32×64。

使用本机 Release 随附的 [Metal 3 着色器](../../crates/ops/shaders/dense_bf16.metal#L379)，
临时 Swift 探针逐层载入真实权重，按项目顺序拼接 [QKV](../../models/voxcpm/crates/engine/src/core/model/metal_layers.rs#L564)
和 [gate/up](../../models/voxcpm/crates/engine/src/core/model/metal_layers.rs#L931)。
每层按顺序测试 `(K,N)` 为 (1024,2560)、(2048,1024)、(1024,8192)、(4096,1024)
的四次无偏置乘法。输入为种子 42 的合成 BF16 数据，各层独立，未模拟注意力或完整语音推理。
每组 128 个线程，交替测试两种分块，每个命令缓冲区重复三遍，GPU 起止时间差除以三。
预热三组后取 15 组中位数，两轮分别启动进程。

| 48 次投影合计 | 默认 32×64 | 优化 32×32 | BF16 输出逐字节相同 |
| --- | ---: | ---: | ---: |
| 第一轮 | 13.686 毫秒 | 9.083 毫秒 | 48/48 |
| 第二轮 | 13.628 毫秒 | 9.019 毫秒 | 48/48 |

两轮的投影合计用时均下降约 34%。更窄的分块让同一输出宽度的线程组数量翻倍。
正式验收的诊断构建生成 23 个音频块，四组投影各命中 3,864 次。具体收益来源仍要用
[Apple Metal 性能计数器](https://developer.apple.com/documentation/xcode/finding-your-metal-apps-gpu-occupancy)
检查，整机 GPU 利用率无法单独说明原因。实际解码还包含自回归计算、同步和音频解码，
整段音频的收益以端到端对照为准。
