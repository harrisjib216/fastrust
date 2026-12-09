# tgrep (trigram-indexed grep with a client/server mode)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Trigram-indexed grep with a background server; 1.3x to 52x faster than ripgrep per query suite on large repos once the index is built, losing one of 18 cells (Kubernetes on Linux, 0.93x).

| | |
|---|---|
| **Beats** | ripgrep (installed with cargo install ripgrep --locked), which scans every file on each search |
| **Claimed result** | ripgrep total / tgrep total over each repo's query suite (Windows / macOS / Linux): chromium 17.6x / 15.8x / 3.81x; gecko-dev 38.6x / 51.9x / 7.36x; linux 34.8x / 21.0x / 9.38x; rust 7.69x / 2.69x / 1.61x; kubernetes 7.08x / 2.81x / 0.93x; go 7.53x / 3.12x / 1.29x. Geometric mean 14.6x on Windows, 8.61x on macOS, 2.82x on Linux. Kubernetes on Linux: 101.8 ms vs 94.4 ms per query. Index build for chromium (504,351 files) took about 52s on Linux, 73s on Windows and 248s on macOS. |
| **Workload** | 30 to 122 literal, multi-word and regex queries per repository over chromium (504K files), gecko-dev, the Linux kernel, rust-lang/rust, kubernetes and go; each query run through a fresh tgrep client process talking to a running tgrep serve with the index already built, against one rg process per query capped at 120 s |
| **Metric** | total wall time over the query suite (search only; index build excluded) |
| **Hardware** | GitHub-hosted runners: windows-latest (AMD64), macos-latest (Apple Silicon arm64), ubuntu-latest (x86_64) |
| **OS** | Windows, macOS and Linux (GitHub Actions images) |
| **Toolchain** | cargo build --release (MSRV 1.88; rustc version of the runner not stated) |
| **Measured** | 2026-08-24 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Windows, macOS and Linux |
| **Install** | brew install tgrep (or cargo install from the repository) |
| **Links** | [repository](https://github.com/microsoft/tgrep) · [documentation](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/README.md) · [benchmark](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md) |

## Verdict

The README's own summary holds against the committed sweep of 24 August 2026: tgrep beat ripgrep in 17 of 18 repo/platform cells, from 1.29x to 51.9x, and lost Kubernetes on Linux at 0.93x. The authors flag that macOS ripgrep times vary 1.4x between identical runs and that Linux, the stable column, is the least flattering (geometric mean 2.82x). The comparison is of searches with a pre-built index and a running server against a cold-start scanner, and the kernel query set was replaced after an earlier one, full of very common tokens, lost every run.

**Why tier A:** Benchmark scripts, per-repo query files and GitHub Actions workflows are public, results link to the workflow runs, and the platforms (GitHub-hosted windows-latest, macos-latest and ubuntu-latest runners) and build (cargo build --release, MSRV 1.88) are stated; first-party, and shared runners are not controlled machines.

## Use it when

- You search the same very large repository (tens of thousands to hundreds of thousands of files) many times, especially on Windows or macOS where file reads are slow
- Your queries are selective identifiers or phrases, as code navigation and coding-agent searches usually are

## Skip it when

- You search a repository once or rarely: building the index costs seconds to minutes (about 4 s for rust-lang/rust, 52 to 248 s for chromium) and gigabytes of disk for the largest trees
- Your queries match very common tokens; with millions of matches the delivery cost made tgrep lose every run of the old kernel suite
- You need guaranteed-fresh results: the index can lag file changes unless you pass --no-index

## How it is fast

An on-disk trigram index maps each query's required trigrams to the few files that can contain a match, so only those files are read and checked with the regex engine in parallel; a long-running server keeps the index hot and updates it as files change, where ripgrep reads every file on every search.

## What it costs

- Disk for the index (about 2.6 GB for chromium) and memory for the server (up to about 470 MiB while indexing chromium)
- A background process and possible staleness between file changes and index updates

## Problems with the evidence

- Search time only; index build and the running server are excluded from the timed totals
- Shared CI runners: the authors measured a 1.4x spread for ripgrep on macOS across identical runs and advise treating a single macOS column as an order of magnitude
- The kernel query set was changed to selective identifiers after the previous set, dominated by common tokens, lost to ripgrep at 0.74x to 0.95x
- Every query starts a fresh tgrep client process and TCP connection, but the server and page cache are warm; ripgrep starts from scratch each time

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | chromium/chromium | 504,351 | 30 | **17.6x** | **15.8x** | **3.81x** | | mozilla/gecko-dev | 387,841 | 122 | **38.6x** | **51.9x** | **7.36x** | | torvalds/linux | 95,831 | 102 | **34.8x** | **21.0x** | **9.38x** | | rust-lang/rust | 62,326 | 102 | **7.69x** | **2.69x** | **1.61x** | | kubernetes/kubernetes | 31,300 | 97 | **7.08x** | **2.81x** | **0.93x** | | golang/go | 15,833 | 103 | **7.53x*…
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> Geometric mean speedup across the six repos is **14.6x on Windows, 8.61x on macOS, and 2.82x on Linux**.
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> **Kubernetes on Linux is the one cell ripgrep wins**, at 0.93x — a near-tie (101.8 ms versus 94.4 ms per query)
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> The large-repo benchmarks measure **search time only** — the trigram index is built before timing starts.
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> measured on GitHub-hosted runners (`windows-latest`, `macos-latest`, `ubuntu-latest`)
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> - **Index build time**: ~52s (Linux), ~73s (Windows), ~248s (macOS) - **Index size**: ~2,584 MB
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> On that query set kernel Linux lost every run: 0.81x, 0.74x and 0.95x
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> so treat a single macOS column as an order of magnitude rather than a precise figure. The Linux column is the stable one, and it is also the least flattering.
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/BENCHMARKS.md)

> run: cargo install ripgrep --locked
>
> — [github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe998…](https://github.com/microsoft/tgrep/blob/2cae6ca05658fe7861332f04699097fe9984acfa/.github/workflows/benchmark.yml)

</details>
