# fdf (file finder, against fd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0 OR MPL-2.0` · 🟢 active

> POSIX file finder that lists directory trees about 2x faster than fd from a warm cache; on cold disks it ties.

| | |
|---|---|
| **Beats** | fd (sharkdp/fd), the multi-threaded find replacement, with the same -HI flags |
| **Claimed result** | Warm cache: '. /home/alexc -HI' 188.3 ms vs 385.9 ms, '. /tmp/llvm-project -HI' 17.7 ms vs 39.5 ms, '--size -1mb' on home 390.5 ms vs 1088.8 ms; cold cache on home '. /home/alexc -HI' 7.927 vs 7.795 (0.98x); llvm-project -d 2 2.9 ms vs 42.8 ms (15x); README 'Average Speedup: 2.54x' |
| **Workload** | Listing, extension, regex, size and type filters over a home directory and an llvm-project clone with hidden and ignored files included (-HI), warm and after dropping caches |
| **Metric** | mean wall time (hyperfine) |
| **OS** | Linux |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, FreeBSD, NetBSD, OpenBSD (Windows planned) |
| **Install** | cargo install fdf |
| **Links** | [repository](https://github.com/alexcu2718/fdf) · [documentation](https://docs.rs/fdf) · [benchmark](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md) |

## Verdict

With a warm page cache, hyperfine runs on the author's home directory and an LLVM checkout put fdf at 1.7-2.8x faster than fd on every listed query (e.g. 188.3 ms vs 385.9 ms for a full -HI listing of the home directory), which supports the README's 'roughly >=2x'. The cold-cache table does not add much: on the home directory both tools take the same time (rows of about 7.8-10 that, from the warm results, must be seconds rather than the ms the header says), and the 4-15x llvm-project rows run against /tmp, which may be tmpfs, where dropping caches does not make reads cold; fdf's cold and warm times there are nearly identical. The 15x row is a two-level-deep walk finishing in 2.9 ms, which mostly measures fd's start-up.

**Why tier C:** First-party; the hyperfine scripts (fd_benchmarks/, which drop caches with /proc/sys/vm/drop_caches and diff both tools' output) are public, but no CPU, disk, fd version or rustc version is given and the cold-cache table has a unit inconsistency.

## Use it when

- Repeated searches over trees that are already in the page cache
- You want an fd-like CLI and can accept a pre-1.0 tool

## Skip it when

- Cold-cache searches on real disks, where both tools wait on I/O
- You need Windows, or a stable library API (the author advises against library use before 1.0)

## How it is fast

Reads directory entries with getdents64 and similar raw syscalls into its own buffers instead of going through std::fs::read_dir, checks names and types with SWAR/SIMD tricks, and walks directories on a thread pool.

## What it costs

- Symlink-following behaviour differs from fd and find

## Problems with the evidence

- No hardware, fd version or toolchain stated
- Cold-cache home-directory rows are labelled ms but appear to be seconds
- The llvm-project tree is in /tmp, so its 'cold' rows may not be cold
- The author plans to rename the project before 1.0

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks show fdf running roughly >=2x faster than comparable tools in most cases
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> | `. /home/alexc -HI` | 188.3 ± 1.6 | 385.9 ± 3.2 | 2.0x | +100% | | `. /tmp/llvm-project -HI` | 17.7 ± 0.5 | 39.5 ± 1.2 | 2.2x | +120% |
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> | `-HI --size -1mb '' /home/alexc` | 390.5 ± 1.5 | 1088.8 ± 12.1 | 2.8x | +180% |
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> | `. /tmp/llvm-project -HI -d 2` | 2.9 ± 0.2 | 42.8 ± 1.1 | 15x | +1400% |
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> | `. /home/alexc -HI` | 7.927 ± 0.341 | 7.795 ± 0.025 | 0.98x | −1.7% |
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> --*Average Speedup: 2.54x*--
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/README.md)

> export RESET_CACHES="sync; echo 3 | sudo tee /proc/sys/vm/drop_caches"
>
> — [github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf…](https://github.com/alexcu2718/fdf/blob/2e01398707e7d2333f69bc02391a196ff5bf4e55/fd_benchmarks/new_prelude.sh)

</details>
