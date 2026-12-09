# h3o (H3 geospatial indexing for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> R bindings to the pure-Rust h3o implementation of Uber's H3; README benchmarks run 4.8x to 34x faster than h3jsr's V8-hosted h3-js.

| | |
|---|---|
| **Beats** | h3jsr, the CRAN H3 package, which runs Uber's h3-js JavaScript build inside the V8 engine |
| **Claimed result** | Median times, h3o vs h3jsr: cells to polygons 476.6µs vs 8.62ms; polygons to cells 5.19ms vs 29.83ms; points to cells 120.4µs vs 3.24ms; edges 514.2µs vs 2.47ms; edge endpoints 20.7µs vs 701.3µs (about 4.8x to 34x, derived from page data) |
| **Workload** | 100 random points over western Europe indexed at H3 resolution 3 and 5, the resulting cells turned into polygons and edges, and the 100 North Carolina counties from sf's nc.gpkg polyfilled at resolution 5 |
| **Metric** | median time per call (bench::mark) |
| **Toolchain** | h3o crate 0.11.1 through extendr; h3jsr and V8 versions not stated |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any platform CRAN builds R packages for (needs a Rust toolchain to build from source); no V8 or H3 C library needed |
| **Install** | install.packages("h3o") |
| **Links** | [repository](https://github.com/extendr/h3o) · [documentation](https://extendr.rs/h3o/) · [benchmark](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md) |

## Verdict

The README's bench::mark runs have h3o ahead of h3jsr on all five operations, by roughly 4.8x to 34x in median time: cells to polygons 476.6µs vs 8.62ms, polygons to cells 5.19ms vs 29.83ms, points to cells 120.4µs vs 3.24ms, edges 514.2µs vs 2.47ms, and edge endpoints 20.7µs vs 701.3µs (ratios derived from page data). The inputs are small (100 random points and their cells, North Carolina's 100 counties), so per-call overhead of shuttling data into V8 as strings and GeoJSON is a large share of h3jsr's time; the gap says more about that bridge than about H3 itself.

**Why tier C:** First-party README output with the code inline; no hardware, R, V8 or package versions stated, and inputs of 100 features.

## Use it when

- Indexing points or polygons to H3 cells inside an sf or tidyverse workflow
- You want H3 without installing V8/libnode or Uber's C library

## Skip it when

- You need an H3 function the package does not expose; h3jsr wraps the full h3-js API
- You already use DuckDB's or another engine's H3 extension for bulk work outside R

## How it is fast

h3o stores cells as 64-bit integers in a vctrs vector and calls the h3o crate directly from R through extendr, returning sf geometries without an intermediate format. h3jsr passes H3 addresses as strings and geometries as GeoJSON into a V8 JavaScript context running h3-js, then parses the results back, which costs time and memory on every call.

## What it costs

- Smaller API surface than h3jsr
- Building from source needs Cargo

## Problems with the evidence

- Inputs are 100 points and 100 counties; no large-input runs are published
- No machine, R or V8 version stated, and the README does not date its runs
- Several comparisons use check = FALSE, so output equivalence (including polyfill containment mode: h3o is called with 'centroid') is not asserted

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> uses [extendr](https://extendr.rs/) to wrap the eponymous [h3o Rust crate](https://crates.io/crates/h3o), which offers a pure Rust implementation of H3, so no linking to Uber’s H3 C library.
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> x = runif(100, -5, 10),
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> #> 1 h3o         441.5µs  476.6µs     1982.    9.85KB     14.6 #> 2 h3jsr        8.16ms   8.62ms      113.    2.67MB     93.0
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> #> 1 h3o          4.88ms   5.19ms     190.     22.3KB    11.2  #> 2 h3jsr       27.85ms  29.83ms      32.8   753.9KB     2.05
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> #> 1 h3o         103.2µs  120.4µs     7358.      848B    11.4  #> 2 h3jsr        2.69ms   3.24ms      303.     989KB     8.67
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> #> 1 h3o         358.5µs  514.2µs     1649.      848B     13.1 #> 2 h3jsr         1.6ms   2.47ms      408.    67.9KB     18.4
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> #> 1 h3o          14.6µs   20.7µs    44330.    7.86KB     13.3 #> 2 h3jsr       622.3µs  701.3µs     1311.   19.82KB     15.6
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> h3o = sfc_to_cells(nc, 5, "centroid"),
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/README.md)

> h3o = { version = "0.11.1", features = ["geo"] }
>
> — [github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac9…](https://github.com/extendr/h3o/blob/ca8c84c4d4d06e92fc7bf9462edbea3b633aac90/src/rust/Cargo.toml)

> Provides access to Uber's H3 library for geospatial indexing via its JavaScript transpile 'h3-js'
>
> — [cran.r-project.org/package=h3jsr](https://cran.r-project.org/package=h3jsr)

</details>
