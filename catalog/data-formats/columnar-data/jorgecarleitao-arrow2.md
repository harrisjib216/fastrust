# arrow2 and parquet2 (Parquet reading and writing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Unmaintained Arrow/Parquet rewrite that claimed 5-20x faster Parquet reads than arrow-rs in 2021; arrow-rs has since rewritten its reader and the data is gone.

| | |
|---|---|
| **Beats** | the arrow and parquet crates from arrow-rs as of 2021 (arrow 6 and parquet 6 in the linked benchmark), reading a Parquet column into an Arrow array and writing one back |
| **Claimed result** | README vs the arrow crate: reading parquet 10-20x faster and writing 3-10x faster single-core (April version), later revised to 5-10x faster reading and 3-10x faster writing; parquet2 README: 10-20x faster when reading to arrow format. The results behind them (arrow 6 and parquet 6 on an Azure Standard D4s v3) were deleted charts. arrow-rs's own releases since: Parquet reading up to 60x faster in some cases than previous versions, nested reading and writing 30% faster |
| **Workload** | parquet-benchmark: read a single i64, bool or utf8 column from a Parquet file already in memory (plain or dictionary-encoded, one or many pages, uncompressed or snappy) into an Arrow array, and the reverse write, for 2^10 to 2^20 rows. |
| **Metric** | time |
| **Hardware** | Azure Standard D4s v3 (4 vCPUs, 16 GiB) |
| **Measured** | 2021-10 |
| **Last commit** | 2024-01-29 |
| **Platforms** | portable; parquet2 IO forbids unsafe |
| **Install** | cargo add arrow2 (last release 0.18.0, September 2023; unmaintained) |
| **Links** | [repository](https://github.com/jorgecarleitao/arrow2) · [documentation](https://docs.rs/arrow2) · [benchmark](https://github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf80b0e56d0f6186f6ffeef104440/README.md) |

## Verdict

The 5-10x read and 3-10x write claims (10-20x in earlier READMEs) were made in 2021 against arrow-rs 6, and the only results behind them were charts in a Google spreadsheet that has since been deleted. arrow-rs then rewrote its Parquet reader (up to 60x faster in some cases by arrow 9.0, nested types 30% faster by 16.0), arrow2 has been unmaintained since January 2024, and polars carries on as a fork. No published head-to-head shows arrow2 ahead of a current arrow-rs.

**Why tier D:** First-party README ranges; the benchmark code is public, but its results were only ever chart images from a spreadsheet that no longer exists.

## Use it when

- Only to maintain existing code; for new work use arrow-rs, or polars-arrow and polars-parquet inside Polars

## Skip it when

- Any new project: the crate is unmaintained and gets no fixes
- Reading untrusted Parquet: the README warns it may panic on malformed files

## How it is fast

arrow2 avoided ArrayData's untyped buffers and runtime transmutes in favour of typed arrays, and parquet2 split Parquet reading into an IO step that returns compressed pages and a CPU step that decompresses and deserializes them, so pages could be decoded in parallel. In 2021 the arrow crate's reader went through a generic record reader that was slow for many encodings; arrow-rs rewrote that path in 2022 with specialized decoders for each encoding and dictionary preservation.

## What it costs

- Unmaintained since January 2024: no security or correctness fixes
- A different array API from arrow-rs, so DataFusion and most of the Arrow Rust ecosystem cannot use it directly

## Problems with the evidence

- The claims compare against arrow and parquet 6 (October 2021); arrow-rs is now past version 57
- The results spreadsheet linked from parquet-benchmark has been deleted and its chart images return HTTP 410, so the numbers cannot be checked
- The claim shrank from 10-20x to 5-10x for reads within seven months, before arrow-rs's 2022 reader rewrite
- The benchmark reads one column from a file already in memory, which leaves out IO and metadata
- No toolchain or OS stated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> * Reading parquet is 10-20x faster (single core) and deserialization is parallelizable * Writing parquet is 3-10x faster (single core) and serialization is parallelizable
>
> — [github.com/jorgecarleitao/arrow2/blob/66fb870cdbb20bde5e841e0c1a9d4…](https://github.com/jorgecarleitao/arrow2/blob/66fb870cdbb20bde5e841e0c1a9d4d34f2ee8acb/README.md)

> ## Features in `arrow2` not in the `arrow` crate
>
> — [github.com/jorgecarleitao/arrow2/blob/49a9798911500c4065428ed40daf4…](https://github.com/jorgecarleitao/arrow2/blob/49a9798911500c4065428ed40daf4d0636f06b2e/README.md)

> * 5-10x faster at reading parquet (single core) and deserialization is parallelizable * 3-10x faster at writing parquet (single core) and serialization is parallelizable
>
> — [github.com/jorgecarleitao/arrow2/blob/49a9798911500c4065428ed40daf4…](https://github.com/jorgecarleitao/arrow2/blob/49a9798911500c4065428ed40daf4d0636f06b2e/README.md)

> * it is faster (10-20x when reading to arrow format)
>
> — [github.com/jorgecarleitao/parquet2/blob/b0e654526ce06bcb02b3e0e1f5a…](https://github.com/jorgecarleitao/parquet2/blob/b0e654526ce06bcb02b3e0e1f5aa3e1a10580350/README.md)

> The results on Azure's Standard D4s v3 (4 vcpus, 16 GiB memory) are available
>
> — [github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf…](https://github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf80b0e56d0f6186f6ffeef104440/README.md)

> The benchmark reads a single column from a file pre-loaded into memory, decompresses and deserializes the column to an arrow array.
>
> — [github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf…](https://github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf80b0e56d0f6186f6ffeef104440/README.md)

> arrow = "6" parquet = "6"
>
> — [github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf…](https://github.com/DataEngineeringLabs/parquet-benchmark/blob/54a1150de00bf80b0e56d0f6186f6ffeef104440/Cargo.toml)

> It is also significantly faster to read parquet data (up to 60x in some cases) than with previous versions of the parquet crate.
>
> — [arrow.apache.org/blog/2022/02/13/rust-9.0/](https://arrow.apache.org/blog/2022/02/13/rust-9.0/)

> has revamped / rewritten support for reading and writing structured types, which both improved the support for arbitrary nested schemas, and is 30% faster.
>
> — [arrow.apache.org/blog/2022/06/16/rust-16.0.0/](https://arrow.apache.org/blog/2022/06/16/rust-16.0.0/)

> As of 2024-01-17 this crate is no longer maintained.
>
> — [github.com/jorgecarleitao/arrow2/blob/65c0ac4182748ec39b0a158ec5ebd…](https://github.com/jorgecarleitao/arrow2/blob/65c0ac4182748ec39b0a158ec5ebde829aae12b6/README.md)

> description = "Minimal implementation of the Arrow specification forked from arrow2"
>
> — [github.com/pola-rs/polars/blob/85ea93a8053e20ac4eedb6f4abbf604c12ed…](https://github.com/pola-rs/polars/blob/85ea93a8053e20ac4eedb6f4abbf604c12ed7022/crates/polars-arrow/Cargo.toml)

</details>
