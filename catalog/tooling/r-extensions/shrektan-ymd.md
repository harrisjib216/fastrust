# ymd (Rust date parsing and date arithmetic for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (extendr, chrono) with R wrappers` · `MIT` · 🟢 active

> Parses YMD dates in R 35-390x faster than lubridate::ymd and 34x faster than as.Date, though data.table is still faster at extracting years.

| | |
|---|---|
| **Beats** | lubridate (ymd, %m+%, ceiling_date, year) and base as.Date, with clock and data.table as peers |
| **Claimed result** | Median µs: mixed YMD strings ymd 43.3 vs lubridate 1534.8; numeric YMD 4.8 vs 1864.3; ISO strings ymd 32.0, clock 177.9, lubridate 930.1, as.Date 1090.4; edate(x, 2) 13.3 vs clock 166.9 vs %m+% 1431.7; year() on 1e6 dates data.table 3502.2, ymd 6942.4, clock 18977.2, lubridate 238408.2 |
| **Workload** | Parsing 300-500 element vectors of YMD strings and numbers to Date, end-of-month and month shifting, and extracting the year from 1e6 dates |
| **Metric** | median time (bench::mark) |
| **Toolchain** | ymd 0.1.7 (extendr 0.9, chrono), rustc >= 1.71 |
| **Last commit** | 2026-08-23 |
| **Platforms** | R (CRAN; source builds need Cargo and rustc >= 1.71) |
| **Install** | install.packages("ymd") |
| **Links** | [repository](https://github.com/shrektan/ymd) · [documentation](https://shrektan.github.io/ymd/) · [benchmark](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md) |

## Verdict

In the README's bench::mark runs ymd parses 500-element date vectors 35-390x faster than lubridate::ymd (43.3 vs 1534.8 µs for mixed strings, 4.8 vs 1864.3 µs for numbers) and 34x faster than as.Date on ISO strings, and shifts months about 100x faster than lubridate's %m+%. It is not the fastest everywhere: data.table::year extracted years from 1e6 dates in 3502.2 µs against ymd's 6942.4 µs.

**Why tier C:** First-party; the bench::mark code and output are in the rendered README, but no hardware, R version or date is stated.

## Use it when

- Converting columns of YYMMDD / YYYYMMDD numbers or strings to Date
- Month-end and month-shift arithmetic on many dates

## Skip it when

- Extracting date parts where data.table::year is already faster
- You need lubridate's broader format guessing or time zones

## How it is fast

Parsing and calendar arithmetic run in Rust through chrono on whole vectors, without lubridate's format guessing over regular expressions or as.Date's strptime path.

## What it costs

- Narrower API than lubridate or clock
- Building from source needs a Rust toolchain

## Problems with the evidence

- Most inputs are only 300-500 elements, so per-call overhead weighs heavily
- No hardware or R version given

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | ymd::ymd(x)       |   41.8 |   43.3 | 21861.1 | 810.52KB  |    2.2 |  9999 |    1 | | lubridate::ymd(x) | 1365.3 | 1534.8 |   627.8 | 9.11MB    |   13.2 |   286 |    6 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> | ymd::ymd(x)       |    4.1 |    4.8 | 179995.6 | 3.17KB    |     18 |  9999 |    1 | | lubridate::ymd(x) | 1688.7 | 1864.3 |    508.7 | 365.38KB  |     15 |   237 |    7 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> | ymd::ymd(x) | 30.5 | 32.0 | 30464.0 | 2.39KB | 0.0 | 10000 | 0 | | clock::as_date(clock::year_month_day_parse(x)) | 160.6 | 177.9 | 3698.0 | 3.66MB | 14.9 | 1734 | 7 | | lubridate::ymd(x) | 792.3 | 930.1 | 940.8 | 193.52KB | 12.9 | 436 | 6 | | as.Date(x) | 1054.4 | 1090.4 | 889.7 | 101.69KB | 2.0 | 441 | 1 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> | ymd::edate(x, 2) | 12.3 | 13.3 | 73041.1 | 6.2KB | 0.0 | 10000 | 0 | | clock::add_months(x, 2, invalid = “previous”) | 157.2 | 166.9 | 5423.6 | 161KB | 25.7 | 2534 | 12 | | x %m+% months(2) | 1354.3 | 1431.7 | 675.3 | 496.5KB | 6.1 | 332 | 3 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> | data.table::year(x)    |   3353.1 |   3502.2 |   260.6 | 7.64MB    |   55.7 |   131 |   28 | | clock::get_year(x)     |  17215.0 |  18977.2 |    41.8 | 30.53MB   |   39.8 |    21 |   20 | | lubridate::year(x)     | 205532.1 | 238408.2 |     4.3 | 64.85MB   |    7.2 |     3 |    5 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> | ymd::year(x)           |   6806.8 |   6942.4 |   140.5 | 3.82MB    |    9.9 |    71 |    5 |
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> x <- as.Date(data.table::as.IDate(sample(seq(-25000, 45000), 1e6, TRUE)))
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

> x <- c("210101", "21/02/03", "89-1-03", "1989.03.05", "01 02 03") x <- rep(x, 100)
>
> — [github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b95924244…](https://github.com/shrektan/ymd/blob/aa47433c660b551583fef11cf2473b959242448c/README.md)

</details>
