<div align="center">

# Run Qwen4-35B on Your Laptop

**Qwen4-35B-A3B at 34.5 tokens/s on an 8 GB laptop GPU, with no SSD reads during generation**

RTX 5070 Laptop 8 GB · Core i7-13620H · 24 GB RAM · Windows 11 · strata-q4-lite 0.1.77

English | [中文](README_zh.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/p5-speed-dark.svg">
  <img alt="Decode speed: B* 9.8, J10 23.4, P5O-VR640 34.5 tokens/s. Time to first token: B* 51.0 s, J10 7.5 s, P5O-VR640 5.2 s." src="assets/p5-speed-light.svg">
</picture>

## Latest result: P5 (2026-12-21)

Qwen4-35B-A3B is a mixture-of-experts model: 35B parameters in total, about 3B active per token. On an 8 GB card, speed depends on where the experts are stored. The new profile **P5O-VR640** keeps every expert in VRAM (4,569) or system RAM (5,671) and none on the SSD, so the NVMe drive is no longer read while the model generates.

| | B* (old default) | J10 (P4 best) | **P5O-VR640** |
|---|---:|---:|---:|
| Decode speed | 9.80 tok/s | 23.43 tok/s | **34.5 tok/s** |
| Time to first token | 51.0 s | 7.52 s | **5.20 s** |
| End-to-end latency | 72.7 s | 14.2 s | **9.8 s** |
| Gap between tokens, p95 | 125 ms | 63 ms | **47 ms** |
| GPU energy per request | 0.554 Wh | 0.186 Wh | **0.146 Wh** |
| NVMe read per request | 51.1 GiB | 3.15 GiB | **40 MiB** |

Paired comparisons, with 95% intervals from a 10,000-sample clustered bootstrap:

- **vs B\***: decode **3.62×** faster [3.55, 3.69], first token 9.7× sooner, end to end 6.7× faster. P5O-VR640 won all 60 pairs.
- **vs J10**: decode **1.47×** faster [1.45, 1.48], first token 31% sooner, end to end 32% faster. It won all 48 pairs, and every greedy output was identical token for token.

**Stability.** A 32-minute continuous run (16 rounds, 192 requests) passed every G2 check. With 512-token prompts the first token came in 1.33 s, decoding ran at 34.0 tok/s, and the p95 gap was 47 ms. The first and last rounds stayed within the drift limit and gave the same anchor output. The whole run read 1.19 GiB from the drive.

**Multi-turn chat.** Prefix caching cut time to first token from 1.38 s on turn 1 to 0.66 s on turn 4. After a cancelled request, the next turn still reused 1,161 cached tokens.

## What changed

| | B* | J10 | P5O-VR640 |
|---|---:|---:|---:|
| Prefill chunk | 64 | 512 | 512 |
| VRAM reserve | 1,024 MiB | 1,024 MiB | 640 MiB |
| RAM budget | 2,048 MiB | 4,096 MiB | 5,120 MiB |
| Frozen expert-usage profile | off | on | on |
| Expert swaps per round | 0 | 64 | 64 |
| Experts on SSD | 4,990 | 2,041 | **0** |

In plain words:

1. **Larger prefill chunks** (64 → 512 tokens) give a much faster first token.
2. **A frozen usage profile plus live swaps** keeps the hottest experts on the GPU: 75% of expert calls are served from VRAM.
3. **A smaller VRAM reserve and a larger RAM budget** make room for every expert, so the SSD tier is empty.

| Stage | Best profile | Decode |
|---|---|---:|
| P3 | B*: experts streamed from the SSD | 9.8 tok/s |
| P4 | J10: chunk 512, usage profile and swaps | 23.4 tok/s |
| P5 | P5O-VR640: no experts on the SSD | **34.5 tok/s** |

## Run it

Weights come from [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) at revision `be0314c`: `Qwen4-35B-A3B-Compact.strata` and `Qwen4-35B-A3B-PLE-Q4.gguf`, 11.5 GB each. The engine is `strata-q4-lite` 0.1.77.

```powershell
strata-q4-lite --model Qwen4-35B-A3B-Compact.strata --ple-gguf Qwen4-35B-A3B-PLE-Q4.gguf `
  --device 0 --max-ctx 4096 --chunk 512 --parallel 1 --kv fp16 --elastic on --kv-init-cells 4096 `
  --vram-reserve-mib 640 --ram-budget-mib 5120 --ring-slots 512 --ple-io direct `
  --expert-order strp --usage-swaps 64 --usage-profile configs/frozen-p5/expert-profile.bin --serve
```

`--serve` runs the engine's request loop over stdin and stdout. Our launcher, which puts a local HTTP API in front of it, is not part of this repository.

The process peaks at about 12.5 GiB of committed memory. Start it with system commit at or below about 50%: during the benchmarks, peak commit reached roughly 90% of the limit on this 24 GB machine.

[`configs/profiles.json`](configs/profiles.json) lists the other profiles: `B-p5-ctx-8k` (8K context, 31.4 tok/s, nothing on the SSD), `B-j10-4k` (less RAM, 24 tok/s) and `B-star-4k` (the old default, kept for rollback).

## How it was measured

- **Workload.** Four synthetic task domains: Chinese extraction, rule following and summarization, code (Python and Rust), retrieval from long documents, and tool calls. Prompts of 512, 2,048 and 3,584 tokens; greedy decoding with a fixed seed.
- **Formal comparisons.** AB and BA sessions alternate in blocks, the GPU cools to within 5 °C between sides, and each request is paired with its twin.
- **Telemetry.** NVMe traffic comes from the drive's SMART counters and GPU energy from power sampling.
- **Code review.** Every batch of new benchmark code was reviewed once by an independent model before it ran on the GPU.

## Status and limits

- The launcher still defaults to B\*. The live HTTP smoke test of P5O-VR640 was postponed because desktop apps were using too much memory at the time, and switching the default waits for it.
- P5O-VR640 matches J10 token for token. Compared with B\*, the larger prefill chunk changes the numerics: 31 of 60 greedy outputs are identical, and the top-K KL lower bound is 0.10. This difference was reviewed and accepted when J10 was adopted.
- Speculative decoding with the official MTP draft model is blocked. A regression in engine 0.1.77 (upstream commit `57ff6341`) loads a 203 MiB fp32 trunk, which is projected to push memory past the 92% hard limit. It has not been measured.
- A variant with 32 swaps per round scored slightly higher in screening (geometric mean 37.18 vs 36.89) but has not had a formal paired run.
- The sealed blind test set has not been opened yet.

## Files

| Path | Contents |
|---|---|
| [`results/`](results) | Official P5 reports: paired runs against B\* and J10, the 32-minute G2 run, multi-turn prefix reuse, and two screening tables |
| [`configs/frozen-p5/`](configs/frozen-p5) | The frozen P5O-VR640 config, the expert-usage profile it loads, the 8K and mmap variants, and the B\* rollback |
| [`configs/profiles.json`](configs/profiles.json) | Every launcher profile with its exact engine flags |
| [`assets/`](assets) | Charts |

Paths inside the JSON files refer to the original working tree. Model weights, the engine binary, benchmark prompts and raw run logs are not included.
