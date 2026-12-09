# Proa (compiled SSR components)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust web framework whose components compile to straight-line HTML writers; its maker's suite has it 13x to 58x ahead of MiniJinja and 47x to 91x ahead of React, but 1.1x to 4x ahead of Askama.

| | |
|---|---|
| **Beats** | Runtime-parsed template engines (MiniJinja 3.1.0 in Rust; Handlebars 4.7.8 on Bun) and React 19.2.4 server rendering on Bun 1.4.2; Askama 0.15.6 and Sailfish 0.10.2 are the compiled Rust templates in the same table |
| **Claimed result** | P50 render time and multiple of Proa, December 1, 2026 capture: component page Proa 0.001 ms, Askama 0.001 ms (1.31×), Sailfish 0.002 ms (1.96×), MiniJinja 0.056 ms (57.6×), Handlebars 0.027 ms (27.7×), React 0.089 ms (91.2×); 1,000-row table Proa 0.19 ms, Askama 0.76 ms (4.04×), Sailfish 0.65 ms (3.43×), MiniJinja 2.38 ms (12.7×), Handlebars 4.47 ms (23.7×), React 11.3 ms (60.1×); product grid Proa 0.010 ms, Askama 0.025 ms (2.41×), Sailfish 0.024 ms (2.34×), MiniJinja 0.18 ms (17.6×), Handlebars 0.22 ms (21.1×), React 0.48 ms (47.5×). Showcase pages vs Sailfish 1.08× to 1.43×. Component page in µs: Proa 0.976, Askama 1.274, MiniJinja 56.191, React 89.059 |
| **Workload** | Render-only SSR: the same prepared input objects are turned into fresh owned HTML for a component page (4 sections, 32 cards, 160 list items), a 1,000-row table (12 columns with escaping, formatting and branches) and a product grid (96 cards, 480 SVG stars), plus five showcase pages; template construction, routing, HTTP and hydration are excluded, and every adapter must pass a browser-DOM parity gate first. |
| **Metric** | time (P50 render latency per page) |
| **Hardware** | Intel Xeon 6985P-C @ 2.30GHz |
| **OS** | Linux |
| **Toolchain** | rustc 1.95.0 (2026-04-14) for Proa 0.4.0, Askama, Sailfish and MiniJinja; Bun 1.4.2 for React and Handlebars |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Any target Rust 1.98 supports for server rendering; an axum adapter; RSJS islands compile to browser JavaScript |
| **Install** | cargo add proa (Rust 1.98 or newer); cargo install proa-cli --locked for the CLI |
| **Links** | [repository](https://github.com/proa-labs/proa) · [documentation](https://proa.so/docs) · [benchmark](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md) |

## Verdict

In its maker's suite Proa renders the three canonical pages 12.7x to 57.6x faster than MiniJinja and 47.5x to 91.2x faster than React, which holds for the comparison it states. But against the compiled Rust templates a Rust team would actually weigh it against, the lead is 1.31x to 4.04x over Askama and 1.08x to 3.43x over Sailfish, those two emit 44,849 bytes for the component page to Proa's 25,108 because they keep authored whitespace, and the Proa row is a later refresh compared with peer rows that keep their original capture dates.

**Why tier A:** First-party (the suite is maintained by Proa Labs), but every adapter, pinned runtime version, raw sample table and DOM-parity check is in the public proa-benchmarks repository, with the CPU and rustc 1.95.0 stated.

## Use it when

- Server-rendered pages in Rust where you want components, streaming and small interactive islands instead of a JavaScript SSR stack
- Replacing runtime-parsed templates (Tera, MiniJinja, Handlebars) on hot rendering paths

## Skip it when

- You already use Askama or Sailfish and only need templates: the remaining gap is a few microseconds per page
- Templates must be edited without recompiling, which runtime engines allow

## How it is fast

The html_sync! macro checks the template at compile time, merges adjacent static markup into single writes and escapes only the dynamic slots, so rendering is a sequence of buffer appends with no template parse, virtual DOM or interpreter at run time; it also drops authored whitespace, so it writes fewer bytes than Askama or Sailfish for the same DOM.

## What it costs

- Templates are Rust code compiled into the binary: changing markup means a rebuild
- Requires Rust 1.98 or newer and a young, single-vendor framework (0.4)

## Problems with the evidence

- Benchmarks are run and published by Proa Labs; the README discloses this
- The Proa row is a 'PROA-only refresh'; peer rows keep their original capture dates, so the table mixes captures on the same machine
- Askama and Sailfish output 44,849 bytes for the component page against Proa's 25,108, so part of the gap is whitespace the others keep
- React and Handlebars run on Bun 1.4.2, not Node.js; render-only time excludes HTTP, which the suite reports separately

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> **December 1, 2026 · Intel(R) Xeon(R) 6985P-C CPU @ 2.30GHz · linux**
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> measured Proa rendering the component page 91.2× faster than React, the 1,000-row table 60.1× faster than React, and the product grid 47.5× faster than React.
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Proa | 0.001 ms · 1.00× | 0.19 ms · 1.00× | 0.010 ms · 1.00× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | React | 0.089 ms · 91.2× | 11.3 ms · 60.1× | 0.48 ms · 47.5× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Handlebars | 0.027 ms · 27.7× | 4.47 ms · 23.7× | 0.22 ms · 21.1× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Askama | 0.001 ms · 1.31× | 0.76 ms · 4.04× | 0.025 ms · 2.41× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | MiniJinja | 0.056 ms · 57.6× | 2.38 ms · 12.7× | 0.18 ms · 17.6× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Sailfish | 0.002 ms · 1.96× | 0.65 ms · 3.43× | 0.024 ms · 2.34× | 0.011 ms · 1.23× | 0.016 ms · 1.43× | 0.12 ms · 1.22× | 0.27 ms · 1.22× | 0.005 ms · 1.08× |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> In the PROA-only refresh, Proa has the lowest P50 on all three workloads, including against the retained Askama and Sailfish rows. Peer results retain their original capture date.
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> Both emit a 44,849-byte component page against Proa's 25,108 bytes because their templates keep authored whitespace.
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Component page | 4 sections, 32 cards, and 160 feature-list items | | 1,000-row table | 12 columns with escaping, formatting, branches, and variable-length lists | | Product grid | 96 product cards and 480 SVG stars |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Proa | Component page | 0.976 µs |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | React | Component page | 89.059 µs |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Askama | Component page | 1.274 µs |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | MiniJinja | Component page | 56.191 µs |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Proa | 0.4.0 @ 367cc10ae520cdf00c16cb38b4ca46d4ab23ebd5 / rustc 1.95.0 (59807616e 2026-04-14) |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | React | 19.2.4 / Bun 1.4.2 |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | Handlebars | 4.7.8 / Bun 1.4.2 |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> | MiniJinja | 3.1.0 / rustc 1.95.0 (59807616e 2026-04-14) |
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/docs/reports/scoreboard.md)

> Maintained by [Proa Labs](https://github.com/Proa-Labs), which develops Proa, one of the measured frameworks.
>
> — [github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7…](https://github.com/proa-labs/proa-benchmarks/blob/14dd3b698bfc44fe949fd45d7e4209a9ba3a2719/README.md)

> It requires Rust 1.98 or newer.
>
> — [github.com/proa-labs/proa/blob/c0f5160e52d68c4e77bf6de3f3dffcb564bc…](https://github.com/proa-labs/proa/blob/c0f5160e52d68c4e77bf6de3f3dffcb564bccadd/README.md)

</details>
