# png-decoder (mpizenberg's nom-based PNG decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · No open-source license · `Rust` · `MPL-2.0` · 🔴 abandoned

> 2019 experiment in a nom-based PNG decoder that beat png 0.15 on 5 of 7 images and by 2-4x in wasm; never published, incomplete, and the png crate has since overtaken libpng.

| | |
|---|---|
| **Beats** | The png crate 0.15 (image-rs), natively and compiled to WebAssembly |
| **Claimed result** | Native decode time, this crate vs png crate: depth.png 4.2 vs 9.1 ms, eye.png 0.69 vs 0.99 ms, inkscape.png 10.1 vs 9.8 ms, rgb.png 7.4 vs 16.1 ms, screen.png 8.6 vs 10.8 ms, texture_alpha.png 0.75 vs 1.9 ms, transparent.png 22.5 vs 17.6 ms. WebAssembly: 12 vs 42 ms, 3 vs 8 ms, 19 vs 43 ms, 17 vs 61 ms, 15 vs 43 ms, 2 vs 8 ms, 38 vs 81 ms ("always 2 to 4 times faster in wasm"). |
| **Workload** | Decoding seven of the author's own PNG files (depth map, photos, screenshots, images with alpha), natively and in a browser through wasm-png |
| **Metric** | time per decode (ms) |
| **Toolchain** | Release profile with opt-level 3 and lto = true; rustc version not stated |
| **Measured** | 2019-08 |
| **Last commit** | 2019-08-13 |
| **Platforms** | Any Rust target including wasm32 |
| **Install** | Not published; git dependency only |
| **Links** | [repository](https://github.com/mpizenberg/png-decoder) · [benchmark](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952) |

## Verdict

In August 2019 this experiment decoded 5 of 7 test images faster than png 0.15 (depth.png 4.2 ms vs 9.1 ms, rgb.png 7.4 ms vs 16.1 ms) and was slower on inkscape.png and transparent.png (22.5 ms vs 17.6 ms), with larger gains in WebAssembly. It was never published to crates.io (the png-decoder crate there is a different project), has no tests, cannot decode palette or interlaced images, and has not changed since August 2019, while the png crate it was measured against has since become, by image-rs's 2026 corpus benchmark, faster than libpng, spng and zune-png.

**Why tier D:** A single forum table from the author with the bench harness in the repository but the test images unpublished and no hardware, toolchain or run count stated.

## Use it when

- Studying allocation-light PNG decoding as a reference

## Skip it when

- Any production use: use the png crate (through image), which is maintained and now benchmarks ahead of libpng
- Images with palettes or interlacing, which it cannot decode

## How it is fast

Parses chunks with nom, inflates with miniz_oxide and unfilters scanlines with few intermediate allocations, which the author credits for the gain, especially under WebAssembly where allocation is costly.

## What it costs

- Decoding only; no palette or interlaced support
- Unmaintained since 2019

## Problems with the evidence

- Compared with png 0.15 in 2019; the png crate has been substantially optimized since
- Slower than png on images dominated by the Paeth filter (transparent.png, inkscape.png)
- No tests and unpublished test images

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> depth.png 4.2 ms 9.1 ms 12 ms 42 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> eye.png 0.69 ms 0.99 ms 3 ms 8 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> inkscape.png 10.1 ms 9.8 ms 19 ms 43 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> rgb.png 7.4 ms 16.1 ms 17 ms 61 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> screen.png 8.6 ms 10.8 ms 15 ms 43 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> texture_alpha.png 0.75 ms 1.9 ms 2 ms 8 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> transparent.png 22.5 ms 17.6 ms 38 ms 81 ms
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> This code is generally faster than the png crate in native compilation, and always 2 to 4 times faster in wasm!
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> Most PNG files, except those with palettes and interlaced progressive data.
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> There are no tests, the API is barely usable
>
> — [users.rust-lang.org/t/new-rust-png-decoding-library/30952](https://users.rust-lang.org/t/new-rust-png-decoding-library/30952)

> png = "0.15"
>
> — [github.com/mpizenberg/png-decoder/blob/6bff61184b4a131a4c5e817f5eb6…](https://github.com/mpizenberg/png-decoder/blob/6bff61184b4a131a4c5e817f5eb60f1e39281ff8/Cargo.toml)

> A year ago it was already the fastest PNG decoder in the world.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

</details>
