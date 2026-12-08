# pco (Pcodec numerical compression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Numerical-column codec that compresses 1.4x-3.5x smaller than zstd or Parquet+zstd and decompresses 1.5x-3.7x faster, at similar compression speed.

| | |
|---|---|
| **Beats** | Parquet with its default zstd level 1, and zstd (the C library through the zstd crate) at its default level 3 on the raw little-endian numbers |
| **Claimed result** | vs Parquet with zstd level 1 on one MacBook Pro M3 Max core: taxi 333011652 vs 456466661 bytes, compress 4.15804 vs 5.4059153 s, decompress 0.61712253 vs 0.9250652 s, and r/place decompress 1.1687357 vs 2.3506918 s. vs zstd at level 3 on an Intel Xeon Platinum 8488C: taxi 34603523 vs 55608726 bytes, decompress 0.08090266 vs 0.19306792 s, but housing compress 0.007225446 vs 0.003790446 s. Paper: 29-94% higher compression ratio than the best alternative codec, single-threaded decompression 2,298 vs 1,248 MiB/s (taxi) and 5,450 vs 1,350 MiB/s (Twitter) against Zstd. Ratios: 1.37x-2.61x smaller and 1.50x-2.21x faster decompression than Parquet+zstd, 1.38x-3.46x smaller and 1.79x-3.70x faster decompression than raw zstd, compression 0.52x-1.13x the speed of raw zstd (derived from page data) |
| **Workload** | Numeric columns only (i16/i32/i64/f64) of real datasets: air quality, NYC taxi trips, Reddit r/place, plus housing, payments and Twitter IDs in the Xeon run; each column compressed as one sequence and decompressed back, single-threaded. |
| **Metric** | compressed size and compress/decompress time |
| **Hardware** | One performance core of an Apple MacBook Pro M3 Max (README run); bare-metal 96-core Intel Xeon Platinum 8488C (paper and Xeon CSV) |
| **Toolchain** | rustc 1.89 for the M3 run and rustc 1.88 for the Xeon run (from the result file names); release build of pco_cli |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target (pure Rust, MSRV 1.87); Python, Java and C bindings |
| **Install** | cargo add pco |
| **Links** | [repository](https://github.com/pcodec/pcodec) · [documentation](https://docs.rs/pco) · [benchmark](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results.md) |

## Verdict

The claim is a better ratio at moderate speed, and the data shows it: 1.37x to 2.61x smaller than Parquet+zstd and 1.38x to 3.46x smaller than raw zstd on every dataset, with 1.5x to 3.7x faster decompression. Compression is only about as fast as zstd level 3, and slower on three of six datasets.

**Why tier A:** Public CSVs from the repository's own pcodec bench command on downloadable datasets, with the CPU and rustc version stated; the arXiv paper is by the authors, so it adds detail but not independence.

## Use it when

- Storing or shipping columns of integers or floats: time series, tensors, columnar files, numeric data sent to web clients
- Read-heavy data where smaller files and faster decompression both pay off
- Chunks of at least about 10k numbers from one column

## Skip it when

- The data is strings, mixed binary or small chunks; pco needs over 10k numbers per chunk to compress well
- Compression speed is the bottleneck; it matches zstd level 3 at best and was slower on air quality, housing and Twitter
- You need a format other tools read; Parquet and zstd are far more widely supported

## How it is fast

It models numbers instead of bytes. A mode step splits each value into smoother latent integers (for example multiples of a common factor plus a remainder), optional delta encoding removes trends, and each latent is coded as an entropy-coded bin plus an exact offset, which approaches the Shannon entropy of smooth distributions. Decoding runs in fixed batches of 256 numbers, which keeps the inner loops tight; an LZ codec instead looks for repeated byte strings, which numeric data rarely has.

## What it costs

- Its own format: Parquet readers and zstd tools cannot read it; it is meant to be wrapped in a container format
- Numbers interleaved from different columns, or inherently 2D data, compress poorly
- About a hundred unsafe blocks in the core crate

## Problems with the evidence

- All numbers are from the authors: the repository CSVs and their own arXiv paper
- The paper's per-dataset ratios differ from the repository CSVs (air quality 14.62 in the paper vs about 10.0 in the CSVs), so they come from different pco versions or data cuts
- Large datasets were cut to 2 million rows in the Xeon run, so taxi and r/place there are 240 MB and 56 MB, not the full files
- Blosc2 and Vortex decompressed faster than pco on some datasets in the paper's Table 3; the decompression win is against zstd and Parquet
- An independent PLOS ONE study of microscopy data ranked Pcodec first overall, but its numbers are in figures, not text

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> For these results, we used a single performance core of a MacBook Pro M3 Max. Only numerical columns were used. For Blosc, the SHUFFLE filter and the Zstd default of Zstd level 3 were used. For Parquet, the Parquet default of Zstd level 1 was used.
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results.md)

