# smalloc (global allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0 OR TGPPL-1.0` · 🟢 active

> A 406-line Rust memory allocator that cut simd-json and rebar benchmark time 18-27% versus the system allocator, in the same band as mimalloc and rpmalloc.

| | |
|---|---|
| **Beats** | The default Rust global allocator (the system malloc: glibc on Linux, libmalloc on macOS); jemalloc, snmalloc, mimalloc and rpmalloc through their Rust wrappers are also measured |
| **Claimed result** | simd-json weighted sum (ms): Apple M4 Max smalloc 141.4 (-20%), rpmalloc 142.5 (-19%), mimalloc 149.2 (-15%), snmalloc 154.6 (-12%), jemalloc 171.6 (-3%), default 176.4; AMD EPYC 9754 default 442.5, jemalloc 358.1 (-19%), snmalloc 346.9 (-22%), mimalloc 323.3 (-27%), rpmalloc 333.7 (-25%), smalloc 330.8 (-25%); Intel Core Ultra 9 185H default 318.2, mimalloc 214.9 (-32%), smalloc 231.2 (-27%). rebar regex compile, normalized sum: M4 Max smalloc 10.8s (-22.8%) vs default 14.0s; EPYC smalloc 11.5s (-17.9%), mimalloc 10.2s (-26.9%). EPYC 64-thread micro-benchmark: smalloc diff from default -87%, from mimalloc -40%. Intel single-threaded micro-benchmark: smalloc diff from mimalloc +12%, from rpmalloc +26% |
| **Workload** | Each allocator installed as #[global_allocator] in otherwise identical builds of a simd-json fork (21 parse benchmarks on log, twitter, citm_catalog, canada and other files, weighted), a rebar fork (14 regex-compile benchmarks) and smalloc's own malloc/free/realloc micro-benchmarks at 1 to 64 threads. |
| **Metric** | time (weighted sums and per-operation latency) |
| **Hardware** | Apple M4 Max (16 cores); AMD EPYC 9754 128-core; Intel Core Ultra 9 185H; also AMD Ryzen 9 3900X (Windows/msys) and Cortex-A76 |
| **OS** | macOS (darwin25) and Linux (glibc), plus Windows/msys |
| **Toolchain** | cargo release builds of the forks; rustc version not stated |
| **Measured** | 2026-08-13 |
| **Last commit** | 2026-08-08 |
| **Platforms** | 64-bit targets with large virtual address space (Linux, macOS, Windows); not browser wasm |
| **Install** | cargo add smmalloc --rename smalloc, then set #[global_allocator] |
| **Links** | [repository](https://github.com/zooko/smalloc) · [benchmark](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AppleM4Max.darwin25/COMBINED-REPORT.md) |

## Verdict

Swapping only the global allocator, smalloc cut simd-json's weighted benchmark sum by 20% on an Apple M4 Max and 25-27% on AMD EPYC and Intel Core Ultra Linux machines, and rebar's regex-compile sum by 18-23%, against the system allocator. It is in the same band as mimalloc and rpmalloc rather than ahead of them: best of six on the M4 Max, a few points behind mimalloc on the x86 Linux runs, and slower than mimalloc and rpmalloc in single-threaded micro-benchmarks on Intel.

**Why tier A:** First-party, but bench-allocators is a public harness that rebuilds forks of simd-json and rebar with each allocator, records CPU, OS, crate versions and git commits in each result file, and has results from five machines.

## Use it when

- Rust programs that spend measurable time in malloc/free on Linux glibc or macOS and want a pure-Rust replacement
- Heavily multi-threaded allocation patterns, where its 64-thread micro-benchmarks beat the system allocator by up to 87%
- You value a small, auditable allocator (hundreds of lines) over the C allocators' tens of thousands

## Skip it when

- You need hardening against heap exploitation: smalloc has none
- You already use mimalloc or rpmalloc on x86 Linux, where they were as fast or faster in these runs
- The target limits virtual address space (browser wasm caps it at 16 GiB)

## How it is fast

smalloc reserves one huge virtual address range up front and carves it into fixed size classes of slabs, so finding a slot and the class of a pointer is arithmetic on the address with no metadata lookups; each thread prefers its own slab per size class and free lists are lock-free, and small allocations are packed into cache lines.

## What it costs

- Reserves a very large virtual address range at start-up
- No security hardening features

## Problems with the evidence

- First-party harness; results are rebuilt by the author on his machines, with different timestamps per platform (February to August 2026) and smalloc versions moving between runs
- rebar runs compile benchmarks only, and the 'normalized sum' rescales every allocator to 14 benchmarks
- The README states it is less efficient than mimalloc, snmalloc and rpmalloc in its own 'free hotspot' worst case
- The crate is published as smmalloc; an unrelated smalloc crate exists on crates.io

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> smalloc           rpmalloc          mimalloc          snmalloc          jemalloc          default
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AppleM4Max.darwin25/simd-json.result.txt)

