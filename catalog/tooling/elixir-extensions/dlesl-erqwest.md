# erqwest (reqwest HTTP client NIF for Erlang/Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust NIF (reqwest via rustler) with an Erlang API` · `Apache-2.0` · 🟡 stale

> Erlang/Elixir HTTP client wrapping Rust's reqwest; about 4.6-4.9x hackney's request rate on a localhost echo test, never compared with Finch/Mint.

| | |
|---|---|
| **Beats** | hackney 1.17.4, the long-standing Erlang HTTP client behind HTTPoison; katipo (a libcurl NIF) also measured. Finch/Mint, the current Elixir default under Req, were not |
| **Claimed result** | No TLS, 50 workers: erqwest 29209.698384 r/s vs hackney 5955.975472 vs katipo 15676.499017. TLS: 20558.048065 vs 4424.667578 vs 9280.786536 |
| **Workload** | 50 Erlang processes POST a 10-byte body to a local nginx echo endpoint in a loop for 30 s, over plain HTTP and over HTTPS with certificate checks disabled |
| **Metric** | throughput (requests per second) |
| **Hardware** | Intel Core i5-6260U @ 1.80GHz |
| **Toolchain** | erqwest with reqwest 0.11 (native-tls) and tokio via rustler 0.29.1; hackney 1.17.4; katipo 1.0.1 |
| **Last commit** | 2023-07-02 |
| **Platforms** | Erlang/OTP on platforms where the Rust NIF builds (needs a Rust toolchain) |
| **Install** | {:erqwest, "~> 0.2"} in mix.exs or {erqwest, "0.2.5"} in rebar.config |
| **Links** | [repository](https://github.com/dlesl/erqwest) · [documentation](https://hexdocs.pm/erqwest/) · [benchmark](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md) |

## Verdict

On its own localhost benchmark erqwest served 29209.698384 requests/s against hackney's 5955.975472 without TLS and 20558.048065 against 4424.667578 with TLS, about 4.9x and 4.6x, and roughly 1.9-2.2x katipo (derived from page data). The author disclaims the setup (no pool or worker tuning, hackney limited to HTTP/1.1 in the TLS case), the payload is a 10-byte echo against a local nginx, the run is undated with no Erlang or Rust versions, and Finch/Mint, what Elixir's Req uses today, is absent. The package has not changed since 2023 (reqwest 0.11).

**Why tier C:** First-party; the bench escript, nginx config and client versions are in the repository and the CPU is named, but no OS, Erlang or rustc versions or date, and the published results predate the script's current 10-second duration.

## Use it when

- You make many small HTTP requests from Erlang and hackney's throughput is the bottleneck
- You want reqwest's HTTP/2 and TLS handling from the BEAM

## Skip it when

- You use Req/Finch/Mint, which this benchmark never measured
- You cannot build a Rust NIF in your deployment or want a pure-Erlang dependency tree

## How it is fast

Requests run on reqwest's connection pool inside a Tokio runtime in the NIF, with HTTP/2 multiplexing and keep-alive, and results are messaged back to the calling process; hackney does its pooling, parsing and TLS in Erlang processes.

## What it costs

- Builds a Rust NIF with native-tls (OpenSSL on Linux)
- A smaller ecosystem than hackney or Finch (telemetry, middleware)

## Problems with the evidence

- Author's disclaimer: no tuning of pool sizes or worker counts, and hackney lacks HTTP/2 for the TLS run
- Localhost echo with a 10-byte body measures client overhead, not network-bound work
- Certificate verification is disabled for all clients in the TLS run
- Undated results with no Erlang or Rust versions; the library has not been updated since 2023

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> The aim is to deliver the best possible performance and correctness.
>
> — [elixirforum.com/t/erqwest-a-fast-and-correct-http-client-based-on-r…](https://elixirforum.com/t/erqwest-a-fast-and-correct-http-client-based-on-reqwest/41425)

> Disclaimer: I haven't put any effort into optimising pool sizes or number of workers or anything else really.
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> Hackney might also be at a disadvantage for the TLS benchmark, since it doesn't support HTTP2.
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> Run on an Intel(R) Core(TM) i5-6260U CPU @ 1.80GHz
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> === Benchmarking erqwest, no TLS, 50 workers === 876437 requests succeeded in 30005 ms, 29209.698384 r/s === Benchmarking erqwest, TLS, 50 workers === 616762 requests succeeded in 30001 ms, 20558.048065 r/s
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> === Benchmarking katipo, no TLS, 50 workers === 470342 requests succeeded in 30003 ms, 15676.499017 r/s === Benchmarking katipo, TLS, 50 workers === 278470 requests succeeded in 30005 ms, 9280.786536 r/s
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> === Benchmarking hackney, no TLS, 50 workers === 178715 requests succeeded in 30006 ms, 5955.975472 r/s
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> 132771 requests succeeded in 30007 ms, 4424.667578 r/s
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/README.md)

> -define(PAYLOAD_SIZE, 10).
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/bench.escript)

> {profiles, [ {hackney, [{deps, [{hackney, "1.17.4"}]}]}
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/bench/rebar.config)

> reqwest = { version = "0.11", features = ["native-tls", "stream"] }
>
> — [github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ac…](https://github.com/dlesl/erqwest/blob/a86b1002eb0ffb1dc2a2620d900f7be46b7ace7d/native/Cargo.toml)

</details>
