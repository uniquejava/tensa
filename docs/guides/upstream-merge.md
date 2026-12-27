# uniquejava/tensa 同步上游版本

**默认用线性 rebase，再强推本仓库的 `main`。** 保持 `tyrchen/tensa` 的历史原样，只在选定版本后重放本仓库的提交，不创建合并提交。

1. 在干净的 `main` 上执行 `git fetch --no-tags origin main`，用 `old=$(git rev-parse FETCH_HEAD)` 记下远端提交。检查 `git log --left-right --oneline "$old"...HEAD`，先处理远端独有的改动。
2. 从 `upstream` 获取并核对目标标签。把 `base` 设为上次同步的上游版本，`target` 设为新版本。运行 `git rebase --no-rebase-merges --onto "$target" "$base" main`，将冲突解决在对应提交中。
3. 用 `git log --oneline "$target"..HEAD` 核对提交，`git rev-list --count --merges "$target"..HEAD` 应为 0。按下文检查代码和功能。
4. 执行 `git push --no-follow-tags --force-with-lease=refs/heads/main:"$old" origin main:main`。若远端已变化，先核对新增提交。推送后确认 `git ls-remote origin refs/heads/main` 与本地 `HEAD` 一致。

若 HTTPS 凭据缺少更新 `.github/workflows` 所需的 `workflow` 权限，把推送命令中的 `origin` 换成已授权的 `git@github.com:uniquejava/tensa.git`，保留相同的提交校验。

## 解决冲突时保留什么

- **保留 VoxCPM2 优化**（[本仓库 #1](https://github.com/uniquejava/tensa/issues/1)）。[共享算子](../../crates/ops/src/metal.rs)提供 `linear_bf16_32x32`。[VoxCPM](../../models/voxcpm/crates/engine/src/metal_runtime/ops.rs) 仅在 M2 Max 的 Metal 3 路径上，对四种 22 行、无偏置的 BF16 DiT 投影启用它。上游移动模块时跟随新路径，其他形状和设备沿用默认分派。
- **不再补回 Qwen4 Metal 缓存补丁**（[上游 #83](https://github.com/tyrchen/tensa/issues/83)）。[#192](https://github.com/tyrchen/tensa/pull/192) 修复了设备缓冲区清零和填充，[#210](https://github.com/tyrchen/tensa/pull/210) 修复了分配时忽略 `Placement` 的问题。沿用上游的 [Metal 实现](../../crates/metal/src/context.rs)和 [Backend 默认实现](../../crates/core/src/device.rs)。

## 变基后怎么确认

2026-12-27 同步至 [v0.15.0](https://github.com/tyrchen/tensa/releases/tag/v0.15.0)（`b3c7ecf`）。用 `git diff --stat "$target" HEAD -- '*.rs'` 对照目标版本。本次只有上面两个 VoxCPM 优化相关的 Rust 文件有差异。升级时在 M2 Max 上跑这三项回归测试，确认每项都实际运行。

```sh
cargo test --locked -p tensa-metal --test conformance test_should_respect_placement_for_filled_and_zeroed_buffers
cargo test --locked -p tensa-ops --lib test_should_match_default_bf16_bits_and_preserve_tile_edges
cargo test --locked -p tensa-voxcpm --lib test_should_limit_narrow_tiles_to_m2_max_dit_projections
```

用 `make build-cli` 构建。在独立端口用原配置试跑，重启时沿用 `tensa-service` 的启动参数，再查 `http://127.0.0.1:8420/health` 的版本。

- **Qwen4** 用 `maxPrefixCache: 4`，不重载模型，连续给 `qwen4-reasoner` 发 8 个不同问题。通过 `/v1/contexts` 确认缓存 ID 轮换，8 次都应正常返回。v0.11.0 在第 6 次报 `MetalBuffer::as_mut_bytes`，v0.15.0 全部通过。
- **VoxCPM2** 用本机 8-bit 权重、15 步合成短句，检查 48 kHz WAV 有效且非静音。上次未用完整 BF16 权重做端到端验证。

v0.15.0 全量测试有 15 项失败，逐项在纯上游同标签复现（Qwen4 5、Gemma4 4、Strands Decider 3、Lance 1、训练 API 1、VoxCPM 8-bit 量化误差 1）。下次按测试名和报错对照目标标签，不能只比失败总数。
