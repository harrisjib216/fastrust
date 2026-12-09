# fastalp (ALP float compression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust ALP float codec; its README shows ~22x zstd's decode speed and 3.8x C++ ALP's compression speed, but the ratio claim dropped from +60% to +28% since launch.

| | |
|---|---|
| **Beats** | zstd level 3 on the raw floats (the category default), and the C++ ALP reference implementation (cwida/ALP) from the ALP paper; pcodec, lz4_flex, snap, Chimp128 and Gorilla also in the table |
| **Claimed result** | Geometric mean over 37 datasets, fastalp vs C++ ALP vs zstd level 3: decompression 24.8 vs 17.9 vs 1.1 GB/s; end-to-end compression 1.5 vs 0.4 vs 0.4 GB/s (README: 3.83x faster than C++ ALP); pure encoding kernel 6.6 vs 3.2 GB/s (2.05x); compression ratio 7.25x vs 5.65x vs 4.99x (+28% over C++ ALP). Against zstd that is about 22x faster decompression and about 3.8x faster compression (derived from page data). The forum announcement gave 25.3 GB/s decode, 2.1 GB/s compression (2.58x) and a 9.50x ratio (+60%, vs 5.93x) for the same comparison. Weak spot: on the civic-economics slice zstd's ratio is 11.24x against fastalp's 10.95x |
| **Workload** | Compression and decompression of double-precision columns from the 31 datasets of the ALP paper plus 6 NOAA/USGS time series, reported as geometric means across the 37. The benchmark data files in the repository hold 1,024 values each (one ALP vector); decompression is timed with divan and the C++ ALP side with std::chrono around the paper's kernels, median steady-state. End-to-end compression includes the per-vector parameter search; 'pure kernel' assumes the exponent/factor are known, as the paper's own benchmark does. |
| **Metric** | throughput (GB/s) and compression ratio |
| **Hardware** | Apple M2 Max (12 cores) |
| **OS** | macOS 26.5.1 |
| **Toolchain** | Rust 1.100.0-nightly with the bench profile at opt-level 3, fat LTO, codegen-units 1, mimalloc 0.1.52; C++ ALP built with Clang -O3 |
| **Measured** | 2026 |
| **Last commit** | 2026-09-23 |
| **Platforms** | Rust library with a C-compatible API; measured on Apple silicon only |
| **Install** | cargo add fastalp |
| **Links** | [repository](https://github.com/webc-site/fastalp) · [documentation](https://docs.rs/fastalp) · [benchmark](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md) |

## Verdict

Against zstd the README's own table holds up by a wide margin: 24.8 vs 1.1 GB/s decompression and a 7.25x vs 4.99x geometric-mean ratio. But the September 2026 forum headline (2.6x faster, 60% higher ratio than C++ ALP, 25 GB/s) has already been revised down in the README to 3.83x faster end-to-end compression and a 28% higher ratio (7.25x vs 5.65x), the benchmark files are 1,024 values per dataset, and zstd beats fastalp's ratio on one of the six scenario slices.

**Why tier A:** First-party, but the divan benchmark and its data files are in the repository and the README states the CPU, OS, rustc (a nightly) and allocator; the C++ ALP side is the authors' rebuild of the paper code, not an independent run.

## Use it when

- Storing or shipping columns of decimal-origin doubles (sensor readings, prices, coordinates) where zstd's ratio and its ~1 GB/s decode are the bottleneck
- Streams of stationary series where a reused Encoder can skip the parameter search on every block

## Skip it when

- Your floats are not decimals at heart (scientific doubles, ML weights): ALP falls back to exceptions or raw storage
- You need a ratio that beats zstd on every column: on the civic-economics slice zstd reached 11.24x against fastalp's 10.95x
- You need numbers measured on x86: every figure is from one Apple M2 Max

## How it is fast

ALP maps decimal-origin doubles to integers with a per-vector exponent and factor, then frame-of-reference and bit-packs them. fastalp prunes the parameter search with a three-tier cascade (early exit for pure decimals, 4/16-sample short-circuits, abort for non-decimal data), which is where C++ ALP spends over 80% of compression time; adds a delta mode and division reconstruction to cut bit-widths; and decodes with const-generic bit-unpackers per width that fuse unpacking, FOR addition and float reconstruction in registers.

## What it costs

- A float-specific codec: it only applies to f32/f64 columns
- Young crate (0.1.x) with its own format; not interchangeable with the C++ ALP or DuckDB ALP on-disk layouts

## Problems with the evidence

- The headline moved between the forum post and the current README: compression ratio 9.50x (+60%) became 7.25x (+28%), and decode 25.3 GB/s became 24.8 GB/s
- The benchmark data files hold 1,024 values each, so a whole dataset fits in L1 cache; GB/s on 8 KB inputs overstates what a column scan from memory will see
- Single machine, nightly rustc, first-party run; the C++ ALP comparison is the authors' own build of the paper code
- Geometric means across 37 datasets hide the spread; the README's 'Total Bytes' ratio is only 3.75x vs C++ ALP's 3.14x

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> - **CPU: Apple M2 Max (12 Cores)**<br> - **OS: macOS 26.5.1 ｜ Toolchain: Rust 1.100.0-nightly / Clang (-O3)**<br> - **Memory Allocator**: `mimalloc 0.1.52`<br>
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> | **fastalp (Rust)** | Specialized Float | **24.8 GB/s** | **1.39x vs C++** | **1.5 GB/s (3.83x faster)** | **6.6 GB/s** | **2.05x vs C++** | **7.25x** | | **C++ ALP** (Paper Reference) | Specialized Float | **17.9 GB/s** | Baseline (1.0x) | **0.4 GB/s** | **3.2 GB/s** | Baseline (1.0x) | **5.65x** |
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> | Zstd (level 3) | General Byte | **1.1 GB/s** | 0.06x (17.0x slower) | **0.4 GB/s** | — | — | **4.99x** |
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> | **Compression Ratio** | GeoMean **7.25x**<br>Total Bytes **3.75x** | GeoMean 5.65x<br>Total Bytes 3.14x | GeoMean **+28% higher**<br>Total Bytes **+19% higher** |
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> | **Public Demographics & Civic Economics** | 6 sets (6,144 pts) | **59.6 GB/s**<br>**2.4 GB/s**<br>**10.95x** | 22.5 GB/s<br>0.4 GB/s<br>9.50x | 2.83 GB/s<br>0.3 GB/s<br>8.57x | Zstd:<br>2.7 GB/s<br>2.0 GB/s<br>11.24x |
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> Evaluated across all 31 public datasets from the original C++ ALP paper plus 6 real-world physical observation time-series (NOAA tides, USGS hydrology and global meteorology), totaling 37 real benchmarks.
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/README.md)

> 2.58x faster end-to-end compression (2.1 GB/s vs 0.8 GB/s)
>
> — [users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pur…](https://users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pure-rust-2-6x-faster-60-higher-ratio-25-gb-s-decode/142387)

> 60% higher compression ratio (9.50x vs 5.93x GeoMean)
>
> — [users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pur…](https://users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pure-rust-2-6x-faster-60-higher-ratio-25-gb-s-decode/142387)

> 1.31x faster decompression (25.3 GB/s vs 19.3 GB/s GeoMean)
>
> — [users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pur…](https://users.rust-lang.org/t/fastalp-evolving-alp-float-compression-in-pure-rust-2-6x-faster-60-higher-ratio-25-gb-s-decode/142387)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/Cargo.toml)

> const RAW_CSV_NEON_AIR_PRESSURE: &str = include_str!("real_data/neon_air_pressure.csv");
>
> — [github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de…](https://github.com/webc-site/fastalp/blob/50a222114adccabe3bd47c5f17438d4de8007ab3/fastalp/benches/bench.rs)

</details>
