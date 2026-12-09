# quick-m3u8 (HLS playlist reader/writer, against m3u8-rs and hls_m3u8)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense` · 🟢 active

> Line-oriented, zero-copy HLS playlist reader/writer, 2.5-3.5x faster than m3u8-rs and hls_m3u8 on a delta-update task those crates cannot fully express.

| | |
|---|---|
| **Beats** | m3u8-rs 6.0 (the most-downloaded m3u8 parser) and hls_m3u8 0.5 |
| **Claimed result** | Delta update of a 27,985-line playlist (Apple M1 Max): quick-m3u8 1.8166 ms vs m3u8-rs 6.4085 ms (about 3.5x faster) vs hls_m3u8 4.5693 ms (about 2.5x faster) |
| **Workload** | Reading a 27,985-line HLS media playlist and writing an HLS delta update that skips 9,204 segments |
| **Metric** | time per run (Criterion) |
| **Hardware** | Apple M1 Max, 64 GB |
| **Last commit** | 2026-02-17 |
| **Platforms** | Any Rust target |
| **Install** | cargo add quick-m3u8 |
| **Links** | [repository](https://github.com/theRealRobG/m3u8) · [documentation](https://docs.rs/quick-m3u8) · [benchmark](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md) |

## Verdict

On one 27,985-line playlist, the author's delta-update implementation took 1.8166 ms with quick-m3u8 against 6.4085 ms with m3u8-rs and 4.5693 ms with hls_m3u8 on an M1 Max (3.5x and 2.5x). But the author says neither competitor can express a correct delta update (m3u8-rs lacks EXT-X-SKIP and EXT-X-SERVER-CONTROL and drops repeated EXT-X-DATERANGE tags), so the competing implementations do different, incomplete work; the README itself calls the figures a rough indication.

**Why tier C:** First-party; the Criterion bench (benches/delta_update_bench.rs) with all three implementations and the machine are public, but it is one input and the baselines do not produce equivalent output.

## Use it when

- Proxies or edge functions that rewrite HLS playlists line by line
- You need tags the object-model crates drop or reject

## Skip it when

- You want a full typed playlist model and performance is not a concern

## How it is fast

Reads a playlist line by line with tags borrowed from the input (Cow) and only allocates for tags that are mutated, so pass-through rewriting copies bytes instead of building a full playlist object model.

## What it costs

- Streaming line API rather than a document model

## Problems with the evidence

- Baselines implement the delta update incompletely, so they do different work
- One playlist, one machine; the author calls the figures a rough indication

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> the time taken to run this delta update on a massive playlist (27,985 lines, resulting in 9,204 skipped segments) is measured as `1.8166 ms` (running locally, Chip: Apple M1 Max, Memory: 64 GB).
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> Playlist delta update implementation using m3u8-rs library                         time:   [6.4054 ms 6.4085 ms 6.4122 ms]
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> These results show that the implementation we've made using this library is about 3.5x faster than the implementation we've made using `m3u8-rs`.
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> Playlist delta update implementation using hls_m3u8 library                         time:   [4.5292 ms 4.5693 ms 4.6107 ms]
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> These results show that the implementation we've made using this library is about 2.5x faster than the implementation we've made using `hls_m3u8`.
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> there was significant difficulty implementing a delta update using this library, and ultimately, I have not been able to do it correctly.
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> These bench figures are just a rough indication of comparative performance when run consecutively on the same machine.
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/README.md)

> m3u8-rs = "6.0.0"
>
> — [github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9…](https://github.com/theRealRobG/m3u8/blob/23d4a7e60d7a23562ca462dcf8e7cb42e9d6a5b5/Cargo.toml)

</details>
