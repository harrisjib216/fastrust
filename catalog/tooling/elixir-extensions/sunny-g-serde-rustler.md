# serde_rustler (Serde for Elixir NIF terms)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Rustler NIF)` · `MIT` · 🔴 abandoned

> Serde serializer/deserializer for Erlang terms in Rustler NIFs; encoded JSON faster than jiffy and Jason on most inputs in 2019 but decoded up to 2-3x slower.

| | |
|---|---|
| **Beats** | Jason (pure-Elixir JSON) and jiffy (C NIF), as measured with the Poison benchmark suite |
| **Claimed result** | Encode GitHub input: serde_rustler 0.35 ms vs jiffy 0.57 ms vs Jason 2.23 ms; decode GovTrack: serde_rustler 317.37 ms vs Jason 170.57 ms vs jiffy 124.06 ms; README: 'no more than ~2-3x as slow as jiffy or jason when decoding' |
| **Workload** | Encode and decode the Poison benchmark JSON inputs (Blockchain, Giphy, GitHub, GovTrack, Issue 90, JSON Generator, Pokedex, UTF-8) from Elixir through a NIF that transcodes with serde_json |
| **Metric** | Average time per operation (Benchee, 5 s, parallel 4) |
| **Hardware** | Intel Core i7-6820HQ @ 2.70GHz, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.8.2, Erlang/OTP 21.3.8.2; Rust NIF built in release mode (version not stated) |
| **Measured** | 2019-06-09 |
| **Last commit** | 2024-01-20 |
| **Platforms** | Wherever Rustler NIFs build (Erlang/OTP with a Rust toolchain) |
| **Install** | cargo add serde_rustler (inside a Rustler NIF crate) |
| **Links** | [repository](https://github.com/sunny-g/serde_rustler) · [documentation](https://docs.rs/serde_rustler) · [benchmark](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler/README.md) |

## Verdict

Encoding JSON through serde_json and serde_rustler was faster than both on most inputs (GovTrack was the exception, where jiffy beat the non-dirty NIF): on the GitHub input 0.35 ms against 0.57 ms for jiffy and 2.23 ms for Jason. Decoding is mixed: on GovTrack it took 317.37 ms against 170.57 ms for Jason and 124.06 ms for jiffy, and the README itself says decoding is up to 2-3x slower than jiffy or Jason. These are June 2019 numbers on Elixir 1.8 and OTP 21; Jason has been optimized since, OTP 27 ships a native json module, and the crate has had no code changes since 2021.

**Why tier C:** Public Benchee suite with the machine, Elixir and Erlang versions recorded, first-party; the Rust toolchain is not stated and the runs are from 2019.

## Use it when

- You already write a Rustler NIF and want Serde-derived types on both sides

## Skip it when

- You only need JSON: Jason, jiffy or OTP 27's json module avoid a custom NIF
- Decoding large documents, where it was slower than Jason and jiffy

## How it is fast

Converts between Erlang terms and Rust values through Serde in native code, so a NIF can hand terms to serde_json (or any Serde format) without building intermediate Elixir maps.

## What it costs

- A native NIF can crash the BEAM VM, unlike pure-Elixir Jason

## Problems with the evidence

- June 2019 numbers on Elixir 1.8 and OTP 21; never re-run
- Decoding is slower than Jason on several inputs (Giphy, GovTrack, Pokedex)
- Long-running NIF calls on large inputs block a scheduler unless the dirty variant is used, which was much slower for decoding
- The crate targets an old Rustler version

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks suggest that **`serde_rustler` is somewhat faster than [`jiffy`](https://github.com/davisp/jiffy) when [encoding](https://github.com/sunny-g/serde_rustler/blob/master/serde_rustler_tests/output/encode.md) JSON**, and generally comparable to / **no more than ~2-3x as slow as [`jiffy`](https://github.com/davisp/jiffy) or [`jason`](https://github.com/michalmuskala/jason) when [decoding](ht…
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler/README.md)

> Benchmark run from 2019-06-09 03:23:55.412427Z UTC
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/encode.md)

> Intel(R) Core(TM) i7-6820HQ CPU @ 2.70GHz
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/encode.md)

> __Input: GitHub__  Run Time <table style="width: 1%">   <tr>     <th>Name</th>     <th style="text-align: right">IPS</th>     <th style="text-align: right">Average</th>     <th style="text-align: right">Devitation</th>     <th style="text-align: right">Median</th>     <th style="text-align: right">99th&nbsp;%</th>   </tr>   <tr>     <td style="white-space: nowrap">serde_rustler</td>     <td style=…
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/encode.md)

>     <td style="white-space: nowrap">jiffy</td>     <td style="white-space: nowrap; text-align: right">1760.45</td>     <td style="white-space: nowrap; text-align: right">0.57 ms</td>
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/encode.md)

>     <td style="white-space: nowrap">Jason</td>     <td style="white-space: nowrap; text-align: right">449.38</td>     <td style="white-space: nowrap; text-align: right">2.23 ms</td>
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/encode.md)

> __Input: GovTrack__  Run Time <table style="width: 1%">   <tr>     <th>Name</th>     <th style="text-align: right">IPS</th>     <th style="text-align: right">Average</th>     <th style="text-align: right">Devitation</th>     <th style="text-align: right">Median</th>     <th style="text-align: right">99th&nbsp;%</th>   </tr>   <tr>     <td style="white-space: nowrap">jiffy</td>     <td style="white…
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/decode.md)

>     <td style="white-space: nowrap">serde_rustler</td>     <td style="white-space: nowrap; text-align: right">3.15</td>     <td style="white-space: nowrap; text-align: right">317.37 ms</td>
>
> — [github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fe…](https://github.com/sunny-g/serde_rustler/blob/3613d3f13c0658a3ee01c5eac17fed7e92bb3c37/serde_rustler_tests/output/decode.md)

</details>
