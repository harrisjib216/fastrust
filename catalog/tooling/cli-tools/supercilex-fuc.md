# fuc (cpz and rmz, parallel cp and rm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Parallel replacements for cp and rm that copy and delete large file trees 2x to 4.8x faster than coreutils on Linux.

| | |
|---|---|
| **Beats** | GNU coreutils cp -r and rm -r (find -delete, rsync, tar, xcp and fcp also measured) |
| **Claimed result** | 1M empty files: rmz 4.711 s vs rm -r 9.491 s (2.01x); 1M files, 1 GB total: 6.559 vs 23.354 s (3.56x). Copy 1M empty files: cpz 5.076 s vs cp -r 18.436 s (3.63x); 1M files, 1 GB: 7.593 vs 28.173 s (3.71x). Flat directory (remove_100_000_files_0_bytes_0_depth and the copy equivalent): rmz 830.7 ms vs rm -r 847.1 ms (1.02x); cpz 1.365 s vs cp -r 1.618 s, with xcp at 1.133 s. |
| **Workload** | Delete or copy generated directory trees of 10 to 1 million files, empty or totalling 1 GB, nested or flat, on XFS; each command timed with hyperfine after 3 warm-ups, the tree regenerated before each run. |
| **Metric** | wall-clock time (hyperfine mean) |
| **Hardware** | Intel i7-7700, 15 GiB RAM, /tmp on XFS |
| **OS** | Linux 5.14.0-162.18.1.el9_1.x86_64 |
| **Toolchain** | cargo b --workspace --release (rustc version not stated) |
| **Measured** | 2023-03 |
| **Last commit** | 2026-10-04 |
| **Platforms** | Linux first; macOS and Windows on a best-effort basis |
| **Install** | cargo install cpz rmz |
| **Links** | [repository](https://github.com/supercilex/fuc) · [documentation](https://docs.rs/fuc_engine) · [benchmark](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md) |

## Verdict

On nested trees of 10,000 to 1 million files rmz deletes 1.75x to 4x faster than rm -r and cpz copies 3.4x to 4.8x faster than cp -r. The gains shrink to almost nothing on a single flat directory (1.02x for rm, 1.43x for cp, where xcp is fastest), and the speed comes from using many cores: rmz spent about twice rm's system CPU time on the million-file delete.

**Why tier C:** First-party but thorough: hyperfine with warm-ups, exact commands, generated file trees (ftzz), the kernel, CPU and file system stated, and every variant including in-repo strawmen published. No Rust toolchain version is given and the runs date from March 2023.

## Use it when

- Deleting or copying build outputs, node_modules or other trees with many thousands of files on Linux
- Fast multi-core machines with SSDs, where a single-threaded walk leaves the disk idle

## Skip it when

- A single flat directory: rmz is within 2% of rm -r and xcp copies faster than cpz
- You need coreutils' full option set or portable behaviour on other platforms

## How it is fast

Directories are processed in parallel across threads, and on Linux the tools work relative to directory file descriptors (openat, unlinkat, mkdirat, statx) and copy file contents with copy_file_range, avoiding repeated path resolution and user-space copies.

## What it costs

- Uses many threads and much more system CPU than rm or cp
- Fewer options than coreutils; Linux is the primary target

## Problems with the evidence

- All numbers are from the author, on one 4-core machine, in March 2023
- No Rust toolchain version stated
- The tools trade more total CPU (system time) for less wall-clock time

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> - Linux: 5.14.0-162.18.1.el9_1.x86_64 - CPU: Intel i7-7700 - Memory: 15GiB
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/rmz /tmp/ftzz`* | 4.711 ± 0.649 | 4.208 | 6.099 | 0.535 | 18.650 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `rm -r /tmp/ftzz` | 9.491 ± 0.059 | 9.444 | 9.650 | 0.465 | 8.768 | 2.01 ± 0.28 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/rmz /tmp/ftzz`* | 6.559 ± 0.463 | 5.977 | 7.689 | 0.556 | 28.872 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `rm -r /tmp/ftzz` | 23.354 ± 0.990 | 21.777 | 24.772 | 0.563 | 17.907 | 3.56 ± 0.29 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/cpz /tmp/ftzz /tmp/ftzzz`* | 5.076 ± 0.976 | 4.283 | 6.700 | 2.769 | 23.713 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz` | 18.436 ± 0.097 | 18.313 | 18.622 | 2.836 | 15.261 | 3.63 ± 0.70 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/cpz /tmp/ftzz /tmp/ftzzz`* | 7.593 ± 0.735 | 7.141 | 9.648 | 3.151 | 40.109 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz` | 28.173 ± 0.091 | 28.047 | 28.343 | 2.950 | 24.495 | 3.71 ± 0.36 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> #### `remove_100_000_files_0_bytes_0_depth.md`
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/rmz /tmp/ftzz`* | 830.7 ± 21.7 | 805.1 | 863.2 | 31.6 | 769.5 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `rm -r /tmp/ftzz` | 847.1 ± 15.3 | 833.9 | 871.3 | 53.1 | 775.2 | 1.02 ± 0.03 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `xcp -r /tmp/ftzz /tmp/ftzzz` | 1.133 ± 0.014 | 1.109 | 1.161 | 0.474 | 3.606 | 1.00 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | *`./target/release/cpz /tmp/ftzz /tmp/ftzzz`* | 1.365 ± 0.005 | 1.357 | 1.373 | 0.167 | 1.171 | 1.20 ± 0.02 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz` | 1.618 ± 0.012 | 1.594 | 1.636 | 0.255 | 1.335 | 1.43 ± 0.02 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz` | 159.8 ± 2.5 | 156.7 | 164.3 | 29.7 | 126.2 | 4.75 ± 0.09 |
>
> — [github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba7…](https://github.com/supercilex/fuc/blob/c2d634f092576430d1b24603f702261d2ba71984/comparisons/README.md)

</details>
