# quantette (Wu and k-means colour quantization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Image colour quantizer whose k-means mode matched imagequant's accuracy at 3.3x to 10.8x its speed without dithering (1.1x to 4.6x with), on its author's unnamed machine.

| | |
|---|---|
| **Beats** | imagequant 4.4.1 (libimagequant, the usual palette quantizer) at default settings; also color_quant 1.1.0, which the image crate uses, and exoquant 0.2.0 |
| **Claimed result** | 256 colours, ms, 4 threads for quantette and imagequant. Without dithering, Akihabara 5663x3769: Wu (sRGB) 25, Wu (Oklab) 80, k-means 97, imagequant 1044, color_quant 2155, exoquant 4815; Futuristic 6000x4000: 30, 72, 76, 253, 1572, 2598; Akihabara 1920x1278: k-means 31 vs imagequant 266; Futuristic 1920x1280: k-means 32 vs imagequant 93. With dithering, Akihabara 5663x3769: Wu (Oklab) 137, k-means 282, imagequant 1303, exoquant 7400; Futuristic: 156, 318, 360, 5874. DSSIM without dithering, Akihabara: k-means 0.003991 vs imagequant 0.004436, Wu (Oklab) 0.005379; Futuristic: k-means 0.000658 vs imagequant 0.000608. k-means is 10.8x and 3.3x faster than imagequant on the large images, 8.6x and 2.9x on the 1920-wide ones, and 4.6x and 1.13x with dithering (derived from page data). |
| **Workload** | Quantizing and remapping eleven Unsplash photos (about 17 to 30 megapixels, and 1920-wide downscales) to 256 colours, with and without dithering, timed by the example CLI with --verbose |
| **Metric** | time |
| **Toolchain** | -C target-feature=+avx2; rustc version not stated |
| **Measured** | 2025-10 |
| **Last commit** | 2026-08-02 |
| **Platforms** | Any Rust target; SIMD through the wide crate; threads through rayon (optional); wasm builds |
| **Install** | cargo add quantette |
| **Links** | [repository](https://github.com/IanManske/quantette) · [documentation](https://docs.rs/quantette) · [benchmark](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md) |

## Verdict

Without dithering, quantette's k-means took 76 to 97 ms on 21- and 24-megapixel photos where imagequant took 253 to 1044 ms (3.3x to 10.8x faster), with DSSIM close to imagequant's (better on some images, worse on others); its Wu quantizer was faster still but less accurate. With dithering the k-means lead narrows to 1.1x to 4.6x. Both used 4 threads; color_quant and exoquant are single-threaded, so their much larger gaps are partly threading. No CPU is named.

**Why tier C:** First-party, with the CLI and accuracy binaries, the images and the rustc flag in the repository, and 30 trials averaged, but the CPU and rustc version are not stated.

## Use it when

- Generating 256-colour palettes for large photos (GIF/PNG8 output, palette extraction) where imagequant is the bottleneck
- You want fast, deterministic palettes: Wu is an order of magnitude faster still if somewhat lower quality is acceptable

## Skip it when

- Images with an alpha channel: quantette does not support alpha, imagequant does
- You need imagequant's tuning options and quality targets

## How it is fast

Wu's quantizer builds a 3D colour histogram and splits it by variance in one pass; k-means starts from the Wu palette and refines it with sampled online updates in Oklab, and remapping uses SIMD and rayon threads.

## What it costs

- No alpha channel support
- Wu (sRGB/Oklab) is fastest but has noticeably worse DSSIM than k-means or imagequant

## Problems with the evidence

- No CPU, core count or rustc version stated
- color_quant and exoquant ran single-threaded against 4-thread quantette and imagequant; the doc says to scale by 4 as you see fit
- imagequant ran at quality 100 with default options; other settings may change its speed
- Written by quantette's author; the doc says each library has options that can make it perform better or worse
- Imazen, maker of the competing zenquant quantizer, compared quantette 0.5 k-means with imagequant 4 and others on 50 images at 256 colours with dithering in a March 2026 run (hardware not stated): quantette had the best SSIMULACRA2 and DSSIM and took about 265 ms per image against about 315 ms for imagequant at speed 4 and 546 ms at speed 1, but those times come from a multi-threaded run that zenquant's own methodology calls approximate and unfit for timing claims.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-10</summary>

> see Benchmarks and Accuracy for comparisons with other libraries.
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/README.md)

