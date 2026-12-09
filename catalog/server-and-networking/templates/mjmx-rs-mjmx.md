# mjmx (Rust port of MJML email rendering, against mjml 5.4.0 and 4.18.0 on Node and the mrml Rust port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust MJML renderer reproducing mjml 5.4.0 byte for byte, ~32x faster than mjml in-process natively; the npm build today is WebAssembly and the project is pre-production.

| | |
|---|---|
| **Beats** | mjml 5.4.0 (and 4.18.0), the reference JavaScript MJML-to-HTML renderer, run in Node |
| **Claimed result** | 81-85 MJML fixtures, warm, 200 iterations: mjmx 10.6 µs per render (94,432 renders/sec) against mjml 5.4.0's 330.1 µs (3,030/sec) and mjml 4.18.0's 344.0 µs; README: ~32× faster than mjml 5.4.0 and ~1.6× faster than mrml (17.2 µs) |
| **Workload** | Rendering the repository's MJML fixtures to HTML, warm and in-process, excluding process startup |
| **Metric** | microseconds per render (single run) |
| **Hardware** | not stated |
| **Toolchain** | Rust release build with LTO (native, not the published WebAssembly package); mjml 4.18.0 and 5.4.0 on Node.js (version not stated); mrml 6.0.1 |
| **Measured** | 2026-07-29 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Rust (git dependency) and CLI; npm package is WebAssembly for Node, bundlers and browsers; native Node package not yet published |
| **Install** | npm install @mjmx-rs/mjmx |
| **Links** | [repository](https://github.com/mjmx-rs/mjmx) · [documentation](https://www.npmjs.com/package/@mjmx-rs/mjmx) · [benchmark](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md) |

## Verdict

The live-generated table supports '~32× faster than mjml 5.4.0' for the Rust library timed in-process (10.6 µs against 330.1 µs per render) and ~1.6x over mrml. But the README calls it a single run on an unnamed machine, 'directional, not paper-grade', the only npm package today is the WebAssembly build (the faster native Node package is unpublished), and the project says it is not yet recommended for production.

**Why tier C:** Benchmark harness committed (benches/perf) with pinned mjml versions and 200 iterations, but no hardware, OS or Node.js version, and a single run.

## Use it when

- You render large volumes of MJML email templates and can use the Rust crate or CLI
- You need byte-identical output to mjml 5.4.0 or 4.18.0

## Skip it when

- You need production stability now: the README says it is not yet recommended
- You use it from Node and expect the native speed: only the WebAssembly package is published

## How it is fast

MJML is parsed and lowered to HTML in a compiler-style Rust pipeline (parse, semantic analysis, codegen) instead of mjml's JavaScript component tree, which also pulls in HTML beautifying and async rendering in 5.x.

## What it costs

- Work in progress; APIs may change

## Problems with the evidence

- Single run on an unstated machine, which the README itself calls directional
- The table measures the native Rust build, not the published WebAssembly package
- No published crate or tagged release: depend by git commit

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Rust port of [MJML](https://github.com/mjmlio/mjml), built as an oxc-style compiler toolchain (parse → semantic → codegen → lint), rendering MJML to responsive HTML email.
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> Not yet recommended for > production use.
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> **JavaScript** — `@mjmx-rs/mjmx` (WebAssembly; runs in Node, bundlers and browsers):
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> `@mjmx-rs/node` (native, faster) is not published yet
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> Warm in-process render, MJML fixtures, 200 iterations, release build (LTO).
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> | **mjmx** | 5.4.0 / 4.18.0 | Rust | **10.6** | **94,432** | 1.000× | | [mrml](https://github.com/jdrouet/mrml) | 6.0.1 | Rust | 17.2 | 58,062 | 0.615× | | [mjml](https://github.com/mjmlio/mjml) | 4.18.0 | JS (Node) | 344.0 | 2,907 | 0.031× | | [mjml](https://github.com/mjmlio/mjml) | 5.4.0 | JS (Node) | 330.1 | 3,030 | 0.032× |
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> mjmx renders **~32× faster than mjml 5.4.0** and **~1.6× faster than mrml**. Rust engines were timed on the 81 fixtures both render (mrml fails 4); both mjml lines render all 85.
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> Single machine, single run — directional, not paper-grade.
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> every V5 behaviour is verified byte-for-byte against real `mjml@5.4.0` output.
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/README.md)

> pins both   releases as npm aliases (`mjml418`, `mjml540`)
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/benches/perf/README.md)

> license = "MIT"
>
> — [github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618…](https://github.com/mjmx-rs/mjmx/blob/11348316b8c48963b50a59b04e3efac6578618c6/Cargo.toml)

</details>
