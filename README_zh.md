<div align="center">

# Run Qwen4-35B on Your Laptop

**8 GB 笔记本显卡跑 Qwen4-35B-A3B：每秒 34.5 个 token，生成时不读 SSD**

RTX 5070 Laptop 8 GB · Core i7-13620H · 24 GB 内存 · Windows 11 · strata-q4-lite 0.1.77

[English](README.md) | 中文

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/p5-speed-dark.svg">
  <img alt="解码速度：B* 9.8，J10 23.4，P5O-VR640 34.5 token/s。首 token 时间：B* 51.0 秒，J10 7.5 秒，P5O-VR640 5.2 秒。" src="assets/p5-speed-light.svg">
</picture>

## 最新结果：P5（2026-12-21）

Qwen4-35B-A3B 是混合专家模型，总参数 35B，每个 token 只激活约 3B。在 8 GB 显卡上，速度取决于专家放在哪里。新档位 **P5O-VR640** 把全部专家放进显存（4,569 个）和内存（5,671 个），SSD 上一个都不放，所以生成时不再读 NVMe 盘。

| | B*（原默认） | J10（P4 最佳） | **P5O-VR640** |
|---|---:|---:|---:|
| 解码速度 | 9.80 tok/s | 23.43 tok/s | **34.5 tok/s** |
| 首 token 时间 | 51.0 秒 | 7.52 秒 | **5.20 秒** |
| 端到端时间 | 72.7 秒 | 14.2 秒 | **9.8 秒** |
| token 间隔 P95 | 125 ms | 63 ms | **47 ms** |
| 每请求 GPU 耗电 | 0.554 Wh | 0.186 Wh | **0.146 Wh** |
| 每请求 NVMe 读盘 | 51.1 GiB | 3.15 GiB | **40 MiB** |

配对比较，95% 区间来自 1 万次聚类 bootstrap：

- **对 B\***：解码快 **3.62 倍** [3.55, 3.69]，首 token 快 9.7 倍，端到端快 6.7 倍。60 对全部胜出。
- **对 J10**：解码快 **1.47 倍** [1.45, 1.48]，首 token 时间少 31%，端到端时间少 32%。48 对全部胜出，贪心输出逐 token 完全一致。

**稳定性。** 连续 32 分钟（16 轮、192 个请求）通过全部 G2 检查。512 token 输入的首 token 时间 1.33 秒，解码 34.0 tok/s，间隔 P95 47 ms。首轮和末轮在漂移限值以内，锚点输出一致。在 32 分钟计分窗口内，整盘 SMART 物理读取共 1.19 GiB（每请求 6.3 MiB，文件层专家读取为 0；首次冷启动加载模型一次性读取约 10.5 GiB）。

**多轮对话。** 前缀缓存让首 token 时间从第 1 轮的 1.38 秒降到第 4 轮的 0.66 秒。取消一次请求后，下一轮仍复用了 1,161 个缓存 token。

## 改了什么

| | B* | J10 | P5O-VR640 |
|---|---:|---:|---:|
| 预填充分块 | 64 | 512 | 512 |
| 显存预留 | 1,024 MiB | 1,024 MiB | 640 MiB |
| 内存预算 | 2,048 MiB | 4,096 MiB | 5,120 MiB |
| 冻结的专家使用画像 | 关 | 开 | 开 |
| 每轮专家交换 | 0 | 64 | 64 |
| SSD 上的专家 | 4,990 | 2,041 | **0** |

简单说：

1. **预填充分块加大**（64 → 512 token），首 token 快很多。
2. **冻结画像加动态交换**，把最常用的专家留在显卡上：75% 的专家调用由显存直接完成。
3. **显存预留调小、内存预算调大**，所有专家都放得下，SSD 层清空。

| 阶段 | 最佳档位 | 解码 |
|---|---|---:|
| P3 | B*：专家从 SSD 流式读取 | 9.8 tok/s |
| P4 | J10：分块 512，使用画像和交换 | 23.4 tok/s |
| P5 | P5O-VR640：SSD 上不放专家 | **34.5 tok/s** |

## 运行

权重来自 [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) 的 `be0314c` 版本：`Qwen4-35B-A3B-Compact.strata` 和 `Qwen4-35B-A3B-PLE-Q4.gguf`，各约 11.5 GB。引擎是 `strata-q4-lite` 0.1.77。

```powershell
strata-q4-lite --model Qwen4-35B-A3B-Compact.strata --ple-gguf Qwen4-35B-A3B-PLE-Q4.gguf `
  --device 0 --max-ctx 4096 --chunk 512 --parallel 1 --kv fp16 --elastic on --kv-init-cells 4096 `
  --vram-reserve-mib 640 --ram-budget-mib 5120 --ring-slots 512 --ple-io direct `
  --expert-order strp --usage-swaps 64 --usage-profile configs/frozen-p5/expert-profile.bin --serve
