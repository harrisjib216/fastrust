# @visulima/tui

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Terminal UI frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `TypeScript, Rust` · `MIT` · 🟢 active

> Ink-compatible React TUI library; its 1.2x-2.3x faster mounts than Ink come from its TypeScript renderer, not the opt-in Rust diff engine.

| | |
|---|---|
| **Beats** | Ink (React for CLIs); the README table says Ink 6.8, the benchmark package pins ink 8.0.0 |
| **Claimed result** | Mount + render simple 3,221 vs 2,694 ops/s (1.2x), dashboard 1,659 vs 718 ops/s (2.3x); rerender simple 19,111 vs 25,743 ops/s (0.74x, slower). None of these runs uses the Rust renderer |
| **Workload** | Mount, first paint and unmount of a two-line component and an 80x24 bordered three-panel dashboard; rerender of a counter line; output to an 80x24 PassThrough stream |
| **Metric** | operations per second (vitest bench, production build) |
| **Toolchain** | vitest bench; @visulima/tui production build; ink 8.0.0 and @jrichman/ink 7.1.0 as installed by the bench package |
| **Last commit** | 2026-11-20 |
| **Platforms** | Node.js; optional napi-rs binding packages for macOS, Linux (glibc and musl) and Windows on x64 and arm64 |
| **Install** | npm install @visulima/tui |
| **Links** | [repository](https://github.com/visulima/vis) · [documentation](https://www.npmjs.com/package/@visulima/tui) · [benchmark](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/__bench__/render.bench.ts) |

## Verdict

The mount speedups over Ink are real in the project's own table (1.2x simple, 2.3x dashboard) and it is 0.74x on rerender, but they say nothing about Rust: the Rust cell-diff renderer is opt-in (useNativeRenderer defaults to false) and is used only on a TTY, while the benchmark renders into a PassThrough stream without that option. The measured path is TypeScript plus yoga-layout, the same layout engine Ink uses.

**Why tier C:** First-party vitest bench in the repository; no hardware, Node.js version or date beside the README table, and the table names a different Ink version from the one the bench installs.

## Use it when

- You have an Ink app with heavy first renders (dashboards, bordered panels) and want a drop-in API
- You can try useNativeRenderer on a real terminal and measure it yourself

## Skip it when

- Your app mostly rerenders small components: the project measures it at 0.74x Ink's speed there
- You chose it for the Rust engine: nothing published measures that path

## How it is fast

The Ink-compatible path is a rewritten TypeScript reconciler and output pipeline on yoga-layout. The optional Rust part (crossterm, about 900 lines) keeps a front buffer of cells and emits only the ANSI sequences for cells that changed, which can cut terminal writes on a real TTY.

## What it costs

- Optional native binaries add install surface for a feature the defaults do not use
- Layout still runs in yoga-layout (WebAssembly), as in Ink

## Problems with the evidence

- useNativeRenderer is off by default and applies only to TTY output; the benchmark uses neither
- The README table names Ink 6.8 while the bench package pins ink 8.0.0, so the table may be from an older run
- The feature list says 1.3-2.3x on mount; the table shows 1.2x for the simple case
- No hardware, Node.js version or run date is given

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Mount + render (simple)    |   3,221 ops/s |  2,694 ops/s | **1.2x faster** | | Mount + render (dashboard) |   1,659 ops/s |    718 ops/s | **2.3x faster** | | Rerender (simple)          |  19,111 ops/s | 25,743 ops/s |           0.74x |
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/README.md)

> | Scenario                   | @visulima/tui |      Ink 6.8 |         Speedup |
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/README.md)

> - **Faster than Ink** on mount (1.3-2.3x), competitive on rerender
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/README.md)

> Applies to interactive output on a TTY, on the alternate screen or inline. Non-TTY, screen-reader and debug output,      * and setups where native bindings are not available, use string-based rendering.      * @default false      */     useNativeRenderer?: boolean;
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/src/ink/render.ts)

> const renderOptions = { exitOnCtrlC: false, patchConsole: false };
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/__bench__/render.bench.ts)

> const stream = new PassThrough() as NodeJS.WriteStream;
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/__bench__/render.bench.ts)

> "ink": "8.0.0",
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/__bench__/package.json)

> import Yoga from "yoga-layout";
>
> — [github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56d…](https://github.com/visulima/vis/blob/7ff7181195f80c8a0d900f78a493d7b66ba56dd9/packages/terminal/tui/src/react/layout.ts)

</details>
