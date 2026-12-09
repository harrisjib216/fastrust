# timeless (general-purpose date parser for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust-backed 'parse any date format' for R; 28x faster than anytime on a ~93-string sample, but anytime failed on a fifth of it and the package is off CRAN.

| | |
|---|---|
| **Beats** | anytime, the standard CRAN 'parse any date format' package (C++ with Boost.Date_Time) |
| **Claimed result** | microbenchmark medians on bench_date: chronos 1.682819 ms vs anytime 47.659737 ms (about 28x, derived from page data); anytime left 0.2150538 of the inputs unparsed |
| **Workload** | Parsing the package's bench_date vector of mixed date/time formats (epoch seconds/milliseconds/nanoseconds, RFC 3339, RFC 2822, timezone-suffixed and 12-hour strings) into POSIXct, 100 repetitions |
| **Metric** | median time per call (microbenchmark) |
| **Toolchain** | timeless 0.3.0 on the dateparser 0.2 and chrono 0.4 crates; anytime version not stated |
| **Last commit** | 2026-04-02 |
| **Platforms** | Builds wherever R and Cargo do |
| **Install** | pak::pak("schochastics/timeless") |
| **Links** | [repository](https://github.com/schochastics/timeless) · [documentation](https://schochastics.github.io/timeless/) · [benchmark](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md) |

## Verdict

The README's microbenchmark has chronos() at a median 1.68 ms against anytime's 47.66 ms on its bench_date vector (about 28x, derived from page data), but that vector holds only about 93 strings, anytime returned NA for 21.5% of them, so the two were not doing the same work, and the larger benchmark in data-raw/benchmark.md publishes only charts. The package was archived on CRAN in September 2024 and the README says the fix was not sufficient; it is installable only from GitHub.

**Why tier C:** First-party README microbenchmark with code; no machine or versions stated, a tiny input, and the fuller benchmark is chart-only.

## Use it when

- Cleaning messy columns that mix epoch numbers, ISO 8601, RFC 2822 and US-style dates in one vector
- anytime returns NA for formats you need and you do not want to register them with addFormats()

## Skip it when

- Your dates are in one known format: as.POSIXct with a format, fasttime or lubridate's parsers are faster and better tested
- Your column is pure epoch numbers; the package's own benchmark notes as.POSIXct is best there
- You need a CRAN dependency

## How it is fast

chronos() hands the whole character vector to Rust, where the dateparser crate tries a fixed list of format patterns per string and chrono builds the timestamps, in parallel with rayon. anytime tries its format list through Boost.Date_Time stream facets string by string, which is comparatively slow per attempt.

## What it costs

- Heuristic multi-format parsing can silently pick the wrong interpretation for ambiguous dates such as 01/02/2020
- Needs a Rust toolchain to install from source

## Problems with the evidence

- The published speed figure is on about 93 strings with no hardware or versions stated
- anytime failed to parse 21.5% of that input, so the timings cover different amounts of work
- The README's own disclaimer: timeless is far less battle tested than anytime, and it only checks that something was parsed, not that it was parsed correctly
- Archived on CRAN since September 2024

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> A fast general purpose date/time converter written in Rust with crates [dateparser](https://github.com/waltzofpearls/dateparser) and [chrono](https://github.com/chronotope/chrono).
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md)

> **The fix I submitted for [\#22](https://github.com/schochastics/timeless/issues/22) was apparently not sufficient and the package was archived.**
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md)

> #> [1] 0.2150538
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md)

> #>           chronos(bench_date)  1.538591  1.607271  1.734865  1.682819  1.811504 #>  anytime::anytime(bench_date) 45.582038 46.085446 48.846431 47.659737 50.206716
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md)

> While it might seem that `timeless` has an edge over `anytime`, it is far less battle tested and mature.
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/README.md)

> This benchmark just checks **if** something was parsed and does **not** say if the result is actually correct.
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/data-raw/benchmark.md)

> When the date vector only consists of epoch timestamps, it is best to parse them diretly with `as.POSIXct`
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/data-raw/benchmark.md)

> dateparser = '0.2'
>
> — [github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70c…](https://github.com/schochastics/timeless/blob/7a028fdcc05769d9ed213a491c70ca14d367cbad/src/rust/Cargo.toml)

> Archived on 2024-09-11 for policy violations.
>
> — [cran.r-project.org/package=timeless](https://cran.r-project.org/package=timeless)

</details>
