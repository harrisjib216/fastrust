# Picomatch Mortis (Rust port of picomatch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of picomatch's glob matcher that passes all 1,977 upstream tests but matches about 18x slower than picomatch on Node.

| | |
|---|---|
| **Beats** | picomatch (commit 4f41a8e) on Node.js 24.18.0, the JavaScript glob matcher it ports |
| **Claimed result** | Median of three runs, 1,000,000 matches over four precompiled pattern/input pairs: picomatch on Node 7,184,496 ops/s vs direct native Rust 395,048 ops/s (picomatch about 18.2x faster); Rust through the synchronous proof bridge 11,602 ops/s |
| **Workload** | Four precompiled pattern/input pairs (a globstar, a negative extglob, a three-digit brace range and an extglob suffix), rotated, 75% matches; 10,000 warm-up calls then 1,000,000 timed matches per run. |
| **Metric** | throughput (matches per second) |
| **Hardware** | AMD Ryzen 9 3950X |
| **OS** | Windows 11 (build 10.0.26200) |
| **Toolchain** | rustc 1.97.1, release profile |
| **Measured** | 2026-08-01 |
| **Last commit** | 2026-08-01 |
| **Platforms** | Any platform with a Rust toolchain; the compatibility bridge needs Node.js |
| **Install** | Build from the repository (cargo build --release) |
| **Links** | [repository](https://github.com/LubuSeb/picomatch-mortis) · [benchmark](https://github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578bd94a9c0c5bc25/BENCHMARK.md) |

## Verdict

The port passes picomatch's 1,977 upstream tests, but matches 395,048 times per second against picomatch's 7,184,496 on Node: about 18x slower, and 34x slower again through its JavaScript compatibility bridge. The author presents it as a compatibility port, not a speedup.

**Why tier A:** Public benchmark scripts with npm commands, CPU, OS, Node and rustc versions, the pinned reference commit and per-run results.

## Use it when

- You need picomatch-compatible glob semantics in a Rust program or CLI without Node, and 0.4 million matches per second is enough
- Bounded matching that fails explicitly on pathological patterns instead of backtracking indefinitely

## Skip it when

- Speed matters: picomatch on Node is about 18x faster, and globset is the usual Rust choice
- Calling it from JavaScript through the bridge, which runs at 11,602 matches per second

## How it is fast

It isn't: patterns compile to ECMAScript regular expressions executed by the safe regress interpreter with execution-fuel accounting, while picomatch uses V8's optimizing RegExp engine.

## What it costs

- Execution fuel and bounds cost throughput in exchange for predictable worst cases

## Problems with the evidence

- A microbenchmark on four patterns; a hackathon project

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> - Date: 2026-08-01 - OS: Windows 11, build 10.0.26200 - CPU: AMD Ryzen 9 3950X - Node.js: 24.18.0 - Active rustc: 1.97.1 - Build profile: release
>
> — [github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578…](https://github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578bd94a9c0c5bc25/BENCHMARK.md)

> - Reference and direct native: 10,000 warm-up calls, then 1,000,000 matches.
>
> — [github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578…](https://github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578bd94a9c0c5bc25/BENCHMARK.md)

> | Pinned Picomatch / Node.js | 1,000,000 | 7,184,496 ops/s | 7,153,342 ops/s | 7,255,715 ops/s | **7,184,496 ops/s** | | Rust API, direct native | 1,000,000 | 395,936 ops/s | 395,048 ops/s | 393,696 ops/s | **395,048 ops/s** | | Rust through proof bridge | 25,000 | 9,855 ops/s | 11,602 ops/s | 12,144 ops/s | **11,602 ops/s** |
>
> — [github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578…](https://github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578bd94a9c0c5bc25/BENCHMARK.md)

> Picomatch is about 18.2x faster than the direct native path in this microbenchmark.
>
> — [github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578…](https://github.com/LubuSeb/picomatch-mortis/blob/d0684188b1c39275f3caaab578bd94a9c0c5bc25/BENCHMARK.md)

</details>