> - `imagequant` version `4.4.1` run with the default library options (quality of `100`).
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> - `color_quant` version `1.1.0` run with a `sample_frac` of `10`.
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> The "Time" tables below provide the total time, in milliseconds, for quantization and remapping as reported by the `cli` binary in `examples/` with the `--verbose` flag. 30 trials were run and averaged for each data point. The `Wu`, `k-means`, and `imagequant` columns used 4 threads, while `color_quant` and `exoquant` only support single-threaded execution. So, multiply or divide b…
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> All results below are for 256 colors, and the `-C target-feature=+avx2` `rustc` flags were used. The images used can be found in img/unsplash/.
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> Note that `quantette` currently doesn't support alpha channel/component, while the other libraries do.
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Image                | Dimensions | Wu (sRGB) | Wu (Oklab) | k-means | imagequant | color_quant | exoquant |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Akihabara            | 5663x3769  | 25        | 80         | 97      | 1044       | 2155        | 4815     |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Futuristic           | 6000x4000  | 30        | 72         | 76      | 253        | 1572        | 2598     |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Akihabara            | 1920x1278  | 3         | 10         | 31      | 266        | 262         | 953      |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Futuristic           | 1920x1280  | 3         | 10         | 32      | 93         | 156         | 327      |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Akihabara            | 5663x3769  | 0.007178  | 0.005379   | 0.003991 | 0.004436   | 0.007313    | 0.005661 |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Futuristic           | 6000x4000  | 0.001906  | 0.002126   | 0.000658 | 0.000608   | 0.001026    | 0.000663 |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Image                | Dimensions | Wu (Oklab) | k-means | imagequant | exoquant |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Akihabara            | 5663x3769  | 137        | 282     | 1303       | 7400     |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> | Futuristic           | 6000x4000  | 156        | 318     | 360        | 5874     |
>
> — [github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1…](https://github.com/IanManske/quantette/blob/0140c6abcc2262766bd2833fadedde1ac3358473/quantette/docs/Benchmarks%20and%20Accuracy.md)

> Averaged over 50 images from three corpora ([CID22](https://zenodo.org/records/11186568), [CLIC 2025](https://storage.googleapis.com/clic2025), screenshots). All quantizers configured for 256 colors with default dithering.
>
> — [github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f…](https://github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f7c098/README.md)

> | quantette (k-means) | 3.86 | **83.9** | **0.00050** | 616 KB | 799 KB | 265 | | imagequant s1 d100 | 4.10 | 82.2 | 0.00056 | 637 KB | 848 KB | 546 | | imagequant s4 d100 | 4.39 | 81.9 | 0.00057 | 640 KB | 854 KB | 315 |
>
> — [github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f…](https://github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f7c098/README.md)

> quantette's k-means mode leads on per-pixel metrics (highest SSIMULACRA2, lowest DSSIM).
>
> — [github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f…](https://github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f7c098/README.md)

> The default run is multi-threaded across images and reports **approximate** times (printed as `~ms`) — fine for the quality columns, not for timing claims.
>
> — [github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f…](https://github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f7c098/benchmarks/README.md)

> | [`quantette`](https://crates.io/crates/quantette) | 0.5 (`kmeans`, `std`) | competitor quantizer |
>
> — [github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f…](https://github.com/imazen/zenquant/blob/17da63ce5fb21fb2f7ba9dc489aa8f4540f7c098/benchmarks/README.md)

</details>
