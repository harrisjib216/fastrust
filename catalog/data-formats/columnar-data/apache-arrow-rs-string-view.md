# arrow-rs StringViewArray ("German-style" strings) for Parquet reads in DataFusion

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Arrow's view-based string array in arrow-rs; its authors report Parquet string loading almost 2x faster than StringArray and string-heavy ClickBench queries 20-200% faster.

| | |
|---|---|
| **Beats** | arrow-rs StringArray (offset-based Utf8 columns) when reading Parquet and running DataFusion queries, the representation used before DataFusion's schema_force_view_types option |
| **Claimed result** | String-intensive ClickBench queries 20%- 200% faster; loading StringViewArray from Parquet "almost 2x faster" than StringArray. ClickBench Q20 (URL LIKE '%google%'), three iterations: 944.3 ms, 869.6 ms, 861.9 ms with StringView vs 1186.1 ms, 1126.1 ms, 1138.3 ms without, "a 24% end-to-end performance improvement". Means 891.9 ms vs 1150.2 ms, 1.29x (derived from page data). |
| **Workload** | ClickBench hits.parquet queries in DataFusion via dfbench (release-nonlto profile), with and without --string-view; microbenchmarks of Parquet string-column loading |
| **Metric** | time (end-to-end query, three iterations); load throughput |
| **Toolchain** | cargo --profile release-nonlto (rustc version not stated); arrow-rs v52.2.0, DataFusion v41.0.0 |
| **Measured** | 2024-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target supported by arrow-rs |
| **Install** | cargo add arrow parquet (StringViewArray since arrow-rs 52.2.0); in DataFusion, datafusion.execution.parquet.schema_force_view_types (now true by default) |
| **Links** | [repository](https://github.com/apache/arrow-rs) · [documentation](https://docs.rs/arrow/latest/arrow/array/type.StringViewArray.html) · [benchmark](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/) |

## Verdict

The arrow-rs and DataFusion developers report that reading Parquet strings as StringViewArray is almost 2x faster than as StringArray and that string-heavy ClickBench queries got 20% to 200% faster; the one query timed in the text, Q20, went from about 1.13-1.19 s to 0.86-0.94 s. DataFusion has since made the view types its default for Parquet reads.

**Why tier C:** First-party (an arrow-rs/DataFusion maintainer and the StringView implementer, published by InfluxData); the exact dfbench command is given, but the machine is only called "our benchmarking machine" and the 20%-200% range is shown in a chart.

## Use it when

- Analytical queries over Parquet with many string filters, comparisons or group-bys (URLs, IDs, labels)
- You use DataFusion or arrow-rs directly and can accept Utf8View columns in your schema

## Skip it when

- Downstream code or another Arrow implementation only accepts Utf8/LargeUtf8 and would force a cast back
- Columns of mostly long strings that are read once and passed through, where the per-value 16-byte view adds memory over a plain offset

## How it is fast

Each StringViewArray element is a 16-byte view holding the length and a 4-byte prefix (or the whole string if it is at most 12 bytes) plus a buffer pointer, so Parquet pages can be referenced without copying string bytes and comparisons can often be decided from the inlined prefix. The arrow-rs work also validates UTF-8 across whole pages when lengths are under 128 bytes, avoids copying buffers, and specializes the short-string copy path.

## What it costs

- A newer Arrow type: some tools, older readers and IPC consumers do not support Utf8View
- Views pin their data buffers, so filtering can keep large buffers alive unless arrays are compacted (gc)

## Problems with the evidence

- First-party measurement; the 20%-200% range is from a chart (Figure 1) and only Q20 has numbers in the text
- UTF-8 validation of a StringViewArray buffer is slower than of a contiguous StringArray buffer; the 2x loading result depends on the page-level validation trick for strings under 128 bytes
- Short strings were initially slower than with StringArray until the copy path was specialized, so older arrow-rs versions may not show the gain
- Numbers are from August 2024 (arrow-rs 52.2.0, DataFusion 41); both have moved on since

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> significantly accelerating string-intensive queries in the ClickBench benchmark by 20%- 200%
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> As expected, with this optimization, loading StringViewArray is almost 2x faster than loading StringArray.
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> With StringViewArray we saw a 24% end-to-end performance improvement, as shown in Figure 7. With the –string-view argument, the end-to-end query time is 944.3 ms, 869.6 ms, 861.9 ms (three iterations). Without –string-view, the end-to-end query time is 1186.1 ms, 1126.1 ms, 1138.3 ms.
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> cargo run --profile release-nonlto --bin dfbench -- clickbench --queries-path benchmarks/queries/clickbench/queries.sql --iterations 3 --query 20 --path benchmarks/data/hits.parquet --string-view
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> StringView support was released as part of arrow-rs v52.2.0 and DataFusion v41.0.0.
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> StringArray's contiguous buffer can be validated much faster than StringViewArray's buffer
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> constructing long strings was 10x faster than constructing short strings, which made short strings slower on StringViewArray than on StringArray
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> Aug 22, 2024
>
> — [influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/](https://www.influxdata.com/blog/faster-queries-with-stringview-part-one-influxdb/)

> datafusion.execution.parquet.schema_force_view_types true (reading) If true, parquet reader will read columns of Utf8/Utf8Large with Utf8View
>
> — [datafusion.apache.org/user-guide/configs.html](https://datafusion.apache.org/user-guide/configs.html)

</details>
