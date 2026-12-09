# blazediff (Rust image diff, core-native binary)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SIMD Rust image differ; 5.1x to 5.9x faster than odiff on differing 4K images, but about 1.5x to 2x on identical or small images.

| | |
|---|---|
| **Beats** | odiff 4.3.8, the native image-diff CLI used by visual regression tools (pixelmatch for the JavaScript and WASM builds) |
| **Claimed result** | Mean of 25 runs, image IO included, odiff vs blazediff 7.0.0: 4k/1 1185.48ms vs 233.03ms; 4k/2 1560.92ms vs 299.62ms; 4k/3 1739.76ms vs 294.50ms; 4k/1 (identical) 278.67ms vs 186.78ms; page/1 1003.68ms vs 361.01ms; blazediff/4 24.16ms vs 11.29ms; pixelmatch/6 (identical) 1.06ms vs 1.15ms. The page states 5.1-5.9x faster than odiff on 4K images and ~44.8% improvement on average. Ratios: 5.1x, 5.2x, 5.9x, 1.5x, 2.8x, 2.1x and 0.92x (derived from page data). |
| **Workload** | Comparing PNG image pairs from the repository's fixtures (4K screenshots, web pages, pixelmatch's and blazediff's own test images, identical and differing), including PNG decode, through each tool's native binary |
| **Metric** | time |
| **Hardware** | MacBook Pro, Apple M1 Max, 32 GB |
| **OS** | macOS (Darwin 25.6.0) |
| **Toolchain** | rustc 1.97.1; Node.js v22.14.0 harness |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux and Windows binaries; also an npm native package, WASM build and Python bindings |
| **Install** | cargo install blazediff (CLI) or cargo add blazediff; npm i @blazediff/core-native |
| **Links** | [repository](https://github.com/teimurjan/blazediff) · [documentation](https://docs.rs/blazediff) · [benchmark](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md) |

## Verdict

The 5.1-5.9x over odiff is measured only on the three 4K image pairs that differ (e.g. 1185.48 ms vs 233.03 ms). On identical 4K pairs it was 1.5x to 1.6x, on web-page screenshots 2.1x to 3.9x, on the small fixtures 1.1x to 2.2x and once slower (1.15 ms vs 1.06 ms); the page's own average is ~44.8% time saved, about 1.8x.

**Why tier A:** First-party, but the harness, fixtures and raw JSON results are in the repository, and the results record the machine, rustc 1.97.1 and the odiff version.

## Use it when

- Visual regression suites diffing large screenshots that actually change, where the 4K results show about 5x over odiff

## Skip it when

- Most of your comparisons are identical or small images: there the gain over odiff was 1.5x to 2x, and on one fixture it was slower
- You rely on odiff-specific options or output formats

## How it is fast

It compares images block by block and skips blocks that are identical, then runs the YIQ perceptual delta and anti-aliasing checks with SSE4.1 or NEON SIMD on the rest, so large images with localized changes avoid most per-pixel work; an optional in-house PNG decoder cuts the decode share further.

## What it costs

- The fastest PNG path is opt-in (BLAZEDIFF_PNG_ENABLED=1)
- SIMD paths exist for SSE4.1 and NEON only

## Problems with the evidence

- First-party benchmark on one Apple M1 Max; a Linux run exists only as JSON and on the project's website
- PNG decode is included, so part of the gap is the PNG decoder, not the diff
- Measured with blazediff 7.0.0; the crate is now at 8.1.3

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> ## JavaScript Native Binary (`@blazediff/core-native` vs `odiff`) (image IO included)  _25 runs (5 warmup)_  > **5.1-5.9x faster than odiff** on 4K images (6.8-7.5x with `BLAZEDIFF_PNG_ENABLED=1`). > **~44.8%** performance improvement on average.
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>4k/1</td>       <td>1185.48ms</td>       <td>233.03ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>4k/2</td>       <td>1560.92ms</td>       <td>299.62ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>4k/3</td>       <td>1739.76ms</td>       <td>294.50ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>4k/1 (identical)</td>       <td>278.67ms</td>       <td>186.78ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>page/1</td>       <td>1003.68ms</td>       <td>361.01ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>blazediff/4</td>       <td>24.16ms</td>       <td>11.29ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> <td>pixelmatch/6 (identical)</td>       <td>1.06ms</td>       <td>1.15ms</td>
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/pixel-by-pixel.md)

> "cpu": "Apple M1 Max", 		"cores": 10, 		"memoryGb": 32, 		"node": "v22.14.0", 		"rustc": "rustc 1.97.1 (8bab26f4f 2026-07-14)"
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/results/darwin-arm64/core-native.json)

> "name": "ODiff", 					"version": "4.3.8",
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/results/darwin-arm64/core-native.json)

> "name": "BlazeDiff", 					"version": "7.0.0",
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/results/darwin-arm64/core-native.json)

> "generatedAt": "2026-11-12T11:38:11.686Z"
>
> — [github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f5…](https://github.com/teimurjan/blazediff/blob/b43a18405e1db864f1bcf4fa8f4d6f519ecaeb10/benchmarks/results/darwin-arm64/core-native.json)

</details>
