# Table RS (WASM data table for Yew, Dioxus and Leptos)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust compiled to WebAssembly` · `MIT` · 🟢 active

> Paginated table component for Rust WASM frontends; its 5x-faster-than-TanStack claim compares a 50-row page with a virtualized million-row React table, without published runs.

| | |
|---|---|
| **Beats** | TanStack Table 8 (React 19, Next.js 15.3) with TanStack Virtual |
| **Claimed result** | 1M rows: page load ~10 seconds (TanStack) vs ~2 seconds (Table RS); heap >3 GB vs ~1.1 GB; sorting 2-4s vs sub-1s; Lighthouse performance 49/100 vs 60/100; first contentful paint 4-5s vs ~1.1s |
| **Workload** | Generate and display a 1,000,000-row table in the browser, then sort and search it |
| **Metric** | page load time, heap size, sort time, Lighthouse score |
| **Measured** | 2025-04-29 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Browsers, through Yew, Dioxus or Leptos |
| **Install** | cargo add table-rs --features yew (or dio, lep) |
| **Links** | [repository](https://github.com/opensass/table-rs) · [documentation](https://docs.rs/table-rs) · [benchmark](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5) |

## Verdict

The article's 1-million-row comparison (about 2 s vs about 10 s page load, about 1.1 GB vs over 3 GB of heap, sorting under 1 s vs 2-4 s, Lighthouse 60 vs 49) gives approximate figures with no run count, browser, machine or build mode, and the bench apps in the repository record no results. The two apps also do different work: the Table RS page shows 50 rows per page, while the React page scrolls all rows through a virtualizer and keeps sorting and filtering state in React. The 'WASM outperforms JS' conclusion is not supported by a like-for-like measurement.

**Why tier D:** First-party blog with rounded numbers and qualitative ratings; bench code is public but no results or environment are published.

## Use it when

- You already build the frontend in Yew, Dioxus or Leptos and want a ready-made sortable, paginated table

## Skip it when

- You are choosing between React and WASM on performance grounds: the published comparison is not like-for-like
- You need infinite scrolling over all rows rather than pages

## How it is fast

Rows live in Rust memory and only the current page (50 rows in the bench) is rendered to the DOM; filtering and sorting run in compiled WebAssembly.

## What it costs

- Ties the table to a Rust WASM frontend framework

## Problems with the evidence

- Approximate figures with no method, browser, machine or build mode
- Different UI models in the two bench apps (pagination vs virtual scroll)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Page Load Time (1M rows) ~10 seconds ~2 seconds
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> Memory Heap Usage >3 GB (heap overflow!) ~1.1 GB
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> Sorting Performance 2-4s for large columns Sub-1s
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> Lighthouse Performance Score 49/100 60/100 (with 1M rows!)
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> First Contentful Paint 4-5s ~1.1s
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> Posted on Apr 29, 2025
>
> — [dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5](https://dev.to/wiseai/table-rs-why-wasm-outperforms-js-at-scale-23d5)

> let rows = (1..=1_000_000)
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/yew/src/pages/landing.rs)

> page_size={50}
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/yew/src/pages/landing.rs)

> import { useVirtualizer } from "@tanstack/react-virtual";
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/next-js/app/page.js)

> const generateData = (count = 1_000_000) => {
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/next-js/app/page.js)

> "@tanstack/react-table": "^8.21.3"
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/next-js/package.json)

> "next": "15.3.1"
>
> — [github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe4…](https://github.com/opensass/table-rs/blob/9f8b7284124af468dc6b5b14ec1374fe43fe7881/bench/next-js/package.json)

</details>
