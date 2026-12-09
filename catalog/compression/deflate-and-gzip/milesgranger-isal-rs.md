# isal-rs (Intel ISA-L gzip bindings, against flate2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust bindings to Intel ISA-L's igzip; committed benchmarks show 1.2-2.8x over zlib-ng flate2, not the README's 5-10x over default flate2.

| | |
|---|---|
| **Beats** | flate2 GzEncoder/GzDecoder at compression level 3; the committed benchmark builds flate2 with the zlib-ng backend |
| **Claimed result** | README: 'roughly 5-10x faster than flate2 with the default features, and ~2-3x faster using flate2 with zlib-ng backend'; committed Criterion means vs zlib-ng flate2 at level 3 give 1.2-2.8x on round-trips (derived from page data) |
| **Workload** | gzip compress plus decompress round-trips at level 3 on Canterbury/Silesia-style files (dickens, sao, mr, webster, html, alice29.txt) |
| **Metric** | mean time per round-trip (Criterion) |
| **Last commit** | 2026-12-02 |
| **Platforms** | x86_64 and aarch64 (builds ISA-L from source with nasm/autotools) |
| **Install** | cargo add isal-rs |
| **Links** | [repository](https://github.com/milesgranger/isal-rs) · [documentation](https://docs.rs/isal-rs) · [benchmark](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/README.md) |

## Verdict

The headline '5-10x faster than flate2 with the default features' has no published data behind it: the benchmark crate builds flate2 with the zlib-ng backend, not the default miniz_oxide, and the Criterion results committed in the repository show isal-rs 1.2-2.8x faster on gzip round-trips (dickens about 50.2 ms vs 110.0 ms, sao 39.4 ms vs 109.7 ms, html 0.37 ms vs 0.44 ms) (derived from page data), in line with the README's second figure of '~2-3x' against zlib-ng. Both sides run at level 3, but ISA-L's level 3 is its own scale (it offers only 0, 1 and 3), and no compressed sizes are reported, so speed is compared at unknown ratios. No hardware is given.

**Why tier C:** First-party; the Criterion harness, input data and raw estimates are in the repository, but there is no hardware, no ratio comparison and no data for the default-backend claim.

## Use it when

- High-throughput gzip/deflate on x86_64 or aarch64 where a C/assembly build dependency is acceptable

## Skip it when

- You need the best compression ratio (ISA-L stops at level 3)
- Pure-Rust builds or targets ISA-L does not support

## How it is fast

Wraps ISA-L's igzip, whose hand-written SIMD assembly implements deflate with fast hashing and Huffman coding at a few fixed effort levels.

## What it costs

- Needs nasm and a C toolchain to build ISA-L

## Problems with the evidence

- 5-10x figure unbacked by published data
- Ratios at "level 3" not compared
- No hardware stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> TL/DR: It's roughly 5-10x faster than flate2 with the default features, and ~2-3x faster using flate2 with zlib-ng backend.
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/README.md)

> _NOTE:_ ISA-L supports compression levels 0, 1, 3. These benchmarks compare gzip using compression level 3 for both flate2 and isal-rs.
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/README.md)

> flate2 = { version = "^1", features = ["zlib-ng"], default-features = false }
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/Cargo.toml)

> let mut encoder = flate2::read::GzEncoder::new(data, flate2::Compression::new(3));
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/igzip.rs)

> "point_estimate":50202384.42666667
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/isal/dickens/new/estimates.json)

> "point_estimate":109968238.36
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/flate2/dickens/new/estimates.json)

> "point_estimate":39359857.19333333
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/isal/sao/new/estimates.json)

> "point_estimate":109736619.62
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/flate2/sao/new/estimates.json)

> "point_estimate":367744.53007475345
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/isal/html/new/estimates.json)

> "point_estimate":435594.3548131325
>
> — [github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f7…](https://github.com/milesgranger/isal-rs/blob/17101806a2575dfed33dbb1510c6f754e268a7c8/benches/criterion/roundtrip/flate2/html/new/estimates.json)

</details>