> SUM                                                                         141.4 ( -20%)     142.5 ( -19%)     149.2 ( -15%)     154.6 ( -12%)     171.6 (  -3%)     176.4 ( base)
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AppleM4Max.darwin25/simd-json.result.txt)

> default           jemalloc          snmalloc          mimalloc          rpmalloc          smalloc
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/simd-json.result.txt)

> SUM                                                                         442.5 ( base)     358.1 ( -19%)     346.9 ( -22%)     323.3 ( -27%)     333.7 ( -25%)     330.8 ( -25%)
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/simd-json.result.txt)

> SUM                                                                         318.2 ( base)     240.0 ( -25%)     229.0 ( -28%)     214.9 ( -32%)     217.4 ( -32%)     231.2 ( -27%)
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/IntelRCoreTMUltra9185H.linuxgnu/simd-json.result.txt)

> smalloc                 10.8s       -22.8%
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AppleM4Max.darwin25/rebar.result.txt)

> default                 14.0s     baseline
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AppleM4Max.darwin25/rebar.result.txt)

> mimalloc                10.2s       -26.9%
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/rebar.result.txt)

> smalloc                 11.5s       -17.9%
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/rebar.result.txt)

> smalloc diff from  default:  -87% smalloc diff from jemalloc:  -78% smalloc diff from snmalloc:  -77% smalloc diff from mimalloc:  -40%
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/smalloc.result.txt)

> smalloc diff from rpmalloc:  +26% smalloc diff from mimalloc:  +12%
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/IntelRCoreTMUltra9185H.linuxgnu/smalloc.result.txt)

> - **default**: the default Rust global allocator (falls through to system allocator)
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/COMBINED-REPORT.md)

> - Each allocator is tested using identical code with only the global allocator changed
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/COMBINED-REPORT.md)

> `smalloc` performs comparably or even better than those other memory managers, while being much simpler. The current implementation is only 406 lines of Rust code.
>
> — [github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a…](https://github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a116/README.md)

> It is less efficient than the best modern    memory allocators (`mimalloc`, `snmalloc`, and `rpmalloc`) in the "free hotspot" scenario
>
> — [github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a…](https://github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a116/README.md)

> `smalloc` doesn't have any features for hardening your process against exploitation of memory management bugs.
>
> — [github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a…](https://github.com/zooko/smalloc/blob/fb3acf3521441458861242a40fa963f1d974a116/README.md)

> CPU type: IntelRCoreTMUltra9185H
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/IntelRCoreTMUltra9185H.linuxgnu/simd-json.result.txt)

> CPUTYPE:                           AMD EPYC 9754 128-Core Processor
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/simd-json.result.txt)

> name:     sm_mt_aww-64, threads:    64, iters:     10000
>
> — [github.com/zooko/bench-allocators/blob/94f1bb15140d50fe575294666866…](https://github.com/zooko/bench-allocators/blob/94f1bb15140d50fe5752946668664d56a345bb84/benchmark-results/AMDEPYC9754128CoreProcessor.linuxgnu/smalloc.result.txt)

</details>
