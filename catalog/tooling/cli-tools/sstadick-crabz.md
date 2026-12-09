# crabz (parallel gzip compressor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> pigz-style parallel gzip, zlib, deflate, BGZF and Snappy compressor built on gzp; 1.6x to 2.6x faster than pigz 2.4 in its README, almost all of it from using zlib-ng instead of zlib.

| | |
|---|---|
| **Beats** | pigz 2.4 (Ubuntu 20.04 package, linked against system zlib) at the same thread count and compression level |
| **Claimed result** | hyperfine means, gzip compression of the same file, zlib-ng backend (crabz's default): level 6, 1 thread 10.367 vs 26.734 s for pigz, 4 threads 2.719 vs 6.887 s, 32 threads 0.549 vs 1.187 s; level 3, 1 thread 6.450 vs 11.404 s, 32 threads 0.383 vs 0.699 s; level 9, 1 thread 30.114 vs 51.369 s, 32 threads 1.337 vs 2.203 s. That is 1.6x to 2.6x (derived from page data). Decompression 1.403 vs 1.724 s. zlib backend: level 6, 1 thread 26.366 vs 26.688 s. Rust backend: level 6, 1 thread 27.064 vs 27.034 s; level 9, 1 thread 44.907 vs 53.109 s. |
| **Workload** | gzip-compress and decompress a text file made of the repository's bench-data (the complete works of Shakespeare) concatenated 100 times, at levels 3, 6 and 9 with 1 to 32 threads; 3 warmups and 3 runs per command |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3950X (16 cores), 64 GB DDR4, 1 TB NVMe drive |
| **OS** | Ubuntu 20 |
| **Toolchain** | crabz 0.5 with the flate2 zlib-ng, zlib and Rust (miniz_oxide) backends (rustc version not stated); pigz 2.4 from apt |
| **Measured** | 2021-08-28 |
| **Last commit** | 2026-08-19 |
| **Platforms** | Linux, macOS and Windows; packaged for Homebrew, Debian (.deb release) and conda-forge |
| **Install** | cargo install crabz (or brew tap sstadick/crabz && brew install crabz, or conda install -c conda-forge crabz) |
| **Links** | [repository](https://github.com/sstadick/crabz) · [documentation](https://docs.rs/crabz) · [benchmark](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md#benchmarks) |

## Verdict

In the README's hyperfine tables crabz built with its default zlib-ng backend compressed 1.6x to 2.6x faster than pigz at every thread count and level, more than the README's own "roughly 30-50%", and decompressed about 1.2x faster. The lead comes mostly from zlib-ng rather than from crabz itself: built on plain zlib it matched pigz within a few percent in all but one setting, and on the pure-Rust backend it ranged from even (level 6) to 38% faster.

**Why tier A:** First-party, but the benchmark script and the input (bench-data/shakespeare.txt concatenated 100 times) are in the repository and the machine, OS and pigz version are stated; the rustc version and the compression ratios are not.

## Use it when

- Compressing large files to standard gzip on many cores, where it beat distribution pigz at every thread count
- You also want BGZF, Mgzip, zlib, raw deflate or Snappy from one tool, on Windows as well as Unix
- Installing a zlib-ng build of pigz is awkward on your platform

## Skip it when

- pigz is already built against zlib-ng, which should close most of the gap (not measured)
- Exact pigz output or maximum compression ratio matters: zlib-ng at the same level produces different and often slightly larger output, and no sizes are reported
- Decompressing plain gzip, where neither tool parallelises and crabz was only about 1.2x faster

## How it is fast

Like pigz it splits the input into blocks, compresses them on a pool of threads and stitches the deflate streams back into one gzip member (via the gzp crate). The default build links zlib-ng, whose SIMD hashing and match-finding make each block several times cheaper to compress than with classic zlib, which is what pigz used in the benchmark.

## What it costs

- Uses every core by default, which competes with other work
- The default zlib-ng backend is a C library, so the default build is not pure Rust; the Rust backend is no faster than pigz at level 6

## Problems with the evidence

- From August 2021 with crabz 0.5 and pigz 2.4 from Ubuntu 20.04; the current releases are crabz 0.10.1 and pigz 2.8
- The comparison mixes compression libraries (zlib-ng against zlib), and no compressed sizes are reported, so time per level is not like-for-like output
- The README understates the zlib-ng gap ("roughly 30-50%") relative to its own tables, and its "5-10%" for the Rust backend does not hold at level 6
- The README tables use command lines (-c for the level, stdin input) that differ from the current benchmark.sh
- One machine; the same data also backs the gzp entry, which measures the library's thread scaling

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> These benchmarks use the data in `bench-data` catted together 100 times. Run with `bash ./benchmark.sh data.txt`.
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> Benchmark system specs: Ubuntu 20 AMD Ryzen 9 3950X 16-Core Processor w/ 64 GB DDR4 memory and 1TB NVMe Drive  `pigz` v2.4 installed via apt on Ubuntu
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> - `crabz` with `zlib` backend is pretty much identical to `pigz` - `crabz` with `zlib-ng` backend is roughly 30-50% faster than `pigz` - `crabz` with `rust` backend is roughly 5-10% faster than `pigz`
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> It is already known that `zlib-ng` is faster than `zlib`, so none of this is groundbreaking.
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 3 < ./data.txt`  |  6.450 ± 0.069 |   6.328 |   6.540 |  16.86 ± 0.24 | | `pigz -p 1 -3 < ./data.txt`     | 11.404 ± 0.152 |  11.186 |  11.717 |  29.81 ± 0.49 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 3 < ./data.txt` |  0.383 ± 0.004 |   0.375 |   0.388 |          1.00 | | `pigz -p 32 -3 < ./data.txt`    |  0.699 ± 0.029 |   0.668 |   0.770 |   1.83 ± 0.08 | | `crabz -p 1 -c 6 < ./data.txt`  | 10.367 ± 0.211 |  10.106 |  10.642 |  27.10 ± 0.61 | | `pigz -p 1 -6 < ./data.txt`     | 26.734 ± 0.345 |  26.234 |  27.135 |  69.89 ± 1.12 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 4 -c 6 < ./data.txt`  |  2.719 ± 0.021 |   2.694 |   2.757 |   7.11 ± 0.09 | | `pigz -p 4 -6 < ./data.txt`     |  6.887 ± 0.013 |   6.871 |   6.916 |  18.00 ± 0.17 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 6 < ./data.txt` |  0.549 ± 0.006 |   0.538 |   0.557 |   1.44 ± 0.02 | | `pigz -p 32 -6 < ./data.txt`    |  1.187 ± 0.011 |   1.172 |   1.210 |   3.10 ± 0.04 | | `crabz -p 1 -c 9 < ./data.txt`  | 30.114 ± 0.196 |  29.842 |  30.420 |  78.72 ± 0.90 | | `pigz -p 1 -9 < ./data.txt`     | 51.369 ± 0.164 |  51.246 |  51.698 | 134.29 ± 1.33 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 9 < ./data.txt` |  1.337 ± 0.072 |   1.220 |   1.411 |   3.49 ± 0.19 | | `pigz -p 32 -9 < ./data.txt`    |  2.203 ± 0.114 |   2.082 |   2.378 |   5.76 ± 0.30 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -d < ./data.6.txt.gz` | 1.403 ± 0.016 |   1.389 |   1.427 | 1.01 ± 0.02 | | `pigz -d < ./data.6.txt.gz`  | 1.724 ± 0.026 |   1.697 |   1.766 | 1.24 ± 0.02 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 6 < ./data.txt`  | 26.366 ± 0.154 |  26.189 |  26.469 | 47.42 ± 0.31 | | `pigz -p 1 -6 < ./data.txt`     | 26.688 ± 0.103 |  26.579 |  26.783 | 48.00 ± 0.23 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 6 < ./data.txt`  | 27.064 ± 0.288 |  26.863 |  27.394 | 49.44 ± 0.66 | | `pigz -p 1 -6 < ./data.txt`     | 27.034 ± 0.090 |  26.938 |  27.117 | 49.38 ± 0.43 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 9 < ./data.txt`  | 44.907 ± 0.283 |  44.585 |  45.116 | 82.03 ± 0.84 | | `pigz -p 1 -9 < ./data.txt`     | 53.109 ± 1.049 |  52.373 |  54.311 | 97.02 ± 2.07 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> default = ["deflate_zlib_ng", "snap_default", "libdeflate"]
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/Cargo.toml)

</details>
