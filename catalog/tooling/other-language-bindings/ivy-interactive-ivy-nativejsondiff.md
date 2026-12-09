# Ivy.NativeJsonDiff (RFC 6902 JSON diff/patch for .NET via Rust FFI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (C ABI) with a C# P/Invoke wrapper` · `MIT` · 🟢 active

> A Rust-backed RFC 6902 JSON diff for .NET that is 2.5-7.4x faster than managed libraries on very large state trees but loses on several payloads and at applying patches.

| | |
|---|---|
| **Beats** | JsonDiffPatch.Net (Newtonsoft.Json), the long-standing .NET JSON diff library; also SystemTextJson.JsonDiffPatch and JsonPatch.Net |
| **Claimed result** | BENCHMARKS.md, end-to-end diff (mean): VeryLargeStateTree 18,393.71 us vs JsonDiffPatch.Net 136,289.89 us (7.41x), SystemTextJson.JsonDiffPatch 44,981.07 us (2.45x), JsonPatch.Net 53,438.97 us (2.91x); LargeStateTree 717.72 us vs 1,766.34 us (2.46x); Large 487.54 us vs JsonPatch.Net 218.51 us (0.45x). Patch apply VeryLargeStateTree 20,168.21 us vs SystemTextJson.JsonDiffPatch 1,658.92 us (0.09x) and JsonPatch.Net 311.73 us (0.02x). |
| **Workload** | BenchmarkDotNet over 7 payload categories up to about 2 MB (Large, DeepNested, ArrayHeavy, ApiResponse, ConfigFile, LargeStateTree, VeryLargeStateTree): end-to-end diff from raw JSON strings, diff with competitors given pre-parsed DOMs, and patch apply. |
| **Metric** | mean time and allocated bytes |
| **Hardware** | Apple M4 Max |
| **OS** | macOS |
| **Toolchain** | .NET 10.0.0, Arm64 RyuJIT AdvSIMD, BenchmarkDotNet v0.14.0 ShortRun |
| **Measured** | 2026-04-12 |
| **Last commit** | 2026-04-12 |
| **Platforms** | .NET on Windows, Linux and macOS, x64 and arm64 |
| **Install** | dotnet add package Ivy.NativeJsonDiff |
| **Links** | [repository](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff) · [documentation](https://www.nuget.org/packages/Ivy.NativeJsonDiff) · [benchmark](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md) |

## Verdict

Billed as 'the fastest JSON diff and patch library for .NET', it wins end-to-end diffs on large state trees (18,393.71 us vs 136,289.89 us for JsonDiffPatch.Net, 7.41x, and 2.45x over SystemTextJson.JsonDiffPatch) and allocates far less, but in the same table JsonPatch.Net is faster on the Large, ArrayHeavy and ConfigFile payloads (0.45x, 0.64x, 0.73x), every managed library beats it on most payloads once JSON is pre-parsed, and for patch apply SystemTextJson.JsonDiffPatch is roughly 4-38x faster on every payload (derived from page data). The README bolds the native column in every row, including the rows it loses.

**Why tier A:** BenchmarkDotNet suite in the repository with the machine, runtime and JIT stated (Apple M4 Max, .NET 10.0.0, Arm64 RyuJIT AdvSIMD); first-party and a ShortRun job (3 iterations).

## Use it when

- You diff large JSON documents (hundreds of KB to MB) straight from strings and care about allocations and GC pressure
- You are replacing JsonDiffPatch.Net, which is slowest at large scale

## Skip it when

- You already hold parsed JsonNode/JToken objects: the managed libraries are faster then
- Your workload is mostly applying patches: SystemTextJson.JsonDiffPatch and JsonPatch.Net are much faster
- Your documents are small to medium, where JsonPatch.Net often wins

## How it is fast

Both documents are passed as raw UTF-8 bytes to Rust, which parses and diffs them without building a managed DOM, so the .NET side allocates almost nothing; the cost is a fixed FFI round-trip and re-parsing on every call.

## What it costs

- Native binaries per platform instead of a pure managed package
- FFI round-trip overhead on every call

## Problems with the evidence

- ShortRun job (3 iterations, 1 launch), first-party
- Results differ sharply by payload shape and by whether parsing is included
- README bolds the native result in every row regardless of which is fastest

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> *Auto-generated on 2026-04-12. Run on Apple M4 Max, .NET 10.0.0, Arm64 RyuJIT AdvSIMD.*
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | VeryLargeStateTree | **18,393.71 us / 121.8 KB** | 136,289.89 us / 83.9 MB (7.41x) | 44,981.07 us / 31.8 MB (2.45x) | 53,438.97 us / 61.9 MB (2.91x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | LargeStateTree | **717.72 us / 40.5 KB** | 1,766.34 us / 4.3 MB (2.46x) | 861.40 us / 1.7 MB (1.20x) | 852.54 us / 2.0 MB (1.19x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | Large | **487.54 us / 26.5 KB** | 501.18 us / 1.1 MB (1.03x) | 286.07 us / 678.4 KB (0.59x) | 218.51 us / 854.1 KB (0.45x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | ArrayHeavy | **164.73 us / 114.7 KB** | 217.00 us / 795.9 KB (1.32x) | 1,976.87 us / 2.8 MB (12.00x) | 105.99 us / 339.1 KB (0.64x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | ConfigFile | **10.61 us / 5.5 KB** | 23.31 us / 79.2 KB (2.20x) | 9.51 us / 28.0 KB (0.90x) | 7.69 us / 27.6 KB (0.73x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | VeryLargeStateTree | **20,168.21 us / 6.9 MB** | 291,134.40 us / 197.4 MB (16.32x) | 1,658.92 us / 4.7 MB (0.09x) | 311.73 us / 507.3 KB (0.02x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | DeepNested | **3.90 us / 1.8 KB** | 12.19 us / 65.9 KB (3.13x) | 881 ns / 4.3 KB (0.23x) | 1.42 us / 5.7 KB (0.36x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> | ApiResponse | **57.31 us / 32.7 KB** | 118.96 us / 494.4 KB (2.08x) | 1.52 us / 7.5 KB (0.03x) | 4.61 us / 9.6 KB (0.08x) |
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> *Benchmarks run with BenchmarkDotNet v0.14.0, ShortRun job (3 iterations, 1 launch, 3 warmup).
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/BENCHMARKS.md)

> The fastest JSON diff and patch library for .NET — powered by native Rust.
>
> — [github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862…](https://github.com/Ivy-Interactive/Ivy.NativeJsonDiff/blob/44a166d79af61862a12a107ee18582b9cf6752ee/README.md)

</details>
