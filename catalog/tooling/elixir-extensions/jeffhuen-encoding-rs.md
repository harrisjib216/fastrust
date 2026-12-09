# encoding_rs for Elixir (WHATWG text encoding NIF)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust NIF (Rustler) with an Elixir API` · `MIT` · 🟢 active

> Mozilla's encoding_rs as an Elixir NIF; 7-15x codepagex and iconv on 10 KB inputs, but only 1.2-2.7x codepagex at 100 B and 1 MB, below its '3x to 15x' claim.

| | |
|---|---|
| **Beats** | codepagex 0.1.13 (pure Elixir) and the iconv 1.0.14 Hex package (an Erlang NIF over libiconv) |
| **Claimed result** | README: '3x to 15x faster than pure Elixir and C iconv bindings'. Apple M1, encoding_rs 0.2.0 vs codepagex vs iconv, ISO-8859-1: encode 100 B 426 ns vs 531 ns vs 2.2 μs ('1.2x / 5.2x faster'), encode 1 MB 5.6 ms vs 15 ms vs 15.6 ms ('2.7x faster'), decode 100 B 347 ns vs 487 ns (1.4x) vs 2.0 us (5.6x), decode 10 KB 9.2 μs vs 118 μs vs 130 μs ('13-14x faster'), decode 1 MB 3.0 ms vs 12.6 ms vs 13.1 ms; Shift_JIS decode 10 KB 13 us vs iconv 196 us (15x) |
| **Workload** | Benchee encode and decode of ISO-8859-1 text (60% ASCII, 40% Latin-1 supplement) and Shift_JIS text (ASCII, Hiragana, Katakana) at 100 B, 10 KB and 1 MB. |
| **Metric** | time |
| **Hardware** | Apple M1 |
| **OS** | macOS |
| **Toolchain** | encoding_rs (Elixir) 0.2.0, codepagex 0.1.13, iconv 1.0.14 |
| **Measured** | 2026-01-22 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Erlang/OTP 24-29 via precompiled NIFs for 10 targets |
| **Install** | {:encoding_rs, "~> 0.5"} in mix.exs |
| **Links** | [repository](https://github.com/jeffhuen/encoding_rs) · [documentation](https://hexdocs.pm/encoding_rs) · [benchmark](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/guides/comparison.md) |

## Verdict

The published tables support large gains at 10 KB (7x encode, 13-14x decode for ISO-8859-1; 14-15x for Shift_JIS against iconv) but not the README's '3x to 15x faster than pure Elixir and C iconv' as a floor: against codepagex the same tables show 1.2x encode and 1.4x decode at 100 bytes and 2.7x encode at 1 MB. The figures were measured on version 0.2.0; the 0.5 release notes' '5.5x to 44x faster CJK encoding' compares the library with its own earlier version, not with another package.

**Why tier C:** First-party; the Benchee script is in the repository and library versions are listed, but the machine is given only as Apple Silicon M1 with no Elixir or OTP version, and the numbers are from an older release.

## Use it when

- Decoding legacy-encoded web content, email or CSV in Elixir, especially CJK encodings and kilobyte-to-megabyte inputs
- You need WHATWG-compliant labels, streaming decode or encoding detection

## Skip it when

- Small strings of a few hundred bytes, where pure-Elixir codepagex is within 1.2-1.4x and needs no NIF

## How it is fast

Conversion runs in Mozilla's encoding_rs (Firefox's encoding library), which converts ASCII runs in bulk with SIMD and uses lookup tables for legacy encodings, on dirty schedulers for large inputs. codepagex maps characters one at a time in Elixir, and the iconv package goes through libiconv's general-purpose converter.

## What it costs

- A NIF dependency (precompiled for 10 targets) instead of pure Elixir
- UTF-16 output is not supported (decode-only in the WHATWG standard)

## Problems with the evidence

- Measured on 0.2.0; current release is 0.5.0
- The '3x to 15x' range omits the 1.2-2.7x results against codepagex in the same tables
- No Elixir or OTP version given; the 0.5 CJK numbers compare against the library's own earlier build

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> 3x to 15x faster than pure Elixir and C iconv bindings
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

> Comparison against `codepagex` (pure Elixir) and `iconv` (Erlang NIF wrapping libiconv) on Apple Silicon M1:
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

> | ISO-8859-1 | 100 B | 347 ns | 487 ns (1.4x) | 2.0 us (5.6x) |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

> | Shift_JIS | 10 KB | 13 us | N/A | 196 us (15x) |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

> | ISO-8859-1 | 1 MB | 3.0 ms | 12.6 ms (4x) | 13.1 ms (4x) |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

> **Library versions tested:** encoding_rs 0.2.0, codepagex 0.1.13, iconv 1.0.14
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/guides/comparison.md)

> | Encode | 100 B | 426 ns | 531 ns | 2.2 μs | 1.2x / 5.2x faster |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/guides/comparison.md)

> | Encode | 1 MB | 5.6 ms | 15 ms | 15.6 ms | 2.7x faster |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/guides/comparison.md)

> | Decode | 10 KB | 9.2 μs | 118 μs | 130 μs | 13-14x faster |
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/guides/comparison.md)

> Version 0.5 also enables `encoding_rs`'s `fast-legacy-encode` tables for 5.5x to 44x faster CJK encoding
>
> — [github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c80…](https://github.com/jeffhuen/encoding_rs/blob/4554ef3051421bc026db42c41e4c803201b70293/README.md)

</details>
