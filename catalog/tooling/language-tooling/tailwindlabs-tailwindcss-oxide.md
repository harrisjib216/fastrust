# Tailwind CSS v4 engine (Oxide scanner in Rust, with Lightning CSS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust and TypeScript` · `MIT` · 🟢 active

> Tailwind CSS v4's rewritten engine, with its source scanner (Oxide) in Rust and Lightning CSS for transforms; 3.78x faster full builds than v3.4 in Tailwind's own table, not the 5x of the headline.

| | |
|---|---|
| **Beats** | Tailwind CSS v3.4, whose engine is JavaScript on PostCSS |
| **Claimed result** | Median build times on Catalyst, v3.4 vs v4.0: Full build 378ms 100ms 3.78x; Incremental rebuild with new CSS 44ms 5ms 8.8x; Incremental rebuild with no new CSS 35ms 192µs 182x. Headline: full builds are up to 5x faster, and incremental builds are over 100x faster. v4 alpha (March 2024): Up to 10x faster, the Tailwind CSS website in 105ms instead of 960ms and Catalyst in 55ms instead of 341ms; its own CSS parser over 2x as fast as PostCSS |
| **Workload** | Generating the CSS for Tailwind Labs' Catalyst UI kit (and, in the alpha post, the tailwindcss.com website): a full build, and incremental rebuilds after a source change with and without new utility classes |
| **Metric** | median build time |
| **Toolchain** | Tailwind CSS v3.4 vs v4.0 |
| **Measured** | 2025-01-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | npm packages (tailwindcss, @tailwindcss/vite, @tailwindcss/postcss, @tailwindcss/cli) with prebuilt Oxide binaries for Linux, macOS, Windows, FreeBSD and Android, plus a WebAssembly fallback |
| **Install** | npm install tailwindcss @tailwindcss/vite (or @tailwindcss/postcss or @tailwindcss/cli) |
| **Links** | [repository](https://github.com/tailwindlabs/tailwindcss) · [documentation](https://tailwindcss.com/blog/tailwindcss-v4) · [benchmark](https://tailwindcss.com/blog/tailwindcss-v4) |

## Verdict

The v4.0 announcement (January 2025) headlines full builds up to 5x faster and incremental builds over 100x faster, but its own table for the Catalyst UI kit shows 3.78x for a full build (378ms to 100ms), 8.8x for an incremental rebuild that adds CSS, and 182x only for rebuilds that need no new CSS, where v4 mostly skips work. The March 2024 alpha post had claimed up to 10x (960ms to 105ms on the Tailwind website). All numbers are Tailwind's own, with no hardware or harness, and only part of the engine is Rust.

**Why tier C:** First-party blog posts from Tailwind Labs giving medians on their own projects, with no machine, Node.js version or benchmark code.

## Use it when

- Upgrading a Tailwind v3 project, where builds get faster as a side effect of the upgrade
- Watch mode in large projects, where most edits reuse classes already generated

## Skip it when

- You need v3's JavaScript configuration and plugin behaviour unchanged; v4 moves configuration into CSS and drops some v3 features
- You must support older browsers: v4 targets modern browsers with cascade layers and @property

## How it is fast

The Oxide crate walks the project and extracts candidate class names from source files in parallel with rayon, using hand-written byte-level extractors instead of v3's regular expressions in JavaScript. The core that turns candidates into CSS stays in TypeScript but uses a purpose-built CSS parser and data structures instead of PostCSS (over 2x faster, by the alpha post), and Lightning CSS handles nesting, prefixes and minification. Incremental rebuilds cache generated utilities, so a change that introduces no new class does almost no work, which is where the 182x figure comes from.

## What it costs

- Native binaries per platform for the scanner and Lightning CSS, with a WebAssembly fallback
- Breaking changes from v3 in configuration and some utilities

## Problems with the evidence

- First-party numbers with no hardware, harness or run count stated
- The headline ('up to 5x', 'over 100x') exceeds the published table for full builds (3.78x) and for rebuilds that add CSS (8.8x)
- The alpha and final posts disagree for the same project: Catalyst 341ms to 55ms (6.2x) in March 2024, 378ms to 100ms (3.78x) in January 2025 (derived from page data)
- The speed-up comes from a rewrite of the whole engine, much of it still TypeScript, so it is not a Rust-versus-JavaScript comparison of the same algorithm

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> New high-performance engine — where full builds are up to 5x faster, and incremental builds are over 100x faster — and measured in microseconds.
>
> — [tailwindcss.com/blog/tailwindcss-v4](https://tailwindcss.com/blog/tailwindcss-v4)

> When benchmarking it on our own projects, we've found full rebuilds to be over 3.5x faster, and incremental builds to be over 8x faster.
>
> — [tailwindcss.com/blog/tailwindcss-v4](https://tailwindcss.com/blog/tailwindcss-v4)

> v3.4 v4.0 Improvement Full build 378ms 100ms 3.78x Incremental rebuild with new CSS 44ms 5ms 8.8x Incremental rebuild with no new CSS 35ms 192µs 182x
>
> — [tailwindcss.com/blog/tailwindcss-v4](https://tailwindcss.com/blog/tailwindcss-v4)

> January 22, 2025
>
> — [tailwindcss.com/blog/tailwindcss-v4](https://tailwindcss.com/blog/tailwindcss-v4)

> Up to 10x faster — we can do a full build of the Tailwind CSS website in 105ms instead of 960ms, or our Catalyst UI kit in 55ms instead of 341ms.
>
> — [tailwindcss.com/blog/tailwindcss-v4-alpha](https://tailwindcss.com/blog/tailwindcss-v4-alpha)

> Rust where it counts — we've migrated some of the most expensive and parallelizable parts of the framework to Rust, while keeping the core of the framework in TypeScript for extensibility.
>
> — [tailwindcss.com/blog/tailwindcss-v4-alpha](https://tailwindcss.com/blog/tailwindcss-v4-alpha)

> making parsing over 2x as fast for us as it was with PostCSS.
>
> — [tailwindcss.com/blog/tailwindcss-v4-alpha](https://tailwindcss.com/blog/tailwindcss-v4-alpha)

> March 6, 2024
>
> — [tailwindcss.com/blog/tailwindcss-v4-alpha](https://tailwindcss.com/blog/tailwindcss-v4-alpha)

> name = "tailwindcss-oxide"
>
> — [github.com/tailwindlabs/tailwindcss/blob/ca814191bda1d89d736dd67e66…](https://github.com/tailwindlabs/tailwindcss/blob/ca814191bda1d89d736dd67e66df3cf04832e9d1/crates/oxide/Cargo.toml)

> rayon = "1.10.0"
>
> — [github.com/tailwindlabs/tailwindcss/blob/ca814191bda1d89d736dd67e66…](https://github.com/tailwindlabs/tailwindcss/blob/ca814191bda1d89d736dd67e66df3cf04832e9d1/crates/oxide/Cargo.toml)

</details>
