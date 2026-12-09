# Photon (photon-rs, Rust and WebAssembly image processing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (compiled to WebAssembly for browsers and Node.js)` · `Apache-2.0` · 🟢 active

> Rust/WebAssembly image-effects library advertised as faster than ImageMagick and PIL; its only published comparison has libvips winning on JPEG and no real PIL numbers.

| | |
|---|---|
| **Beats** | libvips (the vips command-line tool), ImageMagick and the Python Imaging Library (Pillow), as named in the project's README and docs |
| **Claimed result** | Wiki, open + invert + save: PNG Photon 244.87 ms vs libvips 915.1 ms (Photon 3.7x faster); JPG Photon 117.26 ms vs libvips 84.2 ms (libvips 1.39x faster) (ratios derived from page data). Docs page, commented out: flip horizontally Photon 0.2s vs Python Imaging Library 34.4s vs ImageMagick 2.8s; with save as PNG 1.2s vs 34.4s vs 42.8s |
| **Workload** | Open an image file, invert its colours and save it in the same format (one PNG from Imgur and one JPG, sizes not stated); 10 to 18 runs per tool. |
| **Metric** | time |
| **Hardware** | Wiki: not stated. Docs table: "an 8GB RAM w/ i5 Processor laptop". |
| **OS** | Windows (libvips run as vips.exe) |
| **Toolchain** | criterion (cargo bench) for Photon, hyperfine for libvips; versions not stated |
| **Measured** | 2020-06 |
| **Last commit** | 2026-09-18 |
| **Platforms** | Native Rust targets, and wasm32 through the npm package @silvia-odwyer/photon |
| **Install** | cargo add photon-rs, or npm install @silvia-odwyer/photon |
| **Links** | [repository](https://github.com/silvia-odwyer/photon) · [documentation](https://docs.rs/photon-rs) · [benchmark](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md) |

## Verdict

The claim that Photon "outperforms even the fastest of libraries, including ImageMagick" rests on a 2020 wiki page with two runs against libvips: Photon wins a PNG invert (244.87 vs 915.1 ms) but loses the JPEG invert (117.26 vs 84.2 ms), and the two sides were timed with different harnesses. The only Pillow and ImageMagick numbers sit inside an HTML comment in the docs, in a table whose other rows are lorem-ipsum placeholders.

**Why tier C:** First-party; the wiki gives no CPU, OS or image size, and times Photon in-process with criterion but libvips as a whole vips.exe process with hyperfine.

## Use it when

- You want a large set of ready-made photo effects and filters callable from JavaScript through WebAssembly, where the alternative is hand-written canvas pixel loops.

## Skip it when

- You need server-side throughput: libvips beat Photon on the one JPEG test published, and no measurement against Pillow or ImageMagick exists.
- You need resizing or format work in Rust: fast_image_resize and the image crate have current, documented benchmarks.

## How it is fast

Per-pixel filters are plain Rust loops over an RGBA buffer, decoded and encoded through the image crate; in the browser they run as WebAssembly instead of JavaScript canvas code. There is no SIMD-specific or multi-threaded kernel behind the speed claim.

## What it costs

- Effects take a PhotonImage (RGBA) and are applied in place, so other pixel formats are converted first.

## Problems with the evidence

- The libvips times come from hyperfine running vips.exe, which include process start-up and report only 6.2 ms user and 13.1 ms system CPU against a 915.1 ms mean, while Photon's are in-process criterion timings of the same open, invert and save.
- Neither image size is given; the PNG was an Imgur link and the current benchmark file inverts examples/input_images/underground.jpg instead.
- The docs table with Pillow and ImageMagick is inside an HTML comment, so it does not render, and every row but the first is placeholder text; a 34.4 s horizontal flip in Pillow is not plausible for an ordinary photo.
- The crate README still says "Benchmarks coming soon", and the wiki page dates from 2020.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Photon outperforms even the fastest of libraries, including ImageMagick. On the web, its high-performance allows for near-native-speed image processing on the web. Benchmarks coming soon.
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/crate/README.md)

> Benchmarks can be found [here](https://github.com/silvia-odwyer/photon/wiki/Benchmarks).
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/README.md)

> The benchmarking tool used for benchmarking other libraries is [hyperfine](https://github.com/sharkdp/hyperfine).
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> Photon's benchmarking is conducted by executing `cargo bench` in the crate.
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> ### Inverting a PNG image and saving as a PNG.
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> `Benchmark #1: vips.exe invert input.png output.png`
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> `Time (mean ± σ):     915.1 ms ±  36.0 ms    [User: 6.2 ms, System: 13.1 ms]`
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> **Photon**: [238.46 ms **244.87 ms** 254.62 ms]
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> ### Inverting a JPG image and saving as a JPG
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> **Photon**: [114.67 ms **117.26 ms** 122.22 ms]
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> **libvips**: 84.2 ms ±  12.0 ms
>
> — [raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md](https://raw.githubusercontent.com/wiki/silvia-odwyer/photon/Benchmarks.md)

> - **High-performance**: Photon outperforms even the fastest of libraries, including ImageMagick and the Python Imaging Library.
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/photon-docs/docs/index.md)

> These benchmarks were carried out on an 8GB RAM w/ i5 Processor laptop.
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/photon-docs/docs/index.md)

> | Flip horizontally      | 0.2s         | 34.4s        | 2.8s     | yes  | yes | | Ornare viverra ex        | yes         | yes        | yes     | yes  | yes |
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/photon-docs/docs/index.md)

> | Flip horizontally      | 1.2s         | 34.4s        | 42.8s     | yes  | yes |
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/photon-docs/docs/index.md)

> | Orci non pretium         | yes         | partial    | -       | -    | -   | -->
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/photon-docs/docs/index.md)

> open_image("examples/input_images/underground.jpg").expect("File should open");
>
> — [github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b4…](https://github.com/silvia-odwyer/photon/blob/e913bc48cf9609f149d3dbabbc94b43d337fc6a4/crate/benches/photon_benchmark.rs)

</details>
