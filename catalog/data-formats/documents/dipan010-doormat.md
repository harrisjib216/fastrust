# doormat (spreadsheet credential scanner with a Rust .xlsx reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3; zip, quick-xml)` · `MIT OR Apache-2.0` · 🟢 active

> A spreadsheet credential scanner whose Rust .xlsx reader matches openpyxl's output exactly and loads the slowest Enron workbooks about 5.5x faster.

| | |
|---|---|
| **Beats** | doormat 0.4.0's openpyxl-based .xlsx reader (openpyxl after stripping style-only cells) |
| **Claimed result** | 10 slowest Enron workbooks 11.0 s vs 61 s with 0.4.0 (up to 5.5 times); 1.9-million-cell workbook about 3.4 s vs about 11 s |
| **Workload** | Load large real-world .xlsx workbooks (Enron corpus) into cell tuples |
| **Metric** | seconds to load |
| **Measured** | 2026-11-09 |
| **Last commit** | 2026-11-14 |
| **Platforms** | CPython wheels |
| **Install** | pip install doormat |
| **Links** | [repository](https://github.com/dipan010/doormat) · [documentation](https://dipan010.github.io/doormat/) · [benchmark](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/docs/decisions/0021-rust-xlsx-reader.md) |

## Verdict

Version 0.5.0 replaced openpyxl with its own Rust .xlsx reader, ported to give cell output identical to openpyxl 3.1's on all 15,871 Enron .xlsx files. According to the changelog and decision record 0021, the 10 slowest Enron workbooks load in 11.0 s instead of 61 s, 'measured alternately with main in one session'. That is the 'up to 5.5 times' headline. A 1.9-million-cell workbook takes about 3.4 s instead of 11 s, about 3.2x (derived from page data). The baseline is not plain openpyxl but 0.4.0's tuned path, which already stripped style-only cells and skipped cell-less parts; 0.4.0's changelog says that path took 58% less time than openpyxl's own loader on 300 files. The '5.5x' is a best case over the slowest workbooks. No hardware is given, no raw timings are committed, and the repository's bench harness measures precision and recall, not speed. python-calamine, the usual fast Rust alternative, is not compared.

**Why tier C:** First-party, with a stated method (alternating runs, identical output on a public corpus) but no hardware, script or raw timings for the speed figures.

## Use it when

- You scan large .xlsx files for credentials and want openpyxl-identical cell values without openpyxl

## Skip it when

- You only need a fast general .xlsx reader (python-calamine was not compared)

## How it is fast

Streams sheet XML with quick-xml and visits only cells present in the file, reproducing openpyxl's value conversions in Rust instead of building Python cell objects.

## What it costs

- The reader is internal to doormat, not a general spreadsheet API

## Problems with the evidence

- Up to 5.5x is the 10 slowest workbooks
- Baseline is doormat's own tuned openpyxl path
- No hardware or raw timings

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - Large `.xlsx` workbooks load up to 5.5 times faster: the 10 slowest Enron workbooks take 11.0 s instead of 61 s (alternating with 0.4.0 in one session), and a workbook with 1.9 million cells about 3.4 s instead of 11 s
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/CHANGELOG.md)

> The 10 slowest Enron workbooks load in 11.0 s instead of 61 s, measured alternately with main in one session.
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/docs/decisions/0021-rust-xlsx-reader.md)

> Decision 0014 removed style-only cells before openpyxl parsed a sheet, but openpyxl still cost about 6 µs per cell with content
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/docs/decisions/0021-rust-xlsx-reader.md)

> On 300 Enron files timed back to back it takes 58% less time than openpyxl's own loader, with identical output
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/CHANGELOG.md)

> Its output is identical to the openpyxl-based reader's on all 15,871 Enron `.xlsx` files
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/CHANGELOG.md)

> ## [0.5.0] - 2026-11-09
>
> — [github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273eb…](https://github.com/dipan010/doormat/blob/d65bcac66a48f684f283b47eb3b3a273ebe6ea16/CHANGELOG.md)

</details>
