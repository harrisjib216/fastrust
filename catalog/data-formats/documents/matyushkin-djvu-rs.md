# djvu-rs (pure-Rust DjVu decoder, renderer and encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> MIT-licensed pure-Rust DjVu library: renders 1.4-2.0x and encodes 3.1-4.4x faster than DjVuLibre in its own same-machine runs.

| | |
|---|---|
| **Beats** | DjVuLibre 3.5.29 (C++): the libdjvulibre render API and ddjvu for decoding, c44 and cjb2 for encoding |
| **Claimed result** | Render: 61.7 µs vs 124 µs (2.0x faster), colorbook 4.46 ms vs 6.37 ms (1.4x), bilevel 300 dpi 22.6 ms vs 36.8 ms (1.6x); encode 3.1x-4.4x faster than c44/cjb2 (cable 26.6 ms vs 7.0 ms) |
| **Workload** | Rendering four corpus DjVu pages (colour IW44 and bilevel JB2, 72-300 dpi) with the page already decoded, and encoding five scanned pages to IW44 or lossless JB2. |
| **Metric** | time (Criterion mean for renders, median wall time for encodes) |
| **Hardware** | Apple M1 Max |
| **OS** | macOS (arm64) |
| **Toolchain** | Rust 1.98; DjVuLibre 3.5.29 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows, WebAssembly; Python bindings on PyPI |
| **Install** | cargo add djvu-rs (CLI: cargo install djvu-rs --features cli) |
| **Links** | [repository](https://github.com/matyushkin/djvu-rs) · [documentation](https://docs.rs/djvu-rs) · [benchmark](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md) |

## Verdict

The project's benchmark log compares warm djvu-rs renders with the libdjvulibre C API on the same Apple M1 Max: 61.7 µs vs 124 µs (2.0x) on a small colour page, 4.46 vs 6.37 ms on colorbook at 150 dpi, and 22.6 vs 36.8 ms on a 300 dpi bilevel page (1.6x). Encoding against DjVuLibre's c44 and cjb2 was 3.1x-4.4x faster with output sizes within about 5% and fidelity gates passed. The render lead is recent: the same table records djvu-rs as 1.2x-2.1x slower in June 2026, and the encode run was on a loaded machine, though pairs ran back to back. The cold-open comparison (13.7 ms vs 41.6 ms) mixes two differently built harnesses, as the authors note.

**Why tier A:** First-party, but the CPU, OS, Rust version, commands and comparison scripts are published and the DjVuLibre comparison runs in CI.

## Use it when

- Rendering or converting DjVu (to PDF, PNG, EPUB) in a server, WebAssembly or Python pipeline without GPL dependencies
- Batch-encoding scans to DjVu

## Skip it when

- You need DjVuLibre's full tool suite or bit-identical output

## How it is fast

Hand-tuned IW44 wavelet and JB2 decoders with NEON/SIMD inner loops, an inlined ZP arithmetic coder in the encoders, and a compositor that renders straight to RGBA, recorded experiment by experiment in the repository's performance log.

## What it costs

- Encoded files are 0.95x-1.04x the size of DjVuLibre's

## Problems with the evidence

- Render advantage is recent: djvu-rs was 1.2x-2.1x slower than DjVuLibre in the June 2026 run
- First-party numbers on one Apple Silicon machine; encode runs were taken under background load

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Current local run (2026-10-03, macOS arm64, Apple M1 Max, Rust 1.98,
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | `boy.djvu` @ 72 dpi, small color IW44 | **61.7 µs** | **124 µs** | **33.0 ms** | djvu-rs **2.0x faster** | 1.4x slower |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | `colorbook.djvu` @ 150 dpi, color IW44 | **4.46 ms** | **6.37 ms** | **70.1 ms** | djvu-rs **1.4x faster** | 1.2x slower |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | `cable_1973_100133.djvu` @ 300 dpi, native bilevel JB2 corpus | **22.6 ms** | **36.8 ms** | **76.8 ms** | djvu-rs **1.6x faster** | 2.1x slower |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | cable, JB2 lossless vs `cjb2` | 26.6 ms | 7.0 ms | djvu-rs **3.8x faster** | 1.011x |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | Encode (IW44 photo, JB2 lossless) | **djvu-rs** | 3.1-4.4x faster; size 0.952-1.040x |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> (load average about 10); each djvu-rs / DjVuLibre pair ran back to back, so the ratios compare like with like.
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> **6.37 ms** render for the same page (41.6 ms). The two are close but not identical measurements.
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

> | Benchmark | djvu-rs | libdjvulibre C API | ddjvu CLI | Ratio | Ratio 2026-06-18 |
>
> — [github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2…](https://github.com/matyushkin/djvu-rs/blob/be38bc58ac3bbc5645c30097200f75f2bbf3fb95/BENCHMARKS_RESULTS.md)

</details>