> results for columnar datasets on a macbook pro
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results.md)

> taxi,parquet:compression=zstd1,5.4059153,0.9250652,456466661,2297388360
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> taxi,pco,4.15804,0.61712253,333011652,2297388360
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> r_place,parquet:compression=zstd1,14.856851,2.3506918,966767015,4489886912
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> r_place,pco,8.791154,1.1687357,661681846,4489886912
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> air_quality,parquet:compression=zstd1,0.22061092,0.039286293,11193329,42834636
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> air_quality,pco,0.09114979,0.017797291,4283268,42834636
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_mbp_m3_max_rust1_89.csv)

> #[arg(long, default_value = "3")]
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/pco_cli/src/bench/codecs/zstd.rs)

> taxi,pco,0.702555,0.08090266,34603523,240000000
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> taxi,zstd,0.79646283,0.19306792,55608726,240000000
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> housing,pco,0.007225446,0.000421555,241630,743040
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> housing,zstd,0.003790446,0.000752508,345211,743040
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> air quality,pco,0.14154164,0.023510676,4283268,42834636
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> air quality,zstd,0.12166738,0.042096313,14800117,42834636
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> twitter,pco,0.04965191,0.005570506,1773970,32000000
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> twitter,zstd,0.04674818,0.020617127,2725303,32000000
>
> — [github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e…](https://github.com/pcodec/pcodec/blob/7387c94a57d17b2e712ffc7c01a51d1d8c91e05e/docs/benchmark_results/columnar_intel_xeon_platinum_8488c_rust1_88.csv)

> We demonstrate that Pco achieves 29-94% higher compression ratio than other numerical codecs on six real-world columnar datasets while using less compression time.
>
> — [arxiv.org/abs/2502.06112v2](https://arxiv.org/abs/2502.06112v2)

> All benchmarks were performed on a bare-metal 96-core Intel Xeon Platinum 8488C CPU.
>
> — [arxiv.org/html/2502.06112v2](https://arxiv.org/html/2502.06112v2)

> We limited large datasets to 2 million rows.
>
> — [arxiv.org/html/2502.06112v2](https://arxiv.org/html/2502.06112v2)

> 1 Pco 2,206 2,298 2,493 1,432 3,980 5,450
>
> — [arxiv.org/html/2502.06112v2](https://arxiv.org/html/2502.06112v2)

> 1 Zstd 1,550 1,248 1,221 1,069 1,973 1,350
>
> — [arxiv.org/html/2502.06112v2](https://arxiv.org/html/2502.06112v2)

> Air Quality Blosc Shuffle +Zstd (level 4) 7.54 14.62 +94%
>
> — [arxiv.org/html/2502.06112v2](https://arxiv.org/html/2502.06112v2)

> Across a wide range of bandwidth conditions, Pcodec consistently exhibited the most balanced overall performance, followed by Blosc-zstd and zstd.
>
> — [journals.plos.org/plosone/article?id=10.1371/journal.pone.0351560](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0351560)

</details>
