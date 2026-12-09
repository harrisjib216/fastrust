# Impacket-RS (Rust rewrite of the Impacket Windows-protocol toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Single-binary Rust rewrite of Impacket whose README reports 67x to 139x speedups over the Python original, with no benchmark code to back them.

| | |
|---|---|
| **Beats** | Python Impacket 0.12.0 on Python 3.11 |
| **Claimed result** | Python Impacket 0.12.0 vs impacket-rs 0.1.0: CLI cold start 185.4 ms vs 1.8 ms (~103x); NDR PDU pack + unpack 42,000 vs 5,850,000 ops/sec (~139x); RSS 48.2 MB vs 4.6 MB (~10x smaller); parsing 10,000 NTDS hashes 14.8 s vs 0.22 s (~67x); Kerberos ticket encryption 1,250 vs 98,400 tickets/sec (~78x) |
| **Workload** | Process cold start, NDR (DCE/RPC) PDU marshaling round trips, NTDS.dit hash extraction for 10,000 accounts, and Kerberos ticket encryption |
| **Metric** | Latency (ms), operations per second, wall time and peak RSS |
| **Hardware** | Apple Silicon (M-series, 10-core) and AMD EPYC (8-core); which row ran where is not stated |
| **OS** | macOS and Linux |
| **Toolchain** | Release build of impacket-rs 0.1.0; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux (glibc and static musl), macOS and Windows on x86_64 and aarch64; Rust 1.75+ |
| **Install** | cargo install --git https://github.com/nestho/impacket-rs impacket-rs, or prebuilt release binaries |
| **Links** | [repository](https://github.com/nestho/impacket-rs) · [benchmark](https://github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104bb6747acc/README.md) |

## Verdict

The 67x to 139x speedups over Python Impacket are plausible for a compiled rewrite of protocol encoding and hash parsing, but they come as a single round-numbered table for v0.1.0 with no benchmark code in the repository, two machines named without saying which produced which row, and a headline elsewhere in the README ('60x to 100x' for the same NDR marshaling) that disagrees with the table's 139x.

**Why tier C:** First-party README table only; no harness, scripts, inputs or per-machine results are published, and the numbers predate ten minor releases.

## Use it when

- You script many short Impacket-style operations (secretsdump, kerberos, RPC) where Python start-up time and memory add up
- You need a self-contained binary on a host without Python

## Skip it when

- You need to verify the speedups before relying on them: no benchmark harness is published
- You depend on Impacket's Python library API or on modules not yet ported

## How it is fast

A static native binary skips Python interpreter start-up and imports; NDR marshaling uses zero-allocation, compile-time-checked layouts and the crypto (RC4, DES, AES, MD4, HMAC) is in-process Rust rather than Python wrappers.

## What it costs

- A young, single-maintainer rewrite of a widely audited Python toolkit
- Not published on crates.io

## Problems with the evidence

- Numbers are for v0.1.0 (November 2026); the repository is at 0.11.0
- Two machines are named but rows are not attributed to either
- The README's '60x to 100x' NDR claim conflicts with the table's ~139x

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks executed on Apple Silicon (M-series, 10-core) and Linux (AMD EPYC, 8-core) comparing Python 3.11 Impacket v0.12.0 against `impacket-rs` v0.1.0 (release build):
>
> — [github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104b…](https://github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104bb6747acc/README.md)

> | **CLI Cold-Start Latency** | `185.4 ms` | **`1.8 ms`** | **~103x faster** | | **NDR PDU Pack + Unpack** | `42,000 ops/sec` | **`5,850,000 ops/sec`** | **~139x faster** | | **Memory Footprint (RSS)** | `48.2 MB` | **`4.6 MB`** | **~10x smaller** | | **10,000 NTDS Hash Parse** | `14.8 seconds` | **`0.22 seconds`** | **~67x faster** | | **Kerberos Ticket Encryption** | `1,250 tickets/sec` | **`98,4…
>
> — [github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104b…](https://github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104bb6747acc/README.md)

> - **5.85 Million Wire Roundtrips/sec**: Zero-allocation NDR marshaling and compile-time layout verification yield up to **60x to 100x speedups** over pure-Python encoders.
>
> — [github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104b…](https://github.com/nestho/impacket-rs/blob/c755e93bd6a25806009caa63982d104bb6747acc/README.md)

</details>
