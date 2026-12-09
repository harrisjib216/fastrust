# dotnet-fast (Rust formatter, linter and affected-project tool for .NET)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (closed source; native binary shipped as a .NET global tool)` · `Freeware (proprietary EULA)` · 🟢 active

> A closed-source Rust replacement for dotnet format's whitespace and style fixers and dotnet-affected; 6-10x faster on whole solutions, far more on small or already-clean projects.

| | |
|---|---|
| **Beats** | dotnet format (the .NET SDK's formatter, --no-restore) and dotnet-affected 6.2.0 |
| **Claimed result** | Wall time, dotnet-fast vs dotnet format --no-restore: already-formatted 30-file project 21.1 ms vs 5.05 s (~240×); whitespace on synthetic corpora 1,019.0 vs 9,502.1 ms (9.32×, 1,200 files) and 10,370.2 vs 61,237.5 ms (5.91×, 8,000 files); default formatting, one run vs three dotnet format passes, 1,172.2 vs 44,443.0 ms (37.92×); MassTransit whitespace 4.75 vs 41 s (~8.6×), full format 9.6 vs 94 s (~9.8×); affected 94.3 ms vs 6.020 s for dotnet affected (63.8×). Measured spread 5.9× to 389×; README headline 10–100× |
| **Workload** | Formatting synthetic C# solutions (1,200 to 8,000 files) from a pristine tree with output compared before timing, a small already-formatted project, affected-project detection on a reference chain, and the unmodified MassTransit solution (~5,856 files). |
| **Metric** | time (wall clock) |
| **Hardware** | AMD Ryzen 7 5800X, 8 cores |
| **OS** | Windows 11 x64 (build 10.0.26200) |
| **Toolchain** | hyperfine 1.20.0 (-N for startup-bound runs); .NET SDK 10.0.108-10.0.302 per table; dotnet-fast release builds 0.230-1.0 |
| **Measured** | 2026-07-17 |
| **Last commit** | 2026-10-08 |
| **Platforms** | Windows x64 (verified) and Linux x64; .NET 10 SDK required; no macOS binary |
| **Install** | dotnet tool install -g RDLL.dotnet-fast |
| **Links** | [repository](https://github.com/RDalziel/dotnet-fast) · [documentation](https://www.nuget.org/packages/RDLL.dotnet-fast) · [benchmark](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md) |

## Verdict

The '10-100x faster than the official tools' headline sits above most of the whole-solution numbers: whitespace formatting is 9.32x at 1,200 files and 5.91x at 8,000, and the unmodified MassTransit repository is about 8.6x (whitespace) and 9.8x (full format). The 240x and 389x rows are startup-bound runs on tiny or already-formatted projects, and the default-formatting rows count three dotnet format passes against one. The author's methodology page says all of this, and that the tool implements only a subset of dotnet format's fixers.

**Why tier C:** First-party and closed source; the machine, SDK versions, hyperfine settings and output verification are documented in detail, but the tool's code is not public and the speed figures date from 1.0.0 (2026-07-17).

## Use it when

- CI format checks and affected-project detection on .NET solutions, especially small or mostly clean ones
- Formatting rules covered by its verified subset of dotnet format's fixers

## Skip it when

- You need fixers that require type information or dataflow, or byte-identical dotnet format output on an arbitrary repository
- macOS, or you can only use open-source tools

## How it is fast

dotnet format evaluates the MSBuild projects, loads a Roslyn workspace and builds a semantic model before fixing anything; dotnet-fast discovers projects from the file system and XML and applies text-preserving syntactic transforms in a native binary, so it skips seconds of fixed startup and the per-file semantic work. Where it does call real Roslyn analyzers (lint --deep) the gain falls to about 2.9x.

## What it costs

- Freeware licence, no source
- Implements a subset of dotnet format's fixers

## Problems with the evidence

- First-party and closed source; speed figures not re-measured since 1.0.0 (2026-07-17)
- Default-formatting ratios count three dotnet format invocations against one
- The MassTransit format rows are single wall-clock runs and not an output-equivalence comparison

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Roslyn, so they start in milliseconds and run common jobs 10–100× faster than the official tools
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/README.md)

> dotnet-fast — End User License Agreement (Freeware)
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/LICENSE.txt)

> - **CPU** AMD Ryzen 7 5800X, 8 cores
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> - **OS** Windows 11 x64 (build 10.0.26200)
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> A 30-file project that is already formatted, so both tools do the full discovery work and then find
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | 2026-07-17 re-baseline, v0.294.3 | 21.1 ms | 5.05 s | **~240×** |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | medium (8 projects / 1,200 files) | whitespace | 1,019.0 ms ± 197.3 | 9,502.1 ms ± 48.3 | 9.32× |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | medium | default formatting, IDE0007 † | 1,172.2 ms ± 232.3 | 44,443.0 ms ± 163.9 | 37.92× |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | massive (16 projects / 8,000 files) | whitespace | 10,370.2 ms ± 106.6 | 61,237.5 ms ± 410.8 | **5.91×** |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | `affected`, `HEAD~1..HEAD` | 94.3 ms ± 4.4 | `dotnet affected` 6.020 s ± 0.061 | **63.8×** | hyperfine, warmup 1, 5 runs, **identical affected set** |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | `format` whitespace, `--verify-no-changes` | 4.75 s | `dotnet format` 41 s | ~8.6× | single wall-clock run each |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> | `format` full (whitespace + style) | 9.6 s | `dotnet format` 94 s | ~9.8× | single wall-clock run each |
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> **three** `dotnet format` invocations to converge the same corpus, so the official side of those rows
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> spread on the corpora above is **5.9× to 389×**
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

> implements a **verified subset** of `dotnet format`'s fixers
>
> — [github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a2…](https://github.com/RDalziel/dotnet-fast/blob/3343215a8e1a34cad68c03b30324a245ad56c0df/docs/benchmarks.md)

</details>
