# widerwlock (partitioned RwLock)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> 8-way partitioned reader-writer lock, about 4.9x faster than std RwLock with 8 readers on Windows but 2.2x slower in a write-heavy mix.

| | |
|---|---|
| **Beats** | std::sync::RwLock (and parking_lot::RwLock) |
| **Claimed result** | 8 readers: grwl 21,986,720 vs std 108,676,567 ns/iter; 4 readers 14,991,882 vs 56,011,028; uncontended read 9,596,682 vs 13,382,540; uncontended write 10,114,534 vs 14,276,519 (parking_lot 8,028,946); mixed tenth work10 4 threads 220,569,891 vs 102,399,700 |
| **Workload** | 1M read or write lock/unlock pairs per thread, uncontended and with 2-8 reader threads; mixed reader/writer loops with 1% or 10% writers |
| **Metric** | time (ns/iter, libtest bench) |
| **Hardware** | Intel i7-7700K |
| **OS** | Windows 10 |
| **Toolchain** | nightly-x86_64-pc-windows-msvc (date not stated) |
| **Measured** | 2018-11 |
| **Last commit** | 2018-11-11 |
| **Platforms** | Any (benchmarked on Windows only) |
| **Install** | cargo add widerwlock |
| **Links** | [repository](https://github.com/mohrezaei/widerwlock) · [documentation](https://docs.rs/widerwlock) · [benchmark](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md) |

## Verdict

Read scaling holds on the author's Windows run: 8 threads x 1M read locks take 21,986,720 ns vs 108,676,567 ns for std (about 4.9x), and uncontended read/write are about 1.4x faster than std. But in the 4-thread, 10%-writer mix it is 2.2x slower than std (220,569,891 vs 102,399,700 ns), parking_lot beats it on uncontended writes, and the mixed benchmarks drop the guard before the 'work' (r.write(); then work10), so no work happens under the lock. Windows-only numbers from 2018; untouched since.

**Why tier C:** First-party #[bench] code and results with CPU, OS and target stated, but only 'nightly' as the toolchain, and the mixed-workload benches have a guard-drop bug.

## Use it when

- Very read-heavy locks on large shared structures with many reader threads

## Skip it when

- Workloads with more than a few percent writes
- You need a maintained lock: parking_lot or std (futex-based on Linux since 1.62)
- Memory per lock matters: it uses a 576-byte heap area

## How it is fast

Readers increment one of 8 cache-line-separated counters chosen by thread id, so read acquisitions don't contend on one cache line; a writer must claim all partitions, which makes writes and mixed workloads costlier.

## What it costs

- 576 bytes per lock
- Writers pay for all partitions

## Problems with the evidence

- Windows only, 2018 nightly; std RwLock on Linux has changed since
- Mixed benches release the lock before doing the work
- Thread spawning is inside each timed iteration

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> intel i7-7700K, Windows 10, nightly-x86_64-pc-windows-msvc
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_8_reader_grwl                ... bench:  21,986,720 ns/iter (+/- 4,930,849)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_8_reader_std                 ... bench: 108,676,567 ns/iter (+/- 2,381,390)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_4_reader_grwl                ... bench:  14,991,882 ns/iter (+/- 5,051,984)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_4_reader_std                 ... bench:  56,011,028 ns/iter (+/- 1,106,178)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_uncontended_read_grwl        ... bench:   9,596,682 ns/iter (+/- 126,181)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_uncontended_read_std         ... bench:  13,382,540 ns/iter (+/- 146,634)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_uncontended_write_grwl       ... bench:  10,114,534 ns/iter (+/- 531,415)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_uncontended_write_pk         ... bench:   8,028,946 ns/iter (+/- 38,759)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_uncontended_write_std        ... bench:  14,276,519 ns/iter (+/- 163,786)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_mixed_tenth_work10_4_grwl    ... bench: 220,569,891 ns/iter (+/- 6,972,154)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> test bench_mixed_tenth_work10_4_std     ... bench: 102,399,700 ns/iter (+/- 4,858,920)
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benchmarks/results.md)

> The lock is internally 8x partitioned, which allows it to scale much better with a large number of readers,
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/README.md)

> r.write();                     sum += work10(&mut rng);
>
> — [github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcadd…](https://github.com/mohrezaei/widerwlock/blob/af7b9af5fce7b4400e14c5afabcaddb1b8b973f5/benches/bench.rs)

</details>
