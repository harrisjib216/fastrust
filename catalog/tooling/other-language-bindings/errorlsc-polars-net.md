# Polars.NET (Rust Polars bindings for C# and F#, against Microsoft.Data.Analysis, LINQ and Deedle)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `C# and F# over Rust Polars (native library via FFI)` · `MIT` · 🟢 active

> Polars for .NET: 20-100x faster than Microsoft.Data.Analysis and LINQ on large dataframe jobs, though DuckDB.NET wins several of the same tests.

| | |
|---|---|
| **Beats** | Microsoft.Data.Analysis DataFrame, LINQ/PLINQ, Deedle and System.Text.Json on .NET 10, with DuckDB.NET as a peer |
| **Claimed result** | Intel i7-10700, .NET 10.0.2: CSV parse + GroupBy 100M rows Polars_Streaming 1.688 s vs DuckDB 2.298 s, Microsoft_Data_Analysis 171.973 s, PLINQ 38.723 s; join 20M rows 386.4 ms vs DuckDB 286.9 ms, LINQ 9,254.0 ms, MDA 15,346.4 ms; Deedle rolling 1,824.86 ms vs 41.89 ms (45x); decimal rolling 16.739 s vs DuckDB 5.677 s, PLINQ 3.349 s; cosine similarity 261.96 ms vs TensorPrimitives 37.31 ms |
| **Workload** | Dataframe workloads from .NET: CSV parse and group-by on 100M rows, joins on 20M rows, rolling averages, NDJSON and Excel parsing, cosine similarity |
| **Metric** | mean time (BenchmarkDotNet) |
| **Hardware** | Intel Core i7-10700 @ 2.90GHz, 32 GB RAM |
| **OS** | Fedora Linux 43 |
| **Toolchain** | .NET 10.0.2 (RyuJIT x64), Python 3.14.2; Polars.NET v0.2.1-beta1 |
| **Last commit** | 2026-11-12 |
| **Platforms** | .NET on Windows x64, Linux x64 and arm64, macOS arm64 (native NuGet packages) |
| **Install** | dotnet add package Polars.NET |
| **Links** | [repository](https://github.com/ErrorLSC/Polars.NET) · [documentation](https://errorlsc.github.io/Polars.NET/) · [benchmark](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md) |

## Verdict

In BenchmarkDotNet runs on an i7-10700, Polars.NET grouped a 100M-row CSV in 1.688 s against 171.973 s for Microsoft.Data.Analysis and 38.723 s for PLINQ, joined 20M rows in 386.4 ms against 9,254.0 ms for LINQ, and ran a rolling average 45x faster than Deedle (41.89 vs 1,824.86 ms). The suite reports its losses too: DuckDB.NET was faster on joins (286.9 ms), NDJSON scans and the decimal rolling average (5.677 s vs 16.739 s, where PLINQ won at 3.349 s), and .NET TensorPrimitives beat it 7x on cosine similarity. Measurements are from v0.2.1-beta1, older than current releases.

**Why tier A:** First-party, but the BenchmarkDotNet harness is public in Polars.NET-Benchmark with the CPU, RAM, OS, .NET and Python runtimes and library version stated, and losing cases are published.

## Use it when

- Dataframe-style analytics on millions of rows from C# or F#
- Replacing Microsoft.Data.Analysis, Deedle or hand-written LINQ over large data

## Skip it when

- Dense numeric kernels, where .NET TensorPrimitives was 7x faster
- SQL-shaped joins and JSON scans, where DuckDB.NET measured faster

## How it is fast

Queries are built in C# or F# and executed by Rust Polars' multithreaded, vectorised (and streaming) engine on Arrow buffers, keeping the data off the .NET managed heap.

## Problems with the evidence

- Benchmarks from v0.2.1-beta1 on one desktop
- Native library per platform must be added as a separate package

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

>   - CPU & Memory: Intel Core i7-10700 @ 2.90GHz，32G RAM    - Runtime: .NET 10.0.2 (RyuJIT X64), Python 3.14.2    - Polars.NET & Polars.FSharp Version: v0.2.1-beta1
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

>   - OS: Fedora Linux 43 (KDE Plasma)
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> | Polars_Streaming        |   1.688 s |     2.41 KB | | DuckDB_SQL              |   2.298 s |     5.86 KB | | Microsoft_Data_Analysis | 171.973 s |      498 GB | | Native_PLINQ            |  38.723 s |    15.32 GB |
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> | TensorPrimitives_CosSim |    37.31 ms |         0 B | | Polars_CosSim           |   261.96 ms |      2024 B |
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> | Polars_Rolling_MA  | 16.739 s |     2.73 KB | | DuckDB_Rolling_MA  |  5.677 s |     1.16 KB | | Linq_Rolling_100M  | 28.110 s |     1.29 GB | | PLinq_Rolling_100M |  3.349 s |     7.87 GB |
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> | Polars_Join |    386.4 ms |     3.45 KB | | DuckDB_Join |    286.9 ms |      1.2 KB | | Linq_Join   |  9,254.0 ms |     1.16 GB |   | MDA_Join    | 15,346.4 ms |     5.83 GB |
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> 45x faster than Deedle.
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> | Deedle_Decimal_Rolling      | 1,824.86 ms |     4.24 GB | | Polars_Rolling              |    41.89 ms |     1352  B |
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> ### 6. Join (20M Rows)
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> ### 1. CSV Parsing & GroupBy (100M Rows)
>
> — [github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57…](https://github.com/ErrorLSC/Polars.NET-Benchmark/blob/b529356f145a49919fb57c8a2718a0a3de87466a/README.md)

> <p><i>Powered by Rust Polars & Apache Arrow</i></p>
>
> — [github.com/ErrorLSC/Polars.NET/blob/a3e20a1966233802bc5ee40e1384115…](https://github.com/ErrorLSC/Polars.NET/blob/a3e20a1966233802bc5ee40e1384115df2746dd4/README.md)

</details>
