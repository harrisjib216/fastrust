# rsdom (jsdom fork with an html5ever core as a native addon or WebAssembly, against jsdom and happy-dom)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `JavaScript with a Rust core (html5ever) as a napi-rs addon or wasm32-wasip1 build` · `MIT` · 🟢 active

> Drop-in jsdom fork with an html5ever core (native or WebAssembly) and cached selectors and styles: 4.3x faster than jsdom and 3.7x than happy-dom over 47 scenarios.

| | |
|---|---|
| **Beats** | jsdom 30.1.2, the DOM behind Jest, Vitest and Testing Library, and happy-dom |
| **Claimed result** | Apple M4 (darwin arm64), Node.js v24.21.0, 2026-10-13, min of 10 runs, jsdom 30.1.2 / happy-dom / rsdom: large innerHTML parse 322 / 249 / 46.4 ms (6.94x / 5.36x); full jsdom parse 253 / 268 / 48.2 ms (5.24x / 5.56x); querySelector-many 866 / 218 / 73.8 ms (11.7x / 2.95x); computed style 1246 / 190 / 42.7 ms (29.2x / 4.46x); event delegation 952 / 14.6 / 10.3 ms (92.6x / 1.42x); React complex app 801 / 1184 / 521 ms (1.54x / 2.27x); getByRole on a page 1457 / 632 / 144 ms (10.1x / 4.40x); window per test 387 / 376 / 271 ms (1.43x / 1.39x). Geometric mean over 47 scenarios 4.29x / 3.70x |
| **Workload** | 47 scenarios: building and parsing documents and tables, selectors, events, inline and computed styles, React rendering with Testing Library, accessibility queries, web components, mutation observers, templates, forms, window startup, real pages and XML/SVG |
| **Metric** | time per scenario (min of up to 10 timed iterations after 3 warm-ups, fresh process per scenario); retained heap and peak RSS |
| **Hardware** | Apple M4 |
| **OS** | macOS (darwin arm64) |
| **Toolchain** | Node.js v24.21.0; jsdom 30.1.2; rsdom at 52e8fb48 with its napi-rs native addon |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-10-13 |
| **Platforms** | Node.js: prebuilt native addons where available, otherwise the WebAssembly (WASI) build |
| **Install** | npm install @rsdom/core |
| **Links** | [repository](https://github.com/sagiereder/rsdom) · [documentation](https://www.npmjs.com/package/@rsdom/core) · [benchmark](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md) |

## Verdict

Across 47 scenarios in fresh processes rsdom was 4.29x faster than jsdom 30.1.2 and 3.70x faster than happy-dom (geometric means), from 1.26x on window startup to 92.6x on event delegation, with less retained heap, while passing jsdom's test suite. The Rust part is HTML parsing (5-7x on parse scenarios); the largest gains come from JavaScript-side caches for selectors, styles and events. Only the native addon was benchmarked, not the WebAssembly fallback.

**Why tier A:** First-party, but the suite, its runner and per-scenario results are in the repository with the machine, OS, Node version, commit and date stated; every scenario runs in a fresh process.

## Use it when

- Jest or Vitest suites on jsdom spend their time in DOM parsing, selectors, getComputedStyle or Testing Library queries
- Server-side rendering or scraping on jsdom

## Skip it when

- Your platform has no prebuilt addon and you would run the WebAssembly fallback, which wasn't benchmarked
- Your tests are dominated by window startup or mutation observers, where gains are 1.3-1.9x

## How it is fast

HTML is parsed by a vendored html5ever patched for parse5 parity inside a napi-rs addon, which emits a compact instruction stream that JavaScript replays into ordinary jsdom nodes. On the JavaScript side, selectors are compiled and cached, stylesheet ASTs and cascade results are cached so getComputedStyle doesn't re-match every rule, live collections update incrementally, and event dispatch has a fast path for trees without shadow roots.

## What it costs

- A native addon (or a WASI module) where jsdom is pure JavaScript
- A fork that has to track jsdom releases

## Problems with the evidence

- Only the native addon is benchmarked; run.js refuses to report runs without it
- Much of the gain is from JavaScript-side caching rather than the Rust parser
- Single machine, first-party

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Measured 2026-10-13 on Apple M4 (darwin arm64), Node.js v24.21.0, rsdom at `52e8fb48`. Each number is the min of 10 timed iterations after 3 warmups, every scenario in a fresh process;
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> | **Large documents** | `large/innerHTML-parse` | 322 | 249 | 46.4 | 6.94x | 5.36x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `large/jsdom-full-parse` | 253 | 268 | 48.2 | 5.24x | 5.56x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `selectors/querySelector-many` | 866 | 218 | 73.8 | 11.7x | 2.95x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `style/computed-style` | 1246 | 190 | 42.7 | 29.2x | 4.46x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `events/many-targets-delegation` | 952 | 14.6 | 10.3 | 92.6x | 1.42x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `react/complex-app` | 801 | 1184 | 521 | 1.54x | 2.27x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> | **Accessibility queries and user-event** | `a11y/getByRole-page` | 1457 | 632 | 144 | 10.1x | 4.40x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> | **Window startup** | `startup/window-per-test` | 387 | 376 | 271 | 1.43x | 1.39x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | `startup/window-per-test-scripts` | 355 | 395 | 282 | 1.26x | 1.40x |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> |  | **Geometric mean** |  |  |  | **4.29x** | **3.70x** |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> rsdom is always benchmarked with its native addon; `run.js` refuses to report a run where the addon did not load.
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/BENCHMARKS.md)

> | **All** | **47** | **4.29x** | **3.70x** |
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/README.md)

> HTML is parsed by [html5ever](https://github.com/servo/html5ever), which is vendored and patched for exact parse5 parity, inside a napi-rs addon (`src/native/`).
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/README.md)

> otherwise as a WebAssembly build of the same crate (`@rsdom/core-wasm32-wasi`), which runs anywhere.
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/README.md)

> **CSS cascade caches.** Parsed stylesheet ASTs, declaration blocks and media query results are cached, so `getComputedStyle` no longer re-parses and re-matches every rule on every call.
>
> — [github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8…](https://github.com/sagiereder/rsdom/blob/dbb0b127af61f9ad60f8a31d2b940f90a8a37097/README.md)

</details>
