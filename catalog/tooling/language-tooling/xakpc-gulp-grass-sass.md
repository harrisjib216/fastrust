# gulp-grass-sass (Gulp plugin compiling Sass with the grass crate through N-API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Node.js addon via napi-rs)` · `MIT` · 🟡 stale

> Gulp plugin that swaps Dart Sass for the Rust grass compiler; its 8x claim rests on one 98 KB file shown in a screenshot.

| | |
|---|---|
| **Beats** | gulp-sass, the standard Gulp Sass plugin, with the Dart Sass compiler (sass on npm; version not stated) |
| **Claimed result** | 8x compile speed (tested on 98KB CSS file) against gulp-sass |
| **Workload** | Compiling one 98 KB SCSS stylesheet in a Gulp task. |
| **Metric** | time |
| **Toolchain** | napi-rs 2.12; grass 0.13.3; release profile with lto = true |
| **Measured** | 2024-06 |
| **Last commit** | 2024-08-31 |
| **Platforms** | Prebuilt for darwin-arm64, darwin-x64, linux-x64-gnu and win32-x64-msvc |
| **Install** | npm install --save-dev gulp @xakpc/gulp-grass-sass |
| **Links** | [repository](https://github.com/xakpc/gulp-grass-sass) · [benchmark](https://github.com/xakpc/gulp-grass-sass/blob/99296721694497e3ef17710e074b445b180c4e06/README.md) |

## Verdict

The 8x is one compile of a single 98 KB stylesheet, shown only as a screenshot, with no hardware, Sass version or repeat runs. grass's own benchmarks put the compiler at about 2x faster than dart-sass, with dart-sass 3.79x faster on a module-heavy stylesheet, so an 8x on one run probably includes Dart Sass's JavaScript build starting and warming up rather than steady-state compilation. The plugin is a 0.1.0 wrapper last updated in August 2024.

**Why tier D:** Directional: a single file, with the timings only in a screenshot; no hardware, versions or method.

## Use it when

- Gulp builds (for example Visual Studio's Task Runner Explorer) whose stylesheets grass compiles correctly

## Skip it when

- Stylesheets using Sass features grass does not support, or module-heavy code where dart-sass was faster in grass's own benchmarks
- You can use sass-embedded, the native Dart Sass build that gulp-sass also accepts

## How it is fast

Compiles SCSS in-process with grass, a native Rust Sass implementation loaded as an N-API addon, instead of running the JavaScript build of Dart Sass.

## What it costs

- Limited option surface (syntax, output style, include paths) compared with gulp-sass

## Problems with the evidence

- One file, one screenshot, no versions or hardware
- grass is not fully compatible with Dart Sass

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Sass plugin for <a href="https://gulpjs.com/">Gulp</a> utilizing the speed and performance of <a href="https://github.com/connorskees/grass">Grass</a> rust library to compile SASS to CSS 8x faster than gulp-sass.
>
> — [github.com/xakpc/gulp-grass-sass/blob/99296721694497e3ef17710e074b4…](https://github.com/xakpc/gulp-grass-sass/blob/99296721694497e3ef17710e074b445b180c4e06/README.md)

> - **High Performance:** Drag and drop **8x compile speed** (tested on 98KB CSS file) by utilizing the Grass rust library.
>
> — [github.com/xakpc/gulp-grass-sass/blob/99296721694497e3ef17710e074b4…](https://github.com/xakpc/gulp-grass-sass/blob/99296721694497e3ef17710e074b445b180c4e06/README.md)

> In general, `grass` appears to be ~2x faster than `dart-sass` and ~1.7x faster than `sassc`.
>
> — [github.com/connorskees/grass/blob/a58f10afc59f7881779c609b256e9bda2…](https://github.com/connorskees/grass/blob/a58f10afc59f7881779c609b256e9bda2db4cb5d/README.md)

> './dart-sass/sass duomo.scss ' ran     3.79 ± 0.03 times faster than 'grass duomo.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

</details>
