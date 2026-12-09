# writeable (ICU4X Display alternative with length hints)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Unicode-3.0` · 🟢 active

> Display-like trait with an exact length hint, so to_string allocates once; 1.2x to 2.5x faster than Display::to_string for composite messages.

| | |
|---|---|
| **Beats** | std::fmt::Display with ToString::to_string / write! |
| **Claimed result** | String from 139-char message 15.642 ns vs Display 19.251 ns (1.23x, derived from page data); complex message 35.830 ns vs 89.478 ns (2.5x, derived from page data); write complex message to buffer 57.336 ns vs 64.408 ns (1.12x, derived from page data) |
| **Workload** | Format a single long string, or "There are 55 apples and 8124 oranges" built from three strs and two integers, into a new String or a 500-byte preallocated buffer |
| **Metric** | time per formatting call (criterion) |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no_std with alloc (MSRV 1.82) |
| **Install** | cargo add writeable |
| **Links** | [repository](https://github.com/unicode-org/icu4x) · [documentation](https://docs.rs/writeable) · [benchmark](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/README.md) |

## Verdict

The README's criterion numbers show writeable ahead in all three cases: 15.6 ns against 19.3 ns to build a String from a 139-character message, 35.8 ns against 89.5 ns for a message of three strings and two integers, and 57.3 ns against 64.4 ns writing into a preallocated buffer. Most of the gain is in String creation, where the length hint lets it allocate once instead of growing the String as Display does. The buffer case is close and uses different sinks (a String through fmt::Write against a Vec<u8> through io::Write). No hardware or date is given.

**Why tier C:** First-party criterion benchmarks in the ICU4X repository; no hardware, toolchain or date stated.

## Use it when

- Types formatted to Strings on hot paths (formatters, IDs, localized messages)
- Comparing formatted output to a &str without allocating (writeable::cmp_str)

## Skip it when

- Output goes to an already sized buffer: the gain there was 1.12x

## How it is fast

Each Writeable reports a LengthHint so write_to_string reserves the final size up front, and it writes through fmt::Write directly without fmt::Arguments; a plain borrowed string can be returned as Cow::Borrowed without copying.

## What it costs

- Separate trait to implement alongside or instead of Display
- Length hints must be kept accurate

## Problems with the evidence

- No hardware or date for the numbers
- Buffer comparison uses different sinks on each side

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> 1. More efficient, since the sink can pre-allocate bytes.
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/README.md)

> | Create string from single-string message (139 chars) | 15.642 ns | 19.251 ns |
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/README.md)

> | Create string from complex message | 35.830 ns | 89.478 ns |
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/README.md)

> | Write complex message to buffer | 57.336 ns | 64.408 ns |
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/README.md)

> c.bench_function("complex/display_to_string/medium", |b| {         b.iter(|| ToString::to_string(&black_box(COMPLEX_WRITEABLE_MEDIUM)));
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/benches/writeable.rs)

> let mut buf = Vec::<u8>::with_capacity(500);             write!(&mut buf, "{}", black_box(COMPLEX_WRITEABLE_MEDIUM))
>
> — [github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d…](https://github.com/unicode-org/icu4x/blob/cb3017dc17505ca7ddb5703ced328643d92929c9/utils/writeable/benches/writeable.rs)

</details>
