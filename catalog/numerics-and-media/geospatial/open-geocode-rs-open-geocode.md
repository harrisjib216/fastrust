# open-geocode (self-hosted geocoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A memory-mapped, single-file geocoder whose benchmark answers 3x to 26x faster than Photon and Pelias on a twentieth of the memory.

| | |
|---|---|
| **Beats** | Photon and Pelias, the open-source self-hosted geocoders, built from the same OpenStreetMap extract (Nominatim is in the accuracy table only) |
| **Claimed result** | Netherlands, one request at a time: forward p50/p99 0.72 / 4.2 ms vs 2.0 / 19.4 ms for Photon and 4.7 / 9.6 ms for Pelias; reverse 0.20 / 0.37 ms vs 1.8 / 3.0 ms and 5.3 / 10.5 ms. Max forward throughput 14,087 req/s vs 2,194 and 2,323; reverse at least 65,606 req/s (the load generator's limit) vs 3,098 and 2,406. RAM while serving 1.1 GiB vs 23.5 and 39.4 GiB. Forward answers within 100 m: 98.9% vs 99.7% and 99.5%. |
| **Workload** | Every address in OpenStreetMap for the Netherlands (2026-11-01 extract); 10,000 forward and 10,000 reverse queries drawn with a fixed seed; each engine alone on pinned cores with a memory cap, sized as its documentation says. |
| **Metric** | latency (p50/p99), max throughput with p99 under 100 ms, memory |
| **Hardware** | 16 vCPU / 64 GiB for throughput; engine on cores 16-31 and load generator (oha) on cores 8-15; CPU model not stated |
| **OS** | Linux (Docker for Photon and Pelias) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install --locked --path . --features tui --bin og --bin open-geocode (from a clone), or the og release binaries |
| **Links** | [repository](https://github.com/open-geocode-rs/open-geocode) · [documentation](https://docs.rs/open-geocode) · [benchmark](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md) |

## Verdict

On the authors' Netherlands benchmark open-geocode answers forward queries about 3x faster at p50 and reverse queries 9x to 26x faster than Photon and Pelias, sustains roughly six times their forward throughput, and serves from 1.1 GiB instead of 23.5 to 39.4 GiB. It gives up a little accuracy: 98.9% of forward answers within 100 m against 99.7% and 99.5%.

**Why tier C:** First-party, with the harness, query sets and engine set-up scripts in the repository and the rules written down (cores pinned, memory capped by cgroup), but the CPU model and toolchain aren't named.

## Use it when

- Self-hosting forward or reverse geocoding on small machines or scale-to-zero platforms
- Batch geocoding where per-request latency and memory footprint drive cost

## Skip it when

- You need the last fraction of accuracy: Photon and Pelias placed slightly more answers within 100 m in the same run
- You depend on Nominatim-specific output formats or its update pipeline

## How it is fast

Each region is built into one memory-mapped file with a Tantivy-based text index and spatial lookups, served by a Rust process with no PostgreSQL or Elasticsearch behind it, so a query is an in-process index lookup instead of a round trip through a JVM search cluster or database.

## What it costs

- A new data build is needed for each update (the whole planet took 5 h 20 min on a 24-core desktop)
- A younger project with a smaller ecosystem than Nominatim, Photon or Pelias

## Problems with the evidence

- All numbers are from the open-geocode authors; no independent comparison was found
- One country (the Netherlands); planet-scale serving was measured for accuracy, not speed
- The reverse throughput figure is capped by the load generator, so the real ceiling is unknown
- Photon and Pelias size their heaps to the machine, which inflates their RAM figures

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> The Netherlands: every address in OpenStreetMap (2026-11-01), each engine alone on the same machine.
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | Forward latency p50 / p99 | **0.72 / 4.2 ms** | 2.0 / 19.4 ms | 4.7 / 9.6 ms |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | Reverse latency p50 / p99 | **0.20 / 0.37 ms** | 1.8 / 3.0 ms | 5.3 / 10.5 ms |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | Max forward throughput ² | **14,087 req/s** | 2,194 req/s | 2,323 req/s |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | Max reverse throughput ² | **≥ 65,606 req/s** ³ | 3,098 req/s | 2,406 req/s |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | RAM while serving ¹ | **1.1 GiB** | 23.5 GiB | 39.4 GiB |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> | First answer within 100 m, forward / reverse | 98.9% / 98.8% | 99.7% / 99.9% | 99.5% / 100% |
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> ³ The most the load generator could send.
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/README.md)

> Each engine runs alone on cores 16–31. Its cgroup caps its memory, page cache included. The load generator runs on cores 8–15.
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/bench/README.md)

> Queries are 10,000 forward and 10,000 reverse, drawn with a fixed seed from the extract
>
> — [github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c…](https://github.com/open-geocode-rs/open-geocode/blob/5e246cd75b98ed1fed255c866efa8ac9425f0174/bench/README.md)

</details>
