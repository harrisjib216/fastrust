# shiguredo_zstd (pure-Rust Zstandard for WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A dependency-free, unsafe-free Zstandard for WebAssembly that compresses about 3.7x and decodes about 2x faster than ruzstd in the browser; the Emscripten C build stays somewhat faster.

| | |
|---|---|
| **Beats** | ruzstd 0.9.1, the existing pure-Rust zstd, built into the same WebAssembly module; and C zstd compiled with Emscripten (@bokuweb/zstd-wasm 0.0.27, level 1) |
| **Claimed result** | GitHub Actions, Chromium 159, six Silesia files (46,855,742 bytes): compression 201.7 MiB/s vs C zstd-wasm 212.9 and ruzstd 55.2; ratio 0.336 vs 0.365 and 0.442; decompression 447.7 vs 522.6 and 208.1 MiB/s; linear memory after decoding 63.375 MiB vs 107.563 and 139.938 MiB; .wasm 109,620 vs 251,806 bytes. Earlier local run (Ryzen 9 9955HX): compression 281.6 vs C 452.7 and ruzstd 113.2 MiB/s; decompression 581.1 vs 1,137.0 and 393.4 MiB/s |
| **Workload** | In Chromium, compress six Silesia corpus files (dickens, xml, ooffice, the first 8 MiB of nci and mozilla, and more) without a dictionary, then decode one shared frame made by the C build at level 1; measure throughput, ratio, WebAssembly linear memory and module size. |
| **Metric** | throughput (MiB/s), compression ratio, linear memory, binary size |
| **Hardware** | GitHub Actions ubuntu-26.04 runner (x86_64, 4 vCPU); earlier local run on an AMD Ryzen 9 9955HX |
| **OS** | Ubuntu 26.04 (Chromium 159.0.8154.6) |
| **Toolchain** | Rust 1.95.0 release (thin LTO, codegen-units = 1), wasm-bindgen 0.2.130 (--target web), Binaryen 133 wasm-opt -O3; the C build is emcc -Oz -flto |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target, no_std; built for wasm32 and run in browsers |
| **Install** | cargo add shiguredo_zstd |
| **Links** | [repository](https://github.com/shiguredo/zstd-rs) · [documentation](https://docs.rs/shiguredo_zstd) · [benchmark](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md) |

## Verdict

Against ruzstd it holds up clearly in the same Chromium run (201.7 vs 55.2 MiB/s compressing, 447.7 vs 208.1 MiB/s decoding, a better ratio and less memory); against the C build it is close but behind on the CI runner (201.7 vs 212.9 and 447.7 vs 522.6 MiB/s), and on the developers' Ryzen machine two days earlier C decoded about twice as fast (1,137.0 vs 581.1 MiB/s), so 'within 15% of C' depends on the machine.

**Why tier A:** First-party, but the Playwright harness, corpus script and GitHub Actions workflow are in the repository, and the run records the runner image, Chromium, Rust 1.95.0, wasm-bindgen and Binaryen versions; the authors note runner CPUs vary between runs.

## Use it when

- Zstd in the browser or another wasm host where module size and memory matter
- You want a pure-Rust zstd without unsafe or C, and ruzstd's compressor is too slow

## Skip it when

- Native code, where the C zstd library through the zstd crate is available and faster
- You need zstd's compression levels or the highest ratio

## How it is fast

Compression uses a single fast match finder (a 7-byte hash with one recent position per bucket in a table of at most 2^18 entries) instead of zstd's levels, and the code is kept small for wasm; there is no compression-level setting.

## What it costs

- No compression levels
- Pull requests and issues are only taken after discussion on the project's Japanese-language Discord

## Problems with the evidence

- Speeds vary with the runner CPU: C decoded 14% faster on the CI runner but about twice as fast on a Ryzen 9 9955HX two days earlier
- The C comparison is a size-optimised Emscripten build (-Oz) whose exact zstd version is unknown, not an -O3 build
- Linear memory depends on the order of operations before decoding (63 to 141 MiB in the authors' runs)
- One run on GitHub Actions; ratios of earlier local runs differ

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> | `shiguredo/zstd-rs`            |        201.7 |                0.336 |        447.7 | | `bokuweb/zstd-wasm` (レベル 1) |        212.9 |                0.365 |        522.6 | | `ruzstd` (`Fastest`)           |         55.2 |                0.442 |        208.1 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> | `shiguredo/zstd-rs` |                1.063 |           18.563 |     63.375 | | `bokuweb/zstd-wasm` |              107.563 |          107.563 |    107.563 | | `ruzstd`            |                1.063 |           27.750 |    139.938 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> - ランナー: GitHub Actions の `ubuntu-26.04` イメージ (x86_64、4 vCPU、イメージバージョン `20261129.15.1`) - Chromium: 159.0.8154.6 - ツール: Rust 1.95.0、wasm-bindgen 0.2.130、Binaryen 133、Node.js 26.14.0
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> Silesia コーパス 6 ファイル (46,855,742 バイト) を使用した。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> 2026-12-05 の [WebAssembly Benchmark の実行]
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> - `shiguredo/zstd-rs`: 109,620 バイト。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> - `bokuweb/zstd-wasm`: 251,806 バイト。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> Ubuntu 26.04 x86_64、Ryzen 9 9955HX、Chromium 159.0.8154.6、Rust 1.95.0 で計測した。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> | zstd-rs 改良版                |        281.6 |             0.383542 |        581.1 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> | Emscripten (bokuweb レベル 1) |        452.7 |             0.365193 |      1,137.0 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> | ruzstd (Fastest)              |        113.2 |             0.442031 |        393.4 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> Rust 1.95.0 のリリースビルド (`thin` LTO、`codegen-units = 1`)、`wasm-bindgen` 0.2.130 (`--target web`)、Binaryen 133 (`wasm-opt -O3`) を使った。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

> bokuweb の配布版は `emcc -Oz -flto` によるサイズ優先のビルドである。
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/README.md)

> | [`ruzstd`](https://crates.io/crates/ruzstd) 0.9.1           | `Fastest`      |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/README.md)

> A pure-Rust zstd for the browser now decodes within 15% of C zstd
>
> — [dev.to/yasha1971coder/a-pure-rust-zstd-for-the-browser-now-decodes-…](https://dev.to/yasha1971coder/a-pure-rust-zstd-for-the-browser-now-decodes-within-15-of-c-zstd-2f9h)

</details>
