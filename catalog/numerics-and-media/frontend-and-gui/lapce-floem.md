# Floem

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Signals-based native Rust UI library (Lapce's toolkit) that claims high performance; an independent benchmark finds it slow to build UI and memory-hungry at scale.

| | |
|---|---|
| **Beats** | Tauri 2.13.0 + SolidJS on WebKitGTK as the web reference, in an independent benchmark that also covers egui, Iced, zgui and other Rust toolkits |
| **Claimed result** | No numbers from the Floem project. Independent benchmark, Floem vs Tauri + Solid: hover 2.7 ms vs 3.1 ms at 3.5k elements and 7.6 ms vs 4.3 ms at 33k; missed refreshes on a 144 Hz glide 0% / 44% / 80% at 300 / 1k / 3k rows; page switch at 3.5k 136/127 ms vs 25/25 ms; restore all after search at 33k 1,352 ms vs 184 ms; RAM per row 376 KB (1.3 GB total) vs ~35 KB |
| **Workload** | The same analytics dashboard in nine GUI stacks with 30 to 3,000 non-virtualized rows (~558 to ~33,000 live elements), written idiomatically by the benchmark author |
| **Metric** | input-to-frame response time (median of 30-50 runs), missed refreshes at 144 Hz, RAM added per row |
| **Hardware** | Intel Core i9-13900K, NVIDIA RTX 3080 Ti (proprietary driver 610.43.03), 1280×800 at 1× scale |
| **OS** | Linux 7.1.5, Wayland |
| **Toolchain** | nightly-2026-04-16 (gui-bench); Floem 1351ffb; Tauri 2.13.0 + SolidJS 1.9.20 on WebKitGTK 2.52 |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-09-23 |
| **Platforms** | Windows, macOS and Linux; wgpu (vger or vello), Skia via AnyRender, or a tiny-skia CPU fallback |
| **Install** | cargo add floem (crates.io 0.2.0 dates from November 2024; use a git dependency for current code) |
| **Links** | [repository](https://github.com/lapce/floem) · [documentation](https://docs.rs/floem) · [benchmark](https://blog.zortax.de/posts/benchmarking-gui-frameworks) |

## Verdict

Floem publishes no numbers for its 'high performance' claim, and the one detailed public benchmark does not support it at scale. Floem tested at its current main commit hovers faster than Tauri only at 3.5k elements (2.7 vs 3.1 ms). At 33k it is slower (7.6 vs 4.3 ms) and misses 44-80% of 144 Hz refreshes while scrolling 1k-3k rows. A page switch takes 136/127 ms against 25/25 ms, restoring 3,000 rows takes 1,352 ms against 184 ms, and it uses 376 KB per row against about 35 KB.

**Why tier B:** Independent of Floem's authors: public harness, pinned toolchain, exact hardware and versions. The benchmark author develops a competing framework (zgui) and wrote every app, including the Floem one.

## Use it when

- Small to medium UIs or virtualized lists, where every toolkit in the benchmark stayed within a frame
- You want Lapce's toolkit and its styling, animation and inspector features

## Skip it when

- Thousands of live elements: page switches, restores and scrolling were among the slowest in the benchmark
- Memory-constrained apps: 376 KB per row, 1.3 GB for a 3,000-row dashboard

## How it is fast

Fine-grained reactive signals update only the views that read them, and the view tree is built once rather than regenerated on every update; layout uses Taffy and rendering goes through wgpu.

## What it costs

- Last crates.io release is two years old

## Problems with the evidence

- Single benchmark by the author of a competing framework, who notes maintainers could likely speed up their apps
- One Linux and NVIDIA machine; Floem measured at commit 1351ffb, unreleased on crates.io

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Floem aims to be a high performance declarative UI library with a highly ergonomic API.
>
> — [github.com/lapce/floem/blob/1351ffb162faeb8be983f1301d718a0d5fb59c2…](https://github.com/lapce/floem/blob/1351ffb162faeb8be983f1301d718a0d5fb59c27/README.md)

> **Performance**: The view tree is constructed only once, safeguarding you from accidentally creating a bottleneck in a view generation function that slows down your entire application.
>
> — [github.com/lapce/floem/blob/1351ffb162faeb8be983f1301d718a0d5fb59c2…](https://github.com/lapce/floem/blob/1351ffb162faeb8be983f1301d718a0d5fb59c27/README.md)

> Hover @ 3.5k
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Missed refreshes (144 Hz glide: 300 / 1k / 3k rows)
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Floem 2.7 ms 7.6 ms 0.16 ms 0% / 44% / 80%
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Tauri + Solid 3.1 ms 4.3 ms 0.03 ms 25% / 28% / 26%
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Page switch @ 3.5k (there / back)
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Search @ 33k: restore all
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Floem 136 / 127 ms 200 ms 1,352 ms 376 KB (1.3 GB total)
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Tauri + Solid 25 / 25 ms 28 ms 184 ms ~35 KB
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Floem and Vizia confirm the flip side: signals alone don’t make a framework fast.
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> 0.6.0-alpha.2, Vizia 0.4.0, Floem 1351ffb, Iced 0.14.0, eframe 0.37.0,
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Maintainers could almost certainly speed up their apps in an afternoon
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> channel = "nightly-2026-04-16"
>
> — [github.com/zortax/gui-bench/blob/09e4a1f269d30d9da650fa128af7879998…](https://github.com/zortax/gui-bench/blob/09e4a1f269d30d9da650fa128af787999839e935/rust-toolchain.toml)

</details>
