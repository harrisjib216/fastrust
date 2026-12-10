# libdeflater (libdeflate bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `C (Rust bindings)` · `Apache-2.0` · 🟢 active

> Bindings to libdeflate for whole-buffer gzip/zlib; 2019 README shows 2-3x over flate2's old C miniz default.

| | |
|---|---|
| **Beats** | flate2 with no feature flags in 2019 (the README calls it the miniz implementation; miniz_oxide results sit on a separate branch), whole-buffer compress and decompress |
| **Claimed result** | Compression: average 2-3x on the Calgary and Canterbury corpora (book1: 32697 vs 10377 us, 3.2x; kennedy.xls 7.3x); decompression: average around 2x (book1 1906 vs 768 us, 2.5x; kennedy.xls only 1.4x, 1241 vs 911 us). |
| **Workload** | Each file of the Calgary and Canterbury corpora (3 KB to 1 MB), read into memory, compressed at default level and decompressed in one call; single-threaded. |
| **Metric** | time |
| **Measured** | 2019-10 |
| **Adoption** | 48 stars |
| **Last commit** | 2026-09-17 |
| **Platforms** | Targets with a C compiler; freestanding feature for wasm32-unknown-unknown |
| **Install** | cargo add libdeflater |
| **Links** | [repository](https://github.com/libdeflater/libdeflater) · [documentation](https://docs.rs/libdeflater) · [benchmark](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md) |

## Verdict

The 2x to 3x figures were measured in 2019 against flate2's old C miniz default, but an independent December 2026 run shows they still hold against flate2's current default, miniz_oxide: 2.8x faster compression at level 6, 2.1x at level 9 and 2.4x faster decompression on Silesia files. The zlib-rs backend narrows the gap to 1.27x-1.35x for compression but not for decompression (1.8x). The win only applies to whole-buffer work, since libdeflate has no streaming API.

**Why tier B:** Beyond the 2019 first-party README, an independent benchmark (deflate-turbo's README, December 2026, public criterion code) measures libdeflate through libdeflater against flate2's current miniz_oxide and zlib-rs backends on Silesia files; it does not name the CPU.

## Use it when

- Inputs arrive whole and their decompressed size is known or bounded (BAM blocks, object-store chunks, game packets)
- You can link C code

## Skip it when

- You need streaming compression or decompression; the README itself points general users to flate2
- You want a pure-Rust build

## How it is fast

libdeflate drops zlib's streaming state machine and works on whole buffers, which lets it use larger Huffman decode tables, word-at-a-time copies and SIMD checksums without handling partial input at every step.

## What it costs

- C dependency handling untrusted input
- Caller must size the output buffer for decompression

## Problems with the evidence

- The README benchmarks date from October 2019 and were never rerun by the project
- Baseline was flate2's C miniz backend of the time, not today's miniz_oxide, zlib-rs or zlib-ng
- No hardware, OS or compiler version stated
- An independent rerun in the deflate-turbo README (criterion, one core, four Silesia files totalling 30 MB, December 2026; libdeflate through libdeflater 1.x) found the lead over today's backends still large: against miniz_oxide, flate2's default, libdeflate compressed 2.8x faster at level 6 (61 vs 22 MiB/s) and 2.1x at level 9 (35 vs 17) and decompressed 2.4x faster (663 vs 281 MiB/s); against zlib-rs through flate2 it was 1.27x at level 6 (61 vs 48), 1.35x at level 9 (35 vs 26) and 1.8x on decompression (663 vs 364) (ratios derived from page data). The CPU is not named.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> The benchmark suite indicates a 2-3x speedup accross the Calgary and Canterbury corpuses
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> Avg. speedup (on this corpus) is around 2-3x
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> book1 768 3.2 32697 10377
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> kennedy.xls 1029 7.3 46598 6427
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> Avg. speedup (on this corpus) is around 2x.
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> book1 768 2.5 1906 768
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> kennedy.xls 1029 1.4 1241 911
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> Comparison made against `flate2` with no feature flags (i.e. `miniz` implementation).
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> You should use something like [flate2](https://github.com/alexcrichton/flate2-rs) if you want a general-purpose deflate library that supports streaming.
>
> — [github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f…](https://github.com/libdeflater/libdeflater/blob/260e1e9a333e32e769855c1ad1f203289e0a3c8d/README.md)

> `cargo bench` ([criterion.rs](https://github.com/bheisler/criterion.rs)), one core, on `dickens`, `ooffice`, `xml` and `x-ray` from the [Silesia corpus](https://sun.aei.polsl.pl/~sdeor/index.php?page=silesia) (30 MB).
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> Every decoder reads libdeflate's level-6 stream.
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | Library | Lang | `unsafe` | Level 1 | Level 6 | Level 9 | Level 12 | Decode |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [libdeflate](https://github.com/ebiggers/libdeflate) | C | — | **138** (**48.7%**) | **61** (**45.1%**) | 35 (**44.8%**) | 6.1 (**43.3%**) | **663** |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [zlib-rs](https://crates.io/crates/zlib-rs) | Rust | yes | 130 (62.9%) | 48 (46.6%) | 26 (44.9%) | — | 364 |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [miniz_oxide](https://crates.io/crates/miniz_oxide) | Rust | none | 115 (55.0%) | 22 (45.2%) | 17 (45.1%) | — | 281 |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> libdeflater = "1"
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/Cargo.toml)

> flate2 = { version = "1", default-features = false, features = ["zlib-rs"] }
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/Cargo.toml)

> let n = libdeflater::Decompressor::new()
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/benches/compression_bench.rs)

</details>
