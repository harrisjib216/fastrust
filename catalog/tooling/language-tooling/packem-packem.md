# Packem (JavaScript module bundler with a native Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Mixed licensing · `Rust (native core, source not published) and JavaScript` · `MIT` · 🔴 abandoned

> Pre-release JavaScript bundler whose module-graph work runs in a closed-source Rust binary; it bundled Lodash about 2.5x faster than Parcel 1.12 in the author's 2019 table.

| | |
|---|---|
| **Beats** | Parcel v1.12.3 (JavaScript) with multicore compilation |
| **Claimed result** | Bundling all of Lodash v4.17.1 into one bundle: Packem 4.23s, 5.12s (cold) and 4.55s vs Parcel 11.01s, 12.39s and 11.80s over three runs; README: '+2X faster than [ParcelJS]'. The measured ratios are 2.6x, 2.4x and 2.6x (derived from page data). Packem v0.2 claims a further 1.2-2.0x on larger module graphs from parsing the graph with V8's JSON.parse(). |
| **Workload** | Compile the whole of Lodash v4.17.1 into a single bundle, three runs (the second cold) |
| **Metric** | build time (s) |
| **Toolchain** | Packem v0.1.3-alpha; Parcel v1.12.3 with multicore compilation; Node.js and rustc versions not stated |
| **Measured** | 2019-04 |
| **Last commit** | 2020-08-31 |
| **Platforms** | Prebuilt binaries for macOS and Linux only; Node.js 8 to 10 tested |
| **Install** | npm install -g packem |
| **Links** | [repository](https://github.com/packem/packem) · [benchmark](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md) |

## Verdict

The README's table does show Packem 2.4x to 2.6x faster than Parcel 1 at bundling Lodash, but the benchmark repository it links is no longer public, the Rust core was never published (the npm package ships a prebuilt index.node binary), the tool never left pre-release, and it has been idle since August 2020.

**Why tier C:** First-party README table of three runs; no hardware, OS or Node.js version, the linked packem-lodash-test repository cannot be fetched, and the Rust source that does the work is not in the repository.

## Use it when

- Studying the 2019 approach of moving a bundler's graph building into a native module; for real builds the category's maintained Rust bundlers fit better

## Skip it when

- Any production build: the README says not to use it in production, and it is unmaintained
- Windows, which has no prebuilt binary

## How it is fast

Module resolution and module-graph construction run in a precompiled native (Rust) module called from Node.js instead of in JavaScript; from v0.2 the graph is handed back to JavaScript as JSON and parsed with V8's JSON.parse().

## What it costs

- Depends on a prebuilt native binary tied to particular Node.js ABI versions
- Pre-release plugin API and configuration format

## Problems with the evidence

- The benchmark compares against Parcel 1.12.3; Parcel 2 rewrote much of its pipeline in Rust, so the gap against today's Parcel is unknown
- The packem-lodash-test repository the README links for the benchmark is no longer public
- The Rust code is not in the repository: the build script copies or downloads a prebuilt bin/index.node from GitHub releases
- Three runs with no hardware, OS or Node.js version stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - Hypersonic speeds that go **+2X faster than [ParcelJS](https://parceljs.org/)**.
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> **Packem (v0.1.3-alpha) is +2X faster than [Parcel](https://parceljs.org/) (v1.12.3 - with multicore compilation).**
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> In a comparison of Packem against Parcel, each bundler had to compile the entire [Lodash v4.17.1](https://github.com/bukharim96/packem-lodash-test#packem-lodash-test) to a single bundle and this was the results of the speed test:
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> | 1        | 4.23s  | 11.01s | | 2 (cold) | 5.12s  | 12.39s | | 3        | 4.55s  | 11.80s |
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> > Packem v0.2 uses a faster method of parsing the module graph using V8's `JSON.parse()` on larger graphs, making it upto 1.2-2.0x faster than previous versions.
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> > **Note:** This is a pre-release version. **Do not use it in production**.
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> Since the v0.2 release, prebuilt Packem binaries are available for UNIX systems only.
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/README.md)

> // Download binaries from Packem's GitHub release page.
>
> — [github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff9068…](https://github.com/packem/packem/blob/40c911ecaf12574fb903c7995427791ff90680ec/scripts/build.js)

</details>
