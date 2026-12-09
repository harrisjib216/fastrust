# roo-oxide (Rust read path for roo's xlsx, formerly roo-calamine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (calamine-based reader; Ruby extension through rb-sys)` · `MIT` · 🟢 active

> Drop-in accelerator for roo's xlsx reads: 23-49x faster than roo 4.0 on a 100,000-row sheet and far less memory, with values checked identical.

| | |
|---|---|
| **Beats** | roo 4.0.0 reading .xlsx with its own Nokogiri-based reader |
| **Claimed result** | 100,000 rows x 20 mixed columns, roo 4.0.0 vs roo + roo-oxide: each_row_streaming 13.49 s vs 0.59 s (23×); parse(headers: true) 19.61 s and 3300 MB vs 0.75 s and 282 MB (26×); 10,000 random cell reads 17.25 s vs 0.48 s (36×); to_xml 50.81 s vs 1.04 s (49×). Other files 18–43× with shared strings, 16–33× with unique strings, 2.6–10× on a 100-row sheet |
| **Workload** | Reading generated workbooks through roo's public API (streaming rows, parse, each, random cell reads, to_csv/to_yaml/to_xml/to_matrix), timed from after require including opening the workbook |
| **Metric** | time and peak RSS |
| **Hardware** | Apple M5 Pro |
| **OS** | macOS |
| **Toolchain** | Ruby 3.4.12; roo 4.0.0; roo-oxide (Rust 1.86+ via rb-sys) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-12 |
| **Platforms** | CRuby 3.3-4.0; precompiled for Linux (glibc, musl), macOS and Windows x64; inert on JRuby |
| **Install** | gem 'roo-oxide' (replaces gem 'roo-calamine') |
| **Links** | [repository](https://github.com/salasebas/roo-oxide) · [documentation](https://rubygems.org/gems/roo-oxide) · [benchmark](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md) |

## Verdict

On a 100,000-row x 20-column sheet, roo with roo-oxide loaded read each_row_streaming in 0.59 s against 13.49 s (23x), parse(headers: true) in 0.75 s against 19.61 s with 282 MB instead of 3,300 MB, and to_xml 49x faster; every value is hashed and compared with plain roo's before timing. Gains are 2.6-10x on a 100-row sheet.

**Why tier A:** First-party, but the bench harness is in the repository, the machine (Apple M5 Pro), Ruby and gem versions are stated, each run is a fresh process and the output is checked against roo's before timing.

## Use it when

- Existing roo code that reads large xlsx uploads
- Memory-bound workers: parse and each stay in the hundreds of MB instead of gigabytes

## Skip it when

- CSV and other formats roo reads itself: there is no gain
- Small sheets, where the gain drops to 2.6-10x and may not matter

## How it is fast

Replaces roo's busiest .xlsx/.xlsm read paths with a native reader that parses the sheet XML in Rust and builds the same Roo::Excelx::Cell objects, instead of walking it with Nokogiri; anything it cannot reproduce exactly goes back to roo's own code.

## What it costs

- Native dependency; values-only API is roo-oxide's own

## Problems with the evidence

- First-party, one machine
- Unofficial plugin, not affiliated with roo-rb

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> On the measured large sheets, reads are **16–36× faster** with **2–31× less memory**.
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> 100,000 rows × 20 mixed columns, Apple M5 Pro, Ruby 3.4.12. Time and peak memory include opening the workbook.
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> | `each_row_streaming` | 13.49 s · 119 MB | **0.59 s · 51 MB** | 23× |
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> | `parse(headers: true)` | 19.61 s · 3300 MB | **0.75 s · 282 MB** | 26× |
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> | 10,000 random `cell(row, col)` | 17.25 s · 3272 MB | **0.48 s · 104 MB** | 36× |
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> | `to_xml` | 50.81 s · 3991 MB | **1.04 s · 711 MB** | 49× |
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> On the other test files it is 18–43× faster with shared strings, 16–33× with unique strings, and 2.6–10× on a 100-row sheet.
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/README.md)

> one run of roo and one of roo-oxide hash every value they read, and the run stops if the two hashes differ.
>
> — [github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096…](https://github.com/salasebas/roo-oxide/blob/cea44e8215d5e17b6349cb9f4231096a1abb15dd/bench/README.md)

</details>
