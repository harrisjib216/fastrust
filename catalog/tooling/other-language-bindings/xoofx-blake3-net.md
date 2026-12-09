# Blake3.NET (Blake3.Native: the Rust blake3 crate wrapped for .NET, against its own C# port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `C# P/Invoke wrapper over the Rust blake3 crate (Blake3.Native); fully managed C# in Blake3 3.0+` · `BSD-2-Clause` · 🟢 active

> The Rust BLAKE3 wrapper for .NET is now only 12-22% faster than the same author's pure C# port, which replaced it as the default package in 3.0.

| | |
|---|---|
| **Beats** | The same repository's fully managed C# Blake3 3.0 package (now the default), plus .NET's System.Security.Cryptography.SHA256, Blake2Fast and Blake3.Managed |
| **Claimed result** | Hasher.Hash mean, Ryzen 9 9950X: 100 bytes managed 123.12 ns vs native 138.03 ns (1.12); 64 KiB 6,030.67 ns vs 4,987.99 ns (0.83); 10 MB 907,587.73 ns vs 756,075.81 ns (0.83). M4 Pro 4 bytes 49.87 ns vs 52.63 ns (1.06). Managed Blake3 at 64 KiB vs SHA256 23,581.89 ns (3.91), Blake2Fast 59,733.70 ns (9.91); '11% faster to 22% slower' than Blake3.Native |
| **Workload** | One-shot BLAKE3 hashing of random buffers from 4 bytes to 10 MB, serial and with explicit parallel joins |
| **Metric** | mean time per hash (BenchmarkDotNet ShortRun) |
| **Hardware** | AMD Ryzen 9 9950X (16 cores); Apple M4 Pro (14 cores) |
| **OS** | Windows 11 25H2; macOS Tahoe 26.5.1 |
| **Toolchain** | .NET SDK 10.0.302 (.NET 10.0.10, RyuJIT x86-64-v4) and .NET 10.0.5 on ARM64; BenchmarkDotNet 0.15.8; native side blake3 crate 1.8.2 with LTO |
| **Last commit** | 2026-09-27 |
| **Platforms** | .NET on Windows, Linux and macOS (x64, ARM64) with per-platform native binaries |
| **Install** | dotnet add package Blake3.Native |
| **Links** | [repository](https://github.com/xoofx/Blake3.NET) · [documentation](https://www.nuget.org/packages/Blake3.Native) · [benchmark](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md) |

## Verdict

Through 2.x this package shipped the Rust implementation; in 3.0 the author made a pure C# port the default because it comes within reach of native: on a Ryzen 9 9950X Blake3.Native is only 12-22% faster from 1 KB to 10 MB, and the managed port is 11% faster at 100 bytes (5% faster at 4 bytes on an M4 Pro). The big wins over SHA256 (3.9x at 64 KiB) belong to the BLAKE3 algorithm, which the managed port gets too; the native library's remaining edge is modest and comes with per-platform binaries.

**Why tier A:** First-party, but the BenchmarkDotNet project is in the repository and the results state the CPUs, OSes, .NET SDK and runtime versions; runs are ShortRun (3 iterations), which the author flags as indicative.

## Use it when

- Hashing large buffers where the last 15-20% matters and shipping native binaries is acceptable

## Skip it when

- Small inputs (around 100 bytes and below), where the managed Blake3 3.0 package was as fast or faster
- Deployments that avoid native dependencies (trimmed, AOT or unusual platforms): use the managed Blake3 package

## How it is fast

Blake3.Native calls the official Rust blake3 crate with its hand-written SIMD kernels (AVX-512/AVX2/NEON) through P/Invoke; the managed port uses .NET hardware intrinsics to reach most of the same throughput without a native library.

## What it costs

- Per-platform native binaries in the package
- P/Invoke call overhead dominates tiny inputs

## Problems with the evidence

- ShortRun BenchmarkDotNet jobs (3 iterations); the parallel table includes an inconsistent native result at 1 MB
- The comparison against SHA256 and Blake2 measures the BLAKE3 algorithm, not Rust

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> > **Breaking change in 3.0:** In versions 2.x and earlier, the `Blake3` package uses the native Rust > implementation. Starting with 3.0, `Blake3` is fully managed.
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/readme.md)

> Across the x64 and ARM64 measurements, it ranges from about **11% >   faster to 22% slower** than `Blake3.Native`.
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> AMD Ryzen 9 9950X 4.30GHz, 1 CPU, 32 logical and 16 physical cores .NET SDK 10.0.302
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> | 'Blake3 default' | 100      |     123.12 ns |      0.984 ns |     0.054 ns |  1.00 |   3,211 B |         - |          NA | | 'Blake3 native'  | 100      |     138.03 ns |      2.187 ns |     0.120 ns |  1.12 |     355 B |         - |          NA |
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> | 'Blake3 default' | 65536    |   6,030.67 ns |     17.941 ns |     0.983 ns |  1.00 |   8,169 B |         - |          NA | | 'Blake3 native'  | 65536    |   4,987.99 ns |     86.206 ns |     4.725 ns |  0.83 |     360 B |         - |          NA |
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> | 'Blake3 default' | 10000000 | 907,587.73 ns | 45,363.456 ns | 2,486.524 ns |  1.00 |   8,441 B |         - |          NA | | 'Blake3 native'  | 10000000 | 756,075.81 ns | 41,412.564 ns | 2,269.962 ns |  0.83 |     360 B |         - |          NA |
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> Apple M4 Pro, 1 CPU, 14 logical and 14 physical cores
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> | 'Blake3 default' | 4        |        49.87 ns |       1.231 ns |      0.067 ns |  1.00 |         - |          NA | | 'Blake3 native'  | 4        |        52.63 ns |       1.330 ns |      0.073 ns |  1.06 |         - |          NA |
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> | Blake2Fast             | 65536    |    59,733.70 ns |     80.460 ns |     4.410 ns |  9.91 |    0.02 |      - |   5,827 B |      88 B |          NA | | SHA256                 | 65536    |    23,581.89 ns |    748.634 ns |    41.035 ns |  3.91 |    0.01 |      - |     342 B |         - |          NA |
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/doc/benchmarks.md)

> blake3 = "1.8.2"
>
> — [github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6…](https://github.com/xoofx/Blake3.NET/blob/064411ea41b8fa29bf9cbec703bc5773d6b89ee2/lib/blake3_dotnet/Cargo.toml)

</details>
