# corncobs (COBS encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · ⚪ finished

> Small no_std COBS codec that its author measured at about 60x faster decode and 3x faster encode than postcard-cobs in 2022.

| | |
|---|---|
| **Beats** | postcard-cobs 0.2 and cobs-rs 1.1 (and cobs 0.1 in the comparison bench); the cobs crate has since been rewritten (0.3 to 0.5, 2025-2026) |
| **Claimed result** | Decoding about 60x faster and encoding about 3x faster than the alternatives (postcard-cobs, cobs-rs) on non-pathological data, i.e. not all zeroes. |
| **Workload** | COBS encoding and decoding of 1 KiB buffers (random, 0xFF-filled and all-zero test files in benches/) |
| **Metric** | throughput |
| **Measured** | 2022-02 |
| **Last commit** | 2022-11-10 |
| **Platforms** | Any Rust target; no_std, no allocation; written for an 80 MHz Cortex-M4 |
| **Install** | cargo add corncobs |
| **Links** | [repository](https://github.com/cbiffle/corncobs) · [documentation](https://docs.rs/corncobs) · [benchmark](https://github.com/cbiffle/corncobs/blob/d03ef8ec8ead5b3536a5fa1113a441c0ecc915dc/README.mkdn) |

## Verdict

The claim is two rounded ratios in prose (decode about 60x, encode about 3x) with no published output, measured in 2022 against postcard-cobs and cobs 0.1. postcard-cobs has since been folded back into the cobs crate, which has had four releases since 2025 that were not measured, and the author has not re-measured. An independent April 2026 instruction count (ucobs, a competitor) against cobs 0.5 does find corncobs using 50x to 77x fewer instructions to decode 4 KB of non-zero or mixed data and about 2.8x fewer to encode it, though 3.8x more to encode all zeros.

**Why tier B:** The project's own claim is prose ratios with no output, but ucobs's README independently measures corncobs 0.1 against the current cobs 0.5 with iai-callgrind instruction counts on three payload patterns and three sizes; those are deterministic counts rather than wall-clock times, and no hardware is stated.

## Use it when

- Embedded framing over serial links where decode speed per byte matters
- You need exact consumed-byte counts and panic-free handling of corrupt input

## Skip it when

- You already use postcard, which uses the cobs crate; re-measure against cobs 0.5 first

## How it is fast

Decoding copies each run between zero markers in bulk rather than byte by byte with per-byte state, and it never panics, so the hot loop carries no extra checks; it is fastest when the data contains few 0x00 bytes.

## What it costs

- Throughput drops on data with many zero bytes, the case where COBS has the most work

## Problems with the evidence

- Only rounded prose ratios, no published benchmark output or hardware
- Measured in 2022 against postcard-cobs and cobs 0.1; the cobs crate was rewritten in 2025-2026 and the author has not re-measured it, though ucobs's independent instruction counts below cover cobs 0.5
- Encoding of empty messages differs from cobs-rs, which the author considers a cobs-rs bug
- Independent: the README of ucobs 0.3.4 (April 2026, a competing COBS crate) counted instructions per call with iai-callgrind against cobs 0.5 and corncobs 0.1; on 4 KB payloads corncobs decoded with 77x fewer instructions than cobs for non-zero data and 50x fewer for mixed data, but only 1.6x fewer for all zeros, and encoded with about 2.8x fewer for non-zero and mixed data but 3.8x more for all zeros. These are instruction counts, not times, on unstated hardware (derived from page data).

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-10</summary>

> At the time, I had identified two main alternatives: [`cobs-rs`] and [`postcard-cobs`]. (Note: `postcard-cobs` says it's a fork of `cobs-rs`, but it isn't, it's a fork of [`cobs`][cobs-crate]. This confused me too.) They didn't quite work for my application:  - At about 8 CPU cycles per incoming bit, I needed decoding to be very, very   fast. `corncobs` decoding is about 60x faster and met my need…
>
> — [github.com/cbiffle/corncobs/blob/d03ef8ec8ead5b3536a5fa1113a441c0ec…](https://github.com/cbiffle/corncobs/blob/d03ef8ec8ead5b3536a5fa1113a441c0ecc915dc/README.mkdn)

> [iai-callgrind](https://github.com/iai-callgrind/iai-callgrind) (instruction counts via Valgrind — deterministic, zero run-to-run variance).
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | Payload | Pattern | μCOBS | `cobs` 0.5 | `corncobs` 0.1 |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | zeros   | 🤝 65,904 | 🤝 65,897 | 🥉 250,271  |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | nonzero | 🤝 22,077 | 🥉 61,993 | 🤝 21,711   |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | mixed   | 🤝 22,932 | 🥉 62,009 | 🤝 22,656   |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | zeros   | 🥇 25,018 | 🥉 139,698 |   86,435   |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | nonzero | 🤝 1,315 | 🥉 103,253 |  🤝 1,337   |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> | 4096 B  | mixed   | 🤝 2,086 | 🥉 103,394 |  🤝 2,067   |
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> Note: `cobs` uses 50–75× more instructions than μCOBS/corncobs for decoding non-zero data.
>
> — [docs.rs/crate/ucobs/0.3.4/source/README.md](https://docs.rs/crate/ucobs/0.3.4/source/README.md)

> cobs = "0.5" corncobs = "0.1"
>
> — [docs.rs/crate/ucobs/0.3.4/source/Cargo.toml.orig](https://docs.rs/crate/ucobs/0.3.4/source/Cargo.toml.orig)

</details>
