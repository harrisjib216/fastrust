# json-repair-rs (Rust drop-in for Python's json_repair)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> json_repair's lenient JSON fixer rewritten in Rust with identical output, about 20-45x faster on broken LLM output.

| | |
|---|---|
| **Beats** | json_repair 0.64.10 (pure Python) |
| **Claimed result** | Small 238 B tool call: 86.0 us vs 2.6 us (32.8x); 116.1 KB truncated tool call: 37.28 ms vs 0.84 ms (44.6x); 110.8 KB nested payload: 31.84 ms vs 0.89 ms (35.8x); batch of 500 broken outputs: 14.85 ms vs 0.79 ms (18.9x) |
| **Workload** | repair_json and loads on malformed JSON resembling LLM outputs (truncation, single quotes, unquoted keys, trailing commas, code fences) |
| **Metric** | median latency |
| **Hardware** | Apple Silicon (Darwin arm64; model not stated) |
| **OS** | macOS |
| **Toolchain** | --release LTO build; Python 3.14.10 |
| **Last commit** | 2026-12-05 |
| **Platforms** | abi3 wheels for CPython 3.9-3.14 |
| **Install** | pip install json-repair-rs |
| **Links** | [repository](https://github.com/brixtonpham/json-repair-rs) · [documentation](https://pypi.org/project/json-repair-rs/) · [benchmark](https://github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d84800dce44cd06c8763/README.md) |

## Verdict

Speedups of 18.9x-44.6x on broken LLM-style JSON are consistent with moving json_repair's character-by-character Python parser into Rust, every timed workload asserts identical output, and upstream's core tests pass against it. The inputs are synthetic (a small tool call, a truncated 1,000-line payload from an upstream issue, a nested agent payload, a batch of 500 short outputs) and measured single-threaded.

**Why tier A:** First-party, but the benchmark script is public, asserts output equality, and the README states json_repair 0.64.10, Python 3.14.10, an LTO release build and Apple Silicon arm64 (chip model not named).

## Use it when

- Agent and tool-calling pipelines that repair many LLM JSON outputs per second

## Skip it when

- Outputs are usually valid JSON: json.loads already succeeds fast
- You use json_repair's schema= option (not implemented here)

## How it is fast

The repairing parser is a linear-time Rust state machine; in string mode it parses and re-serializes entirely in Rust and returns one Python str, allocating no intermediate Python objects.

## What it costs

- schema= raises NotImplementedError to stay dependency-free

## Problems with the evidence

- Synthetic inputs; single-machine measurements

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured against upstream `json_repair` v0.64.10 on Apple Silicon (`Darwin arm64`, Python 3.14.10, `--release` LTO build). Every workload asserts **exact output equality** before timing.
>
> — [github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d848…](https://github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d84800dce44cd06c8763/README.md)

> | Small LLM tool call (`repair_json`) | 238 B | 86.0 us | **2.6 us** | **32.8x** |
>
> — [github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d848…](https://github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d84800dce44cd06c8763/README.md)

> | Issue #245: 1,000-line truncated tool call (`repair_json`) | 116.1 KB | 37.28 ms | **0.84 ms** | **44.6x** | | Large nested agent payload (`repair_json`) | 110.8 KB | 31.84 ms | **0.89 ms** | **35.8x** |
>
> — [github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d848…](https://github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d84800dce44cd06c8763/README.md)

> | Batch of 500 mixed broken LLM outputs (`repair_json`) | 27.8 KB | 14.85 ms | **0.79 ms** | **18.9x** |
>
> — [github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d848…](https://github.com/brixtonpham/json-repair-rs/blob/350cfd030febb9eb00d4d84800dce44cd06c8763/README.md)

</details>
