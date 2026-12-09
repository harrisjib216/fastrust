# Jsonrs (serde_json JSON NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust NIF (serde_json via Rustler) with an Elixir API` · `Unlicense` · 🟡 stale

> A serde_json NIF for Elixir with a Jason-like API; a 2019 chart shows about 10x faster encoding of one 8 MB file than Jason, and nothing newer or for decoding.

| | |
|---|---|
| **Beats** | Jason (the de facto Elixir JSON library), Poison and the jiffy C NIF; since Elixir 1.18 the standard library's JSON module |
| **Claimed result** | README: 'should always be much faster (~5-10x) and consume less memory (~3-30x)' than Jason or Poison in the default mode, and '~3x' faster than jiffy in lean mode. The only measurement is a chart of encoding the 8MB issue-90.json, roughly 100 vs 10 iterations per second against Jason (read off the chart, derived from page data) |
| **Workload** | Encode the 8 MB issue-90.json document from Poison's benchmark data, iterations per second and memory per library. |
| **Metric** | throughput |
| **Measured** | 2019-11 |
| **Last commit** | 2024-12-20 |
| **Platforms** | Erlang/OTP 22+; precompiled NIFs through rustler_precompiled |
| **Install** | {:jsonrs, "~> 0.3"} in mix.exs (Jsonrs.encode!/2, Jsonrs.decode!/1; lean: true skips custom encoders) |
| **Links** | [repository](https://github.com/benhaney/jsonrs) · [documentation](https://hex.pm/packages/jsonrs) · [benchmark](https://github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262d880b/README.md) |

## Verdict

The only evidence is a pair of bar charts committed in November 2019 for encoding one 8 MB file, where Jsonrs reaches roughly 100 iterations per second against about 10 for Jason and Poison and about 25 for jiffy (read off the chart). That supports 'faster at encoding large documents in 2019', not the README's 'should always be much faster (~5-10x)': decoding is never shown, small payloads aren't measured, and the baselines predate the OTP 24 JIT and Elixir 1.18's built-in JSON module.

**Why tier D:** Chart-only, first-party, one input, no versions, hardware or script published; from 2019.

## Use it when

- Encoding large JSON documents is a measured hotspot and you can benchmark against Jason or JSON on your own data first

## Skip it when

- Typical small API payloads, where NIF call overhead and the Elixir first pass dominate and no measurement exists
- You can use Elixir 1.18+'s built-in JSON module or Jason without adding a native dependency

## How it is fast

Encoding runs in two passes: an Elixir pass applies custom Jsonrs.Encoder implementations, then serde_json serialises the whole term in Rust into one binary (lean mode skips the Elixir pass). Jason builds iodata in Elixir, so on large documents the native serialiser wins mostly through lower allocation.

## What it costs

- A NIF: long encodes block a scheduler unless they run on dirty schedulers
- Lean mode ignores custom encoders and encodes structs as maps

## Problems with the evidence

- Evidence is a 2019 bar chart of one encode benchmark with no published script, versions or hardware
- No decoding numbers at all
- Jason and the BEAM have gained substantially since (OTP 24 JIT), so the gap is likely smaller today

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> In the default 2-pass mode, Jsonrs is comparable feature-wise to Jason or Poison and should always be much faster (~5-10x) and consume less memory (~3-30x) than either of them when working with any non-trivial JSON.
>
> — [github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262…](https://github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262d880b/README.md)

> In lean mode, Jsonrs is comparable feature-wise to jiffy and should always be faster (~3x) and use less memory (~100x+) than it.
>
> — [github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262…](https://github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262d880b/README.md)

> here is a benchmark of Jsonrs's speed and memory consumption compared to other popular JSON libraries when encoding the 8MB [issue-90.json]
>
> — [github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262…](https://github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262d880b/README.md)

> ![Speed comparison of JSON libraries](https://raw.githubusercontent.com/benhaney/Jsonrs/bd8a008bcee93a0418646e4a8b32b8e26492fe97/bench-speed.png)
>
> — [github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262…](https://github.com/benhaney/jsonrs/blob/f2c693057f9833f2f368154369c36f8b262d880b/README.md)

</details>
