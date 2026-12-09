# FastRSS (RSS and Atom parsing NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust NIF (Rustler) with an Elixir API` · `Apache-2.0` · 🟢 active

> RSS/Atom parsing NIF for Elixir on the rss crate; 6-51x faster than feeder_ex in a 2020 run, but its millions-x memory claim is a measurement artifact.

| | |
|---|---|
| **Beats** | feeder_ex, the fastest pure Erlang/Elixir feed parser tested (also feed_raptor and elixir_feed_parser) |
| **Claimed result** | README: 'speed improvements anywhere between **6.12x - 50.09x** over the next fastest package (feeder_ex)', 'sometimes **259.91x** faster' than feed_raptor/elixir_feed_parser and '**5,412,308.17x** less memory (0.00156 MB vs 8423.70 MB)'. Benchee tables: feeder_ex 50.9x and 6.12x slower than fast_rss at the extremes; feed_raptor 259.91x slower on one feed; FastRSS memory 0.00154 MB vs feed_raptor 8424.44 MB (5466379.81x) |
| **Workload** | Benchee parse of six real podcast RSS files (anxiety, ben, daily, dave, sleepy, stuff), each library returning its parsed feed; 30 s per job after a 5 s warmup. |
| **Metric** | throughput |
| **Hardware** | Intel Core i9-9880H @ 2.30GHz, 16 threads, 32 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.10.1, Erlang/OTP 22.2.6 (2020 run); current release 0.5.0 on the rss 2.0 crate and rustler 0.33 |
| **Measured** | 2020-02-22 |
| **Last commit** | 2026-10-15 |
| **Platforms** | Erlang/OTP via rustler_precompiled binaries for common targets |
| **Install** | {:fast_rss, "~> 0.5"} in mix.exs, then FastRSS.parse_rss(xml) |
| **Links** | [repository](https://github.com/avencera/fast_rss) · [documentation](https://hex.pm/packages/fast_rss) · [benchmark](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md) |

## Verdict

The speed figures are real but old: in a February 2020 Benchee run on six podcast feeds, FastRSS parsed 6.12x to 50.9x faster than feeder_ex (the README says 50.09x) and up to 259.91x faster than feed_raptor. The memory claim, '5,412,308.17x less memory (0.00156 MB vs 8423.70 MB)', is an artifact: Benchee's memory measurement sees only allocations on the calling BEAM process, so the Rust parser's native allocations never appear and every FastRSS row reads about 0.0015 MB; the quoted 8423.70 MB also matches no row in the published table (8424.44 MB). The numbers are from 2020 (Elixir 1.10, OTP 22) and FastRSS has since moved to newer rss and rustler versions without re-running them.

**Why tier A:** First-party, but the full Benchee report lists the CPU, OS, Elixir and Erlang versions and settings (30 s runs, 5 s warmup), and the benchmark script and feed files are in the repository; it is six years old.

## Use it when

- Parsing many or large podcast and RSS feeds in Elixir, where feed parsing time shows up

## Skip it when

- You need a parser with no native code, or feed formats beyond what the rss and atom crates handle

## How it is fast

The rss and atom_syndication crates parse the XML with quick-xml's streaming reader in native code (on a dirty CPU scheduler) and the result is converted to Elixir maps once, where the pure-Erlang parsers build and walk an XML tree in BEAM terms.

## What it costs

- A NIF dependency (precompiled for common targets)

## Problems with the evidence

- Measured in February 2020 on Elixir 1.10 and OTP 22; not re-run since
- Benchee does not see NIF allocations, so the memory comparison is meaningless
- The README's 50.09x and 8423.70 MB don't match the table it links (50.9x and 8424.44 MB)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> In benchmarks there are speed improvements anywhere between **6.12x - 50.09x** over the next fastest package ([feeder_ex](https://github.com/manukall/feeder_ex)) that was tested.
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> FastRSS was sometimes **259.91x** faster and used **5,412,308.17x** less memory _(0.00156 MB vs 8423.70 MB)_.
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> Benchmark run from 2020-02-22 05:23:47.524699Z UTC
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">Intel(R) Core(TM) i9-9880H CPU @ 2.30GHz</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <th style="white-space: nowrap">Elixir Version</th>     <td style="white-space: nowrap">1.10.1</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">feeder_ex</td>     <td style="white-space: nowrap; text-align: right">3.70</td>     <td style="white-space: nowrap; text-align: right">50.9x</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">feeder_ex</td>     <td style="white-space: nowrap; text-align: right">124.28</td>     <td style="white-space: nowrap; text-align: right">6.12x</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">feed_raptor</td>     <td style="white-space: nowrap; text-align: right">0.127</td>     <td style="white-space: nowrap; text-align: right">259.91x</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">fast_rss</td>     <td style="white-space: nowrap">0.00154 MB</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> <td style="white-space: nowrap">8424.44 MB</td>     <td>5466379.81x</td>
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/README.md)

> #[rustler::nif(schedule = "DirtyCpu")]
>
> — [github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb…](https://github.com/avencera/fast_rss/blob/357e8345fe1476b0771e9bfd5d1d9f7eb624faf6/native/fastrss/src/lib.rs)

</details>
