# sys_metrics (host CPU, memory, disk and network metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [System information and host metrics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟡 stale

> Synchronous, low-dependency host metrics library for Linux and macOS; its 2021 table beats heim and sysinfo on most single reads, but not on disk partitions, and is AGPL-licensed.

| | |
|---|---|
| **Beats** | sysinfo (GuillaumeGomez), the default system-information crate; heim and rust-psutil also measured (versions not stated) |
| **Claimed result** | vs sysinfo: refresh_networks 14.387 us vs 157.39 us, refresh_users 5.3504 us vs 193.49 us, refresh_memory 7.409 us vs 9.584 us, refresh_disks 1.159 ms vs 1.268 ms; vs heim: memory 7.0961 us vs 79.720 us, cpu_times 9.5326 us vs 198.55 us; but disk_partitions 1.1598 ms vs 238.11 us (heim) and 95.982 us (rust_psutil) |
| **Workload** | Criterion benchmarks of individual metric reads (CPU counts, frequency, times; disk I/O and partitions; memory, swap; network I/O; logged-in users), one call per iteration |
| **Metric** | Time per call |
| **Hardware** | Intel Core i7-8750H |
| **OS** | Linux under Windows 11 WSL2 |
| **Measured** | 2021-08 |
| **Last commit** | 2024-12-19 |
| **Platforms** | Linux and macOS only |
| **Install** | cargo add sys_metrics |
| **Links** | [repository](https://github.com/Martichou/sys_metrics) · [documentation](https://docs.rs/sys_metrics) · [benchmark](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md) |

## Verdict

The August 2021 table shows large wins on individual calls (memory 7.0961 us vs 79.720 us for heim; network refresh 14.387 us vs 157.39 us and user refresh 5.3504 us vs 193.49 us for sysinfo), but the memory and disk refreshes are within 10-30% of sysinfo, disk_partitions is 5-12x slower than heim and rust-psutil, the author disowns the CPU comparison because sysinfo does more work, and the net_io_physical row repeats the swap row's numbers exactly. The numbers are five years old against unstated crate versions and have not been rerun.

**Why tier C:** First-party Criterion benches in the repository with the CPU and environment named, but no crate versions, rustc version or build flags, and a run under WSL2.

## Use it when

- An AGPL-compatible agent polls a few specific metrics at a high rate on Linux or macOS
- You want individual synchronous calls rather than sysinfo's refresh-a-snapshot model

## Skip it when

- Your code cannot take an AGPL-3.0 dependency
- You need Windows, FreeBSD or per-process data, which sysinfo covers
- You enumerate disk partitions often: it was the slowest of the three crates there

## How it is fast

Reads each metric directly from the narrowest source for that one value (sysconf for CPU counts, the sysinfo syscall for memory, statvfs for disks, /proc/stat and /proc/net/dev on Linux, sysctl on macOS) instead of refreshing a whole system snapshot, with no async runtime and few dependencies.

## What it costs

- AGPL-3.0 licence
- Less coverage than sysinfo (no Windows, no process table); the project describes itself as work in progress

## Problems with the evidence

- Measured in August 2021 under WSL2 against unstated versions of sysinfo, heim and rust-psutil; sysinfo has had many releases since
- The net_io_physical row (409.02 ns vs 102.94 us) is identical to the swap row, which suggests a copy error
- The author notes sysinfo collects per-processor statistics, so its CPU refresh is not comparable

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> It's a synchronous library which try to be freaking fast (maybe even the fastest) and as dependency-free as possible.
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/README.md)

> `sys_metrics` in it's WIP stage will only support Linux and macOS.
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/README.md)

> The benchmarks were performed on an i7-8750H running Windows 11 WSL2.
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | cpu_times | **9.5326 us** | 198.55 us | 15.485 us |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | disk_partitions | 1.1598 ms | 238.11 us | **95.982 us** |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | memory | **7.0961 us** | 79.720 us | 25.918 us |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | swap | **409.02 ns** | 102.94 us | 94.424 us |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | net_io_physical | **409.02 ns** | 102.94 us | x |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | refresh_cpu\* | 20.578 us | 1.545 ms | get_cpustats + get_cputimes |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | refresh_disks | **1.159 ms** | 1.268 ms | get_partitions |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | refresh_memory | **7.409 us** | 9.584 us | get_memory + get_swap |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | refresh_networks | **14.387 us** | 157.39 us | get_ionets |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> | refresh_users | **5.3504 us** | 193.49 us | get_users |
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

> Therefore I don't consider sys_metrics as faster than sysinfo.
>
> — [github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c353…](https://github.com/Martichou/sys_metrics/blob/e5b324a17d1724bd97923a173c3535cc06a44b0c/BENCHMARKS.md)

</details>
