# OxyMake (content-addressed workflow engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Workflow orchestrators and job schedulers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Content-addressed Rust workflow engine; resolves DAGs 23x faster than Snakemake 7 and rebuilds no-ops 2.5x faster, but cold runs are 1.5x-2.6x slower.

| | |
|---|---|
| **Beats** | Snakemake 7.32.4 (Python), the last release of the 7.x line, on the same synthetic workflow |
| **Claimed result** | Synthetic 10,001-job workflow, 16-way parallel: DAG resolution 118 ms vs 2.72 s (23.01x; 100.86x at 101 jobs); warm no-op rebuild 1.38 s vs 3.48 s (2.52x), 500 ms in mtime mode (6.95x); cold end-to-end 3.3 min vs 1.5 min (Snakemake 2.13x faster; OxyMake 1.47x-2.57x slower across sizes); orchestrator peak RSS 89.9 MiB vs 184.5 MiB |
| **Workload** | A generated four-layer DAG of shell, Python-via-shell and copy rules at 101, 1,001 and 10,001 jobs, declared identically for both engines; DAG resolution timed with hyperfine, end-to-end runs with /usr/bin/time. |
| **Metric** | time (DAG resolution and end-to-end wall-clock), peak RSS |
| **Hardware** | Apple M4 Max, 16 cores, 128 GiB |
| **OS** | macOS (Darwin 25.5.0, arm64) |
| **Toolchain** | cargo build --release (rustc version not stated); Snakemake 7.32.4, Python 3.11+ |
| **Measured** | 2026-08-18 |
| **Last commit** | 2026-12-05 |
| **Platforms** | macOS and Linux |
| **Install** | Build the ox binary from source with cargo (the crates.io name holds a 0.0.0 placeholder) |
| **Links** | [repository](https://github.com/noogram/oxymake) · [benchmark](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md) |

## Verdict

The Rust binary resolves a 10,001-job DAG in 118 ms against Snakemake's 2.72 s (23.01x) and finishes a warm no-op rebuild 2.52x faster, but a cold end-to-end run of the same workflow is slower than Snakemake at every size, 1.47x to 2.57x (2.13x at 10,001 jobs), which the authors attribute to content-key bookkeeping. The DAG-resolution ratio also shrinks with scale (100.86x at 101 jobs), since part of it is Snakemake's fixed startup.

**Why tier A:** First-party, but the harness is in the repository with one reproducer command, the release build and Snakemake version are named, and the host is stated; the rustc version is not given.

## Use it when

- Workflows with thousands of jobs that are re-planned or re-run often, where DAG resolution and no-op rebuilds dominate

## Skip it when

- Cold, run-once pipelines, where Snakemake finished first
- You depend on Snakemake 8/9 features or its plugin ecosystem

## How it is fast

A compiled resolver precompiles output patterns and matches targets against them, avoiding Python interpreter startup and per-rule overhead; on warm runs it decides reuse from content keys (or file mtimes) instead of re-deriving the job graph.

## What it costs

- Content-key bookkeeping makes cold end-to-end runs slower

## Problems with the evidence

- First-party benchmark on one synthetic workflow and one Apple Silicon machine; a Linux/x86_64 rerun is listed as pending
- Compared with Snakemake 7.32.4, not the current 9.x line
- The DAG-resolution ratio includes Snakemake's interpreter startup

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> DAG resolution (cold) | 2.72 s | 118 ms | OxyMake 23.01× faster
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> End-to-end wall time (cold) | 1.5 min | 3.3 min | Snakemake 2.13× faster
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> End-to-end wall time (warm cache) | 3.48 s | 1.38 s | OxyMake 2.52× faster
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> End-to-end warm re-run (`mtime` mode) | 3.48 s | 500 ms | OxyMake 6.95× faster
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> `Darwin 25.5.0 arm64 | Apple M4 Max | 16 cores | 128 GiB`
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> snakemake: `pip install snakemake` (7.x line; this run used 7.32.4)
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> in-tree release build of commit `03864f8`, `cargo build --release`
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> the headline ratios are dominated by the Rust-vs-Python resolver gap
>
> — [github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16…](https://github.com/noogram/oxymake/blob/a7d43687a0967349e036d9f1968d8de8e16b8760/bench/snakemake-vs-oxymake/RESULTS.md)

> Jobs OxyMake ox plan Snakemake --dryrun Speedup 101 5.9 ms 595.1 ms 100.86
>
> — [arxiv.org/html/2606.20989v3](https://arxiv.org/html/2606.20989v3)

> Jobs Snakemake OxyMake OxyMake / Snakemake 101 1.623 s 2.386 s 1.47 × \times (slower) 1,001 6.747 s 17.367 s 2.57
>
> — [arxiv.org/html/2606.20989v3](https://arxiv.org/html/2606.20989v3)

> peak resident set of the orchestrator on the cold 10,001-job run is 89.9 MiB for OxyMake versus 184.5 MiB for Snakemake
>
> — [arxiv.org/html/2606.20989v3](https://arxiv.org/html/2606.20989v3)

> the differential is consistent with content-key bookkeeping on the cold path
>
> — [arxiv.org/html/2606.20989v3](https://arxiv.org/html/2606.20989v3)

</details>
