# Argon2Sharp (Argon2 password hashing for .NET with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `C# API over a Rust core (RustCrypto argon2) via P/Invoke` · `MIT` · 🟢 active

> An Argon2 library for .NET with a Rust core whose '1.9x faster than pure C#' table mislabels its parameters and publishes no raw results.

| | |
|---|---|
| **Beats** | The project's own earlier pure C# Argon2 implementation (v3.x); not compared with Konscious.Security.Cryptography or libsodium bindings |
| **Claimed result** | README, Intel Core i7-12700H, .NET 9.0: Testing ~28 μs (1.9x faster than pure C#); Default 64 MB / 4 / 4 ~8 ms (1.9x); High Security 256 MB / 6 / 4 ~28 ms (1.8x). Pure C# v3.5: Hash_TestParameters 52.67 μs, Hash_DefaultParameters 15,396.13 μs, Hash_HighSecurityParameters 51,167.73 μs |
| **Workload** | Argon2id hashing of a password with the library's test, default and high-security presets |
| **Metric** | time per hash |
| **Hardware** | Intel Core i7-12700H (14 cores) |
| **OS** | EndeavourOS (C# v3.5 run) |
| **Toolchain** | .NET 9.0; Rust core on the RustCrypto argon2 0.6 crate |
| **Last commit** | 2026-11-04 |
| **Platforms** | .NET 8, 9 and 10 on Windows, Linux and macOS |
| **Install** | dotnet add package Argon2Sharp |
| **Links** | [repository](https://github.com/Paol0B/Argon2Sharp) · [documentation](https://www.nuget.org/packages/Argon2Sharp) · [benchmark](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/README.md) |

## Verdict

The README's '1.9x faster than pure C#' table has no published BenchmarkDotNet output for the Rust build, and its parameters do not match the presets the benchmark project runs: the table lists Default as 64 MB, 4 iterations, 4 lanes at ~8 ms, but CreateDefault() is 19 MB, 2 iterations, 1 lane, and CreateHighSecurity() is 64 MB rather than the table's 256 MB. The pure C# reference numbers it divides by (15,396.13 μs for 64 MiB x 4 passes and 51,167.73 μs for 256 MiB x 6 passes) also look implausibly fast for that much memory and that many passes, so neither side of the ratio can be relied on.

**Why tier D:** Approximate first-party figures in a README table with mislabelled parameters; the only raw results published are for the earlier C# versions.

## Use it when

- You want RFC 9106 Argon2id from .NET backed by the RustCrypto implementation and can measure it yourself

## Skip it when

- Choosing it for speed on the strength of the README table

## How it is fast

Hashing is delegated to the RustCrypto argon2 crate with its parallel feature; the C# side only builds parameters and marshals buffers.

## What it costs

- Native binaries per platform

## Problems with the evidence

- README parameters (64 MB/4/4 Default, 256 MB/6/4 High Security) differ from the code's presets (19 MB/2/1 and 64 MB/4/4)
- Baseline is the author's own previous C# code, not a common .NET Argon2 library
- No benchmark output for the Rust-backed versions is in the repository

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks on Intel Core i7-12700H (14 cores), .NET 9.0, Rust-accelerated core.
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/README.md)

> | Testing | 1 MB | 1 | 1 | ~28 μs | **1.9x faster** | | Default | 64 MB | 4 | 4 | ~8 ms | **1.9x faster** | | High Security | 256 MB | 6 | 4 | ~28 ms | **1.8x faster** |
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/README.md)

> MemorySizeKB = 19456,      // 19 MB             Iterations = 2,             // 2 passes             Parallelism = 1,            // Single-threaded
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/src/Argon2Sharp/Argon2Parameters.cs)

> _defaultParams = Argon2Parameters.CreateDefault() with { Salt = _salt };
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/test/Argon2Sharp.Benchmarks/Argon2HashingBenchmarks.cs)

> # Argon2Sharp v3.5 Benchmark Results (Optimized + Parallel)
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/docs/benchmarks/BENCHMARK_v3.5.md)

> | Hash_TestParameters         |      52.67 μs |     0.233 μs |     0.218 μs |     128 B | | Hash_DefaultParameters      |  15,396.13 μs |   286.659 μs |   362.531 μs |     145 B | | Hash_HighSecurityParameters |  51,167.73 μs |   959.467 μs |   897.486 μs |  40,123 B |
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/docs/benchmarks/BENCHMARK_v3.5.md)

> ### Hash_HighSecurityParameters - Memory: 256 MiB (262144 KB) - Iterations: 6 - Parallelism: 4
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/docs/benchmarks/BENCHMARK_v3.5.md)

> argon2 = { version = "0.6", default-features = false, features = ["parallel", "zeroize"] }
>
> — [github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623…](https://github.com/Paol0B/Argon2Sharp/blob/d38607e825cd0513b5e1d89d38e92623e112d948/src/Argon2Sharp.Rust/Cargo.toml)

</details>