```

`--serve` 让引擎通过标准输入输出收发请求。我们在它前面加了一层本地 HTTP 接口，那个启动器没有放进本仓库。

进程峰值提交内存约 12.5 GiB。启动前系统提交内存最好在 50% 左右或更低：基准测试时，这台 24 GB 机器的提交内存峰值到过上限的 90% 左右。

[`configs/profiles.json`](configs/profiles.json) 收录了各启动档位：`B-p5-daily-4k`（上文 `P5O-VR640`，桌面显存负载轻时最快）、`B-p5-vr1024-4k`（同样零 SSD 专家层，将 `--vram-reserve-mib` 调至 `1024`，适合同时开着其他桌面程序时使用）、`B-p5-daily-mmap-4k`（只读 `mmap` PLE，每请求 0.0935 Wh）、`B-p5-ctx-8k`（8K 上下文，31.4 tok/s，SSD 上不放专家）、`B-j10-4k`（4 GiB 内存预算，23.4 tok/s）和 `B-star-4k`（保守回退基线）。

## 怎么测的

- **任务。** 四类合成任务：中文信息提取、规则遵循和归纳，代码（Python 和 Rust），长文档检索，工具调用。输入长度 512、2,048、3,584 token，贪心解码，固定种子。
- **正式对比。** AB 和 BA 两种顺序按块交替，两侧之间等 GPU 降温到 5 °C 以内，每个请求和对侧同一请求配对。
- **遥测。** NVMe 读写量取自硬盘 SMART 计数，GPU 耗电来自功率采样。
- **代码审查。** 每批新的测试代码在上 GPU 前，都由另一个模型独立审查一次。

## 现状与限制

- **桌面显存余量（2026-12-30 实机 HTTP 验证）。** 在同时开着其他桌面 GPU 程序时，预留 640 MiB 的 `B-p5-daily-4k` 在生成途中触发了 416 MiB 软显存保护线（最低空闲显存 394 MiB）；改用预留 1,024 MiB 的 `B-p5-vr1024-4k`（SSD 专家数仍为 0）后完整跑完回环 HTTP 测试（最低空闲显存 516 MiB，取消后重试解码 26.2 tok/s，对照 `J10` 为 21.2 tok/s）。平时同时开着桌面程序建议用 `B-p5-vr1024-4k`，桌面显存空闲充裕时用 `B-p5-daily-4k`；启动器默认档仍保留 `B-star-4k` 作为保守回退。
- P5O-VR640 与 J10 逐 token 一致。和 B\* 相比，分块加大改变了数值：60 个贪心输出里 31 个相同，top-K KL 下界 0.10。这个差异在采用 J10 时已审核并接受。
- **MTP 投机解码源码补丁。** 原版 `strata-q4-lite` 0.1.77 在 `Q4Mtp::load` 中未初始化 `I.use_q8_trunk`，导致分配 203 MiB 的 fp32 主干而非 54 MiB 的 `Q8_G64` 主干，在 24 GB 内存机器上预计超过 92% 提交上限。[`patches/`](patches) 中的两份源码补丁已修复 Q8 主干初始化（减少 97 MiB 预留）及主机端 FP16 最近偶数舍入 scale 转换（126,975 个边界样例 0 误差，已编译验证 `sm_120`/`sm_120a` 目标文件），待后续链接完整 Windows 可执行文件并实测端到端 MTP 速度。
- 每轮交换 32 次的变体在筛选里分数略高（几何平均 37.18 对 36.89），还没有做正式配对测试。
- 封存的盲测集还没有打开。

## 文件

| 路径 | 内容 |
|---|---|
| [`results/`](results) | P5 正式报告：对 B\* 和 J10 的配对测试、32 分钟 G2 运行、多轮前缀复用，以及两张筛选表 |
| [`configs/frozen-p5/`](configs/frozen-p5) | 冻结的 P5O-VR640 配置、它加载的专家使用画像、8K 和 mmap 变体、B\* 回退配置 |
| [`configs/profiles.json`](configs/profiles.json) | 全部启动档位及其引擎参数 |
| [`assets/`](assets) | 图表 |
| [`patches/`](patches) | Blackwell `sm_120` MTP Q8 主干初始化与主机端 FP16 最近偶数舍入源码补丁 |

JSON 里的路径指原工作目录。仓库不含模型权重、引擎二进制、测试题目和原始运行日志。
