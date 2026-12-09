# rlibphonenumber (libphonenumber port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust port of Google's libphonenumber that parses numbers about 4.5x faster than the C++ library with RE2 and 3x faster than the phonenumber crate, by its own benchmarks.

| | |
|---|---|
| **Beats** | Google's C++ libphonenumber with RE2 (and the phonenumber crate, the most-used Rust port) |
| **Claimed result** | C++ (libphonenumber + RE2) vs rlibphonenumber: Parsing ~2.28 µs (2279 ns) vs ~0.50 µs (500 ns), ~4.5x; Format (E.164) ~63 ns vs ~33 ns, ~1.9x; Format (International) ~2.03 µs vs ~0.43 µs, ~4.7x; Format (National) ~2.48 µs vs ~0.56 µs, ~4.4x; Format (RFC3966) ~2.42 µs vs ~0.61 µs, ~4.0x. parse(): rlibphonenumber ~533 ns, phonenumber crate ~1.50 µs ("about 3x slower for parsing"). |
| **Workload** | Average time to parse or format a single phone number, Rust criterion versus C++ google/benchmark. |
| **Metric** | time per operation |
| **Toolchain** | criterion; C++ built with CMake Release against the system libphonenumber, RE2 and protobuf, google/benchmark v1.8.3; compilers not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any target with std; MSRV 1.88; regex or regex-lite backends |
| **Install** | cargo add rlibphonenumber |
| **Links** | [repository](https://github.com/vloldik/rlibphonenumber) · [documentation](https://docs.rs/rlibphonenumber) · [benchmark](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md) |

## Verdict

The README measures parsing at ~0.50 µs against ~2.28 µs for C++ libphonenumber with RE2 (about 4.5x) and formatting 1.9x to 4.7x faster, with a C++ google/benchmark harness committed alongside the criterion benches; against the phonenumber crate parsing is about 3x faster (533 ns vs 1.50 µs). Hardware is not stated and the two tables give slightly different parse times (500 vs 533 ns), but the direction is consistent.

**Why tier C:** First-party; criterion and C++ google/benchmark harnesses are in the repository (cpp_benches with a Release CMake build), but the machine, compilers and libphonenumber build are not stated.

## Use it when

- You parse, validate or format phone numbers at volume in Rust and need libphonenumber-compatible results

## Skip it when

- You only handle a few numbers per request, where the microsecond difference is irrelevant
- You need metadata updates on Google's schedule without waiting for a crate release

## How it is fast

Validation patterns are pre-anchored at build time instead of concatenated at runtime, string-slice checks fail fast before any regex runs, formatting avoids intermediate allocations with Cow and stack buffers, metadata maps use FxHash instead of SipHash, and regexes compile lazily per metadata entry through OnceLock.

## What it costs

- Version 2 changed the public API (typed Region enum, prost types), so upgrades from 1.x need code changes

## Problems with the evidence

- No hardware or compiler versions are given for either side, and the C++ library is whatever the system provides
- The performance table (500 ns parse) and the alternatives table (533 ns) disagree slightly

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks use `criterion` measuring the average time to process a **single phone number** using native toolchains (C++ `google/benchmark` with RE2 vs Rust `rlibphonenumber`).
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **Parsing** | ~2.28 µs *(2279 ns)* | **~0.50 µs *(500 ns)*** | **~4.5x** |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **Format (E.164)** | ~63 ns | **~33 ns** | **~1.9x** |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **Format (International)** | ~2.03 µs *(2028 ns)* | **~0.43 µs *(432 ns)*** | **~4.7x** |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **Format (National)** | ~2.48 µs *(2484 ns)* | **~0.56 µs *(558 ns)*** | **~4.4x** |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **Format (RFC3966)** | ~2.42 µs *(2417 ns)* | **~0.61 µs *(606 ns)*** | **~4.0x** |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | **`rlibphonenumber`** | **~533 ns** | **Fastest & most reliable.** 100% compliant with Google's `libphonenumber`. |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> | `rust-phonenumber` (crate `phonenumber`) | ~1.50 µs | Mostly compliant, but misses some edge cases due to differences in update cycles and older parsing patterns. |
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> which makes it significantly slower (about 3x slower for parsing).
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/Readme.md)

> cmake -B build -DCMAKE_BUILD_TYPE=Release
>
> — [github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d93…](https://github.com/vloldik/rlibphonenumber/blob/7826f776e8537719bee99e26d931308f0717fede/crates/rlibphonenumber/cpp_benches/run.sh)

</details>
