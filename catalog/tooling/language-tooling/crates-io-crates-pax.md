# Pax (JavaScript bundler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Minimal parallel JavaScript bundler that bundled a project in 37 ms against browserify's 2.4 s by skipping most parsing; withdrawn since.

| | |
|---|---|
| **Beats** | browserify (also fuse-box) |
| **Claimed result** | Larger project: px 0m0.037s vs browserify 0m2.385s; with source maps 0m0.046s vs 0m3.142s; small example 0m0.010s vs browserify 0m0.225s and fuse-box 0m0.373s |
| **Workload** | Bundling a small example and an unnamed larger CommonJS project, with and without source maps |
| **Metric** | wall time (time real) |
| **Measured** | 2018 |
| **Platforms** | Unix-like systems |
| **Install** | Not installable: every crates.io version is yanked |
| **Links** | [benchmark](https://static.crates.io/readmes/pax/pax-0.4.0.html) |

## Verdict

On the author's larger project pax bundled in 0.037 s against browserify's 2.385 s, and 0.046 s against 3.142 s with source maps. Pax gets there by not parsing most of the source and implementing only module resolution, so it is not doing browserify's job in full; single runs from 2018 on an unstated machine, and the repository and every release are gone.

**Why tier C:** First-party single time runs on unnamed projects and machine; the code is no longer available.

## Use it when

- You still have a pax binary and want near-instant development bundles of CommonJS or ES modules, using a full bundler for releases

## Skip it when

- Any use: the code and releases are gone
- You need transforms, tree shaking or minification

## How it is fast

Resolves dependencies in parallel and only scans enough of each file to find require and import statements, emitting the concatenated bundle without transforming or fully parsing the code.

## What it costs

- Development-only bundles; the README suggests a full bundler for releases

## Problems with the evidence

- Single runs on an unnamed project; browserify is no longer a typical default
- Pax does far less work than browserify

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> # on a larger project > time browserify src/main.js >browserify.js real    0m2.385s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time px src/main.js >bundle.js real    0m0.037s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time browserify -d src/main.js -o bundle.js real    0m3.142s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time px src/main.js bundle.js real    0m0.046s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time browserify index.js >browserify.js real    0m0.225s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time node fuse-box.js real    0m0.373s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> > time px index.js >bundle.js real    0m0.010s
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> It doesn’t even bother parsing most of your source code.
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

> Use your super-cool, magical, slow-as-molasses bundler for releases, when you don’t care how long it takes to run.
>
> — [static.crates.io/readmes/pax/pax-0.4.0.html](https://static.crates.io/readmes/pax/pax-0.4.0.html)

</details>
