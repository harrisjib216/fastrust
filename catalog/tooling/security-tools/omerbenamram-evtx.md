# evtx (Windows event log parser and evtx_dump)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Windows .evtx parser in Rust; dumps a 30 MB log about 34x faster than libevtx and over 2,000x faster than python-evtx on one thread, and uses all cores.

| | |
|---|---|
| **Beats** | python-evtx (CPython 3.13.11 and PyPy 7.3.19) and libevtx (C), with Velocidex/evtx and golang-evtx (Go) for JSON |
| **Claimed result** | 30MB evtx sample, hyperfine wall-clock: XML, evtx 71.6 ms on 1 thread, 20.7 ms on 8 threads, 22.1 ms on 24; libevtx (C) 2.439 s; python-evtx 2m41.075s on CPython 3.13.11 and 40.096s on PyPy 7.3.19 (each ran once); pyevtx-rs bindings 204.6 ms. JSON: evtx 75.1 ms on 1 thread, 20.5 ms on 8; Velocidex evtx 5.467 s; golang-evtx 1.344 s; pyevtx-rs 223.1 ms. README: 'more than 7,000 times faster than python-evtx' with 8 threads and 'about 65x faster than golang-evtx'. Single-threaded XML is 34x faster than libevtx and about 2,250x faster than python-evtx on CPython (derived from page data). |
| **Workload** | Dumping one 30 MB Security event log sample (samples/security_big_sample.evtx) to XML and to JSON, end to end from process start to exit; hyperfine with 2 warm-up runs and 5 timed runs, python-evtx run once |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3900X, 12 cores |
| **OS** | Arch Linux (Linux 7.0.11-arch1-1 x86_64) |
| **Toolchain** | PGO release build of evtx_dump (rustc not stated); CPython 3.13.11, PyPy 7.3.19, CPython 3.14.5 for pyevtx-rs |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows; evtx_dump CLI, Rust crate, Python bindings (pip install evtx), WebAssembly viewer |
| **Install** | cargo install evtx (for evtx_dump), cargo add evtx, pip install evtx, or a release binary |
| **Links** | [repository](https://github.com/omerbenamram/evtx) · [documentation](https://docs.rs/evtx) · [benchmark](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md#performance) |

## Verdict

On the project's 30 MB sample, evtx_dump writes XML in 71.6 ms on one thread against 2.439 s for libevtx and 2m41s for python-evtx on CPython, about 34x and 2,250x, and 20.7 ms on 8 threads, the 'more than 7,000 times' the README claims. For JSON it is 18x faster than golang-evtx on one thread and 65x on eight. The margins are so large that the caveats (one file, first-party, competitor numbers from an earlier run) can't close them.

**Why tier A:** First-party, but the hyperfine script that runs every parser is in the repository, the machine (AMD Ryzen 3900X, Arch Linux, kernel 7.0.11), the PGO build, the benchmark commit and the Python versions are stated; the rustc version is not.

## Use it when

- Triage of many or large .evtx files, where python-evtx takes minutes per 30 MB (2m41.075s) and evtx tens of milliseconds
- Python forensic scripts: the pyevtx-rs bindings (pip install evtx) parsed the same file in 204.6 ms against 40.096s for python-evtx even on PyPy
- Rust tools that need event logs as XML, JSON or serde_json values; Chainsaw builds on this crate and Hayabusa on a fork of it

## Skip it when

- You need CDATA nodes or the EVTHandle node type, which the README lists as unimplemented
- Occasional reads of small logs from an existing pure-Python tool, where adding a compiled dependency costs more than the time saved

## How it is fast

Event logs are split into independent 64 KB chunks that are parsed in parallel, BinXML templates are compiled once and reused across records instead of being re-expanded each time, UTF-16 strings are decoded and escaped with SIMD, and the release binaries are built with profile-guided optimization. python-evtx walks the same structures in interpreted Python, one record at a time.

## What it costs

- Multithreaded runs use more CPU time than wall time, because of synchronization
- Python bindings return one dict per record, which keeps them about 10x slower than the native CLI

## Problems with the evidence

- First-party, one 30 MB file, one machine
- The competitor columns were carried over from a January 2026 run on the same machine; only the evtx columns were re-measured in June 2026
- python-evtx was run once rather than through hyperfine's repeated runs
- The README labels the June run evtx 0.12.2 while the crate is at 0.16.1; the measured build is identified only by benchmark commit 99a6def

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> The numbers are from `hyperfine` on a 12-core AMD Ryzen 3900X.
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> Bench run: **June 2026** (`evtx` `0.12.2`).  System: **Arch Linux** (`Linux 7.0.11-arch1-1 x86_64`).  Benchmark commit: `99a6def`.
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> The remaining competitor figures (libevtx, velocidex/evtx, golang-evtx, python-evtx) are carried over unchanged from the January 2026 run on the same hardware
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> | evtx (1 thread)      | evtx (8 threads)      | evtx (24 threads)         | libevtx (C)          | velocidex/evtx (go)  | golang-evtx (uses multiprocessing) | pyevtx-rs (CPython 3.14.5) | python-evtx (CPython 3.13.11) | python-evtx (PyPy 7.3.19) |
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> | 30MB evtx (XML)  | 71.6 ms ±   1.8 ms   | **20.7 ms ±   1.0 ms**    | 22.1 ms ±   1.7 ms        | 2.439 s ±   0.035 s  | No support           | No support                         | 204.6 ms ±   5.7 ms         | 2m41.075s (ran once)         | 40.096s (ran once)       |
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> | 30MB evtx (JSON) | 75.1 ms ±   2.1 ms   | **20.5 ms ±   0.8 ms**    | 20.1 ms ±   0.9 ms        | No support           | 5.467 s ±   0.038 s  | 1.344 s ±   0.005 s               | 223.1 ms ±   4.7 ms         | No support                    | No support               |
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> With 8 threads, `evtx` dumps XML more than 7,000 times faster than `python-evtx` on CPython.
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> At that point `evtx` is about **65x** faster than `golang-evtx`, which uses a similar multithreading strategy.
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> **Note**: the numbers are wall-clock time, from start to exit. CPU time is higher when more threads or processes are used, because of the synchronization overhead.
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/README.md)

> # Compares: Rust evtx_dump, C libevtx, Go Velocidex, Go 0xrawsec, Python python-evtx
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/scripts/bench_all_parsers.sh)

> HYPERFINE_WARMUP="${HYPERFINE_WARMUP:-2}" HYPERFINE_RUNS="${HYPERFINE_RUNS:-5}"
>
> — [github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48…](https://github.com/omerbenamram/evtx/blob/b8f839c0e655d7b8235c846ca2e442c48e346abe/scripts/bench_all_parsers.sh)

</details>
