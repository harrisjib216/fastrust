# zgui

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Native Rust GUI with signals, real CSS and a retained wgpu renderer; fastest hover and sort at scale in its author's benchmark, not faster to build UI.

| | |
|---|---|
| **Beats** | Tauri 2.13.0 + SolidJS on WebKitGTK as the web reference; also egui, Iced, GPUI, Freya, Floem, Vizia and Dioxus Native in the same harness |
| **Claimed result** | Medians, zgui vs Tauri + Solid: hover at 3.5k elements 0.8 ms vs 3.1 ms, at 33k 1.7 ms vs 4.3 ms; missed refreshes on a 144 Hz glide 0% vs 25%-28%; sort at 33k 16 ms vs 186 ms. Page switch at 3.5k 24/26 ms vs 25/25 ms (egui 7/8 ms); restore all after search at 33k 239 ms vs 184 ms; RAM per row ~79 KB vs ~35 KB |
| **Workload** | The same analytics dashboard in nine GUI stacks with 30 to 3,000 non-virtualized rows (~558 to ~33,000 live elements): hover, scroll, page switch, search, sort and resize, timed through a custom Wayland compositor |
| **Metric** | input-to-frame response time (median of 30-50 runs), missed refreshes at 144 Hz, RAM added per row |
| **Hardware** | Intel Core i9-13900K, NVIDIA RTX 3080 Ti (proprietary driver 610.43.03), 1280×800 at 1× scale |
| **OS** | Linux 7.1.5, Wayland |
| **Toolchain** | nightly-2026-04-16 (gui-bench); zgui 4903c1ad; Tauri 2.13.0 + SolidJS 1.9.20 on WebKitGTK 2.52 |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Windows, macOS, Linux (Wayland and X11) and headless; stable Rust 1.90+ |
| **Install** | cargo add zgui (Linux needs pkg-config, libxkbcommon, libwayland and the X11 libraries) |
| **Links** | [repository](https://github.com/zortax/zgui) · [documentation](https://zgui.zortax.de) · [benchmark](https://blog.zortax.de/posts/benchmarking-gui-frameworks) |

## Verdict

zgui wins on updates to a large live UI: hover at 33k elements takes 1.7 ms against 4.3 ms for Tauri and 25.4 ms for egui, with no missed 144 Hz refreshes, and sorting at 33k takes 16 ms against 186 ms for Tauri. Creating and tearing down UI is not faster. A 3.5k-element page switch is on par with Tauri (24/26 vs 25/25 ms) and three times egui's 7/8 ms. Restoring 3,000 rows takes 239 ms against Tauri's 184 ms, and RAM per row is more than double (~79 KB vs ~35 KB). The zgui author wrote the harness and all nine apps and discloses this.

**Why tier A:** Public harness with a pinned toolchain, exact hardware, driver, OS and framework versions, and per-run data in an explorer; run by the zgui author, so not independent.

## Use it when

- Desktop apps with many live elements that update often (dashboards, tables, editors) where hover and scroll must stay within a frame
- You want a native, CSS-styled UI without a webview

## Skip it when

- Apps that build and tear down whole screens often: page switches matched Tauri and were three times egui's
- Memory-constrained targets: RAM per row was more than twice Tauri's
- You need API stability: it is an experimental 0.1 release

## How it is fast

Leptos-style fine-grained signals run components once and update only the nodes that read a changed signal; style, layout, paint and rasterization each keep and reuse their previous work, so a small change costs about the same at 33k elements as at 3.5k.

## What it costs

- Retained state costs setup and teardown time and memory per element
- Young ecosystem compared with web stacks or egui and Iced

## Problems with the evidence

- Benchmark written and run by the zgui author, who wrote all nine apps
- One Linux machine with an NVIDIA GPU under Wayland, which the author calls a worst case for Tauri
- zgui was measured at commit 4903c1ad, not a release

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> Disclosure: I work on zgui, one of the frameworks tested here, and I wrote both the harness and all nine apps myself.
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Hover @ 3.5k
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Missed refreshes (144 Hz glide: 300 / 1k / 3k rows)
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> zgui 0.8 ms 1.7 ms 0.03 ms 0% / 0% / 0%
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Tauri + Solid 3.1 ms 4.3 ms 0.03 ms 25% / 28% / 26%
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> egui 4.0 ms 25.4 ms 0.72 ms 0% / 50% / 75%
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Page switch @ 3.5k (there / back)
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Search @ 33k: restore all
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> RAM added per row
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> zgui 24 / 26 ms 36 ms 239 ms ~79 KB
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Tauri + Solid 25 / 25 ms 28 ms 184 ms ~35 KB
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> egui 7 / 8 ms 2 ms 45 ms ~19 KB
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> sorting takes 16 ms in zgui, 26 ms in egui,
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> GPUI, and 186 ms in Tauri (as WebKit lays out a table over 100,000 pixels tall).
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> (Medians over 30–50 runs.
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> One Linux machine, one GPU vendor. Intel i9-13900K, RTX 3080 Ti,
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> my desktop is a worst case for Tauri
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Versions: zgui 4903c1ad, gpui-kit 0.11.0, gpui-fast 0.1.19, Freya
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> Dec 1, 2026
>
> — [blog.zortax.de/posts/benchmarking-gui-frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

> channel = "nightly-2026-04-16"
>
> — [github.com/zortax/gui-bench/blob/09e4a1f269d30d9da650fa128af7879998…](https://github.com/zortax/gui-bench/blob/09e4a1f269d30d9da650fa128af787999839e935/rust-toolchain.toml)

</details>
