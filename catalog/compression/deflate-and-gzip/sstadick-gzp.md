# gzp (parallel gzip compression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> Parallel gzip, zlib, deflate and Snappy writer built on flate2; about 15x faster gzip compression on 16 threads than on one, with standard gzip output.

| | |
|---|---|
| **Beats** | Single-threaded gzip compression with flate2's Rust (miniz_oxide) backend, measured as crabz -p 1 (gzp with one compression thread) |
| **Claimed result** | Level-6 gzip, flate2 Rust backend: 27.064 s on 1 thread, 6.279 s on 4 (4.3x), 3.189 s on 8 (8.5x), 1.756 s on 16 (15.4x) and 1.192 s on 32 (22.7x); level 3: 10.167 vs 0.547 s at 32 threads (18.6x); level 9: 44.907 vs 1.747 s (25.7x) (ratios derived from page data). One thread matches pigz -p 1 -6 (27.034 s). With the zlib-ng backend, level 6 took 10.367 s on 1 thread and 0.549 s on 32. Decompression of plain gzip is not parallel: 1.615 s vs pigz's 1.760 s. |
| **Workload** | gzip compression of bench-data/shakespeare.txt concatenated 100 times (about 550 MB) through the crabz CLI from stdin at levels 3, 6 and 9 with 1 to 32 threads; decompression of gzip -3, -6 and -9 files; hyperfine with 3 warmups. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3950X (16 cores, 32 threads), 64 GB DDR4, 1 TB NVMe |
| **OS** | Ubuntu 20 |
| **Toolchain** | cargo build --release with one flate2 backend feature per run (benchmark.sh); rustc not stated; gzp 0.7.1, pigz 2.4 |
| **Measured** | 2021-08-28 |
| **Last commit** | 2026-08-19 |
| **Platforms** | Any Rust target with std threads; default features build C zlib-ng and libdeflate, deflate_rust is pure Rust |
| **Install** | cargo add gzp (or default-features = false, features = ["deflate_rust"] for pure Rust) |
| **Links** | [repository](https://github.com/sstadick/gzp) · [documentation](https://docs.rs/gzp) · [benchmark](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md) |

## Verdict

Compression time falls almost in step with thread count, as the README says: level-6 gzip went from 27.064 s on one thread to 1.756 s on 16 (15.4x) on a 16-core Ryzen, and the single-thread speed matched pigz. Plain gzip decompression gets no parallel speedup.

**Why tier A:** Public hyperfine script (benchmark.sh in crabz) with the build commands, CPU and OS stated; first-party, by the author of gzp and crabz, and no rustc version given.

## Use it when

- You compress large streams (hundreds of MB) to gzip on a multi-core machine and wall time matters
- Readers must see ordinary gzip, so a block format or zstd is not an option
- You control the reader and can use Mgzip or BGZF, which gzp can also decompress in parallel

## Skip it when

- Inputs are small: a thread pool and chunking only pay off on large streams
- You mainly decompress plain gzip: decompression stays single-threaded
- CPU time, not wall time, is the constraint: the same work is spread over more cores

## How it is fast

Like pigz, it splits the input into chunks, compresses them on a thread pool with flate2, and writes the compressed blocks back in order as one valid gzip stream. It adds no speed per core; it uses more cores.

## What it costs

- Uses a core per thread for the same total work
- With the pure-Rust backend, chunks are compressed without the previous chunk as a dictionary (gzp only sets one with zlib backends), which costs some ratio
- Default features compile C zlib-ng and libdeflate; deflate_rust drops the C code and the zlib format

## Problems with the evidence

- Numbers are from 2021 with gzp 0.7.1 and flate2 1.0's miniz_oxide; gzp is now 2.0.4 and flate2 has faster backends (zlib-rs), with no rerun published
- First-party: gzp and crabz have the same author
- One highly repetitive input (Shakespeare repeated 100 times)
- The one-thread baseline is crabz -p 1 (a compression thread plus the reader), not a plain flate2 GzEncoder; going from 1 to 2 threads cut level-6 time from 27.064 s to 12.400 s, better than 2x
- The 32-thread figures use SMT on a 16-core CPU
- No compressed sizes are published, so any ratio cost of chunking is unmeasured

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-05</summary>

> The primary benchmark takeaway is that compression time decreases proportionately to the number of threads used.
>
> — [github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e…](https://github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e22/README.md)

> This allows for much faster compression of data.
>
> — [github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e…](https://github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e22/README.md)

> As `crabz` is just a wrapper for the `gzp` library
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> Benchmark system specs: Ubuntu 20 AMD Ryzen 9 3950X 16-Core Processor w/ 64 GB DDR4 memory and 1TB NVMe Drive
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> `pigz` v2.4 installed via apt on Ubuntu
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> ### Flate2 rust backend
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 6 < ./data.txt`  | 27.064 ± 0.288 |  26.863 |  27.394 | 49.44 ± 0.66 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `pigz -p 1 -6 < ./data.txt`     | 27.034 ± 0.090 |  26.938 |  27.117 | 49.38 ± 0.43 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 2 -c 6 < ./data.txt`  | 12.400 ± 0.083 |  12.321 |  12.487 | 22.65 ± 0.24 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 4 -c 6 < ./data.txt`  |  6.279 ± 0.023 |   6.263 |   6.305 | 11.47 ± 0.10 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 8 -c 6 < ./data.txt`  |  3.189 ± 0.010 |   3.178 |   3.198 |  5.83 ± 0.05 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 16 -c 6 < ./data.txt` |  1.756 ± 0.015 |   1.740 |   1.771 |  3.21 ± 0.04 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 6 < ./data.txt` |  1.192 ± 0.011 |   1.183 |   1.205 |  2.18 ± 0.03 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 3 < ./data.txt`  | 10.167 ± 0.164 |  10.050 |  10.355 | 18.57 ± 0.33 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 3 < ./data.txt` |  0.547 ± 0.004 |   0.544 |   0.552 |         1.00 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 9 < ./data.txt`  | 44.907 ± 0.283 |  44.585 |  45.116 | 82.03 ± 0.84 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 9 < ./data.txt` |  1.747 ± 0.009 |   1.740 |   1.758 |  3.19 ± 0.03 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 1 -c 6 < ./data.txt`  | 10.367 ± 0.211 |  10.106 |  10.642 |  27.10 ± 0.61 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -p 32 -c 6 < ./data.txt` |  0.549 ± 0.006 |   0.538 |   0.557 |  1.44 ± 0.02 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `crabz -d < ./data.6.txt.gz` | 1.615 ± 0.012 |   1.586 |   1.626 | 1.01 ± 0.01 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> | `pigz -d < ./data.6.txt.gz`  | 1.760 ± 0.030 |   1.687 |   1.797 | 1.10 ± 0.02 |
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> These benchmarks use the data in `bench-data` catted together 100 times.
>
> — [github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e…](https://github.com/sstadick/crabz/blob/93bd25343b0ac4c8f80b1e078db68addcc6e300b/README.md)

> Additionally, this provides multi-threaded decompressors for Mgzip and BGZF formats.
>
> — [github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e…](https://github.com/sstadick/gzp/blob/cb7690439a3b57c67652bc17c194beb3afe18e22/README.md)

</details>
