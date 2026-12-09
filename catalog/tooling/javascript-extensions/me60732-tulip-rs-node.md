# tulip-rs-node (napi-rs bindings for the tulip_rs technical-analysis library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (tulip_rs, SIMD) with napi-rs bindings and a TypeScript API` · `MIT` · 🟢 active

> Native Rust technical indicators for Node.js, measured at a median 46-57x faster than technicalindicators and 4.5-6.6x faster than indicatorts per call.

| | |
|---|---|
| **Beats** | technicalindicators 3.x, the usual pure-JavaScript technical-analysis package; also indicatorts 2.x (pure TypeScript) |
| **Claimed result** | README: '~46× faster than technicalindicators (median across 41 indicators), up to 403× (wma)', '~4.5× faster than indicatorts', candlestick scan '2.9 ms vs 107 ms ... 36.83× faster'. Docs table: 'Median speedup: 56.71x vs technicalindicators', 'Median speedup: 6.62x vs indicatorts'; wma 370.83x, bbands 318.96x, rsi 120.13x, sma 61.76x, ema 19.06x vs technicalindicators; cci 0.78x vs indicatorts. |
| **Workload** | Per-indicator calls on daily OHLCV series of about 6,705 bars (4 symbols from the project's PostgreSQL fixture), averaged over 4 option sets, timing tulip_rs_node through napi against technicalindicators and indicatorts in Node.js. |
| **Metric** | time per call (ns, lower is better) |
| **Toolchain** | Rust nightly-2026-08-30; release profile thin LTO, codegen-units 4 |
| **Last commit** | 2026-09-24 |
| **Platforms** | Node.js 18+ on x86_64 Linux and macOS (x86_64, arm64) |
| **Install** | npm install tulip-rs-node |
| **Links** | [repository](https://github.com/me60732/tulip-rs-node) · [documentation](https://www.npmjs.com/package/tulip-rs-node) · [benchmark](https://me60732.github.io/tulip_rs/benchmarks/standard/node/) |

## Verdict

The project's Node benchmark table shows large per-indicator wins over technicalindicators (median 56.71x, from 17.49x for psar to 370.83x for wma) and smaller ones over the faster indicatorts (median 6.62x, with cci slower at 0.78x). The README quotes an earlier run with lower figures (~46x and ~4.5x medians, 36.83x for candlestick scanning), so the exact multiple moves between runs, but the direction and order of magnitude are consistent.

**Why tier C:** First-party; the bench package is in the repository and the per-indicator table is published, but no hardware, Node version or run date is stated, and the two published runs disagree on the medians.

## Use it when

- You compute indicators over full price series in Node.js
- You process several assets or parameter sets at once (SIMD batch APIs)

## Skip it when

- You call indicators per tick on tiny inputs, where the 4-25 µs per-call overhead dominates (use its streaming state API or batch calls)
- You need a platform without a build (Windows, Linux arm64) or cannot build with a pinned nightly Rust

## How it is fast

Indicators run as tight Rust loops (with optional SIMD across several assets or parameter sets) over a Float64Array handed across napi, instead of technicalindicators' object-heavy per-bar JavaScript; the boundary adds a fixed 4-25 µs per call.

## What it costs

- Native addon built with a pinned nightly toolchain
- Numeric arrays only; results must be copied back into JavaScript

## Problems with the evidence

- No hardware, Node version or date published for either run
- README and docs medians differ (46x vs 56.71x; 4.5x vs 6.62x)
- indicatorts is much closer than technicalindicators and beats it on cci

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **~46×** faster than `technicalindicators` (median across 41 indicators),   up to **403×** (`wma`) - **~4.5×** faster than `indicatorts` (pure TypeScript) - Candlestick pattern scanning (81 patterns, single pass): **2.9 ms** vs   **107 ms** with `technicalindicators` — **36.83×** faster
>
> — [github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb4…](https://github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb404c3f41f727/README.md)

> Median speedup: 56.71x vs technicalindicators Median speedup: 6.62x vs indicatorts
>
> — [me60732.github.io/tulip_rs/benchmarks/standard/node/](https://me60732.github.io/tulip_rs/benchmarks/standard/node/)

> wma 370.83x bbands 318.96x
>
> — [me60732.github.io/tulip_rs/benchmarks/standard/node/](https://me60732.github.io/tulip_rs/benchmarks/standard/node/)

> rsi 7,704 925,453 106,422 120.13x 13.81x sma 7,236 446,865 11,484 61.76x 1.59x
>
> — [me60732.github.io/tulip_rs/benchmarks/standard/node/](https://me60732.github.io/tulip_rs/benchmarks/standard/node/)

> ema 7,776 148,191 20,066 19.06x 2.58x
>
> — [me60732.github.io/tulip_rs/benchmarks/standard/node/](https://me60732.github.io/tulip_rs/benchmarks/standard/node/)

> cci 85,143 4,828,772 66,237 56.71x 0.78x
>
> — [me60732.github.io/tulip_rs/benchmarks/standard/node/](https://me60732.github.io/tulip_rs/benchmarks/standard/node/)

> channel = "nightly-2026-08-30"
>
> — [github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb4…](https://github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb404c3f41f727/rust-toolchain.toml)

> "technicalindicators": "^3.1.0",     "indicatorts": "^2.2.2",
>
> — [github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb4…](https://github.com/me60732/tulip-rs-node/blob/4482551b1102235a2bdc5a8d9dfb404c3f41f727/bench/package.json)

</details>
