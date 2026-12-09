# palmdoc-compression (PalmDoc/MOBI LZ77)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> PalmDoc LZ77 for MOBI/AZW ebooks: compresses 314-443x faster than Calibre's C code; decompresses about 15% slower.

| | |
|---|---|
| **Beats** | Calibre's C PalmDoc compressor (cpalmdoc), the de facto implementation for MOBI/AZW files, built into the same benchmark |
| **Claimed result** | Compression, 4KB lorem ipsum: 109 MiB/s vs Calibre 252 KiB/s; War and Peace chunk: 103 MiB/s vs 336 KiB/s (README: '300-400x'); decompression: 797 MiB/s vs 922 MiB/s and 876 MiB/s vs 1011 MiB/s (Calibre faster); ratio 0.57% vs 0.56% |
| **Workload** | Compressing and decompressing 4KB chunks (the MOBI record size) of lorem ipsum and of War and Peace |
| **Metric** | throughput |
| **Hardware** | Apple M1 Max |
| **Last commit** | 2024-07-21 |
| **Platforms** | Any Rust target |
| **Install** | cargo add palmdoc-compression |
| **Links** | [repository](https://github.com/codetheweb/palmdoc-compression) · [documentation](https://docs.rs/palmdoc-compression) · [benchmark](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md) |

## Verdict

On 4KB chunks, compression runs at 103-109 MiB/s against Calibre's 252-336 KiB/s, 314x and 443x (derived from page data), in line with the '300-400x' claim, with nearly the same ratio. The claim is about compression only: Calibre's decompressor is about 15% faster (922 vs 797 MiB/s and 1011 vs 876 MiB/s).

**Why tier C:** First-party Criterion benchmark that compiles Calibre's C code into the same harness; CPU named (M1 Max) but no toolchain or date.

## Use it when

- Writing MOBI/AZW files or re-compressing ebook libraries

## Skip it when

- Decompression-only workloads: Calibre is slightly faster there

## How it is fast

Finds matches with a hash table over 3-byte prefixes and a sliding window (hash chains), where Calibre's compressor searches backwards through the chunk with repeated memcmp calls for each position.

## What it costs

- Slightly worse compression ratio (0.57% vs 0.56% in the README table)

## Problems with the evidence

- Benchmarked only on an M1 Max, with no compiler flags stated for the C code
- Single-chunk microbenchmarks

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Compression is **300-400x** faster than Calibre's implementation with a comparable compression ratio.
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md)

> MOBI/AZW files are split into 4KB chunks, so benchmarks here also use 4KB chunks. Benchmarks were run on a M1 Max.
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md)

> | Calibre | 922 MiB/s | 252 KiB/s | | palmdoc-compression | 797 MiB/s | 109 MiB/s |
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md)

> | Calibre | 1011 MiB/s | 336 KiB/s | | palmdoc-compression | 876 MiB/s | 103 MiB/s |
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md)

> | calibre | 0.56% (theoretical max) | | palmdoc-compression | 0.57% |
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/README.md)

> .file("calibre/palmdoc.c")
>
> — [github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38…](https://github.com/codetheweb/palmdoc-compression/blob/fac3a82fca3d5eb40f38c2e0eb26476938ca15be/build.rs)

</details>
