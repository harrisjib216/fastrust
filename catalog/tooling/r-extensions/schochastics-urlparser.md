# urlparser (WHATWG URL parsing for R via the url crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (extendr, url crate) with R wrappers` · `MIT` · 🟡 stale

> A small R wrapper around Rust's url crate that parsed 100,000 URLs 2.4x faster than adaR in one README benchmark.

| | |
|---|---|
| **Beats** | adaR, the R binding of the C++ ada URL parser |
| **Claimed result** | Median: adaR::ada_url_parse 293ms vs urlparser::rs_url_parse 123ms (about 2.4x, derived from page data); memory 29.6MB vs 8.28MB |
| **Workload** | Parsing the ada url-various-datasets top100 list (about 100,000 URLs) into a data frame of components |
| **Metric** | median time and memory allocated (bench::mark) |
| **Toolchain** | urlparser 0.1.1 (extendr, url 2.5.4), rustc >= 1.84 |
| **Last commit** | 2025-02-02 |
| **Platforms** | R from GitHub or r-universe (needs Cargo and rustc >= 1.84) |
| **Install** | pak::pak("schochastics/urlparser") |
| **Links** | [repository](https://github.com/schochastics/urlparser) · [benchmark](https://github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed46a04e889b06d/README.md) |

## Verdict

In the README's single bench::mark run on the ada top100 dataset (about 100,000 URLs), rs_url_parse took 123 ms against 293 ms for adaR::ada_url_parse, about 2.4x faster (derived from page data), and allocated 8.28MB vs 29.6MB. Since ada itself is generally the faster parser outside R, the gap most likely comes from how each package builds its R data frame rather than from Rust parsing.

**Why tier C:** First-party, one bench::mark run in the README with the code shown; no hardware, R version or date, and check = FALSE so the outputs were not compared.

## Use it when

- Splitting large vectors of URLs into scheme, host, path, query and fragment columns in R

## Skip it when

- You need adaR's extra helpers (component setters, punycode, public-suffix handling)
- Production code that needs a CRAN release: urlparser is GitHub-only

## How it is fast

Each URL is parsed by the url crate in a single pass over the vector and only the main components are returned, with less intermediate R allocation than adaR.

## What it costs

- Not on CRAN; installs from source with a Rust toolchain

## Problems with the evidence

- A single run on an unstated machine
- The benchmark sets check = FALSE, so the two outputs were not checked for equality
- Measures the R wrappers; ada is usually faster than the url crate as a bare parser

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> This short benchmakr shows that this package outperforms [adaR](https://github.com/gesistsa/adaR), a highly optimized parser written in C++.
>
> — [github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed4…](https://github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed46a04e889b06d/README.md)

> #> 1 adaR::ada_url_parse(top100)        279ms    293ms      3.41    29.6MB     5.11 #> 2 urlparser::rs_url_parse(top100)    123ms    123ms      8.09    8.28MB     0
>
> — [github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed4…](https://github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed46a04e889b06d/README.md)

> "https://raw.githubusercontent.com/ada-url/url-various-datasets/main/top100/top100.txt"
>
> — [github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed4…](https://github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed46a04e889b06d/README.md)

> SystemRequirements: Cargo (Rust's package manager), rustc >= 1.84
>
> — [github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed4…](https://github.com/schochastics/urlparser/blob/2c183447c48c05f7996e17aa3ed46a04e889b06d/DESCRIPTION)

</details>
