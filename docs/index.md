# Docs

Documentation for Tensa: user-facing guides under [`guides/`](guides/) and the multi-page GitHub Pages site (`index.html`, `inference.html`, `training.html`, `api.html`).

## Guides

| Guide | Topic |
| ----- | ----- |
| [同步上游版本](guides/upstream-merge.md) | `uniquejava/tensa` 的线性 rebase、强推、保留的优化和回归检查 |
| [`guides/inference.md`](guides/inference.md) | 11 multimodal model families, CLI, OpenAI/Anthropic/Realtime/Decide HTTP & WebSocket APIs, Studio UI |
| [`guides/training.md`](guides/training.md) | Zero-PyTorch native GPU training (`sft`, `dpo`, `grpo`, `router`, `cartridge`, Strands Decider, `/v1/train/sessions/*`) |
| [`guides/benchmarks.md`](guides/benchmarks.md) | Hardware inference cohorts & zero-PyTorch training parity benchmarks (Apple Metal & NVIDIA CUDA) |
| [`guides/architecture.md`](guides/architecture.md) | Design pillars, workspace layout, crate dependencies, publish order, and building from source (macOS / Linux CUDA) |

## Research

| Memo | Question | Outcome |
| ---- | -------- | ------- |
| [M2 Max 上的 VoxCPM2](research/spike-voxcpm2-m2-max.md) · [#1](https://github.com/uniquejava/tensa/issues/1) | 15 步 Hi-Fi 合成能否提速并保持 PCM 一致？ | 中文样例的服务端中位耗时下降 29.18%，三组共 15 对 PCM 逐字节一致。升级至 v0.15.0 后保留优化，已通过合成功能验证。 |
