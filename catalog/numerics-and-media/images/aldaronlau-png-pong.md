# png_pong (pure Rust PNG/APNG encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `(Apache-2.0 OR BSL-1.0 OR MIT) AND Zlib` · 🟢 active

> Safe pure-Rust PNG/APNG codec derived from lodepng; faster than lodepng but slower than the default png crate in its own benchmarks.

| | |
|---|---|
| **Beats** | The png crate (image-rs), 0.16.8 in the comparison; lodepng alongside |
| **Claimed result** | Rust 1.52.1, µs: decode sRGBA 256x256 png_pong 901.98 vs png 686.29 vs lodepng 982.76; decode sRGB 256x256 752.95 vs 643.09; encode sRGBA 64x64 png_pong 700.80 vs png 203.02 vs lodepng 982.63 |
| **Workload** | Decode and encode eight PNG test images from 1x1 to 4096x4096 (sRGB and sRGBA) in memory |
| **Metric** | Time per image (Criterion, µs) |
| **Toolchain** | Rust 1.52.1 |
| **Measured** | 2021-05 |
| **Last commit** | 2026-07-15 |
| **Platforms** | Any Rust target (MSRV 1.91); forbids unsafe |
| **Install** | cargo add png_pong |
| **Links** | [repository](https://github.com/AldaronLau/png_pong) · [documentation](https://docs.rs/png_pong) · [benchmark](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/README.md) |

## Verdict

png_pong's own table shows the default png crate faster almost everywhere: decoding a 256x256 sRGBA file took 901.98 µs against 686.29 µs for png, and encoding a 64x64 sRGBA image 700.80 µs against 203.02 µs (about 3.5x slower, derived from page data). The README itself says png 'has caught up'. png_pong only beats lodepng, which it was ported from. The table was made in 2021 against png 0.16.8, and png has since gained much faster inflate and filtering, so the gap is unlikely to have closed.

**Why tier C:** Public Criterion comparison crate with pinned versions of every library and the Rust version stated; no hardware, and the README marks the table as out of date.

## Use it when

- You need APNG encoding or chunk-level PNG access with #![forbid(unsafe_code)] and a pix-based API

## Skip it when

- You just need fast PNG encode or decode: the png crate (or image, which wraps it) was faster in png_pong's own table

## How it is fast

Replaced lodepng's own inflate with miniz_oxide and rewrote the codec around pix rasters, which is why it beats lodepng; it has no SIMD filtering or fast inflate path like the png crate's.

## What it costs

- Slower than png on most sizes in both directions

## Problems with the evidence

- Table is from Rust 1.52.1 and png 0.16.8 (2021); the README says 'TODO: Update'
- No hardware stated
- The libpng-sys rows are not valid: the bench passes a null buffer when encoding RGBA and a row stride of width (not width x channels) when decoding, and ignores the return codes

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> [png] - The one everyone uses (used to be able to load less pngs than   png\_pong and slower, but has caught up).
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/README.md)

> TODO: Update, ran on older png\_pong and Rust 1.52.1
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/README.md)

> | Library    | sRGB 1x1 | sRGBA 1x1 | sRGB 64x64 | sRGBA 64x64 | sRGB 256x256 | sRGBA 256x256 | sRGB 4096x4096 | sRGBA 4096x4096 | |------------|----------|-----------|------------|-------------|--------------|---------------|----------------|-----------------| | png_pong   | 41.956   | 8.2661    | 1\_025.7   | 700.80      | 2\_646.1     | 5\_061.5      | 587\_320       | 3\_587\_100     | | png  …
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/README.md)

> | Library    | sRGB 1x1 | sRGBA 1x1 | sRGB 64x64 | sRGBA 64x64 | sRGB 256x256 | sRGBA 256x256 | sRGB 4096x4096 | sRGBA 4096x4096 | |------------|----------|-----------|------------|-------------|--------------|---------------|----------------|-----------------| | png_pong   | 7.7520   | 3.9459    | 77.981     | 99.384      | 752.95       | 901.98        | 178\_880       | 570\_200        | | png  …
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/README.md)

> png = "=0.16.8"
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/comparison/Cargo.toml)

> let decoder = png::Decoder::new(data);
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/comparison/benches/png.rs)

> let memory: *mut std::ffi::c_void = std::ptr::null_mut();
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/comparison/benches/libpng.rs)

> let row_stride = png_image.width as i32;
>
> — [github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a269…](https://github.com/AldaronLau/png_pong/blob/95f54d329e1d90f38df18928703a26905095c374/comparison/benches/libpng.rs)

</details>
