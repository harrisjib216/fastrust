# svelte-rs (Svelte 5 compiler in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (built on OXC), shipped to Node as an npm package` · `MIT` · 🟢 active

> Rust port of the Svelte 5 compiler with byte-exact output: about 9x faster than svelte/compiler on two production codebases.

| | |
|---|---|
| **Beats** | svelte/compiler from svelte@5.56.4, the official Svelte 5 compiler (JavaScript), run serially one file at a time; rsvelte (another Rust port) as a second comparison |
| **Claimed result** | Project A (7,910 files), client mode: svelte 1995.2 ms vs svelte-rs 221.7 ms (9.00×), rsvelte native 820.2 ms; project B (10,093 files), ssr: 2677.5 ms vs 263.3 ms (10.17×); 3.70× to 4.85× over rsvelte's native binding |
| **Workload** | Compile every .svelte file of two anonymized real-world codebases (12.0 MB and 14.4 MB), single-threaded, one file at a time, in client, client-dev, ssr and ssr-dev modes; median of 5 runs. |
| **Metric** | whole-corpus compile wall time (median of 5 runs) |
| **Hardware** | Apple Silicon (macOS arm64) |
| **OS** | macOS |
| **Measured** | 2026-07-27 |
| **Last commit** | 2026-09-26 |
| **Platforms** | Node.js via a native binding; WebAssembly playground |
| **Install** | npm i -D @mrwaip/svelte-rs (or the @mrwaip/vite-plugin-svelte fork) |
| **Links** | [repository](https://github.com/mrwaip/svelte-rs) · [documentation](https://www.npmjs.com/package/@mrwaip/svelte-rs) · [benchmark](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md) |

## Verdict

On two production codebases svelte-rs compiled every .svelte file 8.6-10.2x faster than svelte/compiler in each of the four modes (client, client-dev, ssr, ssr-dev), with byte-exact output checked on about 3,000 cases. The corpora are closed-source, so the headline is not reproducible, but the gap is large and consistent.

**Why tier C:** First-party. The harness (just bench-compare) is public, but the two headline corpora are closed-source and the hardware is given only as Apple Silicon; no rustc version or flags.

## Use it when

- Builds with thousands of .svelte files where compile time dominates
- You can pin svelte 5.56.4 semantics

## Skip it when

- You need Svelte releases newer than 5.56.4: the project is paused and pinned
- Small apps where Vite start-up dominates the build

## How it is fast

Parses and transforms components with the OXC Rust toolchain instead of the JavaScript parser and AST passes of svelte/compiler, so each compile avoids JIT warm-up and garbage collection.

## What it costs

- Pinned to one Svelte version; upstream fixes need porting

## Problems with the evidence

- Headline corpora are closed-source; only the repo fixture corpus is reproducible
- The author paused the project and stopped publishing new npm versions
- rsvelte comparison uses its serial compile, not its parallel compileBatch

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Drop-in replacement for `svelte/compiler` (pinned to **svelte@5.56.4**) — same JS output, ~9× faster.
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> | **A** — 7,910 files, 12.0 MB | client | 1995.2 ms | 221.7 ms | 820.2 ms | 1334.3 ms | **9.00×** | **3.70×** | **6.02×** |
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> | **B** — 10,093 files, 14.4 MB | client | 2831.3 ms | 313.3 ms | 1507.7 ms | 2395.2 ms | **9.04×** | **4.81×** | **7.64×** |
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> | | client-dev | 3050.4 ms | 335.8 ms | 1628.4 ms | n/a | **9.08×** | **4.85×** | n/a |
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> | | ssr | 2677.5 ms | 263.3 ms | 1068.4 ms | 1603.5 ms | **10.17×** | **4.06×** | **6.09×** |
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> Median of 5 runs, measured 2026-07-27 via `just bench-compare <dir>` on Apple Silicon (macOS arm64), against **svelte@5.56.4**
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> Both projects are closed-source, so these runs are not reproducible from this repository
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

> **svelte-rs is on pause.** I'm not actively working on it right now and won't be publishing new versions to npm.
>
> — [github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e…](https://github.com/MrWaip/svelte-rs/blob/255ad61fccec996362c68e7d45150dcf1e5bf707/README.md)

</details>
