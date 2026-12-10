# mtpng (multithreaded PNG encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Parallel PNG encoder; in 2018 it beat libpng 1.5x on one x86 thread and much more with many, but lost single-threaded on 32-bit ARM and was never compared with the png crate.

| | |
|---|---|
| **Beats** | libpng built with gcc (2018 measurements); the png crate, the Rust default, was compared only in a November 2026 run by the authors of a competing encoder |
| **Claimed result** | Dual-4K screenshot, default options. 2015 MacBook Pro i7, Linux: libpng gcc 850 ms, mtpng 555 ms (1 thread), 302 ms (2), 248 ms (4). Xeon E5520: libpng 1695 ms, mtpng 1124 ms (1 thread), 155 ms (16). Raspberry Pi 3B+ armhf: libpng 5368 ms vs mtpng 6068 ms (1 thread), 1875 ms (4); aarch64: 4692 vs 4311 ms. Single-threaded that is 1.5x faster than libpng on both x86 machines and 0.88x on 32-bit ARM (derived from page data) |
| **Workload** | Re-encoding a dual-4K screenshot PNG (samples/dual4k.png) at default options, fastest of several runs |
| **Metric** | time (ms) |
| **Hardware** | MacBook Pro 13" 2015 (Core i7 3.1 GHz, 2 cores + HT); 2x Xeon E5520; Raspberry Pi 3B+ (Cortex-A53) |
| **OS** | Linux x86_64, macOS, Raspbian (armhf) and Fedora 29 (aarch64) |
| **Toolchain** | Rust 1.29.0 (September 2018), cargo run --release; libpng built with gcc |
| **Measured** | 2018-09-26 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Linux, macOS, Windows, iOS; C API included |
| **Install** | cargo add mtpng |
| **Links** | [repository](https://github.com/bvibber/mtpng) · [documentation](https://docs.rs/mtpng) · [benchmark](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md) |

## Verdict

In 2018 mtpng encoded a dual-4K screenshot on one thread in 555 ms against libpng's 850 ms on a 2015 i7 and 1,124 ms against 1,695 ms on a Xeon E5520, and multithreading took it to 248 ms and 155 ms. On a Raspberry Pi 3B+ under 32-bit Linux it was slower than libpng single-threaded (6,068 vs 5,368 ms). The libpng figures are eight years old, the author's own notes say the method used to time libpng is lost, and the 2026 refresh has no libpng or png-crate column.

**Why tier C:** First-party, informal: per-machine timings in docs/perf.md with the encode command, but the libpng side has no recorded method, and the README gives the 2018 toolchain (Rust 1.29.0) only for the headline claim.

## Use it when

- You encode large PNGs (4K screenshots and up) and have spare cores
- Encode latency matters more than the last fraction of a percent of file size

## Skip it when

- Images are under 128 KiB of pixel data, where the README says there is no multithreading gain
- You already use the png crate's fast compression mode, which this project never benchmarked against
- You target 32-bit ARM single-threaded, where it measured slower than libpng

## How it is fast

The image is split into chunks (256 KiB by default) whose filtering and deflate compression run on a thread pool, in the style of pigz, with the deflate streams joined so the output is one valid PNG; the filter step itself is also faster than libpng's.

## What it costs

- Slightly larger files than libpng at the default chunk size
- Spawns or borrows a thread pool, which is wasted on small images

## Problems with the evidence

- The libpng comparison dates from 2018 (Rust 1.29.0) and docs/perf.md carries the note "@fixme how did I measure those libpng times? need to recreate that"
- The 2026 data on current machines times mtpng alone, with no baseline
- One test image; compression ratio is a little worse than libpng's because each chunk's deflate stream starts fresh
- A third-party bake-off on 2026-11-29 by the authors of cu-image, a competing screenshot encoder, on a heavily loaded 15-core Apple M5 Pro (rustc 1.98.1, fat LTO) did compare mtpng 0.4 with the png crate 0.18: on a synthetic 2560x1600 desktop, mtpng's threaded default took 50.71 ms best against 113.39 ms for png's single-threaded default at about the same size (1,481 against 1,450 KiB), and 219.69 against 506.49 ms at 5120x2880, while png's fdeflate Fast mode was 13.23 ms (larger output) against 10.98 ms for mtpng Fast.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> - libpng gcc         --  850 ms (target to beat) - libpng clang       --  900 ms - mtpng @  1 thread  --  555 ms -- 1.0x (victory!) - mtpng @  2 threads --  302 ms -- 1.8x - mtpng @  4 threads --  248 ms -- 2.2x (HT)
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> - libpng gcc         -- 1695 ms (target to beat) - mtpng @  1 thread  -- 1124 ms -- 1.0x (winning!)
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> Refurbed old Dell workstation Xeon E5520 2.26 GHz
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> - mtpng @ 16 threads --  155 ms -- 7.3x (HT)
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> Linux armhf (Raspian): - libpng gcc         -- 5368 ms - mtpng @  1 thread  -- 6068 ms -- 1.0x - mtpng @  2 threads -- 3126 ms -- 1.9x - mtpng @  4 threads -- 1875 ms -- 3.2x  Linux aarch64 (Fedora 29): - libpng gcc         -- 4692 ms - mtpng @  1 thread  -- 4311 ms -- 1.0x
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> @fixme how did I measure those libpng times? need to recreate that
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> MacBook Pro 13" 2015 5th-gen Core i7 3.1 GHz 2 cores + Hyper-Threading
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> As of September 26, 2018 with Rust 1.29.0, single-threaded performance on Linux x86_64 is ~30-40% faster than libpng saving the same [dual-4K screenshot sample image](https://raw.githubusercontent.com/bvibber/mtpng/master/samples/dual4k.png) on Linux and macOS x86_64.
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/readme.md)

> At the default settings, files whose uncompressed data is less than 128 KiB will not see any multi-threading gains, but may still run faster than libpng due to faster filtering.
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/readme.md)

> Raspberry Pi 3B+ Cortex A53 1.4 GHz
>
> — [github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94b…](https://github.com/bvibber/mtpng/blob/a979495a45fb1154c3abe0d4d6e936cc0a94ba8d/docs/perf.md)

> Measured on 2026-11-29 from the code at the commit that last touched this file.
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> Apple M5 Pro (15 cores), 24 GB, macOS 26.6, rustc 1.98.1, release profile (fat LTO, `codegen-units = 1`).
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> About twenty other agents were compiling and testing Rust on it at the same time.
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | png 0.18 Balanced | 124.41 | 113.39 | 1450 | 12.1% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | mtpng 0.4 Default (C zlib, threads) | 57.44 | 50.71 | 1481 | 12.3% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | png 0.18 Balanced | 598.96 | 506.49 | 5189 | 12.0% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | mtpng 0.4 Default (C zlib, threads) | 246.15 | 219.69 | 5357 | 12.4% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | png 0.18 Fast (fdeflate, default filter) | 14.97 | 13.23 | 2231 | 18.6% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | mtpng 0.4 Fast (C zlib, threads) | 13.33 | 10.98 | 1750 | 14.6% |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

</details>
