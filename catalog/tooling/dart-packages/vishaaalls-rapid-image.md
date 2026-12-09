# rapid_image (drop-in native speedups for Dart's package:image)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Dart and Flutter packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Dart FFI through native assets; WebAssembly on the web)` · `MIT` · 🟢 active

> Swap one import and package:image's codecs, resizing, rotation, blur and colour adjustment run in Rust; 2.5-68x faster on a 12 MP photo.

| | |
|---|---|
| **Beats** | package:image 4.12.0, the pure-Dart image library |
| **Claimed result** | Apple M4 (10 cores), 4000x3000 photo, package:image vs rapid_image: decodeJpg 264 vs 49 ms (5.4x), decodePng 241 vs 96 ms (2.5x), encodePng level 6 781 vs 59 ms (13.1x), copyRotate 15 degrees 1889 vs 28 ms (67.2x), adjustColor contrast + saturation 1768 vs 26 ms (67.7x), contrast only 30 vs 7 ms (4.5x), upload flow 476 vs 61 ms (7.9x). iPhone 16 Pro upload flow 684 vs 83 ms (8.3x). Linux x64, 4 cores, PNG level 6: 955 ms vs 404 ms on 1 core (2.4x) and 144 ms parallel (6.6x) |
| **Workload** | Decode, encode, resize, rotate, blur and colour-adjust a 4000x3000 RGB photo, plus an upload flow (decode JPEG, resize to 1080 wide, adjust, encode JPEG q85). |
| **Metric** | time |
| **Hardware** | Apple M4 (10 cores); iPhone 16 Pro (6 cores); a 4-core Linux x64 machine |
| **OS** | macOS; iOS 27.0.1; Linux |
| **Toolchain** | package:image 4.12.0, rapid_image 0.3.0 (zune-jpeg 0.5); Flutter release build on the phone; Dart SDK version not stated |
| **Measured** | 2026 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Dart and Flutter on macOS, iOS, Linux and other native targets; web via WebAssembly |
| **Install** | dart pub add rapid_image, then import package:rapid_image/rapid_image.dart instead of package:image/image.dart |
| **Links** | [repository](https://github.com/vishaaalls/rapid_image) · [documentation](https://pub.dev/packages/rapid_image) · [benchmark](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md) |

## Verdict

On a 12-megapixel photo on an Apple M4 the drop-ins are 2.5x (PNG decode) to 68x (colour adjustment) faster with matching pixels where the README says identical, and a decode-resize-adjust-encode upload flow drops from 476 to 61 ms; on an iPhone 16 Pro the flow goes from 684 to 83 ms. Part of the gain is parallelism: on a 4-core Linux machine PNG encoding is 2.4x faster on one core and 6.6x with all four.

**Why tier C:** First-party; benchmark scripts and raw outputs are in the repository and the devices are named, but the Dart SDK version is not stated.

## Use it when

- Flutter or Dart server code that resizes, compresses or adjusts photos with package:image
- Upload flows on phones, where the decode-resize-encode path drops from hundreds of ms to under 100

## Skip it when

- Palette, 16-bit, float or animated images, which fall back to package:image
- You need bit-identical JPEG decoding to package:image (4:2:0 chroma is interpolated)

## How it is fast

package:image does every pixel operation in single-threaded Dart. rapid_image ports the same algorithms (same floating-point steps, so identical pixels) to Rust, runs them across all cores, and uses native codecs for PNG and JPEG; RapidPipeline keeps pixels in native memory between steps to avoid the copy each drop-in pays.

## What it costs

- Native code per platform (and a WebAssembly module on the web)
- encodeJpg uses a different encoder, so output bytes differ

## Problems with the evidence

- Gains include multi-core parallelism; single-core PNG encoding is about 2.4-2.6x
- First-party; Dart SDK version not stated

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> [`package:image`](https://pub.dev/packages/image), faster. Swap one import
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> run in Rust, in parallel on every core, with the same results.
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> Apple M4 (10 cores), 4000x3000 RGB photo, image 4.12.0
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `decodeJpg` | 264 ms | 49 ms | 5.4x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `decodePng` | 241 ms | 96 ms | 2.5x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `encodePng` level 6 | 781 ms | 59 ms | 13.1x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `copyRotate` 15 degrees, linear | 1889 ms | 28 ms | 67.2x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `adjustColor` contrast + saturation | 1768 ms | 26 ms | 67.7x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | `adjustColor` contrast only | 30 ms | 7 ms | 4.5x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | Upload flow, `RapidPipeline` | 476 ms | 61 ms | 7.9x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> iPhone 16 Pro (iOS 27.0.1, 6 cores), Flutter release build of the
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> | Upload flow, drop-ins (405 KB vs 398 KB) | 684 ms | 83 ms | 8.3x |
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> PNG encoding on Linux x64, 4 cores, level 6: 6.6x faster on a 4000x3000
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/README.md)

> level image ms (KB) rapid 1 core ms (KB) rapid parallel ms (KB) speedup
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/bench/RESULTS-linux-x64-4core.txt)

> 6 955 ( 13632) 404 ( 13859) 144 ( 13744) 2.4x / 6.6x
>
> — [github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb5…](https://github.com/vishaaalls/rapid_image/blob/135e622b7c70ad54986b8abbaeb567d04efdb962/bench/RESULTS-linux-x64-4core.txt)

</details>
