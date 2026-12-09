# nude-rs (nude crate: skin-region nudity detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0` · 🔴 abandoned

> Rust port of the nude.js/nude.py skin-region heuristic; the README's chart shows it classifying images far faster than both, with no published figures.

| | |
|---|---|
| **Beats** | nude.py (hhatto's Python port) and nude.js, the implementations nude-rs ports |
| **Claimed result** | No numbers in text. The README chart of classifying the same four images ten times each shows nude-rs far faster than nude.js, which is far faster than nude.py. |
| **Workload** | Classify a small set of test images repeatedly (the Rust example loops ten times over the images given on the command line) |
| **Metric** | total time (chart only) |
| **Measured** | 2019-04 |
| **Last commit** | 2023-09-18 |
| **Platforms** | Any target the image crate supports |
| **Install** | cargo add nude |
| **Links** | [repository](https://github.com/kpcyrd/nude-rs) · [documentation](https://docs.rs/nude) · [benchmark](https://github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688ca0e3/README.md) |

## Verdict

The README's only evidence is a 2019 bar chart in which nude-rs takes a small fraction of nude.js's time and nude.js well under nude.py's; there are no figures in text, the scripts for the Python and JavaScript runs are not published, and the Rust timer starts only after the images are decoded.

**Why tier D:** Chart-only result (docs/benchmark.png, April 2019) with no hardware or versions; only the Rust side's benchmark (examples/bench.rs) is public.

## Use it when

- You already use this specific skin-colour heuristic and want it without a Python or Node.js runtime

## Skip it when

- You need reliable nudity classification: the README calls the library experimental and offers no support for false positives or negatives
- You need a maintained crate

## How it is fast

The same pixel-classification and region-growing heuristic, compiled to native code over the image crate's in-memory buffers instead of running in a Python or JavaScript interpreter.

## What it costs

- LGPL-3.0 licence
- Accuracy is that of the original heuristic

## Problems with the evidence

- Numbers exist only in a chart; nude.js and nude.py harnesses are not published
- The Rust benchmark decodes the images before starting its timer, so image loading is excluded on the Rust side
- No hardware, compiler, Python or Node.js versions are stated
- The algorithm is a 2005 skin-colour heuristic, not a trained model

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> High performance nudity detection in rust. This is a port based on [nude.js] and [nude.py].
>
> — [github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688c…](https://github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688ca0e3/README.md)

> !benchmark
>
> — [github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688c…](https://github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688ca0e3/README.md)

> Please consider this library experimental.
>
> — [github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688c…](https://github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688ca0e3/README.md)

> let start = Instant::now();      for img in imgs {         for _ in 0..10 {             let _ = nude::scan(&img).analyse();         }     }
>
> — [github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688c…](https://github.com/kpcyrd/nude-rs/blob/d67a9fdebd5024c594cdf2d5cbc7c8b0688ca0e3/examples/bench.rs)

</details>
