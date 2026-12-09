# hashify (compile-time perfect-hash maps and sets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Proc macros that turn string-keyed tables into compile-time perfect-hash lookups, 4.1x to 12.6x faster than phf in its author's benchmark on an M5 Max.

| | |
|---|---|
| **Beats** | phf 0.14 (default CHD layout, SipHash-1-3), plus phf with its experimental ptrhash feature and a plain match on string keys |
| **Claimed result** | Median ns per lookup, hashify map! vs phf (default) vs match: HTTP methods (9) hits 0.68 vs 8.62 vs 1.34 ns (12.6x); random 1.53 vs 8.37 vs 1.91 ns (5.5x); IMAP commands (26) random 1.37 vs 8.77 vs 2.51 ns (6.4x); Sieve keywords (128) random 1.82 vs 8.69 vs 7.54 ns (4.8x); HTML entities (2125) random 1.84 vs 8.71 vs 39.8 ns (4.7x); Synthetic keys (100,000) hits 3.33 vs 13.6 ns (4.1x). The README sums it up as 3.2 to 8.8 times faster than phf ptrhash and 4.1x to 12.6x faster than phf default. Build time added at 1,000 keys: 0.04 s vs 0.02 s for phf (0.6x); at 1,000,000 keys 24.07 s vs 41.77 s (1.7x). |
| **Workload** | Static string-keyed maps of 9 to 100,000 keys; 'hits' looks up every key once in listed order, 'random' does 4096 lookups in pseudo-random order, half of them misses that differ from a member by one bit; synthetic keys are random 3 to 21 byte strings |
| **Metric** | time per lookup (median ns); build seconds |
| **Hardware** | Apple M5 Max |
| **Toolchain** | Rust 1.98, criterion (cargo bench --bench lookup; phf ptrhash run separately with --features phf/ptrhash) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-01 |
| **Platforms** | Any Rust target (separate 32-bit tables); generated code has no runtime dependencies; MSRV 1.88 |
| **Install** | cargo add hashify |
| **Links** | [repository](https://github.com/stalwartlabs/hashify) · [documentation](https://docs.rs/hashify) · [benchmark](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md) |

## Verdict

On an Apple M5 Max with Rust 1.98, hashify's map! looked keys up in 0.68 to 3.33 ns against 8.37 to 13.6 ns for phf's default layout, 4.1x to 12.6x faster, and 3.2x to 8.8x faster than phf with ptrhash. A plain match stayed within 2x on 9 to 26 keys, and hashify's macro is slower to compile than phf below about 10,000 keys.

**Why tier A:** Public criterion benchmark and build-time example in the repository, with CPU, rustc version, phf version and both phf layouts stated; first-party.

## Use it when

- Hot dispatch on a fixed set of string keywords, commands, header names or entity names known at compile time
- You use phf for static maps and lookups show up in profiles

## Skip it when

- The set has a handful of keys, where a plain match was within 2x on 9 to 26 keys
- Keys are only known at runtime: hashify cannot rebuild its tables
- Build time matters more than lookup speed for small sets, where hashify compiled slower than phf (0.6x at 1,000 keys)

## How it is fast

Keys are split by length; keys up to 16 bytes are stored as two 64-bit words read from both ends plus the length, so a lookup compares three integers with no memcmp or pointer chase. Up to 3 keys become a match decision tree, 4 to 64 keys a seeded flat table (one multiply, shift and load), and larger sets a PtrHash-style minimal perfect hash with one-byte pilots, all replacing phf's SipHash-1-3.

## What it costs

- Tables are generated at macro expansion and rebuilt every time the invoking crate compiles, so large key sets belong in their own crate
- Values in map! must be constant expressions

## Problems with the evidence

- First-party benchmark on one Apple CPU; x86 results were not published
- phf ptrhash is an experimental feature and had to be measured in a separate build

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Median time per lookup, measured with [criterion](https://crates.io/crates/criterion) on an Apple M5 Max with Rust 1.98. `hits` looks up every key once, in the order the keys are listed. `random` performs 4096 lookups in a pseudo-random order, half of them for keys that differ from a member by one bit. The synthetic keys are random strings of 3 to 21 bytes over `[a-z0-9_-]`, 12 bytes long on avera…
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> phf is [phf](https://crates.io/crates/phf) 0.14 with its default CHD layout, and phf `ptrhash` is the same crate built with its experimental `ptrhash` feature, which replaces CHD with a PtrHash-style table of 8-bit pilots. Both layouts hash every key with SipHash-1-3.
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | HTTP methods (9) | hits | 1.34 ns | 8.62 ns | 6.01 ns | 0.68 ns (**12.6x**) | 0.68 ns (**12.7x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | HTTP methods (9) | random | 1.91 ns | 8.37 ns | 5.80 ns | 1.53 ns (**5.5x**) | 1.53 ns (**5.5x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | IMAP commands (26) | random | 2.51 ns | 8.77 ns | 6.07 ns | 1.37 ns (**6.4x**) | 1.02 ns (**8.6x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | Sieve keywords (128) | random | 7.54 ns | 8.69 ns | 6.09 ns | 1.82 ns (**4.8x**) | 1.94 ns (**4.5x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | HTML entities (2125) | random | 39.8 ns | 8.71 ns | 5.96 ns | 1.84 ns (**4.7x**) | 1.93 ns (**4.5x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | Synthetic keys (100,000) | hits | n/a | 13.6 ns | 12.4 ns | 3.33 ns (**4.1x**) | n/a |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> hashify's `map!` is **3.2** to **8.8 times** faster than phf with `ptrhash` and **4.1x** to **12.6x faster** than phf with the default layout.
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | 1,000 | 0.58 s | 0.02 s / 0.02 s | 0.02 s / 0.02 s | 0.04 s (**0.6x**) / 0.04 s (**0.5x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> | 1,000,000 | n/a | 41.77 s / 29.16 s | 32.92 s / 26.82 s | 24.07 s (**1.7x**) / 15.24 s (**1.9x**) |
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

> Keys of up to 16 bytes are stored in a table as two 64-bit words read from both ends of the key plus the key length, so a lookup compares three integers and never calls `memcmp` or follows a pointer.
>
> — [github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a…](https://github.com/stalwartlabs/hashify/blob/b6f1ab99609d4514c86df8d19f2c2a25ea3f67bb/README.md)

</details>
