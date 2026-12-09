# gleon (Rust golden-file comparator for Flutter tests)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Dart and Flutter packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (comparison engine over Dart FFI, prebuilt)` · `MIT` · 🟢 active

> A drop-in matchesGoldenFile with a Rust comparison engine; 12-22x faster per widget golden than Flutter's comparator, mostly by not encoding PNGs for passing tests.

| | |
|---|---|
| **Beats** | Flutter's matchesGoldenFile with the default LocalFileComparator |
| **Claimed result** | Mean latency per widget golden, Apple M3 Max, Flutter 3.50.0, Flutter comparator vs gleon (exact): passing 400x300 9.43 vs 0.44 ms (21x), 1170x2532 90.3 vs 7.70 ms (12x); failing 400x300 43.7 vs 1.97 ms (22x), 390x844 77.7 vs 4.33 ms (18x). PNG-bytes comparison: identical bytes 175 vs 37 µs (4.7x), re-encoded 400x300 2.87 vs 0.52 ms (5.5x); 5.9x geometric mean over resolved cases. With text finding (0.6 ms) the 21x case drops to about 9x |
| **Workload** | Golden-file checks in flutter test at 400x300, 390x844 and 1170x2532: passing and failing (small change, failure files written) widget goldens, and comparisons of PNG bytes (identical and re-encoded). |
| **Metric** | latency (mean per comparison) |
| **Hardware** | Apple M3 Max |
| **OS** | macOS |
| **Toolchain** | Flutter 3.50.0, gleon 0.6.2, bench_press |
| **Measured** | 2026 |
| **Last commit** | 2026-12-06 |
| **Platforms** | flutter test on macOS arm64, Linux x64/arm64 (glibc of Ubuntu 26.04+) and Windows x64; not web |
| **Install** | Add gleon as a dev dependency and use its matcher in place of matchesGoldenFile; no Rust toolchain needed |
| **Links** | [repository](https://github.com/gleon-rs/flutter) · [documentation](https://pub.dev/packages/gleon) · [benchmark](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md) |

## Verdict

Per widget golden, from captured frame to verdict, gleon is 12-21x faster on passing goldens (9.43 vs 0.44 ms at 400x300, 90.3 vs 7.70 ms at 1170x2532) and 18-22x on failing ones; comparing ready-made PNG bytes it is 4.7-8.6x, 5.9x geometric mean. Most of the gap is Flutter encoding a PNG for every comparison, which gleon skips; turning on its text detection brings the 21x case to about 9x.

**Why tier A:** First-party, but the benchmark test is in the repository, measured with bench_press, with the machine and Flutter and gleon versions stated and unresolvable ratios flagged.

## Use it when

- Flutter suites with hundreds of golden tests where comparison time adds up
- You also want pixel or SSIM tolerances and ignore regions

## Skip it when

- Web-platform golden tests (dart:ffi does not compile there)
- Linux with older glibc or musl, or macOS x64
- A custom goldenFileComparator that is not a LocalFileComparator

## How it is fast

Flutter's comparator encodes the captured frame as a PNG, decodes both images and compares them pixel by pixel in Dart, and on failure renders two diff images and encodes four PNGs. gleon reads the frame's raw pixels, decodes the golden in Rust, compares equal rows with memcmp, and encodes a PNG only to keep a failure.

## What it costs

- Prebuilt native code in the test toolchain
- Pre-1.0: the API can change

## Problems with the evidence

- First-party, one machine; failing 400x300 ratios are ratios of means because samples varied too much
- Text detection adds 0.6-1.9 ms per golden, which roughly halves the best ratios

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> A drop-in replacement for Flutter's `matchesGoldenFile`, with a comparison engine in Rust (the
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> - **5–20x faster** than Flutter's own comparator ([Performance](#performance)).
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> Exact, no workspace; Apple M3 Max, Flutter 3.50.0, gleon 0.6.2, mean latency with
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | Passing | 400x300 | 9.43 ms | 0.44 ms | 21x |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | | 1170x2532 | 90.3 ms | 7.70 ms | 12x |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | Failing (small change, failure files written) | 400x300 | 43.7 ms | 1.97 ms | 22x |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | | 390x844 | 77.7 ms | 4.33 ms | 18x |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | Passing, identical bytes | 400x300 | 175 µs | 37 µs | 4.7x | 37 µs |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> | Passing, re-encoded (same pixels) | 400x300 | 2.87 ms | 0.52 ms | 5.5x | 0.51 ms |
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> Across the resolved cases gleon is 5.9x faster (geometric mean), and `ssim` costs at most 3% more
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> Encoding the PNG is most of Flutter's cost.
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

> 0.6 ms of text on top of the 0.44 ms of the passing 400x300 golden would bring its 21x to about 9x.
>
> — [github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fd…](https://github.com/gleon-rs/flutter/blob/1899cde44618aa94c8fe12872c23bb55fddb819c/README.md)

</details>
