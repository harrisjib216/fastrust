# OJ (React dev server and bundler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (embeds V8 through rusty_v8; compiler built on oxc)` · `MIT` · 🟢 active

> An experimental Vite replacement for React in Rust with embedded V8: up to about 2x faster starts and 2.5x to 6.6x less memory than default Vite, but Vite's bundled dev mode reloads faster.

| | |
|---|---|
| **Beats** | Vite 8.3.5 (Rolldown-based) in its default dev mode, with its experimental bundled dev mode (vite-fbm) also measured |
| **Claimed result** | Save-to-paint p50/p95 and memory, OJ vs Vite default dev vs vite-fbm. 1,000 components: cold start 466/558ms vs 641/648ms vs 317/356ms; warm start 321/327ms vs 600/606ms vs 317/323ms; reload 166/168ms vs 167/167ms vs 47/48ms; HMR 57/59ms vs 38/76ms vs 56/59ms; footprint 136MB vs 338MB vs 306MB. 10,000 components: cold start 2380/2395ms vs 4554/4559ms vs 1379/1381ms; warm start 1929/1942ms vs 4163/4185ms vs 1373/1378ms; reload 1431/1452ms vs 1383/1407ms vs 266/273ms; HMR 66/175ms vs 152/157ms vs 67/72ms; footprint 201MB vs 1331MB vs 1741MB. README summary: cold 1.4x at 1k to 1.9x at 10k, warm 1.9x to 2.2x, memory 2.5x less at 1k to 6.6x less at 10k against default dev. Production build: oj 697ms vs Vite 476ms (cache cleared), 523ms vs 479ms (primed) |
| **Workload** | Generated fanout-10 React component trees of 1,000, 5,000 and 10,000 components; Playwright measures save-to-paint for cold start, warm start, full reload and HMR edits, p50/p95 over 5 cold+warm restart cycles and 10 HMR edits. Memory is whole-process-tree RSS and macOS physical footprint. Production builds compared on the 10,000-component app, median of 7 interleaved runs. |
| **Metric** | time (dev-server start, reload and HMR latency) and memory |
| **Hardware** | Apple M5 Max |
| **OS** | macOS |
| **Toolchain** | rustc 1.99.1 (rust-toolchain.toml); release profile with lto = "fat", codegen-units = 1, opt-level "z" except opt-level 3 for the dev-loop crates; measured with oj 0.2.46 against Vite 8.3.5 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux glibc and musl x64/arm64, macOS x64/arm64, Windows MSVC x64/arm64 (the targets rusty_v8 ships prebuilt) |
| **Install** | Build from source with cargo (experimental; no stable release channel described) |
| **Links** | [repository](https://github.com/lovablelabs/oj) · [benchmark](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md) |

## Verdict

Against Vite's default dev server OJ starts 1.4x to 1.9x faster cold and 1.9x to 2.2x faster warm, and uses 2.5x to 6.6x less memory, on generated React apps of 1,000 to 10,000 components. But page reloads are level, HMR is slower than default Vite at 1,000 components, Vite's experimental bundled dev mode starts faster and reloads far faster than OJ, and oj build is slower than vite build (697 ms vs 476 ms cold cache). Memory is the clear win; speed depends on which Vite mode you compare with.

**Why tier A:** First-party, but the Playwright harness is in the repository's bench/ directory, the machine (Apple M5 Max), Vite and OJ versions are stated, the Rust toolchain is pinned in rust-toolchain.toml, and the results include Vite numbers where Vite wins.

## Use it when

- Many concurrent dev servers or builds (CI, agents, multi-tenant previews) where memory per instance is the cost that matters
- Large React apps on Vite's default dev mode, where cold and warm starts take seconds

## Skip it when

- You can use Vite's bundled dev mode: it started faster and reloaded 3x to 5x faster than OJ in the same benchmark
- Production builds: oj build was slower than vite build (697 ms vs 476 ms with a cold cache)
- Apps that depend on Vite plugins or frameworks other than React

## How it is fast

The dev server, resolver, CSS handling and an oxc-based JSX/React Refresh compiler run as native Rust in one process with V8 embedded for server rendering, instead of a Node process tree with plugins; that removes Node's start-up and per-module JavaScript transform cost and most of the memory held by the plugin pipeline.

## What it costs

- Experimental, with a much smaller ecosystem than Vite's plugins
- Embeds V8 through rusty_v8, so it only builds on targets with prebuilt V8 static libraries

## Problems with the evidence

- Synthetic generated component trees on one machine; real apps with CSS, assets and plugins are not in these tables
- Measured with oj 0.2.46; the repository is now at 0.5.7
- Memory methodology was revised after issue #202; forced-GC RSS is not compared because it can't be measured symmetrically, and forcing GC lowered Vite's RSS by roughly a third
- Default Vite was faster on HMR at 1,000 components (38 ms vs 57 ms p50)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Generated fanout-10 React component trees, measured save-to-paint with Playwright against Vite 8.3.5 (Rolldown-based) on an Apple M5 Max, in both its default dev mode (vite) and its experimental bundled dev mode (vite-fbm). p50/p95 over 5 cold+warm restart cycles and 10 HMR edits. Measured with oj 0.2.46.
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> | **oj** | **466/558ms** | **321/327ms** | **166/168ms** | **57/59ms** | **180MB** | **136MB** | | vite | 641/648ms | 600/606ms | 167/167ms | 38/76ms | 398MB | 338MB | | vite-fbm | 317/356ms | 317/323ms | 47/48ms | 56/59ms | 357MB | 306MB |
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> | **oj** | **2380/2395ms** | **1929/1942ms** | **1431/1452ms** | **66/175ms** | **684MB** | **201MB** | | vite | 4554/4559ms | 4163/4185ms | 1383/1407ms | 152/157ms | 1414MB | 1331MB | | vite-fbm | 1379/1381ms | 1373/1378ms | 266/273ms | 67/72ms | 1740MB | 1741MB |
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> **1,000 components (p50/p95):**
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> **10,000 components (p50/p95):**
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> Against Vite's default dev, oj starts faster at every size: cold 1.4x at 1k to 1.9x at 10k, warm 1.9x to 2.2x. Reload is level with it. Vite's experimental bundled dev starts faster than oj and reloads far faster, because it serves one bundle instead of thousands of modules.
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> from 2.5x less than default dev at 1k to 6.6x less at 10k, measured over whole process trees.
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> `oj build` is currently slower there: 697ms against Vite's 476ms with oj's cache cleared before each build, 523ms against 479ms primed (median of 7 interleaved runs).
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> forcing GC before measuring lowered vite's tree RSS by roughly a third in our runs
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/README.md)

> channel = "1.99.1"
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/rust-toolchain.toml)

> [profile.release] opt-level = "z" lto = "fat" codegen-units = 1
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/Cargo.toml)

> version = "0.5.7"
>
> — [github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a…](https://github.com/lovablelabs/oj/blob/29b007acaf0dd9b59ac956b8774ddfce6a8a405e/Cargo.toml)

</details>
