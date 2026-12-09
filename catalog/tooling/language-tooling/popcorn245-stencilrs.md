# stencilrs (@popcorn245/stencilrs: Stencil v5 component compiler in Rust via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust compiler for Stencil v5 components: 22x faster per file, about 3x (up to 8x warm) on whole builds, with output checked against Stencil's.

| | |
|---|---|
| **Beats** | Stencil v5 (@stencil/core's TypeScript-based compiler, which already bundles with Rolldown and Lightning CSS) |
| **Claimed result** | i9-10850K, 2026-11-21: per-file compile 222 files 108 ms vs 2.4 s (22×), production vite build 1.0 s vs 3.0 s (2.9×), fresh-process build 4.8×; later 4-vCPU container rerun: warm build 8.4×, Ionic 18.5× cold and 31× warm. SSR: 24.9 vs 33.7 ms per render |
| **Workload** | Compiling a UI kit and Ionic's core with Stencil v5 semantics; production vite builds, dev-server start and SSR renders |
| **Metric** | median wall time of 10 runs; SSR ms per render and req/s |
| **Hardware** | Intel i9-10850K, 10 cores, 64 GB (reference); 4 vCPU cloud container (rerun) |
| **OS** | Windows 11 |
| **Toolchain** | Node 22-26; napi-rs; Stencil v5 baseline |
| **Measured** | 2026-11-21 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Prebuilt binaries for Linux x64/arm64 (glibc and musl), macOS and Windows |
| **Install** | npm install @popcorn245/stencilrs |
| **Links** | [repository](https://github.com/popcorn245/StencilRS) · [documentation](https://popcorn245.github.io/StencilRS/) · [benchmark](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md) |

## Verdict

The README separates its numbers cleanly. Per-file compile of 222 files is 108 ms against 2.4 s (22x), but a whole production vite build is only 1.0 s against 3.0 s (2.9x) on the reference machine, because Stencil v5 already uses Rolldown and Lightning CSS for the rest. Output parity is checked on 222 fixtures and 5,386 stylesheets. It also reports where a rerun did not reproduce its lead: on a 4-vCPU container, SSR throughput tied with Stencil 5 (28.2 against 28.0 req/s). The 18.5x and 31x Ionic build figures come from the later container run, whose ratios the README asks readers to compare rather than its absolute times.

**Why tier A:** Benchmark data files, a dated rerun document and parity suites are committed; hardware (i9-10850K, 64 GB, Windows 11), medians of 10 runs and Node versions stated. First-party.

## Use it when

- Stencil v5 build or dev-server start times slow your component library work

## Skip it when

- You are on Stencil 4 or rely on compiler behaviour outside the parity suite

## How it is fast

The TypeScript-to-component transform and scoped-CSS rewriting that Stencil v5 does in its JS compiler run in native Rust per file. Bundling stays with Rolldown and Lightning CSS, which is why whole builds gain far less than per-file compiles.

## What it costs

- A third-party compiler that must track Stencil releases

## Problems with the evidence

- First-party
- The cloud-container rerun did not reproduce the SSR throughput lead
- Whole-build gains are much smaller than per-file gains

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Stencil v5**: about **22× faster per file** and **2.9× faster** for a production Vite build. From a fresh process, with module load counted, a build is about **4.8× faster**
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> put the production build at **8.4×** (warm) and the fresh-process build at **6.2×**; on Ionic, stencilrs builds **18.5×** (cold) and **31×** (warm) faster than Stencil 5.
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> | Per-file compile, 222 files, source maps on (chart) | **108 ms** vs 2.4 s (22×) | | Production `vite build` of the library (chart) | **1.0 s** vs 3.0 s (2.9×) |
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> Windows 11 desktop, i9-10850K, 64 GB)
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> | ms per render | 338 | 33.7 | **24.9** |
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> at 4 connections, single process, Stencil 5 and stencilrs tied on dsd (28.2 and 28.0 req/s)
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> Those figures are from 2026-11-21.
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/README.md)

> "license": "MIT"
>
> — [github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972…](https://github.com/popcorn245/StencilRS/blob/c088a323294a0075a30844ca267972fe410b7edf/package.json)

</details>
