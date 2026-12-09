# slipstream-rust (QUIC-over-DNS tunnel, Rust rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Rust rewrite of the slipstream QUIC-over-DNS tunnel; on loopback it moved 10 MiB upstream 1.6x faster than the C original and 5x faster than dnstt, before being deprecated.

| | |
|---|---|
| **Beats** | dnstt (Go), the common DNS tunnel, and the original C slipstream |
| **Claimed result** | 10 MiB each way on loopback, average of 5 runs, exfil / download (s): dnstt 16.207 / 2.492; slipstream (C) 5.332 / 1.096; slipstream-rust 3.249 / 0.978; slipstream-rust authoritative mode 1.602 / 0.407. |
| **Workload** | End-to-end transfer of a 10 MiB payload upstream (exfiltration) and downstream through each DNS tunnel on local loopback |
| **Metric** | completion time (s), mean of 5 |
| **Last commit** | 2026-08-27 |
| **Platforms** | Linux and other Unix-like systems (needs cmake, OpenSSL and the picoquic submodule) |
| **Install** | Build from source with cargo after git submodule update --init --recursive |
| **Links** | [repository](https://github.com/Mygod/slipstream-rust) · [documentation](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md) · [benchmark](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md) |

## Verdict

Moving 10 MiB each way over local loopback (average of 5 runs), the Rust rewrite took 3.249 s for exfiltration and 0.978 s for download against 5.332 s and 1.096 s for the C slipstream and 16.207 s and 2.492 s for dnstt; in authoritative mode 1.602 s and 0.407 s. That is about 5x dnstt's upload speed and 1.6x the C version's (derived from page data). Loopback measures protocol and CPU overhead, not behaviour through real recursive resolvers, and the project has since been deprecated.

**Why tier C:** First-party; the scripts for every variant are in scripts/bench, but the results are a local snapshot with no hardware, versions or date.

## Use it when

- You study or test DNS tunneling throughput on networks where only DNS gets out

## Skip it when

- You need a maintained tool: the repository is deprecated

## How it is fast

Carries QUIC (picoquic via FFI, with multipath) inside DNS queries and responses, so congestion control and loss recovery are QUIC's rather than dnstt's KCP-over-DNS; the Rust side is fully async on tokio around a tested DNS codec.

## What it costs

- Depends on the picoquic C library and OpenSSL

## Problems with the evidence

- Loopback only; real resolvers impose query-rate limits that dominate throughput
- No hardware or version details
- Deprecated project

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> # [Deprecation notice](https://github.com/Mygod/slipstream-rust/discussions/111)
>
> — [github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe…](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md)

> All results below are end-to-end completion times in seconds (lower is better), averaged over 5 runs on local loopback. Payload: 10 MiB in each direction.
>
> — [github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe…](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md)

> | dnstt                                | 16.207 | 2.492 | | slipstream (C)                       | 5.332 | 1.096 | | slipstream-rust                      | 3.249 | 0.978 | | slipstream-rust (Authoritative mode) | 1.602 | 0.407 |
>
> — [github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe…](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md)

> See `scripts/bench` for scripts used for obtaining these results.
>
> — [github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe…](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md)

> - picoquic FFI integration for multipath QUIC support.
>
> — [github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe…](https://github.com/Mygod/slipstream-rust/blob/7de506b222c83ae97a19a618e33fe26899af1bd5/README.md)

</details>
