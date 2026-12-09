# @medicomind/rolldown-compression (Rust gzip/brotli/zstd asset compression for Rolldown and Vite, against node:zlib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust build-time compression plugin for Rolldown and Vite: 1.4x to 3.2x faster than node:zlib on a synthetic dist, and 5.4x on one real build, mostly by using every core.

| | |
|---|---|
| **Beats** | node:zlib driven at full parallelism with Promise.all (how vite-plugin-compression2, whose API it mirrors, compresses), limited to libuv's default 4-thread pool |
| **Claimed result** | Apple M5 Pro (18 cores), Node 26: a production build went from 4:20.62 to 48.459 s total (5.38x); synthetic 202-file ~85 MB set with PGO: gzip level 9 0.18s against node:zlib's 0.53s (2.91x), gzip+brotli 9.72s against 23.66s (2.43x), zstd level 19 4.90s against 8.03s (1.64x), brotli quality 6 1.42x |
| **Workload** | Compressing a generated dist-shaped fixture set (202 files, about 85 MB, including two bundles over 16 MiB) with gzip, brotli and zstd at fixed levels; and one real production app build |
| **Metric** | wall-clock time (single runs for the synthetic tables) |
| **Hardware** | Apple M5 Pro (18 cores) |
| **OS** | macOS |
| **Toolchain** | Node 26 (default UV_THREADPOOL_SIZE); flate2 with zlib-rs, mzstd, mbrotli; PGO release build |
| **Measured** | 2026-08-06 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Rolldown and Vite 8+ plugin; prebuilt napi-rs binaries for macOS, Linux (glibc and musl) and Windows, with a WebAssembly fallback |
| **Install** | npm install -D @medicomind/rolldown-compression |
| **Links** | [repository](https://github.com/Medico-Mind/rolldown-compression) · [documentation](https://www.npmjs.com/package/@medicomind/rolldown-compression) · [benchmark](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md) |

## Verdict

The headline 5.4x is one production build (4:20.62 to 48.459 s) on an 18-core M5 Pro; the synthetic tables show 1.4x to 3.2x, mostly from using every core instead of libuv's 4 threads. The README itself says brotli 11 is at per-core parity with node's C brotli, and warns that the brotli rows predate the encoder migration and have not been re-measured.

**Why tier C:** First-party: benchmark script and fixture generator in the repository and the machine stated (Apple M5 Pro, 18 cores, Node 26), but the tables are single runs and the brotli rows are stale by the README's own warning.

## Use it when

- Your Rolldown or Vite build spends minutes pre-compressing assets with gzip, brotli or zstd
- You build on machines with many more cores than libuv's 4-thread pool

## Skip it when

- Your output is small: the sub-second rows are within noise
- You can simply raise UV_THREADPOOL_SIZE; the README says the speedup shrinks when you do

## How it is fast

All eligible assets go to Rust in one batched call and are compressed on a rayon pool across files and algorithms, while node:zlib is capped at libuv's default 4 threads; gzip uses zlib-rs, which the README measured at about 2.4x per core over node's bundled zlib. For brotli 11 the gain is only parallelism: the README measured per-core parity with node's C brotli.

## What it costs

- A native addon per platform (WebAssembly fallback elsewhere)
- Default mode does not see assets other plugins write after generateBundle

## Problems with the evidence

- The README warns the brotli rows predate the mbrotli encoder migration and have not been re-measured
- Synthetic tables are single runs; the 5.38x figure is one build on one machine
- First-party numbers on Apple silicon only

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Switching a production app's build from `node:zlib`-based compression to this plugin (same algorithms and levels), on an Apple M5 Pro (18 cores), Node 26:
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> before: npm run build  890.47s user 4.43s system 343% cpu 4:20.62 total after:  npm run build  705.13s user 4.71s system 1464% cpu 48.459 total
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> **5.38x faster wall clock.** Compression stops being serialized behind the libuv thread pool (default `UV_THREADPOOL_SIZE=4`) and runs on all cores instead
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> generates a dist-shaped fixture set — 202 files / ~85 MB with a long-tail size distribution
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> | gzip+brotli (ref. defaults: 9/11) | 15.07 MB | 9.72s         | 23.66s    | 2.43x   | | gzip (level 9)                    | 9.62 MB  | 0.18s         | 0.53s     | 2.91x   |
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> | brotli (quality 6)                | 9.88 MB  | 0.15s         | 0.22s     | 1.42x   | | zstd (level 19)                   | 5.54 MB  | 4.90s         | 8.03s     | 1.64x   |
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> | gzip (level 9)                    | 9.62 MB  | 0.16s         | 0.53s     | 3.23x   |
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> ~2.4x faster per core than node's bundled zlib in our measurements
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> the Rust encoder is at per-core parity with node's C brotli (we measured a 1.01 single-thread ratio), so the speedup is parallelism
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> **The brotli rows below predate the `mbrotli` migration and have not been re-measured.**
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> The two tables above are single runs of each binding
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> The speedup grows with core count and shrinks if you raise `UV_THREADPOOL_SIZE` for the JS side
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/README.md)

> flate2 = { version = "1.1", default-features = false, features = ["zlib-rs"] }
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/Cargo.toml)

> license = "MIT"
>
> — [github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23…](https://github.com/Medico-Mind/rolldown-compression/blob/e026859dab5b710e23aab16b90e14230aefa9f39/Cargo.toml)

</details>
