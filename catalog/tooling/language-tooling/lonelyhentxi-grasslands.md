# grasslands (napi-rs wrapper of a forked grass Sass compiler with a sass-loader adapter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A napi-rs wrapper of a forked grass for sass-loader, claimed 5-10x faster than the sass package with no published measurements.

| | |
|---|---|
| **Beats** | The sass npm package (Dart Sass compiled to JavaScript), the default implementation for sass-loader |
| **Claimed result** | README: "5~10x" faster than the sass package in the author's tests; grass ~2x faster than dart-sass and ~1.7x faster than sassc (upstream figure) |
| **Workload** | Compiling SCSS through sass-loader (no workload described) |
| **Metric** | not stated |
| **Toolchain** | napi-rs; forked grass |
| **Last commit** | 2024-02-19 |
| **Platforms** | Prebuilt napi-rs binaries |
| **Install** | npm install -D grasslands |
| **Links** | [repository](https://github.com/lonelyhentxi/grasslands) · [documentation](https://www.npmjs.com/package/grasslands) · [benchmark](https://github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1495779b8e9a32/README.md) |

## Verdict

The "5~10x faster than `sass` package" comes from "my tests", with no numbers, inputs, versions or hardware published. The other figures (~2x faster than dart-sass, ~1.7x faster than sassc) are quoted from grass's own benchmarks and concern the upstream crate, while this package uses the author's fork. Custom importers are unsupported because they made it 2x-4x slower. The last commit was in February 2024, before later Dart Sass releases and sass-embedded became the faster default path.

**Why tier D:** An unquantified first-party statement plus a borrowed upstream figure; no harness, data or environment; stale.

## Use it when

- You want to experiment with grass inside an existing sass-loader setup

## Skip it when

- You need custom importers or full Dart Sass compatibility
- You want maintained software: no commits since early 2024

## How it is fast

grass compiles SCSS natively in Rust instead of running Dart Sass compiled to JavaScript.

## What it costs

- Custom importers unsupported

## Problems with the evidence

- No data behind the 5-10x
- Uses a fork of grass
- Stale

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> And In my tests, it is **5~10x** faster than `sass` package.
>
> — [github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1…](https://github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1495779b8e9a32/README.md)

> grass is benchmarked against dart-sass and sassc (libsass) here. In general, grass appears to be ~2x faster than dart-sass and ~1.7x faster than sassc.
>
> — [github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1…](https://github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1495779b8e9a32/README.md)

> Currently not support sassOptions.importer/importers as it 2x ~ 4x slower.
>
> — [github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1…](https://github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1495779b8e9a32/README.md)

> "license": "MIT"
>
> — [github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1…](https://github.com/lonelyhentxi/grasslands/blob/7b39afa2025b1bbbffcad530ed1495779b8e9a32/package.json)

</details>
