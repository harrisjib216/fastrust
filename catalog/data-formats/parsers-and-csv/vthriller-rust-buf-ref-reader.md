# buf-ref-reader

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Growable buffered reader that returns borrowed &[u8] lines and read lines 1.9x faster than std's BufReader::read_until.

| | |
|---|---|
| **Beats** | std::io::BufReader::read_until into a reused Vec<u8> |
| **Claimed result** | read_until over 64 KiB buffer: 3.7798 ms (Vec buffer) and 3.8934 ms (mmap buffer) vs 7.0734 ms for std BufReader; HashMap prefix population wall clock -29.9% (2-byte prefixes) to -10.1% (5-byte) with VecBuffer |
| **Workload** | Read lines from /usr/share/dict/words wrapped in a throttled Read (1 ns sleep per read call), and populate a HashMap with 2-5-byte line prefixes |
| **Metric** | time (criterion) |
| **OS** | Linux (uses /usr/share/dict/words) |
| **Measured** | 2024-06 |
| **Last commit** | 2024-06-22 |
| **Platforms** | Anywhere Rust builds; MmapBuffer needs a Unix-like OS |
| **Install** | cargo add buf-ref-reader |
| **Links** | [repository](https://github.com/vthriller/rust-buf-ref-reader) · [documentation](https://docs.rs/crate/buf-ref-reader) · [benchmark](https://github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e4832213ca7a2a8d163f/README.md) |

## Verdict

Reading /usr/share/dict/words line by line through a 64 KiB buffer took 3.7798 ms with the Vec-backed BufRefReader against 7.0734 ms for std's BufReader::read_until (1.9x, derived from page data), and populating a HashMap with 2-5-byte prefixes was 8.6-29.9% faster in wall clock. The benchmark is fair: both readers are built inside the loop and std reuses one Vec. The gain comes from handing out borrowed slices instead of copying each line, which std's BufRead still doesn't offer beyond fill_buf.

**Why tier C:** First-party criterion results (re-measured in 2024) with the bench code in the repository; hardware and toolchain aren't stated.

## Use it when

- You scan delimited records and only need each one until the next read
- Records are short compared with the buffer

## Skip it when

- You need to keep lines after the next call (the borrow ends there)
- You already use BufRead::fill_buf with memchr, which gives the same zero-copy result

## How it is fast

read_until and read return slices that point into the reader's own buffer, which grows (or, with MmapBuffer, is a mirrored ring) when a record crosses the buffer end, so no bytes are copied into a caller's Vec. std's read_until appends every line to an output Vec.

## What it costs

- Borrowed records tie the borrow checker to the reader
- MmapBuffer is Unix-only and was slower than VecBuffer in these runs

## Problems with the evidence

- The input is an in-memory slice wrapped in a reader that sleeps 1 ns per call; real file I/O would shrink the relative gain
- Hardware and toolchain not stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> throttled_bufref_read_until_mmap_64  time:   [3.8888 ms 3.8934 ms 3.8983 ms] outliers: 3% high mild throttled_bufref_read_until_vec_64   time:   [3.7754 ms 3.7798 ms 3.7847 ms] outliers: 3% high mild 1% high severe throttled_std_read_until_64          time:   [7.0686 ms 7.0734 ms 7.0783 ms] outliers: 2% high mild
>
> — [github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e…](https://github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e4832213ca7a2a8d163f/README.md)

> | 2 |  0.3% | 133.3% | 71.4% | -26.5% | 63.5% | -29.9%
>
> — [github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e…](https://github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e4832213ca7a2a8d163f/README.md)

> | 5 | 27.4% |  23.4% | 12.8% |  -8.6% | 11.0% | -10.1%
>
> — [github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e…](https://github.com/vthriller/rust-buf-ref-reader/blob/5e40e8bea1c905b879d9e4832213ca7a2a8d163f/README.md)

</details>
