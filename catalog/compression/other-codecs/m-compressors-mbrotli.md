# mbrotli (safe-Rust Brotli encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Safe-Rust Brotli port; in its own sweep it decodes about 4.5x and encodes about 2.3x faster than the brotli crate at q5, and edges past Google's C library on large inputs.

| | |
|---|---|
| **Beats** | The brotli crate 9.0.0 (Dropbox's rust-brotli) and Google's C Brotli 1.2.0 |
| **Claimed result** | Decompression, median speed relative to C over 8 corpora: mbrotli 2.588× (per-quality 2.547× to 3.461×), rust-brotli 0.446× at q0, 0.574× at q5, 0.584× at q11. Compression: mbrotli 1.099× C overall; per quality mbrotli 1.349× / 1.017× / 1.493× and rust-brotli 0.090× / 0.442× / 0.834× at q0 / q5 / q11. lzbench on silesia.tar: compress -5 78.2 vs 71.1 MB/s, -2 186 vs 197 MB/s, -11 1.23 vs 0.80 MB/s; decompress 713 vs 587 MB/s (-11), 862 vs 662 MB/s (-8), 585 vs 452 MB/s (-0). That puts mbrotli about 4.5x faster than rust-brotli at decoding q5 streams and 2.3x faster at q5 encoding (derived from page data) |
| **Workload** | Project sweep: one-shot compression and decompression of 8 inputs (empty, 44-byte text, Alice in Wonderland, 1 MiB cyclic text, 64 KiB structured binary, random 64 KiB and 1 MiB, 1 MiB of 'a') at qualities 0 to 11, window 22, construction and allocation timed. lzbench: the 211 MB Silesia corpus, one thread |
| **Metric** | speed relative to C Brotli (median of per-dataset ratios); MB/s in lzbench |
| **Hardware** | AMD Ryzen 9 7950X (two KVM vCPUs, process pinned to one) |
| **OS** | Linux (Ubuntu kernel 7.0) |
| **Toolchain** | rustc 1.99.1 and GCC 15.2, ordinary release defaults with runtime SIMD dispatch, no target-cpu; lzbench run with gcc 15.2 and -march=native |
| **Measured** | 2026-10-30 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target, MSRV 1.89; no_std with alloc; SIMD through fearless_simd |
| **Install** | cargo add mbrotli |
| **Links** | [repository](https://github.com/m-compressors/mbrotli) · [documentation](https://docs.rs/mbrotli) · [benchmark](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md) |

## Verdict

Against the brotli crate the lead is large: in the project's 2026-10-30 sweep rust-brotli decompressed at 0.445x to 0.584x of C's speed where mbrotli ran at 2.547x to 3.461x, and compressed at 0.090x to 0.839x of C where mbrotli ran at 1.004x to 4.323x. The headline 2.588x-over-C decode figure, though, is a median that weights empty and 44-byte inputs equally with megabyte ones and times construction and allocation; on the 211 MB Silesia corpus in lzbench, mbrotli decompressed 22-31% faster than C and compressed 0-54% faster, and C was faster at level 2.

**Why tier A:** Criterion harness in the repository with reproduction commands, rustc 1.99.1 and GCC 15.2 stated, an environment file with source hashes, and the CPU named; a second run used the independent lzbench harness. Both are first-party runs on a two-vCPU KVM guest.

## Use it when

- You compress or decompress Brotli in Rust today with the brotli crate and want a safe, faster replacement
- You serve many small Brotli payloads and can reuse an encoder or decoder workspace between them

## Skip it when

- You need the brotli crate's exact API or its C-compatible FFI surface: mbrotli is format-compatible, not API-compatible
- Your inputs are tiny text at mid qualities, where the project measured mbrotli 11-24% slower than C at decoding

## How it is fast

A line-by-line port of Google's encoder kept byte-compatible with C, plus a new decoder; SIMD paths go through fearless_simd with runtime dispatch, workspaces can be reused between payloads, and the APIs write straight into caller buffers instead of through the 4 KiB I/O adapters rust-brotli uses.

## What it costs

- A different API from the brotli crate, so switching is a code change, not a Cargo.toml rename
- Experimental formats (Shared Brotli framing, serialized dictionaries) sit behind a feature whose API may change in patch releases

## Problems with the evidence

- The 2.588x and 1.099x headlines are medians that weight empty and 44-byte inputs the same as 1 MiB inputs, and include codec construction and allocation; the large-file lzbench run shows a 1.22x to 1.31x decode lead over C
- Measured on a 0.5.19 working tree that the environment file says was uncommitted
- Both runs are first-party on a two-vCPU virtual machine, one sweep each, with a fixed implementation order
- Decoder budgets are unlimited by default, so untrusted input needs explicit limits

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Across 96 corpus/quality pairs, mbrotli's median compression speed is **1.099×** Google C Brotli, with lower mean latency in **67/96** cases.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/README.md)

> Across 96 corpus/quality pairs, mbrotli's median decompression speed is **2.588× C** and **1.006× Burli**; per-quality medians against C range from **2.547× to 3.461×**.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/README.md)

> Both charts were recorded on 2026-10-30 on an AMD Ryzen 9 7950X VDS under Linux, with window 22 and cold serial APIs: construction, allocation, the codec call and disposal are all timed. Each bar is the median of eight equally weighted per-dataset ratios, including empty and tiny inputs.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/README.md)

> | -11   |   **1.23 MB/s**  |       0.80 MB/s |       **713 MB/s** |          587 MB/s | 23.83 (brotli 23.82) | | -8    |   **21.8 MB/s**  |       15.5 MB/s |       **862 MB/s** |          662 MB/s | 26.96 | | -5    |   **78.2 MB/s**  |       71.1 MB/s |       **788 MB/s** |          601 MB/s | 28.10 | | -2    |        186 MB/s  |    **197 MB/s** |       **703 MB/s** |          542 MB/s | 32.12 | |…
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/README.md)

> decompression **22–31% faster** at every level.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/README.md)

> | q0 | 1.000× | 3.059× | 0.446× | 2.873× | 1.036× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> | q5 | 1.000× | 2.572× | 0.574× | 2.555× | 0.982× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> | q11 | 1.000× | 2.847× | 0.584× | 2.662× | 1.067× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> mbrotli remains 3–8% slower than C on Alice at source qualities other than q10 (14% at q8) and 11–24% slower on tiny text at q5–q9, where fixed setup cost dominates a 44-byte output.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> | q0 | 1.000× | 1.349× | 0.090× | 0.100× | 2.011× | 1.000× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison.md)

> | q5 | 1.000× | 1.017× | 0.442× | 0.355× | 0.942× | 1.000× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison.md)

> | q9 | 1.000× | 4.323× | 0.828× | 1.681× | — | 1.000× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison.md)

> | q11 | 1.000× | 1.493× | 0.834× | 0.906× | — | 1.000× |
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison.md)

> Rust 1.99.1 and GCC 15.2 used ordinary release defaults, with runtime backend selection and no profiling or native-CPU flags.
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison.md)

> "mbrotli": "0.5.19 (uncommitted working tree)",     "rust-brotli": "9.0.0",
>
> — [github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606…](https://github.com/m-compressors/mbrotli/blob/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoder-comparison-environment.json)

</details>
