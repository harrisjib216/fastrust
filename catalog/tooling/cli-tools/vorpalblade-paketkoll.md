# paketkoll (installed-package file integrity checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Parallel replacement for paccheck and debsums that checks installed files against the package database; 3.3x to 17x faster wall time on 4 to 24 threads.

| | |
|---|---|
| **Beats** | paccheck (Arch Linux, from pacutils) and debsums (Debian/Ubuntu), distro-installed versions |
| **Claimed result** | Arch, Ryzen 5 5600X: paketkoll --trust-mtime 249.4 ms vs paccheck --file-properties 2.561 s (10.27 ± 0.21 times faster); full check 9.986 s vs paccheck --sha256sum 68.976 s (6.91 ± 0.92). Debian, Raspberry Pi 5: 2.664 s vs debsums -c 8.893 s (3.34 ± 0.15). Ubuntu 22.04, i9-12950HX: 5.341 s vs 92.839 s (17.38 ± 1.49) |
| **Workload** | Verifying every file installed by the package manager against the package database (2,211 Arch packages, 749 and 4,012 Debian/Ubuntu packages), warm disk cache |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | AMD Ryzen 5 5600X (6C/12T, 32 GB, NVMe); Raspberry Pi 5 8 GB (Cortex-A76, SATA SSD over USB 3); Intel Core i9-12950HX (24 threads, 64 GB, NVMe) |
| **OS** | Arch Linux (kernel 6.7.5), Raspberry Pi OS / Debian (kernel 6.1), Ubuntu 22.04 (kernel 6.5) |
| **Toolchain** | musl builds via cross, opt-level 2, fat LTO (rustc version not stated) |
| **Measured** | 2024-02 |
| **Last commit** | 2026-07-18 |
| **Platforms** | Linux (Arch Linux and derivatives, Debian and derivatives) |
| **Install** | cargo install paketkoll (also in the AUR) |
| **Links** | [repository](https://github.com/vorpalblade/paketkoll) · [documentation](https://docs.rs/paketkoll) · [benchmark](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md) |

## Verdict

hyperfine runs on three machines show large wall-time wins: 10.27x over paccheck when trusting mtimes and 6.91x when checking SHA-256 sums on a 6-core Ryzen, and 3.34x and 17.38x over debsums -c on a Raspberry Pi 5 and a 24-thread i9 laptop. The author notes CPU time is about the same as the original tools; the win comes from using every core.

**Why tier A:** First-party, but the hyperfine commands are given verbatim, each machine's CPU, RAM, disk, kernel and package count are listed, and the build flags (musl, opt-level 2, fat LTO) are stated; rustc version not stated.

## Use it when

- You audit installed files on Arch or Debian systems and paccheck or debsums takes minutes
- You have several cores and a fast disk, so the checks can run in parallel

## Skip it when

- You need debsums's extra features, such as ignoring files removed by localepurge, or its exact output format
- Memory is tight: the README says it uses about 3x paccheck's memory

## How it is fast

It parses the pacman and dpkg databases itself instead of going through distro libraries, then checks files on all cores in parallel; with --trust-mtime it skips hashing files whose modification time matches, and it skips the checksum when the size already differs.

## What it costs

- About 3x the memory of paccheck
- Uses all cores, which competes with other work on the machine

## Problems with the evidence

- CPU time is comparable to the original tools; the speedup is parallelism, so it shrinks on machines with few cores (3.34x on the 4-core Pi)
- Measured in early 2024 on distro versions of paccheck and debsums, with warm caches
- Not a drop-in replacement: flags, output and the exact errors reported differ

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Benchmark 1: paketkoll --trust-mtime   Time (mean ± σ):     249.4 ms ±   4.8 ms    [User: 1194.5 ms, System: 1216.2 ms]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 2: paccheck --file-properties --quiet   Time (mean ± σ):      2.561 s ±  0.020 s    [User: 1.504 s, System: 1.053 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> 10.27 ± 0.21 times faster than paccheck --file-properties --quiet
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 1: paketkoll   Time (mean ± σ):      9.986 s ±  1.329 s    [User: 17.368 s, System: 19.087 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 2: paccheck --sha256sum --quiet   Time (mean ± σ):     68.976 s ±  0.339 s    [User: 16.661 s, System: 17.816 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> 6.91 ± 0.92 times faster than paccheck --sha256sum --quiet
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 1: paketkoll   Time (mean ± σ):      2.664 s ±  0.102 s    [User: 3.937 s, System: 1.116 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 2: debsums -c   Time (mean ± σ):      8.893 s ±  0.222 s    [User: 5.453 s, System: 1.350 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> 3.34 ± 0.15 times faster than 'debsums -c'
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 1: paketkoll   Time (mean ± σ):      5.341 s ±  0.174 s    [User: 42.553 s, System: 33.049 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Benchmark 2: debsums -c   Time (mean ± σ):     92.839 s ±  7.332 s    [User: 47.664 s, System: 15.697 s]
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> 17.38 ± 1.49 times faster than debsums -c
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> Note: CPU time is actually comparable to the original tools (slightly better in general). But due to parallelism the wall time is *way* better
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> * The same build flags as used for binary releases in this were used (opt level 2, fat LTO)
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> * This uses much more memory than `paccheck` (3x).
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> * CPU: AMD Ryzen 5 5600X 6-Core Processor (6 cores, 12 threads)
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> ### Ubuntu 22.04 (x86-64 Intel laptop)  * CPU: 12th Gen Intel(R) Core(TM) i9-12950HX (8 P-cores with 16 threads + 8 E-cores with 8 threads)
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

> * Raspberry Pi 5 (8 GB RAM)
>
> — [github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc1456…](https://github.com/vorpalblade/paketkoll/blob/c62bc1a700e8e6e57a3e776bc14569fbe9f1000b/crates/paketkoll/README.md)

</details>
