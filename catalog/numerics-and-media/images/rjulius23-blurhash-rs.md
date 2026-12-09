# blurhash-rs (Rust BlurHash with Node.js and Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (napi-rs and PyO3 bindings)` · `MIT` · 🟢 active

> Rust BlurHash for Node.js and Python whose 445x headline pits native Rust and a downsampling encoder against blurhash-python; the like-for-like decode gain is about 100x.

| | |
|---|---|
| **Beats** | The pure-JavaScript blurhash package (npm) and blurhash-python (PyPI) |
| **Claimed result** | Node.js (Apple M2, Node.js 20): encode 128x128 ~45 ms vs ~0.8 ms (56x), 256x256 ~170 ms vs ~3.0 ms (57x); decode to 32x32 ~5 ms vs ~0.05 ms (100x), to 128x128 100x. Python vs native Rust (Criterion): encode 32x32 6.37 ms vs 14.3 µs (445x), 256x256 372 ms vs 851 µs (437x); decode to 256x256 408 ms vs 3.5 ms (117x). Against another Rust BlurHash on a 16.9-megapixel image: 1,131 µs vs 32,838 µs (29x) |
| **Workload** | BlurHash encode of 32x32 to 256x256 RGB images with 4x3 or 4x4 components, and decode to 32x32-256x256 pixels |
| **Metric** | time per encode or decode |
| **Hardware** | Apple M2 (Node.js table); Apple Silicon, aarch64 (Python table) |
| **OS** | macOS |
| **Toolchain** | Rust 1.93, Python 3.14, Node.js 20; single-threaded |
| **Last commit** | 2026-02-07 |
| **Platforms** | Rust crate (blurhash-core), Node.js addon (blurhash-rs), CPython wheels (blurhash-rust) |
| **Install** | npm install blurhash-rs, or pip install blurhash-rust |
| **Links** | [repository](https://github.com/rjulius23/blurhash-rs) · [documentation](https://www.npmjs.com/package/blurhash-rs) · [benchmark](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/bindings/typescript/README.md) |

## Verdict

The 437-445x encode figures set Criterion timings of native Rust against blurhash-python, not the Python binding against it, and the encoder box-downsamples every input to at most 32x32 before the DCT, so it does less work than the reference and produces different hashes (the README shows its hash differing from another Rust implementation's on the same image). Decode speedups of about 100-118x are like-for-like; the Node.js table has approximate numbers and no committed JavaScript-side benchmark.

**Why tier C:** First-party; Rust and Python versions and 'Apple Silicon' are stated for the Python table and Apple M2 with Node.js 20 for the JavaScript one, but the JavaScript numbers are rounded approximations and the TypeScript benchmark script measures only the binding.

## Use it when

- Generating placeholder hashes for many uploaded images on a server
- Decoding many hashes server-side

## Skip it when

- You need hashes byte-identical to the reference encoder
- A handful of hashes per request, where the reference packages are fast enough

## How it is fast

The DCT is split into two 1-D passes with precomputed cosine and sRGB tables in stack buffers, and encode first box-filters the image down to at most 32x32 pixels, since BlurHash keeps at most 9x9 components; decode uses the same tables without the downsampling.

## What it costs

- A native addon or wheel per platform
- Hashes can differ slightly from other implementations

## Problems with the evidence

- The 445x Python comparison uses the native Rust benchmark, not the Python binding
- Encode does less work than the reference because of downsampling, and outputs differ
- JavaScript-side numbers are approximate (~) and not produced by a committed script

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Operation | Pure JS | blurhash-rs (native) | Speedup | |---|---|---|---| | Encode 128x128, 4x4 components | ~45 ms | ~0.8 ms | **56x** | | Encode 256x256, 4x4 components | ~170 ms | ~3.0 ms | **57x** | | Decode to 32x32 | ~5 ms | ~0.05 ms | **100x** | | Decode to 128x128 | ~70 ms | ~0.7 ms | **100x** |  > *Measured on Apple M2, Node.js 20, single-threaded.*
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/bindings/typescript/README.md)

> **blurhash-rs** rewrites the core algorithm in Rust with precomputed lookup tables, cache-friendly memory layout, and zero unsafe code -- then exposes it to Python and TypeScript as native packages. The result is an **up to 445x performance improvement** with a minimal-migration API.
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/README.md)

> | Operation | Python (blurhash-python) | Rust (blurhash-rs) | Speedup | |---|---|---|---| | Encode 32x32, 4x3 components | 6.37 ms | 14.3 µs | **445x** | | Encode 128x128, 4x3 components | 94.2 ms | 212 µs | **444x** | | Encode 256x256, 4x3 components | 372 ms | 851 µs | **437x** | | Decode to 32x32 | 6.49 ms | 56 µs | **116x** | | Decode to 128x128 | 104 ms | 884 µs | **118x** | | Decode to 256x2…
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/README.md)

> We also outperform [Zaczero's blurhash-rs](https://github.com/Zaczero/pkgs/tree/main/blurhash-rs) (`blurhash-rs` on PyPI), another Rust-based BlurHash implementation. On a **16.9-megapixel** image (5504x3072):
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/README.md)

> | **Encode time** | 1,131 µs | 32,838 µs | | **Speedup** | **29x faster** | baseline | | Hash | `LH9jNDxb0dNGX4fkV@V@tPkBVrfi` | `LJA0d[s:0dV[X4j]i{axtPWoRObG` |
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/README.md)

> //! Large images are automatically downsampled before encoding since BlurHash //! only uses a few frequency components. All intermediate buffers are
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/crates/blurhash-core/src/encode_impl.rs)

> /// Maximum downsampled dimension. After downsampling, w and h are at most this. /// 32 is well above the Nyquist requirement for 9 components (need 18 samples). const MAX_DS: usize = 32;
>
> — [github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f81…](https://github.com/rjulius23/blurhash-rs/blob/150a4d4717e2ffc390e8da4481f818ba99067c18/crates/blurhash-core/src/encode_impl.rs)

</details>
